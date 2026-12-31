# 猫でもわかるKiro IDE アップデート情報

**[Kiro IDE](https://kiro.dev/) のアップデート情報を、初心者にも分かりやすく解説するプロジェクトです。** より正確な情報発信を心がけて更新していきます。

## 🧭 目的別の入口

| 状況 | 行き先 |
|------|-------|
| 🚀 **はじめて Kiro IDE を使う** | [インストール](kiro-ide-docs/03_deployment/01_installation.md) → [認証](kiro-ide-docs/03_deployment/02_authentication.md) → [機能を知る](kiro-ide-docs/01_features/) |
| ⚠️ **0.x から 1.0 に上げたら動かなくなった** | [1.0 移行ガイド](kiro-ide-docs/02_update/03_migration-to-1.0.md)（フックの形式変更・セッション移行） |
| 📖 **最新版で何が変わったか知りたい** | [アップデート情報（1.x 系）](kiro-ide-docs/02_update/01_changelog.md) |
| 📚 **機能の使い方を知りたい** | [機能詳細ガイド（12機能）](kiro-ide-docs/01_features/) |
| 🔍 **設定ファイルやショートカットを引きたい** | [リファレンス](kiro-ide-docs/04_reference/) |
| 🖥️ **VS Code から乗り換えたい** | [VS Code からの移行](kiro-ide-docs/03_deployment/03_migrating-from-vscode.md) |
| 🏢 **組織に導入したい** | [エンタープライズ配布](kiro-ide-docs/03_deployment/04_enterprise.md)・[セキュリティ](kiro-ide-docs/03_deployment/05_security.md) |

## 🐾 姉妹サイト

Kiro IDE・Kiro CLI・Kiro Web・Kiro Crew は別製品です。同名の機能でも仕様が異なることがあります。

| 対象 | サイト |
|------|-------|
| **Kiro IDE** | **本サイト** |
| Kiro CLI | [猫でもわかるKiro CLI アップデート情報](https://github.com/kamogashira-sys/q-cli-docs) |
| Kiro Web | [猫でもわかるKiro Web アップデート情報](https://github.com/kamogashira-sys/kiro-web-docs) |
| Kiro Crew | [猫でもわかるKiro Crew アップデート情報](https://github.com/kamogashira-sys/kiro-crew-docs) |
| Kiro 全体（まとめ） | [猫でもわかるKiro 入門 ― IDE・CLI・Web・Mobile・Crew まとめ](https://github.com/kamogashira-sys/kiro-all-docs) |

Kiro IDE と Kiro CLI の比較は CLI 版サイトの [Kiro IDE 版との比較](https://github.com/kamogashira-sys/q-cli-docs/blob/main/kiro-docs/09_v3/02_kiro-ide-vs-cli.md) にまとめています。

## 📚 コンテンツ

| セクション | 内容 |
|-----------|------|
| [00_information](kiro-ide-docs/00_information/) | **基本情報・公式情報源**。公式サイトの構造マップ・`llms.txt` や changelog の性質と使い分け |
| [01_features](kiro-ide-docs/01_features/) | **機能詳細ガイド（12機能）**: Specs / Chat / Permissions / Autopilot・Supervised / Hooks / Steering / Custom Agents / MCP / Agent Focus Mode / エディタ基盤 / Powers / Cloud Sessions |
| [02_update](kiro-ide-docs/02_update/) | **アップデート情報**。[1.x 系](kiro-ide-docs/02_update/01_changelog.md)・[0.x 系](kiro-ide-docs/02_update/02_changelog-0x.md)の**全100バージョン**＋[1.0 移行ガイド](kiro-ide-docs/02_update/03_migration-to-1.0.md) |
| [03_deployment](kiro-ide-docs/03_deployment/) | **インストール・認証・VS Code 移行・エンタープライズ配布・セキュリティ** |
| [04_reference](kiro-ide-docs/04_reference/) | **リファレンス**: `.kiro/` ファイル仕様・キーボードショートカット（30件）・権限（capability 15種）・チャットの `#` コンテキストプロバイダ（14種）・モデル・起動オプション |

**カバー範囲**: 0.1（2025-07-14）〜 **1.7.76**（2026-12-22）の**全100バージョン**。公式が説明を公開しているものは省略せず掲載しています。

## 📢 Kiro IDE とは

**Kiro IDE** は、AI エージェントを中核に据えた統合開発環境です。公式は「**An agentic IDE that helps you do your best work**」と説明しています。**VS Code の基盤である Code OSS のフォーク**として構築されているため、VS Code の拡張機能・キーバインド・設定を活かしたまま使えます。

**5つの中核機能**（公式ドキュメントトップの Core capabilities）:

| 機能 | 概要 |
|------|------|
| **[Specs](kiro-ide-docs/01_features/01_specs.md)** | 要件・設計・タスクの3成果物で機能を形式化する |
| **[Hooks](kiro-ide-docs/01_features/05_hooks.md)** | ファイル保存やツール呼び出しなどのイベントで自動化を実行する |
| **[Agentic chat](kiro-ide-docs/01_features/02_chat.md)** | 自然言語の対話で機能を構築する |
| **[Steering](kiro-ide-docs/01_features/06_steering.md)** | エージェントの振る舞いをファイルで導く |
| **[MCP](kiro-ide-docs/01_features/08_mcp.md)** | 外部のツールやサービスと連携する |

**1.0（GA・2026-06-25）で加わった主なもの**: [capability ベースの Permissions](kiro-ide-docs/01_features/03_permissions.md)・[Markdown で定義する Custom Agents](kiro-ide-docs/01_features/07_custom-agents.md)・[Agent Focus Mode](kiro-ide-docs/01_features/09_agent-focus-mode.md)（実験的）。

**1.1・1.2 で加わった主なもの**: [Agent Artifacts](kiro-ide-docs/01_features/02_chat.md#12-agent-artifacts11-で追加)・Windows / Linux の[ネイティブ ARM64 版](kiro-ide-docs/03_deployment/01_installation.md#2-配布形態)（1.1）、[Workflows](kiro-ide-docs/01_features/02_chat.md#13-workflows124-で追加)・[信頼していないワークスペースの保護強化](kiro-ide-docs/04_reference/03_permissions.md#72-信頼していないワークスペースworkspace-trust)・[エンタープライズのサインイン制御](kiro-ide-docs/03_deployment/04_enterprise.md#7-サインイン制御12-以降)（1.2.4）。

**1.3・1.4 で加わった主なもの**: [ローカルコマンドのサンドボックス](kiro-ide-docs/01_features/03_permissions.md#10-ローカルコマンドのサンドボックス13-で追加)・[Markdown Review](kiro-ide-docs/01_features/10_editor.md#9-markdown-review1311-で追加)（1.3）、[Memory](kiro-ide-docs/01_features/02_chat.md#16-memory140-で追加)（1.4）、チャットでワークフローを使う頻度を選ぶ [Use workflows](kiro-ide-docs/01_features/02_chat.md#138-use-workflows1426-で追加)（1.4.26）。

**1.4.86〜1.4.178 で加わった主なもの**: ルールで決まらない操作を Kiro が代わりに承認する [Approve for me](kiro-ide-docs/01_features/03_permissions.md#11-approve-for-me14154-で追加)（1.4.154）、Kiro が会話を要約する前後に実行する [Compaction のフック](kiro-ide-docs/01_features/05_hooks.md#22-compaction-のフック14121-で追加)（1.4.121）、ワークフローの実行を専用タブで開いて追う [Workflow タブ](kiro-ide-docs/01_features/02_chat.md#139-workflow-タブと実行の管理1486-以降で追加)（1.4.86〜1.4.178）。

**1.4.215〜1.5.49 で加わった主なもの**: 自分の Linux マシンに SSH でつなぐ、プロジェクトの Dev Container で開く、Cloud Session を IDE のウィンドウで開く[リモート開発](kiro-ide-docs/01_features/10_editor.md#10-リモート開発1511-で追加)（1.5.11）、任意のターンからチャットを分岐する [Fork conversation](kiro-ide-docs/01_features/02_chat.md#83-fork-conversation-で会話を分岐する14215-で追加)（1.4.215）、権限の確認にスクリプトで答える [Permission Request のフック](kiro-ide-docs/01_features/05_hooks.md#23-permission-request-のフックで権限の確認に答える14236-で追加)（1.4.236）、組織の ID プロバイダーで MCP サーバに1回サインインする [組織のサインイン](kiro-ide-docs/01_features/08_mcp.md#28-組織のサインインを-mcp-サーバで共有する14236-で追加)（1.4.236）。

**1.6.2〜1.7.2 で加わった主なもの**: メモリをほかの端末と同期する [Memory の同期](kiro-ide-docs/01_features/02_chat.md#165-メモリを端末間で同期する162-で追加)と[取り込み・書き出し](kiro-ide-docs/01_features/02_chat.md#166-メモリを取り込む書き出す162-で追加)（1.6.2）、変更をレビューする [Kiro reviewer](kiro-ide-docs/02_update/01_changelog.md#v1-6-8)（1.6.8・Preview）、チャットのセッションのタブの[並べ替えと名前の変更](kiro-ide-docs/01_features/02_chat.md#9-セッションの管理)・MCP サーバの[クライアントシークレットの入力](kiro-ide-docs/01_features/08_mcp.md#29-ide-でクライアントシークレットを入力する172-で追加)（1.7.2）。

**1.7.25〜1.7.76 で加わった主なもの**: Kiro から送る [Give Feedback](kiro-ide-docs/03_deployment/02_authentication.md#51-kiro-からフィードバックを送る1725-で追加)・取り込む前に確かめる [メモリの確認の手順](kiro-ide-docs/01_features/02_chat.md#166-メモリを取り込む書き出す162-で追加)（1.7.25）、root とホームの [再帰的な削除の確認](kiro-ide-docs/01_features/03_permissions.md#54-ルートとホームフォルダーの再帰的な削除の確認1725-で追加)・[Post Tool Use のフックの所見](kiro-ide-docs/01_features/05_hooks.md#24-post-tool-use-のフックで所見を返す1725-で追加)（1.7.25）、[MCP のツール呼び出しの時間の上限](kiro-ide-docs/01_features/08_mcp.md#211-ツール呼び出しの時間の上限1743-で追加)・[すべてのメモリを一覧する Memories ビュー](kiro-ide-docs/01_features/02_chat.md#162-memory-ビューで確認削除する)（1.7.43）、[Tab Autocomplete の廃止](kiro-ide-docs/01_features/10_editor.md#14-status-bar)（1.7.54）、[自動要約の閾値の設定](kiro-ide-docs/01_features/02_chat.md#6-コンテキストウィンドウと自動要約)・[Session Start のフックを実行するセッションの選択](kiro-ide-docs/01_features/05_hooks.md#25-session-start-のフックを実行するセッションを選ぶ1776-で追加)（1.7.76）。

**公式情報源**:

| 種別 | URL |
|------|-----|
| 公式サイト | <https://kiro.dev/> |
| 公式ドキュメント | <https://kiro.dev/docs/> |
| 公式 Changelog（IDE） | <https://kiro.dev/changelog/ide/> |
| ダウンロード | <https://kiro.dev/downloads/> |
| Issue 管理 | [GitHub - kirodotdev/Kiro](https://github.com/kirodotdev/Kiro) |

> 各情報源の性質と使い分けは [00_information/02_information-sources.md](kiro-ide-docs/00_information/02_information-sources.md) にまとめています。

Kiro IDE・Kiro CLI・Kiro Web は統一されたエンジンの上に構築されており、設定ディレクトリ `~/.kiro/`（Specs / Hooks / Steering / MCP など）を共有します。ファイル仕様は [04_reference/01_kiro-directory.md](kiro-ide-docs/04_reference/01_kiro-directory.md) にまとめています。CLI 側の情報は[姉妹サイト](https://github.com/kamogashira-sys/q-cli-docs)をご覧ください。

> ⚠️ **Kiro IDE と Kiro CLI は同名の機能でも仕様が異なります。** 特に **hooks は完全な別物**です。
> 本サイトから CLI 版にリンクする場合は `docs/cli/v3/` を指す規約にしています
> （詳細は [00_information/README.md](kiro-ide-docs/00_information/README.md#-ide-と-cli-を混同しないために)）。

## 📂 ディレクトリ構成

```
kiro-ide-docs/
├── README.md         # サイト入口
├── 00_information/   # 基本情報・公式サイト構造・情報源一覧
├── 01_features/      # 機能詳細ガイド（10機能）
├── 02_update/        # アップデート情報（changelog 2本）・1.0 移行ガイド
├── 03_deployment/    # インストール・認証・VS Code 移行・エンタープライズ・セキュリティ
└── 04_reference/     # リファレンス（.kiro/ ファイル仕様・ショートカット・権限・コンテキスト・モデル）
```

## 🤝 コントリビューション

誤りの指摘・改善提案は [Issues](../../issues) までお寄せください。

## 📄 ライセンス

[MIT License](LICENSE)
