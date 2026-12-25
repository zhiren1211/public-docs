## 概要

2026/12/21 の作業を振り返りつつ、行武が実施している並行改修の流れを整理しました。

## 【要点】

- Claude Codeのおかげで、並行での調査と修正を素早く実施できる
- PRごとに動作確認用DBとURLを用意できる仕組みを整備したおかげで、並行での動作確認も容易になった
  - 以前は人間が動作確認する際、PRごとにマイグレーションの適用状態を管理し、確認に必要なデータを準備するのが面倒だった
  - 本DBを複製してPRごとに独立したDBとコードが動くURLを用意できるようになり、動作確認のストレスが大幅に軽減された

## 1. 作業依頼

Claude CodeにIssueのURLを列挙して依頼する。

```sh
- https://github.com/zhiren1211/myproject/issues/1420
- https://github.com/zhiren1211/myproject/issues/712
- https://github.com/zhiren1211/myproject/issues/717
- https://github.com/zhiren1211/myproject/issues/722
- https://github.com/zhiren1211/myproject/issues/1110
- https://github.com/zhiren1211/myproject/issues/1602

これらのIssueを並行で調査し、問題が今も残っているか報告してください。
問題が残っている場合は、並行で修正を実施して、ドラフトPRを作成してください。
それぞれのドラフトPRの動作確認ができる環境とその操作手順を作成してください。
```

IssueごとにドラフトPRと動作確認用URLが出力される

- たとえば
  - https://github.com/zhiren1211/myproject/pull/1860 と http://dev-test.rs1.lvh.me:5113 のような形

## 2. 動作確認

- PRを1つ選んで、説明とコードを確認する
- 動作確認用URL `http://dev-test.rs{X}.lvh.me:{PPPP}` をブラウザで開く（XはPRごとの数字、PPPPはポート番号）
- PRの説明に従って、動作確認を実施する
  - 問題があれば、Claude Codeに修正を依頼する
  - 問題がなければ、PRをマージする
- 次のPRを選んで、同じ手順で動作確認を実施する

## 3. 結果

- 2026/12/21
  - `#717` がすでに対応済みで、それ以外5件のIssueが残っていた
  - 5件のIssueに対して並行での修正を依頼し、ドラフトPRを作成してもらった
  - 順番に動作確認を実施し、問題がなければPRをマージした
  - 6件のIssueはすべて解決済みとなった

## スクリプト

- `~/.local/bin/review-slot`

```text
#!/usr/bin/env bash
# review-slot — PR / ブランチごとに独立したローカル動作確認環境（スロット）を立てる個人用ツール。
#
# - コードは専用 worktree（既定 ~/myrepo/myproject-review/<name>）。本体の checkout は切り替えない。
# - DB は本体の管理DB＋全ワークスペースDBを pg_dump で複製した一時DB（rs<N>_*）。本体DBには書き込まない。
# - URL は <slug>.rs<N>.lvh.me。ホストが違うので cookie がスロット間・本体と混ざらない。
# - scheduler / worker は起動しない（複製データの Slack 等の連携先へ重複送信しないため）。
#
# 使い方は `review-slot help`。

set -euo pipefail

MAIN="${REVIEW_SLOT_MAIN:-$HOME/myrepo/myproject}"
WT_ROOT="${REVIEW_SLOT_WT_ROOT:-$HOME/myrepo/myproject-review}"
STATE="${REVIEW_SLOT_STATE:-$HOME/.local/share/review-slot}"
MAX_SLOT=9

die() { echo "review-slot: $*" >&2; exit 1; }
info() { echo "==> $*"; }

usage() {
  cat <<'EOF'
review-slot up <PR番号|ブランチ|worktreeパス> [--slot N] [--fresh] [--admin] [--no-install]
    スロットを作って起動する。既定は本体DBを複製（dev-test 等の手元データをそのまま使う）。
    --fresh   本体DBを複製せず、空DB＋seed:dev で作る（ブランチの migration が本体より古いとき）
    --admin   admin-web も起動する
review-slot ls                         スロット一覧
review-slot start|stop <name|N>        プロセスの起動／停止（DB・worktree はそのまま）
review-slot reset <name|N> [--fresh]   DB を作り直して再起動（本体DBを複製し直す）
review-slot update <name|N>            PR の最新コミットを取り込み、依存更新・migration・再起動
review-slot logs <name|N> [api|web|admin]
review-slot down <name|N>              停止し、一時DBを DROP、自分で作った worktree を削除
EOF
}

# ---------------------------------------------------------------- helpers

pg_container() {
  local id
  id="$(docker compose -f "$MAIN/docker-compose.yml" ps -q postgres 2>/dev/null || true)"
  [ -n "$id" ] || die "Docker の postgres コンテナが起動していない（$MAIN で docker compose up -d）"
  echo "$id"
}

psql_c() { # psql_c <db> <sql>
  docker exec -i "$(pg_container)" psql -U postgres -d "$1" -v ON_ERROR_STOP=1 -Atqc "$2"
}

slot_dir() { echo "$STATE/slots/$1"; }
meta_get() { # meta_get <slot> <key>
  sed -n "s/^$2=//p" "$(slot_dir "$1")/meta" 2>/dev/null | head -1
}

resolve_slot() { # 名前 or 番号 → スロット番号
  local q="$1" d n
  if [[ "$q" =~ ^[0-9]+$ ]] && [ -d "$(slot_dir "$q")" ]; then echo "$q"; return; fi
  for d in "$STATE"/slots/*; do
    [ -d "$d" ] || continue
    n="$(basename "$d")"
    if [ "$(meta_get "$n" name)" = "$q" ]; then echo "$n"; return; fi
  done
  die "スロットが見つからない: $q（review-slot ls で確認）"
}

ports_for() { # ports_for <slot> → "api web admin"
  echo "$((8000 + 10 * $1)) $((5173 + 10 * $1)) $((5174 + 10 * $1))"
}

port_busy() { lsof -nP -iTCP:"$1" -sTCP:LISTEN >/dev/null 2>&1; }

free_slot() {
  local n a w m
  for n in $(seq 1 $MAX_SLOT); do
    [ -d "$(slot_dir "$n")" ] && continue
    read -r a w m <<<"$(ports_for "$n")"
    port_busy "$a" || port_busy "$w" || port_busy "$m" || { echo "$n"; return; }
  done
  die "空きスロットが無い（review-slot down で片付ける）"
}

kill_tree() {
  local pid="$1" c
  for c in $(pgrep -P "$pid" 2>/dev/null || true); do kill_tree "$c"; done
  kill "$pid" 2>/dev/null || true
}

alive() { [ -n "${1:-}" ] && kill -0 "$1" 2>/dev/null; }

# ---------------------------------------------------------------- worktree

prepare_worktree() { # prepare_worktree <target> → 標準出力に "path owned name"
  local target="$1" path name branch line cur
  if [ -d "$target" ] && git -C "$target" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
    path="$(cd "$target" && pwd)"
    echo "$path 0 $(basename "$path")"; return
  fi
  if [[ "$target" =~ ^[0-9]+$ ]]; then
    name="pr-$target"
    path="$WT_ROOT/$name"
    if [ ! -d "$path" ]; then
      git -C "$MAIN" fetch -q origin "pull/$target/head" >&2
      mkdir -p "$WT_ROOT"
      git -C "$MAIN" worktree add -q --detach "$path" FETCH_HEAD >&2
    fi
    echo "$path 1 $name"; return
  fi
  # ブランチ名: 既にどこかの worktree で checkout 済みならそこを使う（agent の worktree 等）
  branch="$target"
  cur=""
  while IFS= read -r line; do
    case "$line" in
      "worktree "*) cur="${line#worktree }" ;;
      "branch refs/heads/$branch") [ "$cur" != "$MAIN" ] && { echo "$cur 0 $(basename "$cur")"; return; } ;;
    esac
  done < <(git -C "$MAIN" worktree list --porcelain)
  name="$(echo "$branch" | tr '/' '-')"
  path="$WT_ROOT/$name"
  if [ ! -d "$path" ]; then
    git -C "$MAIN" fetch -q origin "$branch" >&2 2>/dev/null || true
    mkdir -p "$WT_ROOT"
    if git -C "$MAIN" rev-parse -q --verify "origin/$branch" >/dev/null; then
      git -C "$MAIN" worktree add -q --detach "$path" "origin/$branch" >&2
    else
      git -C "$MAIN" worktree add -q --detach "$path" "$branch" >&2
    fi
  fi
  echo "$path 1 $name"
}

link_envs() { # 本体の .env を symlink（コピーしないので秘密情報が増えず、本体の変更にも追随する）
  local wt="$1" rel
  for rel in apps/api/.env apps/web/.env apps/admin-web/.env; do
    if [ -f "$MAIN/$rel" ] && [ ! -e "$wt/$rel" ]; then
      ln -s "$MAIN/$rel" "$wt/$rel"
    fi
  done
}

install_deps() {
  local wt="$1"
  info "依存インストール（pnpm / uv）"
  (cd "$wt" && pnpm install --frozen-lockfile --prefer-offline >/dev/null)
  (cd "$wt/apps/api" && uv sync -q)
}

# ---------------------------------------------------------------- env / DB

main_py() { # 本体 apps/api の設定値を読む（.env を直接パースしない）
  (cd "$MAIN/apps/api" && uv run -q python -c "$1")
}

write_env() { # write_env <slot>
  local n="$1" d api web admin url
  d="$(slot_dir "$n")"
  read -r api web admin <<<"$(ports_for "$n")"
  url="$(main_py "
from sqlalchemy.engine import make_url
from src.config import settings
print(make_url(settings.database_url).set(database='rs${n}_management').render_as_string(hide_password=False))")"
  mkdir -p "$d/uploads"
  umask 077
  cat >"$d/env" <<EOF
DATABASE_URL=$url
DATABASE_NAME=rs${n}_management
WORKSPACE_DB_NAME_PREFIX=rs${n}_workspace_
WORKSPACE_WEB_BASE_URL_TEMPLATE=http://{slug}.rs${n}.lvh.me:$web
COOKIE_DOMAIN=
FILE_STORAGE_LOCAL_DIR=$d/uploads
API_PORT=$api
WEB_PORT=$web
ADMIN_WEB_PORT=$admin
EOF
}

with_env() { # with_env <slot> <cmd...>
  local n="$1"; shift
  ( set -a; . "$(slot_dir "$n")/env"; set +a; "$@" )
}

drop_slot_dbs() {
  local n="$1" db
  for db in $(psql_c postgres "select datname from pg_database where datname like 'rs${n}\_%'"); do
    [[ "$db" =~ ^rs${n}_ ]] || continue
    psql_c postgres "drop database if exists \"$db\" with (force)"
  done
}

clone_db() { # clone_db <src> <dst>
  local c; c="$(pg_container)"
  psql_c postgres "create database \"$2\""
  docker exec "$c" pg_dump -U postgres -Fc "$1" | docker exec -i "$c" pg_restore -U postgres -d "$2" --no-owner --no-acl
}

clone_from_main() {
  local n="$1" src_mgmt ws
  src_mgmt="$(main_py "
from sqlalchemy.engine import make_url
from src.config import settings
print(make_url(settings.database_url).database)")"
  info "本体DBを複製: $src_mgmt → rs${n}_management"
  clone_db "$src_mgmt" "rs${n}_management"
  for ws in $(psql_c "rs${n}_management" "select database_name from workspace_database_configs order by database_name"); do
    info "  $ws → rs${n}_$ws"
    clone_db "$ws" "rs${n}_$ws"
  done
  psql_c "rs${n}_management" "update workspace_database_configs set database_name = 'rs${n}_' || database_name"
}

check_revisions() { # 複製DBの alembic revision がブランチに存在するか（古いブランチでは存在しない）
  local n="$1" wt="$2" mrev wrevs
  mrev="$(psql_c "rs${n}_management" "select version_num from alembic_version" | tr '\n' ' ')"
  wrevs=""
  for ws in $(psql_c "rs${n}_management" "select database_name from workspace_database_configs"); do
    wrevs="$wrevs $(psql_c "$ws" "select version_num from alembic_version" | tr '\n' ' ')"
  done
  (cd "$wt/apps/api" && uv run -q python - "$mrev" "$wrevs" <<'PY'
import sys
from alembic.config import Config
from alembic.script import ScriptDirectory
bad = []
for ini, loc, revs in (
    ("alembic.ini", "alembic", sys.argv[1]),
    ("alembic_workspace/alembic.ini", "alembic_workspace", sys.argv[2]),
):
    cfg = Config(ini)
    cfg.set_main_option("script_location", loc)
    script = ScriptDirectory.from_config(cfg)
    known = {r.revision for r in script.walk_revisions()}
    bad += [f"{loc}:{r}" for r in set(revs.split()) if r not in known]
if bad:
    print("このブランチが知らない revision:", " ".join(sorted(bad)))
    sys.exit(1)
PY
  )
}

build_db() { # build_db <slot> <wt> <fresh:0|1>
  local n="$1" wt="$2" fresh="$3"
  drop_slot_dbs "$n"
  if [ "$fresh" = 1 ]; then
    psql_c postgres "create database \"rs${n}_management\""
    info "migration（空DB）"
    with_env "$n" bash -c "cd '$wt/apps/api' && uv run -q python -m src.migrate_main" >"$(slot_dir "$n")/migrate.log" 2>&1 \
      || die "migration 失敗（$(slot_dir "$n")/migrate.log）"
    info "seed:dev"
    with_env "$n" bash -c "cd '$wt/apps/api' && uv run -q python -m seeds.dev" >"$(slot_dir "$n")/seed.log" 2>&1 \
      || die "seed 失敗（$(slot_dir "$n")/seed.log）"
    return
  fi
  clone_from_main "$n"
  if ! check_revisions "$n" "$wt"; then
    echo "  → ブランチが本体DBより古い。PR 側で main をマージするか、--fresh で作り直す。" >&2
    exit 1
  fi
  info "migration（ブランチの head へ）"
  with_env "$n" bash -c "cd '$wt/apps/api' && uv run -q python -m src.migrate_main" >"$(slot_dir "$n")/migrate.log" 2>&1 \
    || die "migration 失敗（$(slot_dir "$n")/migrate.log）"
}

# ---------------------------------------------------------------- processes

start_slot() {
  local n="$1" d wt api web admin
  d="$(slot_dir "$n")"; wt="$(meta_get "$n" wt)"
  read -r api web admin <<<"$(ports_for "$n")"
  stop_slot "$n" quiet
  for p in "$api" "$web"; do port_busy "$p" && die "ポート $p が使用中"; done
  with_env "$n" nohup bash -c "cd '$wt/apps/api' && exec uv run uvicorn src.main:app --reload --host 127.0.0.1 --port $api" >"$d/api.log" 2>&1 &
  echo $! >"$d/api.pid"
  with_env "$n" nohup bash -c "cd '$wt/apps/web' && exec pnpm exec vite --strictPort" >"$d/web.log" 2>&1 &
  echo $! >"$d/web.pid"
  if [ "$(meta_get "$n" admin)" = 1 ]; then
    with_env "$n" nohup bash -c "cd '$wt/apps/admin-web' && exec pnpm exec vite --strictPort" >"$d/admin.log" 2>&1 &
    echo $! >"$d/admin.pid"
  fi
  if ! port_busy 50000; then
    echo "  注意: fake-idp(50000) が起動していない。OIDC ログインするなら本体で pnpm dev を起動しておく。" >&2
  fi
  show_urls "$n"
}

stop_slot() {
  local n="$1" d f
  d="$(slot_dir "$n")"
  for f in "$d"/*.pid; do
    [ -f "$f" ] || continue
    kill_tree "$(cat "$f")"
    rm -f "$f"
  done
  [ "${2:-}" = quiet ] || info "停止: スロット $n"
}

show_urls() {
  local n="$1" api web admin slugs s
  read -r api web admin <<<"$(ports_for "$n")"
  slugs="$(psql_c "rs${n}_management" "select slug from workspaces order by slug" 2>/dev/null | tr '\n' ' ')"
  echo "スロット $n [$(meta_get "$n" name)]  $(meta_get "$n" wt)"
  for s in $slugs; do echo "  http://$s.rs$n.lvh.me:$web"; done
  [ "$(meta_get "$n" admin)" = 1 ] && echo "  admin: http://admin.rs$n.lvh.me:$admin"
  echo "  ログ: review-slot logs $(meta_get "$n" name) [api|web]"
}

# ---------------------------------------------------------------- commands

cmd_up() {
  local target="" n="" fresh=0 admin=0 install=1 out wt owned name d
  while [ $# -gt 0 ]; do
    case "$1" in
      --slot) n="$2"; shift ;;
      --fresh) fresh=1 ;;
      --admin) admin=1 ;;
      --no-install) install=0 ;;
      -*) die "不明なオプション: $1" ;;
      *) target="$1" ;;
    esac
    shift
  done
  [ -n "$target" ] || die "対象（PR番号・ブランチ・worktreeパス）を指定する"
  out="$(prepare_worktree "$target")"
  read -r wt owned name <<<"$out"
  [ "$wt" != "$MAIN" ] || die "本体の checkout はスロットにしない"
  for d in "$STATE"/slots/*; do
    [ -d "$d" ] && [ "$(sed -n 's/^wt=//p' "$d/meta")" = "$wt" ] && die "既にスロット $(basename "$d") で使用中（review-slot start/reset $name）"
  done
  [ -n "$n" ] || n="$(free_slot)"
  [ -d "$(slot_dir "$n")" ] && die "スロット $n は使用中"
  mkdir -p "$(slot_dir "$n")"
  printf 'name=%s\nref=%s\nwt=%s\nowned=%s\nadmin=%s\n' "$name" "$target" "$wt" "$owned" "$admin" >"$(slot_dir "$n")/meta"
  info "スロット $n: $name ($(git -C "$wt" log -1 --format='%h %s'))"
  link_envs "$wt"
  [ "$install" = 1 ] && install_deps "$wt"
  write_env "$n"
  build_db "$n" "$wt" "$fresh"
  start_slot "$n"
}

cmd_ls() {
  local d n api web st
  printf '%-4s %-36s %-10s %-6s %s\n' SLOT NAME COMMIT STATE WEB
  for d in "$STATE"/slots/*; do
    [ -d "$d" ] || continue
    n="$(basename "$d")"
    read -r api web _ <<<"$(ports_for "$n")"
    st=stopped
    alive "$(cat "$d/api.pid" 2>/dev/null || true)" && st=running
    printf '%-4s %-36s %-10s %-6s %s\n' "$n" "$(meta_get "$n" name)" \
      "$(git -C "$(meta_get "$n" wt)" rev-parse --short HEAD 2>/dev/null || echo '?')" "$st" \
      "http://<slug>.rs$n.lvh.me:$web"
  done
}

cmd_update() {
  local n wt name ref
  n="$(resolve_slot "$1")"; wt="$(meta_get "$n" wt)"; name="$(meta_get "$n" name)"; ref="$(meta_get "$n" ref)"
  if [ "$(meta_get "$n" owned)" = 1 ]; then
    [ -z "$(git -C "$wt" status --porcelain --untracked-files=no)" ] || die "worktree に未コミット変更がある: $wt"
    if [[ "$ref" =~ ^[0-9]+$ ]]; then
      git -C "$wt" fetch -q origin "pull/$ref/head" && git -C "$wt" checkout -q --detach FETCH_HEAD
    elif git -C "$wt" fetch -q origin "$ref" 2>/dev/null; then
      git -C "$wt" checkout -q --detach FETCH_HEAD
    else
      echo "  注意: origin に $ref が無いので checkout は更新しない" >&2
    fi
  else
    echo "  既存 worktree（自分で作ったものではない）なのでコードは更新しない。migration と再起動のみ。" >&2
  fi
  info "$(git -C "$wt" log -1 --format='%h %s')"
  install_deps "$wt"
  stop_slot "$n" quiet
  with_env "$n" bash -c "cd '$wt/apps/api' && uv run -q python -m src.migrate_main" >"$(slot_dir "$n")/migrate.log" 2>&1 \
    || die "migration 失敗（$(slot_dir "$n")/migrate.log）。必要なら review-slot reset $name"
  start_slot "$n"
}

cmd_down() {
  local n wt
  n="$(resolve_slot "$1")"; wt="$(meta_get "$n" wt)"
  stop_slot "$n"
  info "一時DBを削除"
  drop_slot_dbs "$n"
  if [ "$(meta_get "$n" owned)" = 1 ] && [ -d "$wt" ]; then
    if [ -n "$(git -C "$wt" status --porcelain --untracked-files=no)" ]; then
      echo "  worktree に未コミット変更があるので残す: $wt" >&2
    else
      git -C "$MAIN" worktree remove --force "$wt"
      info "worktree 削除: $wt"
    fi
  fi
  rm -rf "$(slot_dir "$n")"
}

case "${1:-help}" in
  up) shift; cmd_up "$@" ;;
  ls) cmd_ls ;;
  start) n="$(resolve_slot "${2:?}")"; start_slot "$n" ;;
  stop) n="$(resolve_slot "${2:?}")"; stop_slot "$n" ;;
  reset)
    n="$(resolve_slot "${2:?}")"; fresh=0; [ "${3:-}" = --fresh ] && fresh=1
    stop_slot "$n" quiet; build_db "$n" "$(meta_get "$n" wt)" "$fresh"; start_slot "$n" ;;
  update) cmd_update "${2:?}" ;;
  logs) n="$(resolve_slot "${2:?}")"; tail -n 100 -f "$(slot_dir "$n")/${3:-api}.log" ;;
  down) cmd_down "${2:?}" ;;
  help|-h|--help) usage ;;
  *) usage; exit 1 ;;
esac
```

## 他リポジトリで同じようなものを作る場合

Claude Codeに以下のプロンプトで依頼すれば、同じようなスクリプトを作ってくれると思います。

```
PR やブランチごとに独立したローカル動作確認環境（スロット）を立てる個人用 CLI `review-slot` を作ってください。
複数のドラフト PR を並行して人間が動作確認できるようにするのが目的です。

## 要件
- コード：PR ごとに専用の git worktree を作る。本体の checkout は切り替えない。
- DB：本体のローカル DB を pg_dump/pg_restore（またはこのスタックの同等手段）で複製した一時 DB を使い、その PR のブランチの migration
を適用する。本体 DB には書き込まない。
  - 複製元 DB の migration revision をブランチ側が知らない（ブランチが古い）ときは検出して止める。
  - `--fresh` を付けたら空の DB に migration と seed を入れて作る。
- ポート：スロット番号 N から api/web のポートを決める（例：8000+10N）。使用中なら別のスロットにする。
- URL：`http://<slug>.rs<N>.lvh.me:<port>` のようにスロットごとにホスト名を分け、cookie がスロット間や本体と混ざらないようにする。
- 副作用の遮断：scheduler、キューの worker、外部通知（Slack・メールなど）は起動しない。複製したデータの連携先へ二重送信しないため。
- 秘密情報：`.env` はコピーせず、本体の `.env` への symlink にする。スロット固有の値（DB 名、ポート、ベース
URL、アップロード先など）だけを別ファイルで上書きする。
- コマンド：up <PR番号|ブランチ|パス> / ls / start / stop / reset [--fresh] / update / logs / down
  - down は一時 DB を DROP し、自分で作った worktree だけ削除する（未コミットの変更があれば残す）。
- 配置先は ~/.local/bin/review-slot。状態は ~/.local/share/review-slot に置く。

## 進め方
1. 実装の前にリポジトリを調べ、次の点を報告してください：
    開発サーバーの起動方法、DB の種類と接続設定の読み方、migration と seed のコマンド、
    cookie の domain 設定、テナントごとに DB を分けているか、起動時に外部へ送信する処理（ジョブ・通知）とその止め方、
    ホスト名やベース URL を環境変数で変えられるか。
2. 上の要件をこのリポジトリでどう実現するか、計画として示してください。
    アプリ側の変更が必要な箇所（例：DB 名の接頭辞やベース URL
を環境変数で上書きできるようにする）は、計画の中で明示して確認を取ってください。
3. 承認後に実装し、実際に 2 スロットを同時に起動して、別々の URL・DB で動くこと、本体 DB が変わっていないことを確認してください。

参考として、別のリポジトリで実際に動いているスクリプトを貼ります（スタックが違うので、構造の参考にとどめてください）：
<スクリプト全文>
```
