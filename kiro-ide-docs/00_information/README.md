# 00_information - 基本情報・公式情報源

**Kiro IDE がどういう製品なのか、公式情報がどこにどんな形で置かれているのかをまとめたセクションです。**

---

## 📂 このセクションのファイル

| ファイル | 内容 |
|---------|------|
| [01_official-site-structure.md](01_official-site-structure.md) | **公式サイトの構造マップ**。`kiro.dev` の全体像とドキュメントのセクション構成 |
| [02_information-sources.md](02_information-sources.md) | **情報源一覧**。`llms.txt`・`sitemap.xml`・Atom フィードなど機械可読な資産の性質と使い分け |

---

## 📢 Kiro IDE とは

**Kiro IDE** は、AI エージェントを中核に据えた統合開発環境です。公式は「**An agentic IDE that helps you do your best work**」と説明しています（[公式ドキュメントトップ](https://kiro.dev/docs/)）。

VS Code の基盤である **Code OSS のフォーク**として構築されているため、VS Code の拡張機能・キーバインド・設定を活かしたまま、エージェント前提の機能群を使えます。

### 5つの中核機能

公式ドキュメントトップが「Core capabilities」として挙げるものです。

| 機能 | 公式の説明（要約） | 本サイトの解説 |
|------|-----------------|--------------|
| **Specs** | 構造化された仕様で機能を計画・構築する | [01_features/01_specs.md](../01_features/01_specs.md) |
| **Hooks** | 賢いトリガーで繰り返し作業を自動化する | [01_features/05_hooks.md](../01_features/05_hooks.md) |
| **Agentic chat** | AI との自然な対話で機能を構築する | [01_features/02_chat.md](../01_features/02_chat.md) |
| **Steering** | 独自のルールとコンテキストで AI を導く | [01_features/06_steering.md](../01_features/06_steering.md) |
| **MCP Servers** | 外部のツールやデータソースを接続する | [01_features/08_mcp.md](../01_features/08_mcp.md) |

> 公式トップは6番目に「Privacy First」（プライバシー制御によるコードの保護）も挙げています。
> 本サイトでは [03_deployment/](../03_deployment/) のセキュリティ関連ページで扱います。

### 3つのサーフェス（IDE / CLI / Web）

Kiro は IDE 単体の製品ではありません。公式の `llms.txt` は次の説明で始まります。

> Kiro is a coding agent with an IDE, CLI, and web interface.

| サーフェス | 製品ページ | 公式ドキュメント | 本サイトの扱い |
|-----------|----------|---------------|--------------|
| **IDE** | <https://kiro.dev/ide/> | `/docs/`（117ページ） | **本サイトの対象** |
| **CLI** | <https://kiro.dev/cli/> | `/docs/cli/`（101ページ） | 姉妹サイト [q-cli-docs](https://github.com/kamogashira-sys/q-cli-docs) が扱う |
| **Web** | <https://kiro.dev/web/> | `/docs/web/`（20ページ） | 姉妹サイト [kiro-web-docs](https://github.com/kamogashira-sys/kiro-web-docs) が扱う |

> **モバイル**: <https://kiro.dev/mobile/> も存在しますが、専用のドキュメントツリーはありません。

3つのサーフェスは設定ディレクトリ `~/.kiro/`（Specs / Hooks / Steering / MCP など）を共有します。
ファイル仕様は [04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md) にまとめています。

---

## 🔖 バージョンの数え方

| 項目 | 内容 |
|------|------|
| 形式 | `1.N.NNN`（メジャー.マイナー.**ビルド番号**）。系列ページの版表記は、ページに表示されるビルド番号付きの形（`1.1.14`・`1.2.4`・`1.3.0`・`1.4.0`・`1.5.11`）に従う |
| 最新版 | **1.5.49**（2026-11-25） |
| GA | **1.0.0**（2026-06-25） |
| 最初の公開版 | **0.1**（2025-07-14・Preview release） |
| リリース頻度 | 実測でおおむね**週次**（1.0 系は 2026-06-25 〜 2026-07-28 の約1か月で12版） |

ビルド番号は系列内で連続しません（1.0.52 → 1.0.89 → 1.0.116 …）。
全バージョンの内容は [02_update/](../02_update/) にまとめています。

---

## 🐾 IDE と CLI を混同しないために

Kiro IDE と Kiro CLI は**同じ名前の機能でも仕様が異なる**ことがあります。特に注意が必要な3つ:

| 機能 | Kiro IDE 1.0 | Kiro CLI での対応 |
|------|-------------|-----------------|
| **Permissions** | capability ベース（`fs_read`・`shell` など） | **Kiro CLI V3（early release）**の [`docs/cli/v3/permissions`](https://kiro.dev/docs/cli/v3/permissions) が対応。CLI 2.x は旧モデル |
| **Custom agents** | Markdown 形式・タグベースのツール指定 | IDE 1.0 と Kiro CLI V3 に共通の [`docs/custom-agents/configuration-reference`](https://kiro.dev/docs/custom-agents/configuration-reference/)（`docs/cli/v3/agent-config` はここへの移転スタブ）。CLI 2.x は JSON 形式 |
| **Hooks** | `.kiro/hooks/*.json`（イベント駆動の自動化） | [`docs/hooks`](https://kiro.dev/docs/hooks/)。**CLI 2.x の hooks は完全な別物**（stdin 経由 JSON のライフサイクルフック） |

**スラッシュコマンド**は、同名でも仕組み自体が違います。IDE のスラッシュコマンドの供給元は、**ステアリングファイル・エージェント・スキル**です（公式 [Slash commands](https://kiro.dev/docs/ide/chat/slash-commands/)）。Kiro が用意するステアリングコマンド（`/architecture-selection`・`/quick-spec`・`/bug-fix`）と組み込みサブエージェント（`/context-gatherer`・`/general-task-execution`）のほか、`inclusion: manual` または `inclusion: auto` のステアリングファイルやユーザーが作成したエージェント・スキルが `/` メニューに並びます。CLI 版の固定コマンド一覧を IDE に当てはめないでください。

> 本サイトで Kiro CLI 版のページにリンクするときは、上記のとおり **`docs/cli/v3/` を指す**規約にしています。
>
> **V3 と 3.0 は別の言葉です。** V3 は Kiro IDE・Kiro Web と同じ統一ハーネスを端末で動かす **ハーネスの世代**で、公式ドキュメント [What's new in CLI V3](https://kiro.dev/docs/cli/v3/) は「An early release of Kiro CLI V3 is now available」と書き、`kiro-cli --v3` で opt-in します。3.0 は Kiro CLI の **版番号**で、公式ブログ [Kiro CLI V3 is rolling out as the default experience](https://kiro.dev/blog/cli-3/)（2026-10-09）が公開を予告したものです。本サイトは CLI 側の機能を V3 と呼び、3.0 とは書きません。

---

## 関連セクション

- [01_features](../01_features/) - 機能詳細ガイド（12機能）
- [02_update](../02_update/) - アップデート情報（1.x 系・0.x 系）
- [03_deployment](../03_deployment/) - インストール・認証・エンタープライズ配布
- [04_reference](../04_reference/) - リファレンス（設定ファイル・ショートカットほか）
