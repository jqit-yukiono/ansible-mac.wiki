<!-- mirrored-from-docs: generated from docs/ by scripts/sync_wiki.py. Edit docs/ in the repository, not this page. -->

# 構成要素

矢印は依存先を指します。

```mermaid
flowchart LR
  CMP001["CMP-001 Makefile"]
  CMP002["CMP-002 playbook と Ansible 設定"]
  CMP003["CMP-003 変数とプロファイル"]
  CMP004["CMP-004 homebrew role"]
  CMP005["CMP-005 mas role"]
  CMP006["CMP-006 xcode role"]
  CMP007["CMP-007 pleiades role"]
  CMP008["CMP-008 filezilla role"]
  CMP009["CMP-009 macos role"]
  CMP010["CMP-010 git role"]
  CMP011["CMP-011 dotfiles role"]
  CMP012["CMP-012 mcp role"]
  CMP013["CMP-013 アプリ設定の取り込み"]
  CMP019["CMP-019 thunderbird role"]
  CMP014["CMP-014 CI"]
  CMP015["CMP-015 版数追従ワークフロー"]
  CMP016["CMP-016 PR レビュー後の自動マージ"]
  CMP017["CMP-017 Wiki ミラー"]
  CMP018["CMP-018 文書と台帳"]
  CMP001 --> CMP002
  CMP002 --> CMP003
  CMP004 --> CMP003
  CMP005 --> CMP004
  CMP005 --> CMP003
  CMP006 --> CMP005
  CMP007 --> CMP003
  CMP008 --> CMP003
  CMP009 --> CMP002
  CMP010 --> CMP004
  CMP011 --> CMP004
  CMP011 --> CMP010
  CMP012 --> CMP004
  CMP012 --> CMP011
  CMP013 --> CMP011
  CMP019 --> CMP011
  CMP015 --> CMP003
  CMP015 --> CMP014
  CMP016 --> CMP014
  CMP017 --> CMP018
```

| ID | 名前 | 役割 | パス | 依存先 | 要件 |
| --- | --- | --- | --- | --- | --- |
| CMP-001 | Makefile | 利用者の入口。プロファイルの選択、前提ツール、npm / uv ツールの導入 | Makefile | CMP-002 | REQ-001, REQ-003, REQ-016, REQ-018, REQ-019, REQ-026 |
| CMP-002 | playbook と Ansible 設定 | role の実行順序とタグ、sudo パスワードの入力、実行設定 | site.yml, ansible.cfg, inventory/localhost, requirements.yml | CMP-003 | REQ-018, REQ-019, REQ-025, REQ-029 |
| CMP-003 | 変数とプロファイル | 共通セットとプロファイルごとの差分 | group_vars/all.yml, vars/dev.yml, vars/personal.yml |  | REQ-001, REQ-002, REQ-014, REQ-028, REQ-031 |
| CMP-004 | homebrew role | tap / formula / OpenJDK / cask の導入と jenv への登録 | roles/homebrew | CMP-003 | REQ-004, REQ-005, REQ-014, REQ-020, REQ-024, REQ-025, REQ-027, REQ-030 |
| CMP-005 | mas role | Mac App Store の無料アプリの取得 | roles/mas | CMP-004, CMP-003 | REQ-006, REQ-024 |
| CMP-006 | xcode role | Xcode の導入後に、Xcode 依存の formula を導入 | roles/xcode | CMP-005 | REQ-007 |
| CMP-007 | pleiades role | Pleiades All in One の取得 | roles/pleiades | CMP-003 | REQ-008 |
| CMP-008 | filezilla role | FileZilla の取得 | roles/filezilla | CMP-003 | REQ-008 |
| CMP-009 | macos role | macOS の設定、ホスト名、/etc/hosts | roles/macos | CMP-002 | REQ-009, REQ-010, REQ-011, REQ-024, REQ-026 |
| CMP-010 | git role | Git のグローバル設定 | roles/git | CMP-004 | REQ-012 |
| CMP-011 | dotfiles role | dotfiles の取得と展開 | roles/dotfiles | CMP-004, CMP-010 | REQ-013, REQ-024 |
| CMP-012 | mcp role | Claude Code の MCP サーバの登録 | roles/mcp | CMP-004, CMP-011 | REQ-015, REQ-024, REQ-025, REQ-031 |
| CMP-013 | アプリ設定の取り込み | 現環境のアプリ設定を dotfiles へコピー | scripts/import-app-settings.sh | CMP-011 | REQ-017 |
| CMP-019 | thunderbird role | Thunderbird の設定（user.js）と、ローカルだけのデータの暗号化アーカイブを、書き出して配る | roles/thunderbird, scripts/thunderbird.py, scripts/test_thunderbird.py | CMP-011 | REQ-025, REQ-034 |
| CMP-014 | CI | 書式・lint・構文・文書の検査 | .github/workflows/ci.yml, .yamllint, .ansible-lint, .markdownlint-cli2.jsonc |  | REQ-021, REQ-028 |
| CMP-015 | 版数追従ワークフロー | Jenkins の通知を受けて、版数の更新 PR を作る | .github/workflows/ansible-mac-update-mac-app-version.yml | CMP-003, CMP-014 | REQ-022 |
| CMP-016 | PR レビュー後の自動マージ | Jenkins のレビュー結果を受けて、マージかラベル付けを行う | .github/workflows/copilot-review-handler.yml | CMP-014 |  |
| CMP-017 | Wiki ミラー | docs/ から Wiki のページを生成して反映 | .github/workflows/sync-wiki.yml, scripts/sync_wiki.py | CMP-018 | REQ-023 |
| CMP-018 | 文書と台帳 | 設計文書、台帳、その検査と変更履歴の生成 | docs, scripts/check_docs.py, scripts/update_changes.py, README.md |  | REQ-032, REQ-033 |
