# 権限（Permissions）リファレンス

**エージェントに何を許すかを決める仕組みの辞書です。**

- **一次情報**: [Permissions](https://kiro.dev/docs/permissions/)（公式ページ更新日: 2026-12-25。§7.2 の信頼していないワークスペースの節（Workspace trust）は、この更新版で確認。§6 のシェルコマンドの解析と §8.2 の変数を設定するコマンドの提案は、2026-12-09 の版で確認。§1.1 の `evaluate` は 2026-11-13 の版で確認。ほかの節は 2026-10-20 の版で確認）・[Local command sandbox](https://kiro.dev/docs/sandbox/)（公式ページ更新日: 2026-10-15。`sandbox_network` の項目）
- **収録件数**: capability **15種**
- **導入バージョン**: **1.0**（0.x から更新する場合は [02_update/03_migration-to-1.0.md](../02_update/03_migration-to-1.0.md) を参照）

> **これは何か**: エージェントが行うすべての操作に対する**単一の統一された権限モデル**です。
> 「`npm *` はすべてのセッションで許す」「`.env` の読み取りは拒否し、すべてのツールに同時に守らせる」といったルールを1つ書くだけで済みます。
> 使い方の解説は [01_features/03_permissions.md](../01_features/03_permissions.md) を参照してください。
>
> **Kiro CLI 版の対応ページ**: [`docs/cli/v3/permissions`](https://kiro.dev/docs/cli/v3/permissions)（Kiro CLI V3・early release）。
> **CLI 2.x は旧モデル**なので参照先を間違えないでください。

---

## 1. ルールの構造（4フィールド）

| フィールド | 内容 | 必須 |
|-----------|------|-----|
| **`capability`** | 制御する操作の種別（§3 の一覧） | **必須** |
| `match` | リソースが一致すべき glob パターン | 任意（既定はすべて） |
| `exclude` | ルールの対象から除外する glob パターン | 任意 |
| **`effect`** | **`deny`** / **`ask`** / **`allow`** | **必須** |

### 1.1 効果の優先順位

**`deny` > `ask` > `allow`**（制限が強いほうが勝つ）

**より緩いルールが、より厳しいルールを上書きすることはできません。**

> **公式の効果の一覧には、4つ目の `evaluate` があります（Approve for me の導入に伴うもの）。** 公式 [Permissions](https://kiro.dev/docs/permissions/) の効果の一覧は、`evaluate` を「Kiro が操作を判断する、最も弱い効果。`approve-for-me` のプリセットが加え、信頼の分類器が使えるときだけ有効」と説明し、優先順位を **`deny` > `ask` > `allow` > `evaluate`** と書いています。あなたが書く `effect` の値は、上の表の3つです。`evaluate` を使う Approve for me の使い方は [01_features/03_permissions.md の §11](../01_features/03_permissions.md#11-approve-for-me14154-で追加)（[1.4.154](../02_update/01_changelog.md#v1-4-154)）を参照してください。`permissions.yaml` の `effect` に `evaluate` を直接書く方法は、公式に書き方の例がなく、本サイトでは未確認です（公式は、ユーザーとワークスペースの両スコープが `deny`・`ask`・`allow`・`evaluate` のすべてに対応すると書いています）。

> **例外は `sandbox_network` のホスト規則です。** `sandbox_network` は deny-overrides を使わず、**規則を順に適用して、最初に一致した規則が決めます**（§3・§5.4）。

---

## 2. ルールの置き場所（スコープ）

### 2.1 利用者が書くスコープ

| スコープ | 場所 | 使える効果 |
|---------|------|----------|
| **User**（全ワークスペース） | `~/.kiro/settings/permissions.yaml` | `deny` / `ask` / `allow` |
| **Workspace**（このプロジェクトのみ） | `~/.kiro/workspace-roots/<hash>/permissions.yaml` | `deny` / `ask` / `allow` |
| **Agent**（そのエージェントのみ） | **エージェントプロファイルの `permissions` フィールドに埋め込む** | `deny` / `ask` / `allow` |

> **ワークスペースの権限はリポジトリの外に、利用者ごとに保存されます**（`~/.kiro/workspace-roots/<hash(workspaceRoot)>/`）。
> これは重要な設計です — **クローンしてきたリポジトリが権限ルールを注入することはできません**。

> **Agent スコープ**は、エージェント定義そのものに権限を持たせる方法です。
> 書き方は [01_features/07_custom-agents.md](../01_features/07_custom-agents.md) の `permissions` フィールドを参照してください。

### 2.2 システムが管理するスコープ

| スコープ | 目的 | 使える効果 |
|---------|------|----------|
| **Kiro** | ハードコードされたセキュリティ不変条件（**上書き不可**） | `deny` / `ask` |
| **Administration** | エンタープライズで管理されるポリシー（**`managed-settings.json`**、エンタープライズプランのみ） | `deny` / `ask` |
| **Session** | IDE での承認判断から生まれるメモリ上のルール | `deny` / `ask` / `allow` |

**`allow` を持たないスコープがある**点に注意してください。Kiro スコープと Administration スコープは「制限を加える」ためのもので、緩めることはできません。

### 2.3 スコープ間に優先順位はない

**評価は deny-overrides アルゴリズムで行われ、スコープ同士の優劣はありません。**
どのスコープから来たルールであっても、**最も制限の強い効果が勝ちます**（`deny` > `ask` > `allow`）。

> ⚠️ **どのスコープの `deny` も、他のスコープの `allow` で上書きできません。**
> `deny` ルールは慎重に書いてください。

> **例外**: `sandbox_network` のホスト規則だけは、スコープをまたいで deny-overrides で決まらず、最初に一致した規則で決まります。順序で決まるため、`allow` が先にあれば、後ろの `deny` は効きません（§5.4）。

---

## 3. capability 一覧（15種）

| capability | 制御する対象 |
|-----------|------------|
| **`fs_read`** | ファイルの読み取り・ディレクトリ一覧・検索 |
| **`fs_write`** | ファイルの書き込み・編集・削除 |
| `filesystem` | `fs_read` ＋ `fs_write` の短縮形 |
| **`shell`** | コマンドの実行 |
| `web_fetch` | URL の取得 |
| `web_search` | Web 検索 |
| `mcp` | MCP サーバのツール呼び出し（パターン形式: `server/tool`） |
| `subagent` | サブエージェントへの委譲 |
| `skill` | **Skills** の有効化（可搬な指示パッケージ。置き場所は [01_kiro-directory.md](01_kiro-directory.md#7-agent-skills--kiroskills名前skillmd)・公式 [`/docs/skills`](https://kiro.dev/docs/skills/)） |
| `power` | **Powers** の有効化とツール呼び出し（MCP サーバ・ステアリング・フックのバンドルを動的に読み込む仕組み。[0.7 の導入時の説明](../02_update/02_changelog-0x.md#powers)・公式 [`/docs/powers`](https://kiro.dev/docs/powers/)） |
| `diagnostics` | 診断ツール |
| `context` | コンテキストおよびステアリングのツール |
| `sandbox_network` | **ローカルコマンドのサンドボックスが有効なときだけ適用される**。サンドボックス内のシェルコマンドが到達できるホストを、`allow` と `deny` のルールで指定する（公式 [Permissions](https://kiro.dev/docs/permissions/)・[Local command sandbox](https://kiro.dev/docs/sandbox/)）。**ホスト規則は順に適用され、最初に一致した規則が決める**（他の capability の `deny` 優先とは逆）。**`all` に含まれない**。使い方は §5.4・[01_features/03_permissions.md](../01_features/03_permissions.md#10-ローカルコマンドのサンドボックス13-で追加) |
| `all` | **`sandbox_network` を除くすべての capability**（メタ） |
| `builtin` | **すべての組み込みツール**（メタ） |

---

## 4. 設定ファイルの書き方

`~/.kiro/settings/permissions.yaml` を作ります。

```yaml
rules:
  - capability: shell
    effect: allow
    match:
      - git *
      - npm *
      - npx *
  - capability: mcp
    effect: allow
  - capability: fs_read
    effect: allow
  - capability: fs_write
    effect: allow
    match:
      - src/**
      - tests/**
```

---

## 5. パターンの書き方（capability 種別で異なる）

### 5.1 ファイルシステム系（`fs_read`・`fs_write`）

| 記法 | 意味 |
|------|------|
| `*` | **1つのパス要素の内側**で一致 |
| `**` | **パス区切りをまたいで**一致 |
| `{a,b}` | ブレース展開に対応 |
| `[abc]` | 文字クラスに対応 |
| ワイルドカードなし | **暗黙的に子も一致する**（`~/temp` は `~/temp/child` に一致） |

**1.0.337での評価改善**: `src/`・`src/**`のようなディレクトリパターンは、ディレクトリ自身と子孫を対象にします。絶対パスと`~/`で始まるパターンは正しく一致し、ファイルを変更するコードアクションは`fs_write`で評価されます。

### 5.2 シェル・Web・MCP 系

| 記法 | 対応 |
|------|-----|
| `*` | **任意の文字列**に一致 |
| `**` / `?` / 文字クラス | **非対応** |

**ファイルシステム系のほうが表現力が高い**点を押さえてください。シェルのパターンで `**` は使えません。

### 5.3 記述例

```yaml
rules:
  # npm publish 以外の npm コマンドを許可
  - capability: shell
    effect: allow
    match:
      - "npm *"
    exclude:
      - "npm publish*"

  # どの深さにあっても秘密情報の読み取りを拒否
  - capability: fs_read
    effect: deny
    match:
      - "**/.env"
      - "**/.env.*"
      - "secrets/**"
      - "**/*.pem"

  # 特定の MCP サーバのみ許可
  - capability: mcp
    effect: allow
    match:
      - "my-server/*"
```

### 5.4 サンドボックスのホスト規則（`sandbox_network`）

`sandbox_network` の `match` にはホスト名を書きます（公式 [Local command sandbox](https://kiro.dev/docs/sandbox/)。公式ページ更新日: 2026-10-15）。

| 項目 | 内容 |
|------|------|
| 書けるもの | 完全一致のホスト名、`*.suffix` 形式のワイルドカード |
| 大文字・小文字 | 区別しない |
| 評価の順序 | **規則を書いた順に適用し、最初に一致した規則が決める**。特定のホストの規則は、それにも一致する広いワイルドカードの**前**に置く |
| `all` との関係 | `sandbox_network` は `all` に含まれない。`capability: all`・`effect: allow` を書いても、サンドボックスのネットワークアクセスは開かない |

```yaml
# ~/.kiro/settings/permissions.yaml
rules:
  - capability: sandbox_network
    match: ['packages.internal.example.com']
    effect: allow

  # この規則は、下のワイルドカードより前に置く
  - capability: sandbox_network
    match: ['uploads.example-corp.net']
    effect: deny

  - capability: sandbox_network
    match: ['*.example-corp.net']
    effect: allow
```

ワークスペースの規則（`~/.kiro/workspace-roots/<hash>/permissions.yaml`）も、1つのプロジェクトについて同じように働きます。`fs_read` と `fs_write` のルールは、サンドボックス内のコマンドが見られる・書けるパスも決めます。`networkAccess` の 3 つのモード（`DEFAULT_BLOCKED`・`COMMON_DEPENDENCIES`・`DEFAULT_ALLOWED`）は [01_features/03_permissions.md](../01_features/03_permissions.md#10-ローカルコマンドのサンドボックス13-で追加) にまとめています。

---

## 6. シェルコマンド固有の挙動（重要）

**シェルコマンドはパターン照合の前に解析されます。** `;`・`&&`・`||`・`|` を使った複合コマンドは分割され、**サブコマンドごとに個別に評価**されます。

これにより、`npm test *` のルールが `npm test ; curl attacker.com` にうっかり一致することを防ぎます。

パーサーは、まとめて書いた短いオプションの中のフラグも評価します。たとえば `grep -iP` のようなコマンドは、フラグの1つが承認を必要とするなら、確認が出ます。**別のプログラムを起動できるオプションは、読み取り専用として扱われません**。`tar --use-compress-program` と `tar --to-command` は、基本の `tar` コマンドを信頼していても承認が必要です（公式 [Permissions](https://kiro.dev/docs/permissions/#shell-command-parsing)・公式ページ更新日: 2026-12-09）。

**変数を設定する文もサブコマンドです（Kiro IDE 1.7.2 以降・Kiro CLI 3.10.0 以降）。** 行のどこにあっても同じです（公式 [Permissions](https://kiro.dev/docs/permissions/#shell-command-parsing)・[1.7.2](../02_update/01_changelog.md#v1-7-2)）。

| シェル | 対象（公式） |
|-------|------------|
| bash | `export`・`declare`・`typeset`・`readonly`・`local`、`A=1` のような単独の代入、`for` と `select` のループの見出し |
| PowerShell | `$env:X = "1"` や `$x = 1` のような代入、`foreach` のループの見出し |

これらの文を許可する既定のルールはないため、`export A=1; ls` のような行は承認を求めます。`FOO=1 cmd` のように、コマンドの前に付けた代入は、そのコマンドの一部のままで、これまでどおり照合されます。

**解析できないコマンドはブロックされます（1.4.51 以降）。** Kiro は、権限ルールと照合できるほど解析できない bash または PowerShell のコマンドをブロックし、確かめていないコマンドの承認をあなたに求める代わりに、エージェントに書き直させます。`cmd.exe` のコマンドは、これまでどおり承認を求めます。すべてのシェルコマンドについて尋ねるルールは、シェルの `deny` ルールが当てはまらないとき、いつもの確認を表示します。条件のない `allow` か `deny` のルールは、解析せずに決めます。正しいコマンドが何度か書き直してもブロックされるときは、エージェントが、コマンドを確かめられなかったと伝えます（公式 [Permissions](https://kiro.dev/docs/permissions/#shell-command-parsing)・[1.4.51](../02_update/01_changelog.md#v1-4-51)）。

**1.7.2 以降**は、引用符を bash の書き方（`\"`）でエスケープした PowerShell のコマンドも、`allow` ルールに一致していても拒否し、内側の引用符を `""` と書くか、展開する変数のない外側の文字列を単一引用符で囲むよう、エージェントに書き直させます（公式 [Permissions](https://kiro.dev/docs/permissions/#shell-command-parsing)・[1.7.2](../02_update/01_changelog.md#v1-7-2)）。

> **「信頼するコマンド」（Trusted Commands）とは別の仕組みです。**
> 設定の **Kiro Agent: Trusted Commands** は**単純な前方一致で、構造を解析しません**。
> こちらは複合コマンドを分割しないため、`npm *` を信頼すると連結コマンドも通ります。
> 詳細は [03_deployment/05_security.md](../03_deployment/05_security.md) を参照してください。

---

## 7. 既定の挙動（設定なしの状態）

設定を何も書かない場合、既定のエージェントポリシーは次を許可します。

| 対象 | 内容 |
|------|------|
| `fs_read` on `./**` | **ワークスペース内のあらゆるファイルを読める** |
| `shell` | **よく使う読み取り専用の git コマンド**（`git status`・`git log`・`git diff`・`git branch` など） |
| `shell` | **システム情報のコマンド**（`pwd`・`whoami`・`uname` など） |
| ユーティリティツール | 診断・knowledge など |

**それ以外はすべて承認を求めます。** `permissions.yaml` を作ると、この既定に**追加**されます。

### 7.1 Kiro スコープの不変条件（上書き不可）

| 効果 | 対象 |
|------|------|
| **常に拒否** | `~/.kiro/settings/`・`.kiro/settings/`・`~/.kiro/workspace-roots/` への書き込み（**エージェントが自身の権限ファイルを書き換えるのを防ぐ**）<br>インストール済みの Power の MCP 構成（`~/.kiro/powers/installed/<name>/mcp.json`）への書き込み<br>Kiro 自身の状態ストア（`~/.kiro/sandbox-state/`・`~/.kiro/web-session/`・`~/.kiro/cloud-cache/`・`~/.kiro/sandbox-curl/`）への書き込み |
| **常に確認** | `.git/**`・`.vscode/**`・`**/*.code-workspace`・`.kiroignore`、および**ワークスペースの `.kiro` と `~/.kiro` の両方**の `agents`・`hooks`・`workflows`・`powers` ディレクトリへの書き込み。**信頼済み・信頼していないどちらのワークスペースでも確認**し、どのスコープの `allow` ルールでも確認は消えない |
| **信頼していない間だけ確認** | `.kiro/steering`・`.kiro/skills`・`.kiro/extensions`、および Kiro が宣言していない `.kiro` ディレクトリへの書き込み（§7.2） |

**「常に拒否」と「常に確認」は利用者も管理者も緩められません。** エージェントが権限設定そのものを書き換えられない仕組みになっています。

> **1.2.4 での変更**: 1.2.4 の changelog は、エージェント・フック・Power のファイルと `.kiro/workflows/` の Workflow レシピについて、
> より広いファイル権限で書き込みが許可されていても確認を求めると説明しています（[1.2.4](../02_update/01_changelog.md#v1-2-4)）。

### 7.2 信頼していないワークスペース（Workspace trust）

**開いたリポジトリの中には、エージェントの振る舞いを変える入力があります**（公式 [Permissions](https://kiro.dev/docs/permissions/#workspace-trust)・公式ページ更新日: 2026-12-25）（`.kiro/agents/` のカスタムエージェント・`.kiro/steering/` の Steering・ワークスペースの MCP サーバ構成・Skills・Workflow のファイル）。クローンしたリポジトリがこれらを使ってエージェントの振る舞いを変えられるため、**Kiro はワークスペースを信頼するまで「信頼していない」ものとして扱います**。信頼の判断はワークスペースの外に保存されるので、**リポジトリが自分の信頼状態を変えることはできません**。

**信頼するまでの間、Kiro は次のように動きます**（公式の全項目）:

| # | 挙動 |
|---|------|
| 1 | ワークスペースのカスタムエージェント・Steering ファイル・MCP サーバ構成・Skills を**読み込まない** |
| 2 | ワークスペースの Workflow ファイルを**読み込まない**（ホームやクラウドのレシピディレクトリからリンクで辿れるものも含む）。自分のホーム・クラウド・同梱・生成された Workflows は使える |
| 3 | **すべてのシェルコマンドの開始前に確認する**（バックグラウンドプロセスを含む）。保存済みのルールや広いルールが許可していても同じで、確認には完全なコマンドが表示される。一致する `deny` ルールがあれば拒否される |
| 4 | **すべての MCP ツール呼び出しの前、および Power の有効化・内容の読み取り・ツール呼び出しの前に確認する**。保存済みのルールや `autoApprove` が許可していても同じで、MCP の認証や URL の確認の後に再試行するときも再度確認する。一致する `deny` ルールがあれば拒否される |
| 5 | ワークスペースと `~/.kiro` の両方で、`.kiro/steering`・`.kiro/skills`・`.kiro/extensions`、および Kiro が宣言していない `.kiro` ディレクトリへの書き込みの前に確認する（`agents`・`hooks`・`workflows`・`powers` への書き込みは、どのワークスペースでも確認する） |
| 6 | `~/.kiro/memories/` のメモリデータベースと、エージェントのセッションストア（既定は `~/.kiro/sessions/`）への書き込みを、**確認なしで拒否する**（信頼していないセッションが他のセッションの状態を書き換えられないようにする） |
| 7 | エージェントがメモリ・ナレッジベース・リモートの学習内容を追加・変更・削除できない（読み取りはできる） |
| 8 | **Kiro IDE 1.7.76 以降**と Kiro CLI の ACP セッションでは、**自分の MCP サーバも開始しない**。自分の `mcp.json`・Power・自分のエージェントのサーバが対象で、それぞれ失敗と表示され、`Kiro starts this MCP server after you trust this workspace.` と案内される。Kiro に同梱された MCP サーバは、これまでどおり開始する（[1.7.76](../02_update/01_changelog.md#v1-7-76)） |
| 9 | Kiro CLI 3.7.1 以降は、上の 5 の確認が、ワークスペースとホームフォルダーの `.agents/skills` も対象にする（公式の同じ節。CLI の記述で、本サイトは IDE を扱う） |

利用者・管理・エージェント・セッションのルールはこの間も適用されます。`~/.kiro/workspace-roots/` のワークスペースごとのストアもリポジトリの外にあるため、信頼の有無にかかわらず読み込まれます。

> **信頼していない間だけの確認を外すルール**: 自分の `~/.kiro/settings/permissions.yaml` に、`match` の制限も `exclude` もない
> `fs_write` の `allow` ルールを置くと、`.kiro` ディレクトリへの「信頼していない間だけの確認」が外れます。
> ただし**常に確認するパスは外れず**、一致する `ask`・`deny` も上書きせず、上の表 #1・#2 の入力も読み込まれません。

> **ワークスペースを信頼する IDE の操作手順**は、公式 Permissions ページに記載がありません（**未確認**）。

**Kiro CLI でワークスペースを信頼する方法**（参考。公式の同じ節。CLI の操作は本サイトでは扱いません）:

| 項目 | 内容（公式） |
|------|------------|
| 確認の画面（CLI 2.33 以降の対話型 V3） | フォルダーで初めて Kiro CLI を起動するとき、フォルダーの hooks・agents・MCP サーバ・steering・workflows・言語サーバの設定を読み込む前に、**Trust this workspace?** の画面が出る。**Trust, continue** で読み込んで開始し、**Don't trust, exit** で終了する。終了すると、フォルダーから何も読み込まず、`Not trusted: <folder>. Kiro exited without loading this folder.` と表示する |
| 保存 | 信頼した答えは、`~/.kiro/workspace-roots/` の下のワークスペースごとの権限ファイルに `workspaceTrusted` として保存される。ホームフォルダーの答えは、そのセッションだけに効き、保存されず、起動のたびに尋ねる |
| 1回だけ信頼 | CLI 2.34 以降の `--trust-workspace`。画面を飛ばし、`workspaceTrusted` を保存しない。非対話の実行では `--workspace-trust=trusted` と同じ |
| 画面がない実行 | `--no-interactive`・`--output-format stream-json`・パイプ入力の実行と、V1・V2 のセッションには、画面がなく、既定でワークスペースの設定を尋ねずに読み込む。非対話の実行を始めると、その実行についてフォルダーを信頼することになる。`--trust-tools` と `--trust-all-tools` は、信頼を変えない |
| 信頼しない実行 | CLI 3.11.0 以降の `kiro-cli chat --no-interactive --workspace-trust=untrusted`。フォルダーの MCP サーバ・カスタムエージェント・hooks・言語サーバの設定・Workflows・Steering・AGENTS.md・Skills・プロンプトを読み込まず、フォルダーの `.kiro/settings/cli.json` も無視する。ホームの `~/.kiro` にある自分の hooks を含め、フックを一切実行しないので、`PreToolUse` のガードのフックも動かない。自分のユーザーレベルの設定（自分の MCP サーバとエージェント）は読み込み、権限ルールを適用する。サンドボックスではない。V3 のエージェントだけで動き、`--v2`・保存された `chat.agentEngine` の v2・V2 のセッションの `--resume-id` が選ばれると、始まる前にエラーで終了する（`--v3` を渡すなど）。`--agent` でフォルダー自身のエージェントを指すと、終了コード 4 で止まる。信頼はセッションに保存されないので、`--resume` と `--resume-id` のたびに指定する。クラウドセッション（`--cloud`・`--repo`・クラウドセッションの `--resume-id`）はこのフラグを拒否する。`--trust-workspace` との同時指定は、使い方の誤り |
| `kiro-cli acp` | ACP クライアントが起動する `kiro-cli acp` には、画面がない。Kiro CLI 3.9.0 以降は、クライアントが V3 の起動に `--workspace-trust=trusted` または `--workspace-trust=untrusted` を渡す。フラグがないときは、信頼する |
| 標準エラー出力 | フォルダーにワークスペースの設定があるとき、信頼しない実行は、スキップしたものを挙げる `workspace-trust:` で始まる行を、標準エラーに1行出す。自分の有効な MCP サーバが、コマンドに `npx`・`uvx`・`bunx`・`pnpm`・`pnpx`・`yarn` を使うときは、ランナーと数を挙げる2行目も出す（サーバの名前は出さない）。`sh -c "npx ..."` のように、別のプログラムを通して起動したランナーは報告されない。スクリプトが標準エラーを標準出力に混ぜる（`2>&1`）か、標準エラーへの出力を失敗とみなすなら、標準エラーを別に読むか、`workspace-trust:` で始まる行を許す |
| 取り消し | 画面が示したファイルから `workspaceTrusted` の行を消す。次の起動で、また画面が出る |

> **1.7.43 の修正**（changelog の記述）: ワークスペースを信頼すると、そのウィンドウですでに開いているチャットにも、信頼が適用されます（[1.7.43](../02_update/01_changelog.md#v1-7-43)）。公式 Permissions ページの Workspace trust の節には、この点の記述がありません。
>
> **1.6.32 の修正**（changelog の記述）: ワークスペースの設定が、信頼の確認に答える前に Workspace Trust の保護をオフにできなくなりました。また、Workspace Trust の設定が不正な値のときも、Workspace Trust はオンのままになります（[1.6.32](../02_update/01_changelog.md#v1-6-32)）。公式 Permissions ページの Workspace trust の節には、この2点の記述がありません。
>
> **1.7.2 の修正**（changelog の記述）: ワークスペースを信頼するまで、同梱の JavaScript デバッガーの auto attach は、そのワークスペースのターミナルのオプションを無視します（[1.7.2](../02_update/01_changelog.md#v1-7-2)）。

---

## 8. IDE 上での承認フロー

ツール呼び出しが `ask` と評価されると、チャットパネル上部に権限プロンプトが出ます。

| ボタン | 動作 |
|-------|------|
| **Allow** | この1回だけ許可する |
| **Always allow** | 保存ダイアログを開き、allow ルールを保存する |
| **Deny** | この1回だけ拒否する |
| **Always deny** | 保存ダイアログを開き、deny ルールを保存する |

> **1.0.337での改善**: 保存済みルールが機能するとKiroが検証できないコマンドでは、**Always allow** と **Always deny** を表示せず、理由をプロンプトに示します。

連結したコマンド（例: `cd /path && cargo build`）は、チェーン内のサブコマンドが**それぞれ別に**承認を求められます（公式 [Permissions](https://kiro.dev/docs/permissions/#interactive-approval-flow)・公式ページ更新日: 2026-12-09）。

### 8.1 判断を保存する

「Always allow」「Always deny」を選ぶと、2つの追加コントロールが現れます。

**Pattern**: ルールの glob パターン。IDE がコマンドに応じたパターンを自動提案します（`git add` の呼び出しなら `git add *`）。より具体的にも、より緩くも編集できます。

**Apply to**: ルールの保存先。

| 選択肢 | 保存先 |
|-------|-------|
| **All workspaces** | `~/.kiro/settings/permissions.yaml`（どこでも適用） |
| **This workspace** | `~/.kiro/workspace-roots/<hash>/permissions.yaml`（このプロジェクトのみ） |
| **This session** | メモリ上（セッション終了まで） |

確定するとルールは**即座に有効**になり、選んだスコープ内で一致する操作は以後確認されません。

### 8.2 自動提案されるパターンの例

| 実際の操作 | 提案されるパターン |
|----------|----------------|
| `git add contents/docs/` | `git add *` |
| `.env.local` | `.env*` または `**/.env*` |

提案をそのまま使うか、**より制限的**（特定のサブコマンドだけ）にも**より緩く**（広い操作をまとめて）にも編集できます。

**変数を設定するコマンドは、`*` のパターンを提案しません。** 次のコマンドでは、パターンの選択肢がそのコマンドそのものだけになります。これらに `*` のパターンを付けると、後のコマンドの動きを変えるコマンドまで承認しうるためです（公式 [Permissions](https://kiro.dev/docs/permissions/#interactive-approval-flow)）。1.7.2 の changelog は、`export` の行と PowerShell の代入について、**Always allow** がそのコマンドだけを提案するようになったと書いています（[1.7.2](../02_update/01_changelog.md#v1-7-2)）。

- `export`・`declare`・`typeset`・`readonly`・`local`・`env` で始まるコマンド
- `$env:X = 1` のような PowerShell の代入、および PowerShell の `for` と `foreach` のループ（単なる変数名に対する `foreach` を除く）
- `PATH` のように、どのコマンドが動くかを変える変数に対する `for` と `select` のループ
- 値に引用符・`$` の展開・ほかのシェルの構文を含む `VAR=value` の代入で始まるコマンド

---

## 9. 他の機能との関係

| 機能 | 関係 |
|------|------|
| **Hooks** | フックの実行も権限モデルの対象。`.kiro/hooks/**` への書き込みは「常に確認」 |
| **Custom agents** | エージェントごとにインラインで権限を持てる。`.kiro/agents/**` への書き込みは「常に確認」 |
| **`.kiroignore`** | エージェントに見せないファイルの指定。書き込みは「常に確認」 |
| **Trusted commands** | **別の仕組み**（§6 の注記） |
| **Supervised モード** | **権限とは別物**。レビューのタイミングを変えるだけで、権限は Autopilot と同一（[03_deployment/05_security.md](../03_deployment/05_security.md)）。公式は、権限の層は Agent Autonomy（設定キー `kiroAgent.agentAutonomy`）のモードが進めるかどうかを決めた**後に**適用される、と説明している |
| **ローカルコマンドのサンドボックス**（1.3 以降） | 権限が、シェルコマンドを実行してよいかを開始前に決める。サンドボックスは、実行中のコマンドと子プロセスが到達できる範囲を限定する。**ネットワークの到達先は `sandbox_network` ルールで調整する**（§3・§5.4）。`fs_read` と `fs_write` のルールも、サンドボックス内のコマンドが見られる・書けるパスを決める。サンドボックスは隔離を保証するものではない。詳細は [01_features/03_permissions.md](../01_features/03_permissions.md#10-ローカルコマンドのサンドボックス13-で追加) |

---

## 関連ドキュメント

- [01_kiro-directory.md](01_kiro-directory.md) - `permissions.yaml` の置き場所
- [01_features/03_permissions.md](../01_features/03_permissions.md) - 権限の使い方（解説）
- [01_features/04_autopilot-supervised.md](../01_features/04_autopilot-supervised.md) - 2つのモード
- [03_deployment/05_security.md](../03_deployment/05_security.md) - 信頼するコマンド・保護されるパス
- [02_update/03_migration-to-1.0.md](../02_update/03_migration-to-1.0.md) - 0.x からの移行
