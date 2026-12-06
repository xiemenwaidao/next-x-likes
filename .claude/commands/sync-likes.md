---
description: いいね同期を一気通貫で実行 (S3 取得 → JSON 整形 → db migrate → AI 分類 → 記事要約 → embed → build → push)
---

# /sync-likes — いいね同期タスク

next-x-likes の新しいいいねを S3 から取り込み、検索・カテゴリ閲覧に出るところまで
一括で流して本番 Vercel デプロイまで持っていく。

以前は S3 取得〜JSON 整形を GitHub Actions の定時バッチでやっていたが、2026-12 から
**すべてローカルで実行**する運用に変えた (Actions の schedule は停止済み)。
Claude アプリの予約タスクが **毎朝 4 時** にこの skill を起動する。
ユーザーから「いいね同期して」「ローカル同期」と手動で呼ばれることもある。

この skill が起動したら、ユーザーに確認を取らずに最後まで走り切る。
予約タスクからの起動は無人なので、**途中でユーザーに質問・提案して止まらない**。

## 前提

- 作業ディレクトリは main repo root (`MAIN_ROOT=$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")`、
  現 PC では `/Users/dwk/dev/next-x-likes`) が基本。予約タスクはここで動く
- S3 認証 (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_REGION` / `AWS_BUCKET_NAME`) は
  `$MAIN_ROOT/.env` にある (gitignore 済み、git 追跡外)。worktree には `.env` が無いので、
  worktree から実行する場合は `DOTENV_CONFIG_PATH="$MAIN_ROOT/.env"` を付けて `json:dl` を流す
- worktree では `main` が main repo root 側で checkout 済みのため `git checkout main` は失敗する。
  step 1 / step 9 の worktree 用手順を使う
- worktree から実行する場合、親階層 (main repo root) の `.eslintrc.json` が
  ビルド時に lint をスキップさせる罠あり (step 8 で退避)
- 依存 (`node_modules`) が無ければ先に `pnpm install`。embedding モデル
  (Xenova/multilingual-e5-small) は初回 `pnpm ai:embed` 時に `~/.cache/huggingface` へ自動 DL される

## 手順

### 1. main 取り込み

```bash
# main repo root で実行している場合
git checkout main && git pull --ff-only origin main

# worktree で実行している場合 (作業ブランチを origin/main に追従させる)
git fetch origin main && git merge --ff-only origin/main
```

pull が失敗したら (ローカルに未 push の commit がある等) 無理に解決せず、状況を報告して終了する。

### 2. S3 → JSON (旧 GitHub Actions の処理)

順番に流す。どれかが失敗したらそこで止めて報告する (後続は前段の出力に依存する)。

```bash
pnpm json:dl                   # S3 から新 likes を pull (worktree なら DOTENV_CONFIG_PATH を付ける)
pnpm json:conv                 # 日別 JSON に整形
pnpm json:remove-duplicates
pnpm json:fetch-tweet          # X CDN syndication API で本文・メディアを enrich
pnpm json:build-index          # tweet-index.json
pnpm json:build-activity       # 直近 7 日のアクティビティグラフ用
```

- `json:dl` は取り込み済みの S3 オブジェクトを **S3 から削除する** (取り消せない)。
  テスト目的で走らせない。実行したら step 9 で必ず commit + push まで持っていく
  (取り込んだ raw JSON と `src/scripts/last-sync.txt` がローカルにしか無い状態を残さない)
- 新しい S3 ファイルが 0 件でも、後続 (未分類の残りなど) があり得るので step 3 以降は続ける

### 3. 現状確認 (最初に 1 行報告)

```bash
sqlite3 data/likes.db "SELECT
  COUNT(*) AS total,
  SUM(CASE WHEN parent_category IS NULL AND manual_override=0 AND private=0 AND notfound=0 THEN 1 ELSE 0 END) AS unclassified,
  SUM(CASE WHEN embedding IS NULL THEN 1 ELSE 0 END) AS no_embedding
FROM likes;"
```

報告フォーマット例: `現状 total=12091 unclassified=13 no_embedding=13 — 同期開始します`

### 4. JSON → SQLite (idempotent upsert)

```bash
pnpm db:migrate
```

直後に step 3 のクエリを再実行して、増えた unclassified / no_embedding を把握する。

### 5. AI 分類 (unclassified > 0 のときのみ)

- `Agent` ツールで `subagent_type: like-classifier` を起動 (model 指定不要、agent 側で `sonnet` 固定)。
  1 回 50 件。prompt は `.claude/agents/like-classifier.md` の SUBAGENT PROMPT セクション
  (または「N 件処理して DB に書き戻して」の一文) でよい。
- サブエージェントが完了したら DB を再確認し、残件があれば次バッチを **順番に** 起動する
  (並列にしない。同じ未処理行を取り合う)。
- 1 回の実行で回すのは **最大 10 バッチ (500 件)** まで。それでも残る分は次回の実行に回して先へ進む
  (未分類でも検索には出るので、build / push を止めない)。

### 6. X 記事 (Articles) の本文取得 + 要約 (新しい記事ツイートがあるときのみ)

```bash
pnpm db:fetch-articles
sqlite3 data/likes.db "SELECT COUNT(*) FROM articles WHERE status='ok' AND summary_ja IS NULL;"
```

- `db:fetch-articles` は未取得の記事ツイート (引用含む) だけを FxTwitter API から取る (1 件 1 秒間隔)
- 要約未作成が 1 件以上あれば `Agent` で `subagent_type: article-summarizer` を起動
  (定義は `.claude/agents/article-summarizer.md`。`--shard 0 --shards 1`、結果ファイルは scratchpad 配下を指定)。
  30 件を超える場合は shard を分けて並列起動してよい
- サイトに出すのはタイトル / 冒頭プレビュー / 要約のみ。**本文 (body_text) はサイトに出さない** (著作権)

### 7. embedding + 庭 stats

```bash
pnpm ai:embed            # no_embedding > 0 のときのみ。multilingual-e5-small で 384 次元
pnpm json:build-garden   # トップ「讚の庭」用 public/garden-stats.json (分類後の DB で花色比率を集計)
```

### 8. 検索アセット再生成 + 静的ビルド

親 eslintrc の衝突を回避してビルド。**ビルドが失敗しても eslintrc は必ず戻す**:

```bash
MAIN_ROOT=$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")
IS_WORKTREE=$([ "$MAIN_ROOT" != "$(git rev-parse --show-toplevel)" ] && echo 1)
[ -n "$IS_WORKTREE" ] && mv "$MAIN_ROOT/.eslintrc.json" /tmp/parent-eslintrc.json.bak 2>/dev/null
pnpm build
BUILD_EXIT=$?
[ -n "$IS_WORKTREE" ] && mv /tmp/parent-eslintrc.json.bak "$MAIN_ROOT/.eslintrc.json" 2>/dev/null
[ $BUILD_EXIT -ne 0 ] && echo "BUILD FAILED" && exit $BUILD_EXIT
```

- `pnpm build` 先頭の `build-search-assets.ts` で `public/data/*.gz` 5 個 (search-index / likes-meta / embeddings / embeddings-meta / articles) が再生成される (gitignore 対象、Vercel の prebuild でも作られる)
- 390 ページ前後の static 生成が出れば成功 (内訳: `/archive/[page]` 370 + カテゴリ 11 + その他)
- **ビルドが失敗した場合**: 原因がデータ由来ならそのまま報告。コード由来 (lint エラー等) なら
  無人実行では直さず、step 9 の commit + push だけは行う (データの取り込みを失わないため。
  Vercel 側のビルドも同じ理由で落ちるので、報告に必ず書く)

### 9. データ差分をコミット + push

対象はパイプラインが書き換えるファイルだけ。`git add .` は使わない
(main repo root には他作業の未コミット変更が残っていることがある)。

```bash
git add src/assets/data/x/likes src/content src/scripts/last-sync.txt \
  public/activity-data.json public/garden-stats.json data/likes.db
git diff --staged --quiet && echo "NO CHANGES"
```

差分があれば 1 コミットにまとめる:

```bash
git commit -m "🔧 chore: いいね同期 (+N 件、分類 + embedding)"
git push origin main          # main repo root の場合
git push origin HEAD:main     # worktree の場合
```

- push が non-fast-forward で弾かれたら `git pull --rebase origin main` → 再 push を 1 回だけ試す。
  それでもダメなら報告して終了 (force-push しない)

**コミット時の罠**:

- gitmoji は `.cz-config.cts` の許可リストから選ぶ。`🤖` は弾かれる。
  使ってよいのは `🔧 chore` / `⚡️ perf` / `🐛 fix` / `✨ feat` / `💄 style` / `📝 docs` など
- commit メッセージ **本文** に `xxx:yyy` を書くと commitlint-config-gitmoji が
  gitmoji shortcode と誤認する。例: `pnpm db:migrate` → `pnpm db migrate` のように
  コロンを抜くか言い換える

### 10. 完了報告

Vercel デプロイは数分かかる。報告は **「あとは Vercel 待ち」** で終わる。
即確認したい場合のみ (省略可):

```bash
curl -sL "https://z.xiemen.me/data/likes-meta.json.gz" | gunzip | \
  python3 -c "import json,sys; d=json.load(sys.stdin); print('latest:', max(m[\"l\"] for m in d), 'total:', len(d))"
```

## 最終報告フォーマット (6-10 行)

- S3 取得: 新規 N ファイル
- 現状 → 同期後の総件数差分 (+N 件)
- 分類処理: N 件 → 残未分類 N 件
- 記事: 本文取得 N 件 / 要約 N 件 (新規があった場合のみ)
- embedding 付与: N 件 → 残未 embedding N 件
- ビルド成否
- コミット hash (短形式) と push 完了 (差分なしならその旨)
- Vercel デプロイ待ち

## してはいけないこと

- `json:dl` をテスト目的で流す / 流した後に commit + push せず終わる (S3 側は削除済みでデータを失う)
- 親 worktree の eslintrc を戻し忘れる (他作業に影響)
- `git add .` で無関係な未コミット変更を巻き込む
- gitmoji 許可リスト外を使った commit を試行する
- commit body に `xxx:yyy` を書いて gitlint で弾かれる
- force-push
- AI 分類サブエージェントを並列に起動する / 1 回の実行で 10 バッチを超えて回す
- AI 分類サブエージェントが投げたツイート個別の内容をユーザー向けにエコーする (コンテキスト汚染)
