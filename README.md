# claude-skills

Claude Code の汎用スキル集。複数プロジェクト・複数PCで共通利用するスキルを管理する。

## 構成

```
commands/
├── cross-review/         # GPT+Claudeデュアルレビュー
├── github-secrets-setup/ # GitHub Secrets管理
├── sns-debug/            # SNS Bot障害調査
├── neta-extract/         # ①会話からノウハウ（判断ネタ）を抽出して台帳へ
├── neta-to-draft/        # ②台帳のネタをXスレッド・note原稿へ変換
├── sns-draft-post/       # ③完成原稿をブラウザ操作で下書き保存
├── saas-mcp-verify/      # SaaS・MCPを自分のテナントで安全に実機検証して記録
└── x-bookmark-article/   # 検証記録をX長文記事（保存される型）に書き起こす
```

## 発信パイプライン（neta-extract → neta-to-draft → sns-draft-post）

情シス実務のノウハウを発信に変換する3段構成。各スキルは独立して呼べる。

```
実務の会話（Claude Code / claude.ai）
  ↓ neta-extract
ネタ台帳.md（判断ネタ＋技術メモ）
  ↓ neta-to-draft
コンテンツ素材集.md（Xスレッド原稿 / note原稿）
  ↓ sns-draft-post
X・noteの下書き → 承認 → 公開 → 投稿ログ.md
```

検証もの（SaaS・MCPの実機検証）は `saas-mcp-verify` でレポートを作り、
長文記事にする場合は `x-bookmark-article`（5ポストのスレッドは `neta-to-draft`）。

参照する設定ファイルは `C:\Users\takes\Downloads\` 配下。

| ファイル | 役割 |
|---|---|
| `ネタ台帳.md` | ノウハウの蓄積先 |
| `発信戦略.md` | ブランド軸・変換ロジック・セット表・マネタイズ導線 |
| `編集ポリシー_匿名化ルール.md` | 匿名化・NG判定・セルフチェック |
| `ネタ抽出プロンプト_v3.md` | 抽出プロンプト本体（claude.ai でも使う） |
| `コンテンツ素材集.md` | 完成原稿 |
| `投稿ログ.md` | 公開済みの記録 |

claude.ai のチャットから抽出する場合、Claude Code のスキルは届かない。
`ネタ台帳.md` と `編集ポリシー_匿名化ルール.md` をプロジェクトのナレッジに置き、
`ネタ抽出プロンプト_v3.md` の本体プロンプトをチャット末尾に貼る。出力を Code に貼れば
`neta-extract` のモードBで取り込める。

## 別PCへの導入方法

```bash
# 1. クローン
git clone https://github.com/rafa-stars/claude-skills.git C:/Users/<user>/dev/claude-skills

# 2. シンボリックリンク作成（PowerShell管理者権限）
foreach ($skill in @("cross-review", "github-secrets-setup", "sns-debug", "neta-extract", "neta-to-draft", "sns-draft-post", "saas-mcp-verify", "x-bookmark-article")) {
    New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\commands\$skill" -Target "C:\Users\<user>\dev\claude-skills\commands\$skill"
}
```

## スキルの分類方針

| 種別 | 場所 | 対象 |
|------|------|------|
| 汎用スキル | このリポジトリ | 複数プロジェクトで使う共通ツール |
| プロジェクト固有スキル | 各プロジェクトの `.claude/commands/` | そのプロジェクト専用 |
