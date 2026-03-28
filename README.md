# claude-skills

Claude Code の汎用スキル集。複数プロジェクト・複数PCで共通利用するスキルを管理する。

## 構成

```
commands/
├── cross-review/        # GPT+Claudeデュアルレビュー
├── github-secrets-setup/ # GitHub Secrets管理
└── sns-debug/           # SNS Bot障害調査
```

## 別PCへの導入方法

```bash
# 1. クローン
git clone https://github.com/rafa-stars/claude-skills.git C:/Users/<user>/dev/claude-skills

# 2. シンボリックリンク作成（PowerShell管理者権限）
foreach ($skill in @("cross-review", "github-secrets-setup", "sns-debug")) {
    New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\commands\$skill" -Target "C:\Users\<user>\dev\claude-skills\commands\$skill"
}
```

## スキルの分類方針

| 種別 | 場所 | 対象 |
|------|------|------|
| 汎用スキル | このリポジトリ | 複数プロジェクトで使う共通ツール |
| プロジェクト固有スキル | 各プロジェクトの `.claude/commands/` | そのプロジェクト専用 |
