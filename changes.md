<!-- mirrored-from-docs: generated from docs/ by scripts/sync_wiki.py. Edit docs/ in the repository, not this page. -->

# 変更の履歴

## 最近の変更

| ID | 日付 | 種別 | 要約 | PR | 構成要素 | 解消した課題 |
| --- | --- | --- | --- | --- | --- | --- |
| CHG-047 | 2026-12-03 | refactor | import-app-settings.sh から Thunderbird を外し、変更の台帳を更新する | [#31](https://github.com/jqit-yukiono/ansible-mac/pull/31) | CMP-013, CMP-018 |  |
| CHG-046 | 2026-12-03 | feat | Thunderbird のローカルデータのアーカイブを NAS から読む | [#30](https://github.com/jqit-yukiono/ansible-mac/pull/30) | CMP-003, CMP-018, CMP-019 |  |
| CHG-045 | 2026-12-03 | docs | PR #27 と #28 を変更の台帳に追加する | [#29](https://github.com/jqit-yukiono/ansible-mac/pull/29) | CMP-018 |  |
| CHG-044 | 2026-12-03 | feat | Thunderbird の設定を書き出して、新しい Mac に配れるようにする | [#28](https://github.com/jqit-yukiono/ansible-mac/pull/28) | CMP-001, CMP-002, CMP-014, CMP-018, CMP-019 |  |
| CHG-043 | 2026-11-30 | docs | 確認できた ISS-002 と ISS-037 を解消にする | [#27](https://github.com/jqit-yukiono/ansible-mac/pull/27) | CMP-018 | ISS-002, ISS-037 |
| CHG-042 | 2026-11-30 | docs | opengrep の失敗の原因と、PR #24 の変更を台帳に反映 | [#26](https://github.com/jqit-yukiono/ansible-mac/pull/26) | CMP-018 |  |
| CHG-041 | 2026-11-30 | docs | 文書を design と registers に再構成し、台帳の検査と Wiki 生成を追加 | [#24](https://github.com/jqit-yukiono/ansible-mac/pull/24) | CMP-014, CMP-017, CMP-018 |  |
| CHG-040 | 2026-11-30 | chore | filezilla_version を 3.72.1 に更新 | [#25](https://github.com/jqit-yukiono/ansible-mac/pull/25) | CMP-003 |  |
| CHG-039 | 2026-11-06 | feat | dev に thunderbird を追加し、cask を共通へ移動 | [#23](https://github.com/jqit-yukiono/ansible-mac/pull/23) | CMP-003, CMP-018 |  |
| CHG-038 | 2026-11-06 | ci | PR 自動レビューの受け口を追加し、厳しい lint に通るよう直す | [#22](https://github.com/jqit-yukiono/ansible-mac/pull/22) | CMP-014, CMP-015, CMP-016, CMP-017, CMP-018 |  |
| CHG-037 | 2026-11-05 | ci | shellcheck と markdownlint-cli2 を CI に追加 | [#20](https://github.com/jqit-yukiono/ansible-mac/pull/20) | CMP-014, CMP-018 |  |
| CHG-036 | 2026-11-03 | docs | main のブランチ保護を設定したため KI-05 を削除 | [#19](https://github.com/jqit-yukiono/ansible-mac/pull/19) | CMP-018 | KI-05 |
| CHG-035 | 2026-11-03 | docs | KI-05 の必須チェックを Format, Indent, Static Check だけにする | [#18](https://github.com/jqit-yukiono/ansible-mac/pull/18) | CMP-018 |  |
| CHG-034 | 2026-11-03 | fix | 移管に合わせてリポジトリ参照とGitユーザー名をjqit-yukionoに変更 | [#15](https://github.com/jqit-yukiono/ansible-mac/pull/15) | CMP-003, CMP-011, CMP-015, CMP-018 |  |
| CHG-033 | 2026-11-03 | docs | ansible-lint の解消と CI の Python 固定を反映し、KI-05 を main の保護だけにする | [#17](https://github.com/jqit-yukiono/ansible-mac/pull/17) | CMP-018 |  |

## それより前の変更

| ID | 日付 | 種別 | 要約 | PR | 構成要素 | 解消した課題 |
| --- | --- | --- | --- | --- | --- | --- |
| CHG-032 | 2026-11-03 | fix | ansible-lint の yaml[line-length] 違反 3 件を解消 | [#16](https://github.com/jqit-yukiono/ansible-mac/pull/16) | CMP-012, CMP-014, CMP-015 |  |
| CHG-031 | 2026-10-24 | docs | RELEASE_PAT の登録で KI-01 が解消したことと、版数追従の確認結果を反映 | [#14](https://github.com/jqit-yukiono/ansible-mac/pull/14) | CMP-018 | KI-01 |
| CHG-030 | 2026-10-24 | chore | pleiades を 2026-09 (20261016) に更新 | [#13](https://github.com/jqit-yukiono/ansible-mac/pull/13) | CMP-003 |  |
| CHG-029 | 2026-10-24 | chore | filezilla_version を 3.71.1 に更新 | [#12](https://github.com/jqit-yukiono/ansible-mac/pull/12) | CMP-003 |  |
| CHG-028 | 2026-10-24 | fix | Wiki 同期で PAT を使わず GITHUB_TOKEN のみにする | [#11](https://github.com/jqit-yukiono/ansible-mac/pull/11) | CMP-017, CMP-018 |  |
| CHG-027 | 2026-10-24 | docs | Wiki ミラーの検証結果と、未適用の版数追従の状況を反映 | [#10](https://github.com/jqit-yukiono/ansible-mac/pull/10) | CMP-018 |  |
| CHG-026 | 2026-10-24 | feat | docs/ を GitHub Wiki へ一方向にミラーするワークフローを追加 | [#9](https://github.com/jqit-yukiono/ansible-mac/pull/9) | CMP-017, CMP-018 |  |
| CHG-025 | 2026-10-24 | docs | README を刷新し docs/ に要件定義・基本設計・詳細設計などを追加 | [#8](https://github.com/jqit-yukiono/ansible-mac/pull/8) | CMP-018 |  |
| CHG-024 | 2026-10-17 | refactor | qiita MCP の冗長なトークン再代入を削除 | [#7](https://github.com/jqit-yukiono/ansible-mac/pull/7) | CMP-012 |  |
| CHG-023 | 2026-10-17 | fix | qiita MCP が QIITA_API_TOKEN を直接参照するよう修正 | [#6](https://github.com/jqit-yukiono/ansible-mac/pull/6) | CMP-012 |  |
| CHG-022 | 2026-07-01 | refactor | Nexus 監視を Jenkins Mirror Pipeline に移管 | [#3](https://github.com/jqit-yukiono/ansible-mac/pull/3) | CMP-015 |  |
| CHG-021 | 2026-06-13 | feat | 全環境に AI ツール導入 + MCP 一括登録 role | [#5](https://github.com/jqit-yukiono/ansible-mac/pull/5) | CMP-002, CMP-003, CMP-012 |  |
| CHG-020 | 2026-06-10 | other | 変更 |  | CMP-009 |  |
| CHG-019 | 2026-06-07 | chore | Nexus 上の Pleiades / FileZilla を最新版へ更新 | [#4](https://github.com/jqit-yukiono/ansible-mac/pull/4) | CMP-003 |  |
| CHG-018 | 2026-05-25 | feat | Pleiades/FileZilla を Nexus 配信に切替＋自動更新ワークフロー追加 | [#2](https://github.com/jqit-yukiono/ansible-mac/pull/2) | CMP-003 |  |
| CHG-017 | 2026-05-19 | fix | enable sudo askpass for pkg-based Homebrew casks |  | CMP-001, CMP-002, CMP-003, CMP-004, CMP-009, CMP-018 |  |
| CHG-016 | 2026-05-19 | feat | install Slack/Discord on dev profile (move casks to common) |  | CMP-003, CMP-018 |  |
| CHG-015 | 2026-05-18 | other | hosts修正 |  | CMP-009 |  |
| CHG-014 | 2026-05-17 | other | 修正 |  | CMP-003, CMP-004, CMP-009 |  |
| CHG-013 | 2026-05-10 | other | dev/personal プロファイル整理と FileZilla・内部DNS対応の追加 | [#1](https://github.com/jqit-yukiono/ansible-mac/pull/1) | CMP-001, CMP-002, CMP-003, CMP-005, CMP-008, CMP-009, CMP-018 |  |
| CHG-012 | 2026-04-29 | feat | enable vault restore on personal and install vault CLI |  | CMP-003 |  |
| CHG-011 | 2026-04-29 | fix | use PLAYBOOK_BECOME, fix mas become, uppercase PC name format (MACB/MACM + purpose + serial) |  | CMP-001, CMP-003, CMP-005, CMP-009, CMP-018 |  |
| CHG-010 | 2026-04-29 | other | Download Pleiades with curl |  | CMP-007, CMP-018 |  |
| CHG-009 | 2026-04-29 | other | Add Pleiades download and app settings import |  | CMP-001, CMP-002, CMP-003, CMP-007, CMP-013, CMP-018 |  |
| CHG-008 | 2026-04-29 | other | Document setup troubleshooting notes |  | CMP-018 |  |
| CHG-007 | 2026-04-29 | other | Handle architecture-specific Homebrew packages |  | CMP-001, CMP-002, CMP-003, CMP-004, CMP-006, CMP-018 |  |
| CHG-006 | 2026-04-29 | other | Use supported Ansible YAML output |  | CMP-002 |  |
| CHG-005 | 2026-04-29 | other | Use full serial in Mac host names |  | CMP-009, CMP-018 |  |
| CHG-004 | 2026-04-29 | other | Configure Mac host names automatically |  | CMP-003, CMP-009, CMP-018 |  |
| CHG-003 | 2026-04-29 | other | Manage OpenJDK versions with jenv |  | CMP-003, CMP-004, CMP-018 |  |
| CHG-002 | 2026-04-29 | other | Document clone URLs |  | CMP-018 |  |
| CHG-001 | 2026-04-29 | other | Initial ansible mac setup |  | CMP-001, CMP-002, CMP-003, CMP-004, CMP-005, CMP-009, CMP-010, CMP-011, CMP-014, CMP-018 |  |
