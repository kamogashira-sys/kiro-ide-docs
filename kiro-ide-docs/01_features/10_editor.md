# エディタ基盤（画面構成・索引・Git・アクセス制御）

**Code OSS 由来の画面と、Kiro が加えたエディタ側の機能をまとめます。**

- **一次情報**: [Kiro Interface](https://kiro.dev/docs/ide/editor/interface/)（公式ページ更新日: 2026-12-18。§1.4 のステータスバーは、この更新版で確認。ほかの節は 2026-09-30 の版で確認）・[Codebase indexing（単独ページは廃止。IDE概要ページの Editor 項目内で言及）](https://kiro.dev/docs/ide/)・[Source Control](https://kiro.dev/docs/ide/editor/source-control/)（公式ページ更新日: 2026-10-29。コミットメッセージ生成の読む変更の節は 1.4.51 に関わる箇所のみ再照合）・[Markdown Review](https://kiro.dev/docs/ide/editor/markdown-review/)（公式ページ更新日: 2026-10-29。§9.2 のコメントの流れとキーボード操作は、この更新版で確認）・[Kiroignore](https://kiro.dev/docs/kiroignore/)・[Multi-root Workspaces](https://kiro.dev/docs/ide/editor/multi-root-workspaces/)・[Remote development](https://kiro.dev/docs/ide/remote-development/)・[Connect with Remote SSH](https://kiro.dev/docs/ide/remote-development/ssh/)（公式ページ更新日: 2026-12-09。§10.1 は、この更新版で確認）・[Develop in Dev Containers](https://kiro.dev/docs/ide/remote-development/dev-containers/)（公式ページ更新日: 2026-12-15。§10.2 は、この更新版で確認）・[Open Cloud Sessions in the IDE](https://kiro.dev/docs/ide/remote-development/cloud-sessions/)（公式ページ更新日: 2026-11-20）（§6.1・§10 のリモート開発は、この3ページで確認）

> **前提**: Kiro IDE は **VS Code の基盤（Code OSS）のフォーク**です。エディタの基本操作は VS Code と同じで、
> **AI 機能が全体に統合されている**点が違います。VS Code からの移行は
> [03_deployment/03_migrating-from-vscode.md](../03_deployment/03_migrating-from-vscode.md) を参照してください。

---

## 1. 画面構成（5つの構成要素）

| # | 要素 | 役割 |
|---|------|------|
| 1 | **Editor** | コードを書く中央の作業領域 |
| 2 | **Chat Panel** | AI とやり取りする専用パネル |
| 3 | **Views** | サイドバー（ファイル管理・検索・ソース管理などの専用ビュー） |
| 4 | **Status Bar** | 現在のファイル・Git の状態・エラー/警告の件数 |
| 5 | **Command Palette** | よく使う操作と AI ツールへの素早いアクセス |

### 1.1 Editor

| 機能 |
|------|
| 複数言語の構文ハイライト |
| 行番号とエラー表示 |
| コードの折りたたみ |
| 複数タブでのファイル横断作業 |
| **分割ビュー**（並べて編集） |

### 1.2 Chat Panel

| できること |
|----------|
| コードについて質問する |
| コードの生成・変更を依頼する |
| デバッグとトラブルシューティングの助けを得る |
| コードレビューと最適化の提案を求める |
| **`#` コマンドでコンテキストを含める**（`#File`・`#Folder` など） |
| ボイラープレートやテンプレートを生成する |

> **チャットパネルを反対側に移す**: メニューバーの **View > Appearance > Move Primary Side Bar Right**

チャットの詳細は [02_chat.md](02_chat.md)、`#` の一覧は [04_reference/04_context-providers.md](../04_reference/04_context-providers.md) を参照してください。

### 1.3 Views（サイドバーの6ビュー）

| ビュー | 内容 |
|-------|------|
| **Explorer** | プロジェクトのファイル構造を辿る。**Git の状態表示**、**Specs と MCP サーバの専用セクション**がある。**1つ以上のファイル・フォルダを右クリックし `Select Files as Context` でチャットのコンテキスト参照に追加できる（1.0.288）** |
| **Search** | プロジェクト全体の検索と置換 |
| **Source Control** | Git 操作・変更の確認・**AI 生成のコミットメッセージ**でのコミット（§3） |
| **Run and Debug** | 変数・コールスタック・ブレークポイントの管理 |
| **Extensions** | 拡張機能のインストールと管理（**Open VSX レジストリ**） |
| **Kiro** | **AI 機能の専用ビュー**（下記） |

**Kiro ビューの中身（5種）**:

| 項目 | 参照 |
|------|------|
| **Specs** の概要と管理 | [01_specs.md](01_specs.md) |
| **Agent Hooks** の管理 | [05_hooks.md](05_hooks.md) |
| **Agent Steering** の設定 | [06_steering.md](06_steering.md) |
| **MCP サーバ** | [08_mcp.md](08_mcp.md) |
| アクティブな親セッションの**宣言型ワークフローの実行** | [02_chat.md](02_chat.md#13-workflows124-で追加) |

プロジェクトの **Workspace Configuration** を開くと、プロジェクト固有のエージェント機能を管理できます。アカウントでワークフローが利用できるときは、そこで **Workflows** を選ぶと、新しいチャットセッションで宣言型ワークフローを有効にできます（公式 Kiro Interface。有効にする手順は [02_chat.md の 13.1](02_chat.md#131-有効にする既定で無効)）。

### 1.4 Status Bar

| 表示されるもの |
|-------------|
| 現在のファイルの情報 |
| Git のブランチと同期状態 |
| エラーと警告の件数 |
| **エージェントの状態表示** |

**Tab Autocomplete の廃止（1.7.54 以降）**: Kiro IDE 1.7.54 以降では、Tab Autocomplete は廃止されました。ステータスバーに Autocomplete の項目はなく、入力中にコードの補完候補がインラインで現れなくなりました。Tab Autocomplete をオンにしていた場合、Kiro は `settings.json` の `kiroAgent.enableTabAutocomplete` を無視するので、変更は要りません。この設定は削除してもかまいません（公式 [Kiro Interface](https://kiro.dev/docs/ide/editor/interface/#status-bar)・[1.7.54](../02_update/01_changelog.md#v1-7-54)）。

### 1.5 Command Palette

`Cmd+Shift+P` / `Ctrl+Shift+P` で開きます。

| できること |
|----------|
| よく使う操作の実行 |
| **MCP ツールへのアクセス** |
| 設定の変更 |
| **エージェントフックの実行** |

---

## 2. コードベースの索引（Codebase indexing）

**Kiro はコードベースとドキュメントを自動的に索引化**して、コード補完・ナビゲーション・文脈に応じた支援を提供します。

### 2.1 自動で索引化されるとき

| 契機 | 内容 |
|------|------|
| **プロジェクトのインポート** | Kiro でプロジェクトを初めて開いたとき、ワークスペースの全ファイルの索引化が始まる |
| **ファイルの変更** | 新しいファイルが作成・追加されると自動的に索引化される |
| **外部からの変更** | **Kiro の外で変更されたとき**（git 操作など）に再索引化される |

### 2.2 手動の索引化コマンド

コマンドパレット（`Cmd+Shift+P` / `Ctrl+Shift+P`）から実行します。

| コマンド | 使うとき |
|---------|--------|
| **`Kiro: Codebase Force Re-Index`** | 索引が壊れている・不完全だと疑われる／**プロジェクトに大きな構造変更をした**／**Kiro の提案が古く見える** |
| **`Kiro: Rebuild codebase index`** | 索引が**深刻に壊れている**／コードナビゲーションや提案の問題が**継続している**（force re-index より徹底的） |
| `Kiro: Docs Index` | プロジェクトのドキュメントファイルの索引化を開始する |
| `Kiro: Docs Force Re-Index` | すべてのドキュメントファイルを強制的に再索引化する |

> **`Force Re-Index` と `Rebuild` の違い**: Rebuild は**ゼロから作り直す**ため、より徹底的です。
> まず Force Re-Index を試し、それでも直らない場合に Rebuild を使います。

### 2.3 進捗の確認

| 順 | 操作 |
|----|------|
| 1 | Kiro の **Output** パネルを開く |
| 2 | ドロップダウンから **"Kiro Logs"** を選ぶ |
| 3 | リアルタイムの進捗と状態を見る |

**ログに出るもの**: 索引化の開始と完了／**見つかったファイル数と処理済み数**／大規模コードベースでの**進捗率**／完了までの時間。

### 2.4 索引化される内容

| 種別 | 内容 |
|------|------|
| **ソースコード** | ワークスペース内のすべてのプログラミング言語のファイル |
| **ドキュメント** | Markdown・MDX・その他のドキュメント形式 |
| **設定** | プロジェクトの設定ファイルとマニフェスト |
| **依存関係** | パッケージ定義と依存情報 |

1.7.54 の changelog は、Go と Rust のファイルでコードの索引化が動くようになったと説明しています（[1.7.54](../02_update/01_changelog.md#v1-7-54)。公式の機能ページに該当の記述は見つからない）。

**索引データが可能にする機能**: 賢いコード補完／ファイル横断のナビゲーション／文脈に応じた提案／ドキュメントの参照／リファクタリング支援。

### 2.5 エディタの検索結果と一致（1.0.288 で改善）

**`grep_search` と `file_search` が IDE 自身の検索機能を経由するようになりました。** これにより、エージェントの検索結果がエディタで実際に見える内容と一致します。1.7.25 で、`grep_search` は、非常に長い文脈の行を短くするようになり、一致した行が結果に収まります（[1.7.25](../02_update/01_changelog.md#v1-7-25) の changelog の記述。公式の機能ページに該当の記述は見つからない）。

### 2.6 検索結果へのread権限・ignoreルールの適用（1.0.337）

**ファイル検索・テキスト検索は、各結果をread権限とignoreルールに照らして評価します。** ignore対象または読み取り不可のファイルのパスと、一致する内容は結果に表示されません。対象をeditor searchまたはagent searchのいずれかに限定する公式根拠は確認できないため、本ページでは検索種別をそのまま記載します。

### 2.7 ファイル検索のフォールバック（1.4.215）

Kiro のファイル検索が、自分でファイルシステムをたどる必要があるとき、**1.4.215 以降**は、たどる処理が **30 秒で止まり**、結果が不完全かもしれないことをエージェントに伝えます。除外パターンが対象とするフォルダーは飛ばし、ネストした `.gitignore` のルールには、git と同じように従います（[1.4.215](../02_update/01_changelog.md#v1-4-215)。公式の機能ページに該当の記述は見つからない）。

---

## 3. Source Control（Git 統合）

### 3.1 コミットメッセージの AI 生成

**変更を AI が分析して、意味のあるコミットメッセージを自動生成します。** ステージした変更があれば、メッセージは**ステージした変更だけ**を説明します。**何もステージしていないとき**は、新しい未追跡ファイルの内容を含む**作業ツリーの変更**を説明し、Kiro は「Nothing is staged, so the commit message describes all changes」と表示してそのことを伝えます（公式 [Source Control](https://kiro.dev/docs/ide/editor/source-control/#commit-message-generation)・[1.3.11](../02_update/01_changelog.md#v1-3-11)）。大きな変更は Kiro が読む前に切り詰められるため、網羅性が重要なときは絞った変更をステージするよう公式は案内しています。

| 順 | 操作 |
|----|------|
| 1 | Source Control パネルで**コミットしたい変更をステージする**（ステージせずに、作業ツリーの変更全体を説明させることもできる） |
| 2 | コミットメッセージ入力欄の隣の **🪄 ボタン**を押す |
| 3 | 生成されたメッセージを確認する |
| 4 | 必要なら編集する |
| 5 | コミットする |

> **`Kiro: Generate Commit Message` にカスタムショートカットを割り当てられます**（公式の Tip）。
> 割り当て方は [04_reference/02_keyboard-shortcuts.md](../04_reference/02_keyboard-shortcuts.md#ショートカットをカスタマイズする) を参照してください。

### 3.2 メッセージの形式

**[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) 形式**に、詳細な本文セクションが付きます。

```
<type>(<scope>): <subject>

- First change or addition
- Second change or improvement
- Third change if applicable
- Why this change was needed (if relevant)
```

**type の種類（9種）**:

| type | 内容 |
|------|------|
| `feat` | 新機能 |
| `fix` | バグ修正 |
| `docs` | ドキュメントの変更 |
| `style` | 書式の変更 |
| `refactor` | コードの再構成 |
| `test` | テストの追加・更新 |
| `chore` | 保守作業 |
| `perf` | 性能改善 |
| `ci` | CI/CD の変更 |

### 3.3 Git の変更をチャットに渡す

**`#Git Diff`** と打つと、**ステージ済みとステージしていない変更の両方**を Kiro に見せられます。

```
Hey Kiro, can you fix the merge conflicts? #Git Diff
```

### 3.4 Git 操作が失敗するとき（公式の対処）

- Git の設定と資格情報を確認する
- リポジトリに対する適切な権限があるか確認する

### 3.5 コミットメッセージ生成が読む変更（公式）

| 項目 | 内容 |
|------|------|
| 無視ルールで除外されたファイル | 名前も内容も対象外。Kiro は除外した変更ファイルの数を報告する。変更ファイルがすべて除外されたときは、メッセージを生成しなかったと伝える |
| 除外されたファイルが追跡ファイルのとき | 1.4.51 より前は、Kiro は**追跡ファイルの変更すべて**について diff を出さず、残りの追跡ファイルを名前と状態だけで説明していた。**1.4.51 で修正され**、除外された 1 ファイルのせいで残りの追跡中の変更がファイル名だけに縮められることはなく、メッセージが変更内容を説明できる（[1.4.51](../02_update/01_changelog.md#v1-4-51)）。現行の公式ページには、この挙動の記述は残っていない |
| ターミナルでステージした変更 | Kiro は先にリポジトリの状態を更新するため、ターミナルでステージしたばかりの変更も含まれる（1.4.51 以降） |
| 未追跡ファイル | 内容つきの新しいファイルとして説明する。**バイナリファイルと 1 MB を超えるファイル**は、内容なしで名前だけを挙げる |
| 読む量 | 変更は**最大 8,000 文字**。それを超えると diff は途中で切られて切り詰めと表示され、後ろの変更は説明されないことがある |
| 変更を読めないとき | 「変更がない」とは言わず、理由を報告する |
| 変更がまったくないとき | 「There are no changes to generate a commit message from.」と表示する |

1.3.11 では、何もステージしていないときに追跡されていない無視されないファイルを含む作業ツリーの変更から生成でき、未ステージの変更を使ったことを Kiro が伝えるようになり、チャットを開く前でも生成が働くようになりました（[1.3.11](../02_update/01_changelog.md#v1-3-11)）。

### 3.6 複数のリポジトリを開いているとき（1.2.56）

複数のリポジトリを開いたワークスペースで、Generate Commit Message が誤ったリポジトリを使う問題が修正されました。**クリックしたリポジトリ**を使い、コマンドパレットから実行するときは、複数のリポジトリが開いていれば**どのリポジトリを使うかを尋ねます**（[1.2.56](../02_update/01_changelog.md#v1-2-56)）。

---

## 4. `.kiroignore`（エージェントに読ませないファイル）

**`.kiroignore` は Kiro が特定のファイルを読むのを防ぎます。** 使い慣れた gitignore 構文で、非公開にしたいファイル（資格情報・秘密情報・エージェントのコンテキストに入れたくない内容）のパターンを定義します。

### 4.1 なぜ使うか（公式の4点）

| 目的 | 内容 |
|------|------|
| **セキュリティ** | 資格情報・API キー・機密データを含むファイルへのアクセスを防ぐ |
| **プライバシー** | 秘密情報を AI とのやり取りから除外する |
| **コンプライアンス** | **外部サービスに共有すべきでないファイルにアクセスさせない** |
| **集中** | 大きなファイルやビルド成果物を除外して、コンテキストを関連あるものに保つ |

### 4.2 設定手順

| 順 | 操作 |
|----|------|
| 1 | プロジェクトルート（または任意のサブディレクトリ）に `.kiroignore` を作る |
| 2 | 除外したいファイルのパターンを書く |
| 3 | 設定を開く（`Cmd+,` / `Ctrl+,`） |
| 4 | **Agent Ignore Files** を検索する（設定キー: **`kiroAgent.agentIgnoreFiles`**） |
| 5 | 配列に **`.kiroignore`** を追加する |

> **手順3〜5が必要です。** ファイルを作るだけでは有効になりません。
>
> 公式の Tip: **まず資格情報と秘密情報から始める**（最優先で守るべきファイル）。パターンは後から広げられます。

**設定値の書き方**:

| 値 | 意味 |
|----|------|
| `[".gitignore", ".kiroignore"]` | 複数の無視ファイルを同時に使う |
| `[]` | ワークスペースレベルの無視ファイルを無効化する |

### 4.3 パターンの書き方

**標準的な gitignore 構文**です。

| パターン | 効果 |
|---------|------|
| `file.txt` | 特定のファイルを無視 |
| `*.log` | 拡張子で無視 |
| `folder/` | ディレクトリを無視 |
| `**/temp` | **任意のサブディレクトリで無視** |
| `!keep.txt` | **無視しない（否定）** |

> ⚠️ **親ディレクトリを除外すると、その中のファイルを再包含できません**（公式明記）。
> 例: `secrets/` を無視した場合、`!secrets/public.txt` は**効きません**。
> ディレクトリ内の特定ファイルを含めたい場合は、**ディレクトリ全体を除外せず、より具体的なパターンを使います**。

### 4.4 記述例

**API キーと秘密情報を守る**:

```bash
# Environment files with credentials
.env
.env.local
.env.production

# Keep the template accessible
!.env.example

# Certificate and key files
*.pem
*.key
*.p12
credentials/
```

**ビルド成果物とデータファイルを除外する**:

```bash
# Build outputs
dist/
build/
.next/

# Data files
*.sql
*.dump
data/exports/
```

**チームのコンプライアンス対応**:

```bash
# Customer data directories
customer-data/
pii/

# Audit and compliance docs
compliance/internal/
audit-reports/
```

### 4.5 サブディレクトリとグローバル

| 種別 | 場所 | 設定 |
|------|------|------|
| **サブディレクトリ** | 任意のサブディレクトリの `.kiroignore` | **親のパターンを上書き・拡張できる**（そのディレクトリ内では優先される） |
| **グローバル** | **`~/.kiro/settings/kiroignore`** | **設定不要。存在すれば自動的に尊重される** |
| Git のグローバル無視ファイル | git の `core.excludesfile` | 自動。**ただし git リポジトリ内でのみ適用** |

### 4.6 `.gitignore` との使い分け

公式の指針:

> **エージェントのアクセスとバージョン管理で異なるルールが必要なとき**、または
> **git で追跡しているが Kiro には読ませたくない**ファイルを遮断したいときに `.kiroignore` を使います。

**公式のベストプラクティス**: コメントで**なぜ無視しているかを書き残す**（チームメンバーの助けになる）。

> **`.kiroignore` は保護されたパスです。** エージェントが書き換えようとすると必ず確認が求められます
> （[03_deployment/05_security.md](../03_deployment/05_security.md#3-保護されたパスprotected-paths)）。

### 4.7 作業中も ignore ファイルが即時反映される（1.0.288 で改善）

**`kiroAgent.agentIgnoreFiles` を編集すると、リロードなしで実行中のセッションに反映されます。** さらに以下の改善が入りました。

| 改善内容 |
|---------|
| ignore ルールが**読み取りだけでなく書き込みにも適用される**ようになった |
| **無効なエントリは黙って失敗せず表面化する**ようになった |

---

## 5. マルチルートワークスペース

**1つのワークスペースに複数のルートフォルダを持たせられます。**

作り方: **File > Add Folder to Workspace...** で別のフォルダを選ぶ／Finder や エクスプローラから Kiro の Explorer ビューにドラッグ&ドロップする。

**Kiro は各ルートフォルダ配下の `.kiro` から成果物を読み書きします。**

| 対象 | 挙動 |
|------|------|
| **Specs** | 各ルートから取得し統合表示。**各 spec の隣にルートフォルダ名が表示される** |
| **ステアリング** | 各ルートから取得し **Workspace** グループに統合表示。**新規作成時は保存先のルートを選ぶ** |
| **フック** | 各ルートから取得し **Agent Hooks** に統合表示 |
| **MCP サーバ** | 各ルートから取得し **MCP Servers** に統合表示。**Open MCP config** は既定でユーザーレベルを開き、**Workspace Config** を押すとどのルートかを選ぶ |
| **コードベースの索引・リポジトリマップ** | **すべてのルートのコードを含む**。プロンプトからの参照方法は単一ルートと同じ |

**ファイルパスはルートフォルダを横断して賢く解決されます。**

---

## 6. 拡張機能

| 項目 | 内容 |
|------|------|
| **レジストリ** | **Open VSX**（<https://open-vsx.org>）。**VS Code Marketplace ではない** |
| 対応 | 言語拡張・テーマ・デバッグ拡張・Git 拡張 |
| **制約** | **Open VSX にあるものだけ**が使える |
| 組織での変更 | **`ExtensionGalleryServiceUrl`** ポリシーで社内レジストリに向けられる（[03_deployment/04_enterprise.md](../03_deployment/04_enterprise.md#6-拡張機能レジストリの変更)） |

> ⚠️ **リモート拡張機能の注意**: リモート拡張機能を使うとローカルマシンとリモートマシンの間に接続が開きます。
> **信頼できる相手が所有する安全なリモートマシンにのみ接続してください**
> （[03_deployment/05_security.md](../03_deployment/05_security.md#71-リモート拡張機能の注意)）。

### 6.1 リモートホストの信頼プロンプト（1.0.288 で追加）

**リモートホストへの接続時、リモート拡張機能が実行される前に信頼するかどうかを確認するプロンプトが表示されます。**

| 選択肢 | 内容 |
|-------|------|
| **Trust and Connect** | このホストを信頼して接続する |
| **Don't Connect** | 接続しない |
| **Always trust this remote host** | 常に信頼する（**マシン単位で記憶される**） |

**1.5.37 以降**、**Don't Connect** を選ぶと、Kiro はそのホストへの接続を**一切開きません**。Kiro はそのホストへのあなたの答えを、**ウィンドウを閉じるまで**覚えます。**Always trust this remote host** を選ぶと、この**コンピューター**で覚えます（公式 [Remote development](https://kiro.dev/docs/ide/remote-development/#work-safely)・[1.5.37](../02_update/01_changelog.md#v1-5-37)）。リモートで使えるようになった SSH・Dev Containers は [§10](#10-リモート開発1511-で追加) を参照してください。

### 6.2 サードパーティ拡張機能の組み込みAPI利用（1.0.395）

Kiroは専用のextension hostで動作するため、サードパーティ拡張機能はGit APIなどの組み込みeditor APIへのアクセスを維持できます。公式はVue（Volar）とAWS Toolkitを例に挙げていますが、対応拡張の網羅性やAPI互換性を保証する記述は公開していません。

### 6.3 大きなエージェント応答時のextension host信頼性（1.0.395）

大きなエージェント応答時にextension hostがクラッシュし、進行中の作業を失い得る中断を減らしました。クラッシュが完全になくなったという保証ではありません。

---

## 7. Code OSS のバージョン追従

公式の説明:

> Kiro は定期的なリベースによって VS Code の開発サイクルに同期しています。最新の機能や改善を取り込みますが、**安定した VS Code のリリースを戦略的に選んでいます**。

取り込みは changelog で明示されます（例: **1.0.242 で Code OSS v1.108.2**・**1.0.288 で Code OSS v1.109.5**・**1.1 で Code OSS 1.131**）。推移は [02_update/01_changelog.md](../02_update/01_changelog.md) で追えます。

### 7.1 Code OSS v1.109.5 での新設定（1.0.288 で追加）

| 設定キー | 内容 |
|---------|------|
| `terminal.integrated.stickyScroll.ignoredCommands` | ターミナルのスティッキースクロールで、特定のコマンドを対象外にできる |
| `editorBracketMatch.foreground` | 一致する括弧の色を変更できる |
| `terminal.integrated.allowInUntrustedWorkspace` | 信頼していないワークスペースでもターミナルを使うことを選択できる |

### 7.2 Code OSS 1.131 への移行（1.1）

1.1 で **Code OSS 1.109.5 から 1.131** に移行しました。公式は「エディタ・ターミナル・アクセシビリティ・extension host の更新を含む、**22 回分のプラットフォームリリース**を取り込んだ」と説明しています。

> 1.0.288 のときと違い、1.1 の changelog は**新しく使えるようになった設定キーを列挙していません**。個々の変更点は公式に記載がなく、本サイトでは**未確認**です。

### 7.3 Electron の更新（1.2.4）

1.2.4 で **Electron 44.4.3**（Chromium 152.0.7977.130 を含む）に更新され、CVE-2026-87491 に対処しました。同じ版で、**JavaScript デバッガーが Node.js 24.20 以降にアタッチできない問題**も修正されています。

### 7.4 起動に関する案内（Linux・1.4.5）

展開した tarball から Kiro を起動したときに、システムがユーザー名前空間を制限していて起動が失敗しそうな場合、Kiro は問題を説明して対処手順へのリンクを含む警告を表示します（[1.4.5](../02_update/01_changelog.md#v1-4-5)）。インストールと起動の案内は [03_deployment/01_installation.md](../03_deployment/01_installation.md) を参照してください。

### 7.5 Code OSS 1.145 と Electron 44.11.4（1.4.236）

1.4.236 で **Code OSS 1.131 から 1.145** に移行しました。同じ版で、Kiro IDE が **Electron 44.11.4**（Chromium のセキュリティ修正を含む）で動くようになりました（[1.4.236](../02_update/01_changelog.md#v1-4-236)）。1.4.236 の changelog は、新しく使えるようになった設定キーを列挙していません。個々の変更点は公式に記載がなく、本サイトでは**未確認**です。

---

## 8. ナビゲーションのコツ（公式）

- **キーボードショートカット**を使う（[04_reference/02_keyboard-shortcuts.md](../04_reference/02_keyboard-shortcuts.md)）
- **コマンドパレット**で機能に素早くアクセスする
- よく使うファイルを**ピン留め**する
- **分割ビュー**でコードを比較・参照する

---

## 9. Markdown Review（1.3.11 で追加）

**ワークスペース内の任意の Markdown ファイルを、コメントできる描画済みの文書として開き、コメントをまとめて Kiro に送る機能です。** 文書そのものが成果物のとき（spec・設計メモ・README・runbook など）に、チャットで変更を1つずつ説明する代わりに、該当の文章を指して何が問題かを書けます。Kiro はチャットセッションでファイルを修正し、レビューのパネルはファイルの変更に合わせて再描画されます（公式 [Markdown Review](https://kiro.dev/docs/ide/editor/markdown-review/)・[1.3.11](../02_update/01_changelog.md#v1-3-11)）。

### 9.1 開き方（4通り）

`.md` ファイルがワークスペースのフォルダの中にあれば使えます。

| 入口 | 操作（公式） |
|------|------------|
| **エディタのタイトルバー** | Markdown ファイルを開いて、タイトルバーの **Review Markdown** ボタンを選ぶ。diff エディタでは非表示 |
| **コマンドパレット** | Markdown ファイルをアクティブにして **Kiro: Review Markdown** を実行する |
| **Specs ビュー** | Kiro ペインの Specs の下で、requirements・design・tasks・bugfix の文書にカーソルを合わせ、インラインの **Review Markdown** アクションを選ぶ |
| **spec 文書の Review ボタン** | `.kiro/specs` の requirements・design・bugfix・behavior の文書に、浮動する **Review** ボタンが表示される。**tasks の文書にはこのボタンがなく**、Specs ビューまたはエディタのタイトルバーから開く |

requirements・design・bugfix の文書は Spec モードで、behavior の文書は対象のファイルだけを添付した一般の Markdown として開きます。パネルを開けないときは、Kiro は標準の Markdown プレビューを開きます。パネルはアクティブなエディタグループに開き、ヘッダーの **Review** バッジで読み取り専用の Markdown プレビューと区別できます。

### 9.2 コメントして送る

| 順 | 操作（公式） |
|----|------------|
| 1 | 描画された文書の文章を選ぶ。選択の隣に小さな **Comment** のプロンプトが表示される。選択は文書に残るので、`Cmd/Ctrl+C` でコピーもできる。プロンプトは `Escape` で閉じる（1.4.51 以降） |
| 2 | コメント欄を開く。プロンプトを選ぶか、プロンプトに表示されたショートカット（Mac は `Cmd+Option+M`、Windows と Linux は `Ctrl+Alt+M`）を押すか、入力を始める。欄には選んだ文章が引用され、入力した最初の文字が残る。中国語・日本語・韓国語などの入力メソッドで入力するときは、先に欄を開いてから入力する |
| 3 | **Comment for Kiro…** に直したい内容を書き、`Enter` または **Comment** でコメントを保存する（`Shift+Enter` は改行）。コメントは最も近い見出しの下の Comments パネルに現れる |
| 4 | 直したい箇所ごとに繰り返す |
| 5 | **Send N to Kiro**（N はコメント数）を選ぶか、`Cmd/Ctrl+Enter` を押す。Kiro は、引用した文章とその位置つきで、すべてのコメントを1つのプロンプトで受け取る。同じ語句が複数あっても該当の箇所を見つけられる |

**キーボード操作（1.4.51 で加わった内容）**: コメント欄の中で `Cmd/Ctrl+Enter` を押すと、入力中のコメントを保存してから、すべてのコメントを送ります。Comments パネルを開いたままにしたか閉じたかは記憶され、以降のレビューのパネルに引き継がれます（公式 [Markdown Review](https://kiro.dev/docs/ide/editor/markdown-review/)・[1.4.51](../02_update/01_changelog.md#v1-4-51)）。キーの一覧は公式の Keyboard shortcuts の節にあります。

- コメントは送信するまで Comments パネルに残りますが、**メモリ上にだけ**保持されます。レビューのパネルやウィンドウを再読み込みすると、未送信のコメントは消えます。大事なコメントは再読み込みの前に送信またはコピーしてください。
- Kiro が作業している間、ボタンは **Kiro is reviewing...** と表示され、再送信できません。進捗・必要な承認・最終の応答は、コメントを受け取ったチャットセッションに表示されます。ターンが成功するとパネルは送信したコメントを消し、作業中に編集したコメントは残します。失敗したときは、コメントがエラーとともに残るので、直して再送信できます。
- 送信前にコメントを変えるには、Comments パネルで選んで編集または削除します。パネルのヘッダーのコメントアイコンで Comments パネルを隠せます（隠している間は件数をアイコンに表示）。

**送信先**: コメントは、**最後にフォーカスしたチャットセッション**に届きます。Kiro のセッションが1つもなければ、新しく作ってフォーカスします。レビューのパネルはセッションを所有しないため、送信の間に別のチャットセッションへ切り替えると、次の送信はそのセッションに届きます。送りたいセッションにフォーカスしてから送信してください。

**文書が変わったとき**: ファイルがディスク上で変わる（Kiro が修正した・自分が別の場所で編集した）と、パネルは文書を再描画します。パネルに残っているコメントの文章が文書から消えたときは **document updated** と表示されます。新しい文章を読んで、古いコメントを削除するか、現在の文章に対して新しく書きます。ファイルが削除された、または読めなくなったときは、空の文書の代わりにエラーを表示します。

### 9.3 spec 文書とそのほかの Markdown

| 種類 | 内容（公式） |
|------|------------|
| spec 文書 | `.kiro/specs/<feature>/` の requirements.md・design.md・tasks.md・bugfix.md。ヘッダーに機能名と文書の種類が表示され、レビューは Spec モードで動く。Kiro は同じ spec の兄弟文書をコンテキストとして添付できるので、design へのコメントを、実装する requirements に照らして答えられる |
| それ以外の Markdown | 公式の表記で Vibe モードで動き、レビュー対象のファイルだけを添付する |

**1.5.11 以降**、spec ではない Markdown ファイルのレビューコメントには、ファイルの編集ではなく、チャットでの答えが返ります（[1.5.11](../02_update/01_changelog.md#v1-5-11)。公式の機能ページに該当の記述は見つからない）。

spec の進め方は [01_specs.md](01_specs.md) を参照してください。

### 9.4 長い文書・リッチな文書の読み方

| 機能 | 内容（公式） |
|------|------------|
| アウトライン | 文書に見出しが複数あるとき、ヘッダーに **Show document outline** ボタンが表示される。見出しを一覧し、いま読んでいる見出しを強調し、選ぶとその節へ移動する。**Hide document outline** で閉じる |
| Mermaid 図 | 図ごとに **Zoom in**・**Zoom out**・**Reset zoom and pan** と現在のズーム率を持つツールバーが付く。拡大した図はドラッグで移動できる |
| 幅の広い表 | パネルより広い表は、折り返しや切り取りではなく**横にスクロール**する |

**1.4.0 での find の改善**: Markdown Review の find は、文書が更新されても現在の一致位置を保ち、非表示の数式テキストや図のコントロールを無視し、一致が多い文書も扱えます。コメントは更新をまたいでも、対象の文章に固定されたままです（[1.4.0](../02_update/01_changelog.md#v1-4-0)）。

### 9.5 レンダラーの設定

既定では、Review Markdown は Kiro にインストールされた **Markdown レンダラー拡張機能**で文書を描画します。拡張機能が追加する構文が標準のプレビューと同じ見た目になります。拡張機能の出力を安全に表示できないとき、または描画がタイムアウトしたときは、Kiro 自身のレンダラーに切り替わります。**50 万文字を超える文書は描画されません**（文書が大きすぎてレビューできないというメッセージを表示）。

Kiro のローカルレンダラーを常に使うには、次の設定をオフにします。

```json
{
  "kiroAgent.markdownReview.extensionRendering": false
}
```

この設定は**アプリケーション全体**に効き、ワークスペースごとには設定できません。

---

## 10. リモート開発（1.5.11 で追加）

**1.5.11 で、Kiro IDE のウィンドウを、リモートの環境につなげられるようになりました。** エディタは自分のコンピューターに残り、ファイル・ターミナル・Kiro のエージェントの作業は、選んだ環境で動きます（公式 [Remote development](https://kiro.dev/docs/ide/remote-development/)・[1.5.11](../02_update/01_changelog.md#v1-5-11)）。自分で管理する計算環境を使う道で、Kiro が管理するクラウドの計算環境を使う [Cloud Sessions](12_cloud-sessions.md) とは別です。

| やりたいこと | 使うもの（公式） | 作業が動く場所 |
|------------|--------------|--------------|
| Linux のホストにあるプロジェクトで作業する | Remote SSH（§10.1） | その SSH ホスト |
| プロジェクトが定義する環境を使う | Dev Containers（§10.2） | 自分のコンピューターか SSH ホストのコンテナ |
| Linux ホストのプロジェクトのコンテナを使う | Remote SSH のあとに Dev Containers | SSH ホストのコンテナ |
| Kiro が管理する計算環境を IDE で開く | IDE の Cloud Sessions（[12_cloud-sessions.md の §4.4](12_cloud-sessions.md#44-cloud-session-を-ide-のウィンドウで開く1511-で追加)） | 管理されたクラウドのサンドボックス |

**安全に使うために**（公式の Work safely）:

- リモートのコードとプロジェクトの設定コマンドは、リモート環境で動く。リモートの機能には、自分のコンピューターと通信するものもある
- ホストに入れた拡張機能は、接続したときに動き、自分のコンピューターでコードを実行できる。信頼していないホストにつなぐ前に、Kiro は信頼するかどうかを尋ねる（[§6.1](#61-リモートホストの信頼プロンプト10288-で追加)）
- SSH のホストキーは、新しいものや変わったものを、つなぐ前に確かめる。Dev Container の設定は、Kiro が実行する前に確認する。秘密鍵・パスワード・証明書・アクセストークンは、プロンプトやプロジェクトのファイルに入れない

### 10.1 Remote SSH で Linux ホストにつなぐ

**Remote SSH は、SSH ですでに入れる Linux コンピューターに、Kiro IDE をつなぎます。** ファイル・ターミナルのコマンド・Kiro のエージェントの作業は、そのホストで動き、エディタは自分のコンピューターで使います（公式 [Connect with Remote SSH](https://kiro.dev/docs/ide/remote-development/ssh/)）。

**前提**: 自分のコンピューターは macOS・Windows・Linux のいずれか。SSH ホストには次が必要です。

- x64 または ARM64 の Linux で、glibc 2.28 以降
- ホームディレクトリのあるファイルシステムに、4 GiB 以上の空き
- ほかのユーザーが書き込めないホームディレクトリ
- `/bin/sh`
- `stat`・`which`・`flock`・`tar`・`gzip`・`sha256sum`・`diff`・`find`・`id`・`sort`・`readlink`
- Kiro のダウンロード・認証・サービスのエンドポイントへの HTTPS アクセス

Kiro を使う前に、いつもの SSH クライアントでつなげることを確かめます。

1.7.54 の changelog は、Remote SSH が RHEL 8 と Debian 10 のホストで起動するようになったと説明しています（[1.7.54](../02_update/01_changelog.md#v1-7-54)。公式の Connect with Remote SSH ページに、この2つのホストの記述は見つからない）。

| 順 | 操作（公式） |
|----|------------|
| 1 | コマンドパレットを開く |
| 2 | **Kiro: Connect to Host…** を選ぶ |
| 3 | 設定済みのホストか **Enter SSH Destination…** を選ぶ |
| 4 | ホストを保存するときは **Add New SSH Host…** を選び、`user@host` か完全な SSH コマンドを入力して、SSH の設定ファイルを選ぶ |
| 5 | Kiro がリモートホストを信頼するかを尋ねたら **Trust and Connect** を選ぶ。次回からこのコンピューターでこの確認を省くには、**Trust and Connect** の前に **Always trust this remote host** を選ぶ |
| 6 | 新しい、または変わったホストキーを受け入れる前に、ホストのフィンガープリントを確かめる |
| 7 | SSH の認証を終える |
| 8 | 新しい Kiro ウィンドウで、ホストのフォルダーを開く |
| 9 | 求められたら、ワークスペースの信頼を承認し、Kiro にサインインする |

Kiro は、対応するリモートのコンポーネントをホストに入れます。そのホストに Kiro CLI や Node.js を入れる必要はありません。

- **確かめる**: 統合ターミナルで `hostname` と `pwd` を実行し、ホスト名とパスがリモートのコンピューターのものであることを見る。テストのファイルを作って保存し、Kiro に読ませて、エディタ・ターミナル・エージェントが同じリモートのワークスペースを使っていることを確かめる
- **SSH と Kiro のサインインは別**: SSH の認証はホストへのアクセスを与え、Kiro のサインインは、そのホストからエージェントが Kiro のサービスを使えるようにする。Remote SSH は、鍵・証明書・SSH エージェント・パスワード・キーボードインタラクティブ認証に対応する。秘密情報は、それを求めるプロンプトにだけ入力する。Kiro は SSH のホストキーを検証する。ホストキーが思いがけず変わったら止め、つなぎ直す前に、新しいフィンガープリントをホストの持ち主に確かめる
- **ジャンプホストとプロキシ**: `ProxyJump` のチェーンは最大 8 ホップ、最初のホップの `ProxyCommand` に対応する。`ProxyJump` のあとの `ProxyCommand`・証明書を混ぜた `ProxyJump` のチェーン・`Match exec`・`ProxyUseFdpass` には対応しない。信頼したローカルの SSH 設定は、自分のコンピューターで `ProxyCommand` を実行することがあるので、つなぐ前にそのコマンドを確認する
- **切断と戻り**: **Kiro: Close Remote Connection** でエディタを切断する。もう一度つなぐには **Kiro: Connect to Host…**、または **File > Open Recent** のリモートのフォルダーを使う。プロジェクトのファイルはホストに残る。リモートの Kiro ウィンドウには、独自のサインインとチャット履歴があり、ローカルの Kiro ウィンドウのチャットは表示されない。保存したリモートのチャットと承認済みのエージェントの作業は、ホストとリモートのエージェントが動き続ける間は残りうる。ホストのシャットダウンやリモートのエージェントが使えなくなると、その作業が中断されることがある
- **リモートのエージェントが切れたとき（1.7.2 以降）**: 編集を続けられることと、ホストでのエージェントの作業がまだ動いているかもしれないことを示す警告が出る。その作業を確かめるには、警告の **Reconnect** を選ぶか、コマンドパレットで **Kiro: Reconnect Remote Agent** を実行する（公式 [Connect with Remote SSH](https://kiro.dev/docs/ide/remote-development/ssh/#disconnect-and-return)・[1.7.2](../02_update/01_changelog.md#v1-7-2)）

**うまくいかないとき**: 1.7.2 以降、接続に失敗すると、通知がその原因を示します。原因の例は、接続を拒否した・届かなかったホスト、タイムアウト、2.28 より古い glibc、足りない必須のコマンド、足りない空き容量です。通知には次の操作があります（公式 [Troubleshoot Remote SSH](https://kiro.dev/docs/ide/remote-development/ssh/#troubleshoot-remote-ssh)・[1.7.2](../02_update/01_changelog.md#v1-7-2)）。

| 操作（公式） | 内容 |
|------------|------|
| **Reconnect Window** | ウィンドウを再読み込みして、もう一度つなぐ |
| **Show Details** | **Kiro Remote** の出力を開く |
| **Copy Diagnostics** | 失敗の要約をクリップボードにコピーする |
| **Open SSH Configuration** | SSH の認証に失敗したときに出る。SSH の設定ファイルを開く |
| **Verify or Repair** | SSH ではつながったが、Kiro がリモートのサーバを用意または起動できなかったときに出る。ホストに入っているファイルを検証済みの写しと比べて直す。ホストから Kiro のダウンロードサービスに届く必要がある。作業中のエージェントを止めず、資格情報とセッションの履歴を変えない |

- Kiro にサインインしている間にリモートの拡張機能の接続が閉じると、Kiro はサインインのページを隠し、サインインが中断されたことを通知する。**Reconnect Window** を選んで、もう一度サインインする
- ホストが見えないときは **Kiro: Add New SSH Host…** を選んで一覧を更新する。インストールに失敗したときは、ホストの前提と空き容量を確かめる。プロキシがインストールを妨げるときは、`kiroRemote.httpProxy` または `kiroRemote.httpsProxy` を設定してリモート環境を再起動する。Kiro がサポート外の SSH 設定を報告したら、そのホストに対応した設定を使う。TLS の検査が Kiro のサービスへの接続をリセットするときは、公式の TLS inspection compatibility に従う

> 1.7.2 では、Remote SSH のウィンドウと SSH ホストの dev container で、メモリの同期（[02_chat.md の §16.5](02_chat.md#165-メモリを端末間で同期する162-で追加)）・クラウドのステアリング・クラウドのスキルが動くようになりました（[1.7.2](../02_update/01_changelog.md#v1-7-2)）。

### 10.2 Dev Containers でコンテナの環境を使う

**Dev Containers は、プロジェクトの Dev Container の設定が定義する環境の中で、プロジェクトを開き直します。** エディタは自分のコンピューターに残り、ターミナル・プロジェクトのツール・Kiro のエージェントは、コンテナの中で動きます。自分のコンピューターのコンテナも、先に Remote SSH でつないだ Linux ホストで動かすコンテナも使えます（公式 [Develop in Dev Containers](https://kiro.dev/docs/ide/remote-development/dev-containers/)）。

| 項目 | 内容（公式） |
|------|------------|
| プロジェクトの前提 | `.devcontainer/devcontainer.json` または `.devcontainer.json` |
| コンテナの前提 | x64 または ARM64 の Linux（glibc あり）・コンテナのユーザーの絶対パスのホームディレクトリ・`tar` |
| ローカルのコンテナ | Docker 互換のエンジンを入れて起動する。Kiro は `kiroDevContainers.dockerPath` が指す CLI を使う（既定 `docker`） |
| SSH ホストのコンテナ | そのホストに Docker を入れ、`docker` コマンドがリモートの `PATH` にあり、`/bin/sh` が使えること。自分のコンピューターで Docker を動かす必要はない |
| 信頼 | 設定は、セットアップのコマンドを実行し、拡張機能を入れ、ファイルをマウントし、コンテナの環境を変えられる。信頼できる設定だけを開く。Kiro は、設定を実行する前にワークスペースの信頼を求める |

| 順（ローカルのプロジェクト） | 操作（公式） |
|--------------------------|------------|
| 1 | プロジェクトのフォルダーを Kiro IDE で開く |
| 2 | Dev Container の設定を確認する |
| 3 | コマンドパレットで **Dev Containers: Reopen in Container** を選ぶ |
| 4 | ワークスペースの信頼を承認する。Kiro が `initializeCommand` を示したら、承認の前に確認する（自分のコンピューターか SSH ホストの、コンテナの外で動くため） |
| 5 | Kiro がコンテナを構築または起動するのを待つ。進み具合は **Dev Containers: Show Container Log** で見る |

**開くことの提案（1.7.43 以降）**: 開いているフォルダーに Dev Container の設定があると、Kiro は、通知の **Reopen in Container** で、コンテナで開き直すことを提案します。提案は、ウィンドウを開いたときと、あとで設定がフォルダーに加わったとき（たとえば Kiro のエージェントが書いたとき）に出ます。ウィンドウごとに1回だけ出ます。そのフォルダーの提案を止めるには、**Don't Show Again** を選びます（公式 [Develop in Dev Containers](https://kiro.dev/docs/ide/remote-development/dev-containers/#open-a-local-project-in-a-container)・[1.7.43](../02_update/01_changelog.md#v1-7-43)）。

**Docker Desktop の起動（1.7.43 以降）**: Kiro が使うエンジンが Docker Desktop で、起動していないとき、Kiro はコンテナを開く前に Docker Desktop を起動し、進行状況の通知に **Starting Docker Desktop** と表示します。Docker Desktop は入っているが、使っているエンジンかどうか Kiro が判断できないときは、先に尋ねて **Start Docker Desktop** を提示します。Kiro が自分で Docker Desktop を起動しないようにするには、`kiroDevContainers.startDockerDesktop` をオフにします。オフのとき、Kiro は Docker Desktop が動いていないことを伝え、**Start Docker Desktop** を提示します。Docker が応答しないままのとき、Kiro は見つけた状況を伝え、次の1つの操作を提示します（公式の同じ節・[1.7.43](../02_update/01_changelog.md#v1-7-43)）。

**Kiro パネルから開く（1.7.2 以降）**: Kiro パネルの **Remote Environments** の節を開きます。開いているフォルダーに Dev Container の設定があると、この節に **Dev Containers** のグループが現れ、設定ごとに1行が並びます。各行は `.devcontainer/<name>` のフォルダー名かプロジェクトのフォルダー名で呼ばれ、設定ファイルのパスを示します。使いたい行にカーソルを合わせ、**Open in Current Window** か **Open in New Window** を選びます。Kiro は、**Dev Containers: Reopen in Container** と同じ信頼の承認を求め、同じ Docker の確認をします。設定を加えたり消したりすると、グループが更新されます（公式 [Develop in Dev Containers](https://kiro.dev/docs/ide/remote-development/dev-containers/#open-a-local-project-in-a-container)・[1.7.2](../02_update/01_changelog.md#v1-7-2)）。1.7.2 の changelog は、これでコマンドパレットで正しい設定を探す必要がなくなったと説明しています。

- **SSH ホストのコンテナ**: Remote SSH でホストにつなぎ、ホストのプロジェクトのフォルダーを開き、Docker が動くことを確かめて、**Dev Containers: Reopen in Container** を選ぶ。コンテナは SSH ホストで構築・起動される。ローカルのフォルダーに戻らずにコンテナを出るには、**Dev Containers: Reopen Folder on the Remote Machine** を選ぶ
- **`initializeCommand`**: フォルダーがすでに信頼されているときも、`initializeCommand` が自分のコンピューターか SSH ホストで動く前に、Kiro が尋ねる。初めてフォルダーを信頼するときは、ワークスペースの信頼のプロンプトがそのコマンドを示す。コマンドが変わると、Kiro はもう一度尋ねる
- **確かめる**: 統合ターミナルで `uname -s`・`uname -m`・`pwd` を実行し、期待したコンテナとプロジェクトのパスで動いていることを確かめる。テストのファイルを作って保存し、Kiro に読ませる
- **ポートの転送**: Kiro は、宣言されたコンテナのポートと検出したポートを、既定で `127.0.0.1` に転送する。ローカルのアドレスは **Ports** パネルから開く。⚠ `remote.localPortHost` を変えると、転送したサービスがほかのマシンから届くようになることがある。サービスとネットワークの方針が許すときだけ変える
- **開き直しと再構築**: 現在のコンテナの環境に戻るには **Dev Containers: Reopen in Container**。イメージや設定を変えたあとは **Dev Containers: Rebuild Container**。再構築は、コンテナの中で動いている Kiro のエージェントの作業を止め、コンテナの書き込み可能なレイヤー（そこに保存されたセッション履歴を含む）を置き換える。マウントしたプロジェクトのファイルは残る。再構築の前に、作業を保存かコミットする。残したいデータは、書き込み可能なレイヤーの外に置く
- Dev Container のウィンドウには、独自の Kiro サインインとチャット履歴があり、ローカルや SSH のウィンドウのチャットは表示されない
- **うまくいかないとき**: 設定が見つからないときは、`.devcontainer/devcontainer.json` か `.devcontainer.json` のあるプロジェクトを開く。コンテナが起動しないときは、エンジン・イメージのアーキテクチャ・glibc・ホームディレクトリ・`tar` を確かめる。SSH ホストのプロジェクトでは、リモートの Docker・`/bin/sh`・Remote SSH を確かめる。セットアップに失敗したときは **Dev Containers: Show Container Log** を見る。TLS の検査が Kiro のサービスへの接続をリセットするときは、公式の TLS inspection compatibility に従う
- **SSH ホストの dev container の権限メニュー（1.7.2）**: Remote SSH のホストの dev container で、権限のメニューに **Approve for me** が出るようになった（[1.7.2](../02_update/01_changelog.md#v1-7-2)。Approve for me は [03_permissions.md の §11](03_permissions.md#11-approve-for-me14154-で追加)）

> 1.5.11 の changelog は、**Reopen in Container** が、リポジトリの Dev Container を Docker で構築して、プロジェクトをその中で開くと説明しています（[1.5.11](../02_update/01_changelog.md#v1-5-11)）。

### 10.3 IDE で Cloud Session を開く

Kiro が管理するクラウドの計算環境を IDE のウィンドウで開く **Open in IDE** は、[12_cloud-sessions.md の §4.4](12_cloud-sessions.md#44-cloud-session-を-ide-のウィンドウで開く1511-で追加)に書いています。

---

## 関連ドキュメント

- [02_chat.md](02_chat.md) - チャットパネルの使い方
- [01_specs.md](01_specs.md) - spec 文書の Review ボタン
- [04_reference/02_keyboard-shortcuts.md](../04_reference/02_keyboard-shortcuts.md) - ショートカット30件
- [04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md) - `.kiro/` と `.kiroignore` の仕様
- [03_deployment/03_migrating-from-vscode.md](../03_deployment/03_migrating-from-vscode.md) - VS Code からの移行
- [03_deployment/04_enterprise.md](../03_deployment/04_enterprise.md) - 拡張機能レジストリの変更
- [03_deployment/05_security.md](../03_deployment/05_security.md) - 保護されたパス・リモート拡張機能
