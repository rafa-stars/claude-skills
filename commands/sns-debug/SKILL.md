---
name: sns-debug
description: SNS自動投稿Botの障害調査・修正スキル。「投稿されていない」「自動投稿が動いていない」「Botが止まっている」「GitHub Actionsが失敗」「cron-jobが動かない」などの報告があった場合に使用する。parenting-bot、ai-news-bot、kabu-botの3プロジェクトに対応。投稿障害、API認証エラー、レート制限、GitHub Actions遅延、環境変数未設定などの問題を体系的に調査・修正する。
---

# SNS Bot Debug Skill

SNS自動投稿Botの障害を体系的に調査し、修正するためのスキル。

## 対象プロジェクト

| Bot | ローカルパス | GitHub リポジトリ |
|-----|-------------|------------------|
| parenting-bot | `C:\Users\takes\dev\parenting-bot` | `rafa-stars/parenting-bot` |
| ai-news-bot | `C:\Users\takes\dev\ai-news-bot` | `rafa-stars/ai-news-bot` |
| kabu-bot | `C:\Users\takes\dev\kabu-bot` | `rafa-stars/kabu-bot` |

## 調査手順

ユーザーが障害を報告したら、以下の順序で調査する。ユーザーにどのBotか聞く前に、文脈から判断できる場合はそのまま進める。

### Step 1: GitHub Actions ログ確認

```bash
# 直近の失敗ワークフローを確認
gh run list --repo rafa-stars/<bot-name> --status failure --limit 5

# 直近の全ワークフロー実行を確認（成功含む）
gh run list --repo rafa-stars/<bot-name> --limit 10

# 失敗したrunの詳細ログ
gh run view <run-id> --repo rafa-stars/<bot-name> --log-failed
```

確認ポイント:
- ワークフローが起動しているか（cron-job.orgからのトリガーが届いているか）
- 起動しているが途中でエラーになっているか
- エラーメッセージの内容

### Step 2: エラーパターンの特定

よくあるエラーパターンと対処法:

| パターン | エラーメッセージ例 | 対処法 |
|---------|-------------------|--------|
| API認証エラー | `401 Unauthorized`, `Invalid OAuth` | GitHub Secrets の値を確認・更新 |
| レート制限 | `429 Too Many Requests`, `Rate limit exceeded` | 投稿間隔の調整、リトライ待機時間の追加 |
| GitHub Actions遅延 | ワークフローが起動していない | cron-job.orgの設定確認、手動トリガーでテスト |
| 環境変数未設定 | `KeyError`, `Missing required env` | `gh secret list` で確認、不足分を登録 |
| トークン期限切れ | `Token expired`, `Invalid token` | トークンの再取得・更新 |
| APIサービス障害 | `503 Service Unavailable` | サービス側の障害か確認、リトライ |
| DB競合 | `database is locked`, `UNIQUE constraint` | concurrency group設定の確認 |

### Step 3: GitHub Secrets 確認

```bash
# 登録済みのSecretsを一覧表示
gh secret list --repo rafa-stars/<bot-name>
```

各Botで必要なSecrets:

**parenting-bot:**
- `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_TOKEN_SECRET`
- `THREADS_ACCESS_TOKEN`, `THREADS_USER_ID`
- `RAKUTEN_APP_ID`, `RAKUTEN_AFFILIATE_ID`
- `ANTHROPIC_API_KEY`
- `GEMINI_API_KEY`
- `DISCORD_WEBHOOK_URL`
- `CF_ACCOUNT_ID`, `CF_R2_ACCESS_KEY_ID`, `CF_R2_SECRET_ACCESS_KEY`
- `GH_PAT` (Threadsトークンリフレッシュ用)

**ai-news-bot:**
- `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_TOKEN_SECRET`
- `ANTHROPIC_API_KEY`
- `DISCORD_WEBHOOK_URL`

**kabu-bot:**
- `JQUANTS_EMAIL`, `JQUANTS_PASSWORD`
- `ANTHROPIC_API_KEY`
- `DISCORD_WEBHOOK_URL`
- `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN`
- `GH_PAT`

### Step 4: cron-job.org 確認

cron-job.orgはAPIアクセスできないため、ブラウザ操作で確認する。
確認ポイント:
- ジョブが有効(Enabled)になっているか
- 最終実行時刻と結果
- webhook URLが正しいか（`https://api.github.com/repos/rafa-stars/<bot-name>/dispatches`）
- 認証トークン(Bearer token)が有効か

### Step 5: 修正と手動テスト

問題を特定したら:
1. 修正を適用（コード修正、Secrets更新、設定変更）
2. コミット・プッシュ
3. 手動でワークフローをトリガーしてテスト:
```bash
gh workflow run <workflow-name>.yml --repo rafa-stars/<bot-name>
```
4. 実行結果を確認:
```bash
gh run list --repo rafa-stars/<bot-name> --limit 3
gh run view <run-id> --repo rafa-stars/<bot-name> --log
```

### Step 6: 結果報告

修正完了後、以下を報告する:
- 原因（何が問題だったか）
- 対処内容（何を修正したか）
- テスト結果（手動実行が成功したか）
- 残タスクの有無（次回の自動実行で問題ないか）
