<!-- mirrored-from-docs: generated from docs/ by scripts/sync_wiki.py. Edit docs/ in the repository, not this page. -->

# 要件の一覧

| ID | 種別 | 内容 | 優先度 | 値の根拠 | 構成要素 | 確認 | 旧 ID |
| --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-001 | functional | dev / personal の 2 プロファイルを切り替えて適用できる | 必須 | current | CMP-001, CMP-003 | TC-20 | FR-01 |
| REQ-002 | functional | 共通セットを 1 か所で定義し、プロファイルは差分だけを持つ | 必須 | current | CMP-003 | TC-20 | FR-02 |
| REQ-003 | functional | 前提ツール（Homebrew・Ansible・collection）を導入できる | 必須 | current | CMP-001 | TC-06 | FR-03 |
| REQ-004 | functional | Homebrew の tap / formula / cask を宣言的に導入できる | 必須 | current | CMP-004 | TC-07 | FR-04 |
| REQ-005 | functional | OpenJDK を複数バージョン導入し、jenv に登録できる（Apple Silicon では openjdk@8 を除く） | 必須 | current | CMP-004 | TC-08 | FR-05 |
| REQ-006 | functional | Mac App Store の無料アプリを導入できる | 必須 | current | CMP-005 | TC-15 | FR-06 |
| REQ-007 | functional | Xcode 依存の formula を、Xcode の導入後に導入できる | 推奨 | current | CMP-006 | TC-16 | FR-07 |
| REQ-008 | functional | Homebrew で提供されない配布物（Pleiades・FileZilla）を取得できる | 必須 | current | CMP-007, CMP-008 | TC-17 | FR-08 |
| REQ-009 | functional | macOS の設定（Finder・キー入力・Dock・スクリーンショット）を適用できる | 必須 | current | CMP-009 | TC-10 | FR-09 |
| REQ-010 | functional | 機種・用途・シリアルからホスト名を生成して設定できる | 必須 | current | CMP-009 | TC-09 | FR-10 |
| REQ-011 | functional | 社内 FQDN を内部 VIP に向ける /etc/hosts のエントリを管理できる | 必須 | current | CMP-009 | TC-11 | FR-11 |
| REQ-012 | functional | Git のグローバル設定を適用できる | 必須 | current | CMP-010 | TC-12 | FR-12 |
| REQ-013 | functional | dotfiles を取得して展開できる。personal では Vault から秘密情報も復元する | 必須 | current | CMP-011 | TC-13 | FR-13 |
| REQ-014 | functional | AI アシスタント（Claude・ChatGPT・Codex・Copilot の GUI / CLI）を全プロファイルに導入できる | 必須 | current | CMP-003, CMP-004 | TC-07 | FR-14 |
| REQ-015 | functional | Claude Code の MCP サーバを一括登録できる（未登録のものだけ） | 必須 | current | CMP-012 | TC-14 | FR-15 |
| REQ-016 | functional | npm グローバルパッケージと uv ツールを導入できる（dev のみ） | 推奨 | current | CMP-001 | TC-18 | FR-16 |
| REQ-017 | functional | 現環境のアプリ設定を dotfiles へ取り込める（秘密情報は除外） | 推奨 | current | CMP-013 | TC-19 | FR-17 |
| REQ-018 | functional | 対象を絞って部分的に実行できる | 必須 | current | CMP-001, CMP-002 | TC-22 | FR-18 |
| REQ-019 | functional | 変更を加えずに実行内容を確認できる（ドライラン） | 推奨 | current | CMP-001, CMP-002 | TC-05 | FR-19 |
| REQ-020 | functional | pkg ベースの cask が必要とする sudo を、非対話の実行で通せる | 必須 | current | CMP-004 | TC-23 | FR-20 |
| REQ-021 | functional | 静的検査（書式・lint・構文）を PR と main への push で自動実行する | 必須 | current | CMP-014 | TC-01, TC-02, TC-03, TC-04, TC-27, TC-28 | FR-21 |
| REQ-022 | functional | Pleiades / FileZilla の新版を検知し、追従 PR を自動作成する | 推奨 | current | CMP-015 | TC-24 | FR-22 |
| REQ-023 | functional | docs/ を GitHub Wiki へ一方向に反映する（正本は docs/）。PR では生成とリンクの検査だけを行う | 推奨 | current | CMP-017 | TC-26 | FR-23 |
| REQ-034 | functional | 現環境の Thunderbird の設定（アカウント、カレンダー、連絡先、画面の設定）と、ローカルだけのデータを書き出し、新しい Mac に配れる。起動中でも使える | 推奨 | agreed | CMP-019 | TC-32, TC-33, TC-34 |  |
| REQ-024 | non-functional | 冪等性: 繰り返し実行しても同じ状態に収束する | 必須 | current | CMP-004, CMP-005, CMP-009, CMP-011, CMP-012 | TC-21 | NFR-01 |
| REQ-025 | non-functional | 機密保護: パスワード・トークンをリポジトリ・ログ・設定ファイルに平文で残さない | 必須 | current | CMP-002, CMP-004, CMP-012, CMP-019 | TC-25 | NFR-02 |
| REQ-026 | non-functional | 権限: root で実行しない。sudo は必要な箇所だけで使う | 必須 | current | CMP-001, CMP-009 | review | NFR-03 |
| REQ-027 | non-functional | 継続性: 個別の cask の失敗で全体を止めない | 必須 | current | CMP-004 | TC-07 | NFR-04 |
| REQ-028 | non-functional | 保守性: 値は変数に 1 回だけ書く。lint が通る。既存の流儀に合わせる | 必須 | current | CMP-003, CMP-014 | TC-01, TC-03 | NFR-05 |
| REQ-029 | non-functional | 可観測性: 実行結果が読みやすい形式で出力される（result_format = yaml） | 必須 | current | CMP-002 | review | NFR-06 |
| REQ-030 | non-functional | 移植性: macOS 専用。Apple Silicon を前提とし、Intel は一部を分岐で扱う | 必須 | current | CMP-004 | TC-08 | NFR-07 |
| REQ-031 | non-functional | 再現性: Pleiades / FileZilla の版数は固定し、Homebrew と MCP は最新に追従する | 必須 | current | CMP-003, CMP-012 | review | NFR-08 |
| REQ-032 | non-functional | 運用性: 失敗時の切り分け手順が文書化されている | 必須 | current | CMP-018 | review | NFR-09 |
| REQ-033 | non-functional | 公開前提: リポジトリは公開。公開してよい情報だけを置く | 必須 | current | CMP-018 | review | NFR-10 |
