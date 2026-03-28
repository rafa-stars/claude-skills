---
name: github-secrets-setup
description: GitHub Secretsの一括管理スキル。「GitHub Secretsの登録」「API鍵の設定」「シークレットの確認」「環境変数の登録」「キーの更新」などの依頼があった場合に使用する。リポジトリのGitHub Secretsの確認・登録・更新を効率的に行う。全Botプロジェクト（parenting-bot、ai-news-bot、kabu-bot）に対応。
---

# GitHub Secrets 管理スキル

GitHub Secretsの確認・登録・更新を効率的に行う。

## 対象リポジトリ

| Bot | リポジトリ |
|-----|-----------|
| parenting-bot | `rafa-stars/parenting-bot` |
| ai-news-bot | `rafa-stars/ai-news-bot` |
| kabu-bot | `rafa-stars/kabu-bot` |

## コマンド一覧

### 現在のSecrets確認
```bash
gh secret list --repo rafa-stars/<bot-name>
```

### Secret登録・更新
```bash
# 値を直接指定
gh secret set SECRET_NAME --repo rafa-stars/<bot-name> --body "secret-value"

# ファイルから読み込み
gh secret set SECRET_NAME --repo rafa-stars/<bot-name> < secret-file.txt
```

### Secret削除
```bash
gh secret delete SECRET_NAME --repo rafa-stars/<bot-name>
```

## 各Botの必須Secrets一覧

### parenting-bot
| Secret名 | 用途 | 取得元 |
|-----------|------|--------|
| `X_API_KEY` | X API Consumer Key | X Developer Portal |
| `X_API_SECRET` | X API Consumer Secret | X Developer Portal |
| `X_ACCESS_TOKEN` | X APIアクセストークン | X Developer Portal |
| `X_ACCESS_TOKEN_SECRET` | X APIアクセストークンSecret | X Developer Portal |
| `X_BEARER_TOKEN` | X APIベアラートークン | X Developer Portal |
| `THREADS_ACCESS_TOKEN` | Threads APIトークン | Meta Developer |
| `THREADS_USER_ID` | ThreadsユーザーID | Meta Developer |
| `RAKUTEN_APP_ID` | 楽天APIアプリID | 楽天 Webサービス |
| `RAKUTEN_AFFILIATE_ID` | 楽天アフィリエイトID | 楽天アフィリエイト |
| `ANTHROPIC_API_KEY` | Claude API Key | Anthropic Console |
| `GEMINI_API_KEY` | Gemini API Key | Google AI Studio |
| `OPENAI_API_KEY` | OpenAI API Key | OpenAI Platform |
| `DISCORD_WEBHOOK_URL` | Discord通知用Webhook | Discord Server Settings |
| `CF_ACCOUNT_ID` | Cloudflare Account ID | Cloudflare Dashboard |
| `CF_R2_ACCESS_KEY_ID` | R2 Access Key | Cloudflare R2 |
| `CF_R2_SECRET_ACCESS_KEY` | R2 Secret Key | Cloudflare R2 |
| `GH_PAT` | GitHub Personal Access Token | GitHub Settings > Developer |
| `IG_ACCESS_TOKEN` | Instagram APIトークン | Meta Developer |
| `IG_USER_ID` | InstagramユーザーID | Meta Developer |
| `FB_APP_SECRET` | Facebook App Secret | Meta Developer |

### ai-news-bot
| Secret名 | 用途 |
|-----------|------|
| `X_API_KEY` | X API Consumer Key |
| `X_API_SECRET` | X API Consumer Secret |
| `X_ACCESS_TOKEN` | X APIアクセストークン |
| `X_ACCESS_TOKEN_SECRET` | X APIアクセストークンSecret |
| `ANTHROPIC_API_KEY` | Claude API Key |
| `DISCORD_WEBHOOK_URL` | Discord通知用Webhook |

### kabu-bot
| Secret名 | 用途 |
|-----------|------|
| `JQUANTS_EMAIL` | J-Quants登録メールアドレス |
| `JQUANTS_PASSWORD` | J-Quantsパスワード |
| `ANTHROPIC_API_KEY` | Claude API Key |
| `DISCORD_WEBHOOK_URL` | Discord通知用Webhook |
| `TURSO_DATABASE_URL` | Turso DB接続URL |
| `TURSO_AUTH_TOKEN` | Turso認証トークン |
| `GH_PAT` | GitHub Personal Access Token |

## 操作フロー

### 新規プロジェクトセットアップ時
1. `gh secret list` で現状確認
2. 必須Secrets一覧と照合して不足分を特定
3. ユーザーに必要な値を確認（API鍵の取得が必要な場合はガイド）
4. `gh secret set` で一括登録
5. 登録後に `gh secret list` で確認

### トラブルシュート時
1. `gh secret list` で登録済みSecrets確認
2. 必須一覧と照合して不足分を特定
3. ワークフローログでどのSecret関連のエラーか特定
4. 更新が必要なSecretを特定し、更新手順をガイド

### トークン更新時
特にThreads/Instagramのトークンは期限切れしやすい:
1. Meta Graph API Explorerで新しいトークンを取得
2. 短期トークンを長期トークンに変換
3. `gh secret set` で更新
