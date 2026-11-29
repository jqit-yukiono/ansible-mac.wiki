<!-- mirrored-from-docs: generated from docs/ by scripts/sync_wiki.py. Edit docs/ in the repository, not this page. -->

# 既知の課題

重大度ごとの未対応（open / fixing）の件数です。

| 重大度 | 件数 |
| --- | --- |
| critical | 0 |
| high | 7 |
| medium | 16 |
| low | 12 |

## high

### ISS-002 自動マージ後に main の CI と Wiki 同期が動かない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / confirmed |
| 起きること | main が検査されず、Wiki が docs/ と食い違う。失敗にならないので気づけない |
| 直し方の案 | RELEASE_PAT を直す（ISS-001）。GITHUB_TOKEN へ切り替わった場合に失敗させるか、マージ後に同期を起動する。 原因が GITHUB_TOKEN への切り替えであることは推定 |
| 根拠 | PR #23 のマージ者は github-actions[bot]。commit 3a9da4b に CI と Sync docs to Wiki の run がない / 公開 Wiki の catalog は、PR #23 の前の件数のまま（2026-11-29 に確認） / .github/workflows/copilot-review-handler.yml:160 |
| 構成要素 | CMP-016, CMP-017 |

### ISS-003 main への反映の統制

状態: open。詳細は非公開です。

### ISS-004 サードパーティ tap の formula が、信頼設定なしでは読み込めない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / suspected |
| 起きること | 新しい Mac では formula の導入タスクが失敗し、以降の role が実行されない可能性がある（playbook では未再現） |
| 直し方の案 | 必要な formula を brew trust で信頼するタスクを追加するか、packer の導入方法を見直す。新しい環境で再現を確認する |
| 根拠 | vars/dev.yml:19 の packer は homebrew/core になく hashicorp/tap に解決される / この Mac（Homebrew 7.0.17）で brew info --formula packer が Refusing to load formula ... from untrusted tap / roles/homebrew/tasks/main.yml:19 は一覧をまとめて導入する。tap を信頼する処理はリポジトリにない |
| 構成要素 | CMP-004, CMP-003 |

### ISS-005 Dock の tilesize が float だと macos role が失敗する

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / confirmed |
| 起きること | play が停止し、macos role の残り（ホスト名、/etc/hosts など）と後続の git / dotfiles / mcp が実行されない |
| 直し方の案 | type: float にするか check_type: false を指定する。int で保存された環境でも確認する |
| 根拠 | roles/macos/tasks/main.yml:44 / この Mac の defaults read-type com.apple.dock tilesize は float（2026-11-29）。2026-10-24 の --check で失敗を確認 |
| 構成要素 | CMP-009 |
| 旧 ID | KI-14 |

### ISS-006 部分実行のターゲットがプロファイルを引き継がない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / confirmed |
| 起きること | make macos で用途名（DEV / OA）が消えてホスト名が変わる。make pleiades は何もしない。 make homebrew / mas は共通セットだけ。make dotfiles は personal でも秘密情報を復元しない |
| 直し方の案 | make のターゲットに PROFILE 変数を受け取り、-e @vars/$(PROFILE).yml を付ける |
| 根拠 | Makefile:94 / Makefile:109 / group_vars/all.yml:141 |
| 構成要素 | CMP-001 |
| 旧 ID | KI-03 |

### ISS-007 ドライラン（make check-*）が完走しない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / confirmed |
| 起きること | 実機に適用する前の確認ができない |
| 直し方の案 | askpass のタスクに when: not ansible_check_mode を付ける。読み取りの command に check_mode: false を付ける。 update_homebrew を check モードで外す |
| 根拠 | roles/homebrew/tasks/main.yml:57（check モードでは tempfile の path が未定義。2026-10-24 に確認） / roles/macos/tasks/main.yml の /etc/hosts タスクは check モードでも昇格が必要（2026-10-24 に確認） |
| 構成要素 | CMP-004, CMP-009, CMP-001 |
| 旧 ID | KI-02 |

### ISS-008 MCP サーバの実行時の秘密情報の扱い

状態: open。詳細は非公開です。


## medium

### ISS-009 無効化された cask（qview）を導入対象にしている

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / confirmed |
| 起きること | 新しい Mac では導入できない。失敗は無視されるため気づきにくい（ISS-012） |
| 直し方の案 | 一覧から外すか、代わりのアプリにする |
| 根拠 | group_vars/all.yml:61 / brew info --json=v2 --cask qview が disabled（理由 fails_gatekeeper_check、2026-09-01） |
| 構成要素 | CMP-003 |

### ISS-010 登録済みの MCP サーバは、定義を変えても更新されない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | drift / confirmed |
| 起きること | 修正（PR #6、#7 など）が、登録済みの Mac に反映されない |
| 直し方の案 | 登録内容を比較し、違うときは remove してから add する |
| 根拠 | roles/mcp/tasks/main.yml:48（未登録のときだけ追加） / この Mac の qiita の起動引数が roles/mcp/defaults/main.yml と異なる（2026-11-29） |
| 構成要素 | CMP-012 |

### ISS-011 Homebrew の外で入れたアプリがあり、定義と管理状態が一致しない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | drift / suspected |
| 起きること | 次の実行で cask の導入が失敗し、無視される可能性がある。更新を Homebrew で管理できない（実行しての確認は未実施） |
| 直し方の案 | brew install --cask --adopt で取り込むか、扱いを決めて手順に書く |
| 根拠 | この Mac では chatgpt / claude / thunderbird の .app があるが、cask としては未導入（2026-11-29） / roles/homebrew/tasks/main.yml:84（失敗を無視） |
| 構成要素 | CMP-004 |

### ISS-013 ホスト名の変更に昇格がない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / suspected |
| 起きること | 名前が違う Mac では scutil --set が権限不足で失敗する可能性がある（変更を伴うため未実行） |
| 直し方の案 | 名前が未設定の Mac で確認し、必要なら become を付ける |
| 根拠 | roles/macos/tasks/main.yml の Set Mac host names は become を指定していない |
| 構成要素 | CMP-009 |

### ISS-014 設定の取り込み後は、dotfiles の更新が失敗する可能性がある

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / suspected |
| 起きること | 取り込みで ~/dotfiles に未コミットの変更ができると、git モジュールの更新が失敗する可能性がある（未再現） |
| 直し方の案 | 再現を確認する。取り込み先を分けるか、更新前に未コミットの変更を知らせる |
| 根拠 | scripts/import-app-settings.sh:22 / roles/dotfiles/tasks/main.yml:7 |
| 構成要素 | CMP-011, CMP-013 |

### ISS-015 make xcode が何もしない。make mcp がない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / confirmed |
| 起きること | 実行したつもりで何も起きない |
| 直し方の案 | ターゲットを追加するか、記載を削除する |
| 根拠 | Makefile:1 / Makefile:31 / make -n xcode / make -n mcp（2026-10-24） |
| 構成要素 | CMP-001 |
| 旧 ID | KI-04 |

### ISS-016 mas get が常に changed になり、sudo 要求の失敗を見逃す

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / confirmed |
| 起きること | 冪等性を確認できず、取得できていなくても成功になる |
| 直し方の案 | mas list の結果から、未導入のものだけを取得する |
| 根拠 | roles/mas/tasks/main.yml:6 / roles/mas/tasks/main.yml:9 |
| 構成要素 | CMP-005 |
| 旧 ID | KI-06 |

### ISS-017 ~/.gitconfig が二重管理になっている

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | drift / confirmed |
| 起きること | git role の設定と dotfiles の内容のどちらが効くか分かりにくい。git role が dotfiles の作業コピーを書き換える |
| 直し方の案 | どちらかに一本化する |
| 根拠 | roles/git/tasks/main.yml:2 / この Mac の ~/.gitconfig は ~/dotfiles/home/.gitconfig へのリンク（2026-11-29） |
| 構成要素 | CMP-010, CMP-011 |
| 旧 ID | KI-07 |

### ISS-018 dev では ~/.secrets.env が自動で配置されない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | weakness / confirmed |
| 起きること | 新しい dev の Mac では、認証情報が要る MCP サーバが使えない |
| 直し方の案 | dev でも復元するか、意図した運用として手順に固定する |
| 根拠 | vars/dev.yml:1（dotfiles_install_command を上書きしない） / vars/personal.yml:7 |
| 構成要素 | CMP-011, CMP-012 |
| 旧 ID | KI-08 |

### ISS-019 github MCP は Docker 前提だが personal に Docker がない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / confirmed |
| 起きること | personal では登録されても起動できない |
| 直し方の案 | mcp_servers をプロファイル別にするか、Docker を共通にする |
| 根拠 | roles/mcp/defaults/main.yml:26 / vars/dev.yml:45 |
| 構成要素 | CMP-012, CMP-003 |
| 旧 ID | KI-09 |

### ISS-020 一時ファイルの後始末

状態: open。詳細は非公開です。

### ISS-021 外部から受け取る値の扱い

状態: open。詳細は非公開です。

### ISS-022 自動化の失敗を検知する仕組みがない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | missing / confirmed |
| 起きること | 追従の停止や Wiki の遅れ（ISS-001、ISS-002）が続く |
| 直し方の案 | 失敗の通知と、定期的な版数・Wiki の差分確認（sync_wiki.py --check）を追加する |
| 根拠 | 版数追従の失敗（2026-07-15 から 10-16 の 4 回、2026-11-14 と 11-16）が放置されていた / .github/workflows/ にスケジュール実行の確認はない |
| 構成要素 | CMP-015, CMP-017 |

### ISS-023 実機への適用が自動で検証されない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | missing / confirmed |
| 起きること | macOS 固有の失敗（ISS-004、ISS-005、ISS-009）がマージ後まで分からない |
| 直し方の案 | macOS ランナーで、プロファイルごとの一覧の存在確認と一部の role の実行を追加する |
| 根拠 | .github/workflows/ci.yml:13（ubuntu-latest。構文チェックはプロファイルなし） |
| 構成要素 | CMP-014 |

### ISS-033 外部から取得するコードの版の管理

状態: open。詳細は非公開です。

### ISS-037 PR の自動レビューで opengrep が失敗し、差し戻しになる

| 項目 | 内容 |
| --- | --- |
| 状態 | fixing |
| 種別 | bug / confirmed |
| 起きること | コードに指摘がなくても VERDICT が REQUEST_CHANGES になり、自動マージされない |
| 直し方の案 | jenkins-cli の PR 377（2026-11-30 にマージ）で、そのビルドの verify ディレクトリを検査対象から外した。 次のレビューで PASS になることを確認したら fixed にする |
| 根拠 | PR #24 と #25 のレビューコメントで opengrep (yaml, bash) が FAIL（2026-11-29）。#25 の差分は版数の 1 行 / ansible-mac-pr-review #20 のログで、Jenkins が workspace に書き出した verify_20/OPENGREP_SCAN.sh の 引用符なしの変数がルールに一致していた |
| 構成要素 | CMP-016 |


## low

### ISS-024 homebrew_upgrade_all は未使用

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | drift / confirmed |
| 起きること | true にしても何も起きない |
| 直し方の案 | 削除するか、homebrew モジュールの upgrade_all に渡す |
| 根拠 | roles/homebrew/defaults/main.yml:5 |
| 構成要素 | CMP-004 |
| 旧 ID | KI-11 |

### ISS-025 Homebrew の存在判定が Apple Silicon 固定

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | weakness / confirmed |
| 起きること | Intel Mac では毎回インストーラが走る |
| 直し方の案 | 両方のパスを調べる |
| 根拠 | roles/homebrew/tasks/main.yml:4 |
| 構成要素 | CMP-004 |
| 旧 ID | KI-12 |

### ISS-026 取得物の検証

状態: open。詳細は非公開です。

### ISS-027 CI で使うツールと collection の版が固定されていない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | weakness / confirmed |
| 起きること | 変更していなくても CI が失敗しうる。実際に Python の版の解決で失敗した（PR #16） |
| 直し方の案 | 版を固定し、更新は PR で行う |
| 根拠 | .github/workflows/ci.yml:32 / .github/workflows/ci.yml:35 / requirements.yml:3 |
| 構成要素 | CMP-014, CMP-002 |

### ISS-028 GitHub Actions の一部が非推奨の Node.js 20 を対象にしている

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | weakness / confirmed |
| 起きること | ランナー側の対応終了で CI が失敗しうる |
| 直し方の案 | actions の版を上げる |
| 根拠 | run 42111531947 の Node.js 20 is deprecated の警告 / .github/workflows/ci.yml:17 |
| 構成要素 | CMP-014 |

### ISS-029 非推奨の OpenJDK を導入対象にしている

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | weakness / confirmed |
| 起きること | 将来、導入に失敗する |
| 直し方の案 | 必要な版を確認して、不要な版を外す |
| 根拠 | group_vars/all.yml:129 / brew info で openjdk@8 と openjdk@11 が deprecated（unmaintained） |
| 構成要素 | CMP-003 |

### ISS-030 docker の cask が改名され、docker-desktop と重複している

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | drift / confirmed |
| 起きること | 同じアプリを 2 回指定している。件数が実際より 1 多い |
| 直し方の案 | docker を外す。CLI が必要なら formula にする |
| 根拠 | vars/dev.yml:45 / brew info --cask docker は docker-desktop に解決される |
| 構成要素 | CMP-003 |

### ISS-031 Makefile の .PHONY が実際のターゲットと一致しない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | drift / confirmed |
| 起きること | 同名のファイルがあると、ターゲットが実行されない |
| 直し方の案 | .PHONY を実際のターゲットに合わせる |
| 根拠 | Makefile:1 |
| 構成要素 | CMP-001 |

### ISS-032 リポジトリのセキュリティ設定

状態: open。詳細は非公開です。

### ISS-034 設定の取り込み対象の範囲

状態: open。詳細は非公開です。

### ISS-035 この Mac の状態が定義と一致していない

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | drift / confirmed |
| 起きること | 定義を信じて状態を判断できない。ほかの Mac の状態は未確認 |
| 直し方の案 | ISS-005 などを直してから適用し、残る差分を確認する |
| 根拠 | Dock の autohide が false（定義は true、roles/macos/defaults/main.yml:7） / 定義にある App Store アプリ 2 件と、一部の cask が mas list / brew list にない（2026-11-29） |
| 構成要素 | CMP-009, CMP-004, CMP-005 |

### ISS-036 レビューが差し戻しのとき、自動マージの予約解除が失敗する

| 項目 | 内容 |
| --- | --- |
| 状態 | open |
| 種別 | bug / confirmed |
| 起きること | ドラフトの PR では予約の解除がエラーになり、本当の失敗と区別できない。 request-human のラベルとコメントは付く |
| 直し方の案 | ドラフトの PR では解除を飛ばすか、予約の有無を確かめてから解除する |
| 根拠 | .github/workflows/copilot-review-handler.yml:309 / ドラフトの PR #24 で、request-human（run 46267487449）と cancel-auto-merge（run 46268037315）が Can't disable auto-merge for this pull request で失敗（2026-11-29） / ドラフトでない PR #25 では request-human が成功した（run 46269958990） |
| 構成要素 | CMP-016 |


## 解消した課題と、受け入れた課題

| ID | 題名 | 重大度 | 状態 |
| --- | --- | --- | --- |
| ISS-001 | 版数の追従が止まっている（RELEASE_PAT が空） | high | fixed |
| ISS-012 | cask の導入失敗が、結果に残らず流れる | medium | accepted |
