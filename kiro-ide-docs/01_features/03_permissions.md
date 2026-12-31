# Permissions（権限）

**エージェントに何を許すかを、1つのルールで全ツールに効かせる仕組みです。1.0 の中核機能です。**

- **一次情報**: [Permissions](https://kiro.dev/docs/permissions/)（公式ページ更新日: 2026-12-25。§5.4 の再帰的な削除の確認と §11 の Approve for me は、この更新版で確認。§5.2 のシェルコマンドの解析は、2026-12-09 の版で確認。§6 の Kiro スコープと信頼していないワークスペースの記述は、2026-10-20 の版で確認）・[Local command sandbox](https://kiro.dev/docs/sandbox/)（公式ページ更新日: 2026-12-25。§10 の冒頭の「サンドボックスが守る範囲」と §10.1 の Windows の行は、この更新版で確認。§10.5 の stdio MCP サーバのラップと、冒頭の組織が管理するファイルモードの適用範囲は、2026-12-09 の版で確認。§10.2 のステータスバー表記は、2026-10-29 の版で確認）
- **辞書的な一覧**: [04_reference/03_permissions.md](../04_reference/03_permissions.md)（capability 15種・書式・既定の挙動）
- **導入バージョン**: **1.0**（2026-06-25）

> **本ページは使い方の解説です。** フィールドの一覧や capability の全種類は
> [04_reference/03_permissions.md](../04_reference/03_permissions.md) を引いてください。
>
> **Kiro CLI 版の対応ページ**: [`docs/cli/v3/permissions`](https://kiro.dev/docs/cli/v3/permissions)（Kiro CLI V3・early release）。
> **CLI 2.x は旧モデル**です。

---

## 1. 何が変わったのか

**エージェントが行うすべての操作に対する、単一の統一された権限モデル**です。公式の説明:

> ルールを1つ書けば `npm *` コマンドをすべてのセッションで許可できます。
> あるいは `.env` の読み取りを拒否すれば、**すべてのツールが同時にそれを守ります**。

0.x では機能ごとに承認の仕組みが分かれていましたが、1.0 でこれが1つにまとまりました。移行の詳細は [02_update/03_migration-to-1.0.md](../02_update/03_migration-to-1.0.md) を参照してください。

---

## 2. 使い始め方: 設定ファイルを書かなくてよい

**最初にやることは何もありません。** 既定の状態でも動きます。

| 既定で許可されるもの | 内容 |
|-------------------|------|
| `fs_read` on `./**` | **ワークスペース内のあらゆるファイルを読める** |
| `shell`（読み取り専用の一般的なコマンド） | `git status`・`git log`・`git diff` など |
| ユーティリティツール | 診断・knowledge など |

**それ以外はすべて承認を求めます。**

そして**承認するたびにポリシーが育ちます**。公式の言い方では「視覚的な同意フローが、作業しながらポリシーを組み立てる」— プロンプトで許可か拒否を選び、パターンを選び、スコープを選ぶだけです。

---

## 3. 承認プロンプトの使い方

ツール呼び出しが `ask` と評価されると、チャットパネル上部にプロンプトが出ます。

| ボタン | 動作 |
|-------|------|
| **Allow** | この1回だけ許可 |
| **Always allow** | **保存ダイアログを開く**（allow ルールを保存） |
| **Deny** | この1回だけ拒否 |
| **Always deny** | 保存ダイアログを開く（deny ルールを保存） |

> **1.0.337での改善**: Kiroが保存済みルールが機能すると検証できないコマンドでは、**Always allow** と **Always deny** を表示せず、理由をプロンプトに示します。解析できるコマンドの永続化方法は変わりません。

### 3.1 「Always」を選んだあとに決める2つのこと

**(a) Pattern（パターン）**

IDE が実際の操作から**一般化したパターンを自動提案**します。

| 実際の操作 | 提案されるパターン |
|----------|----------------|
| `git add contents/docs/` | `git add *` |
| `.env.local` | `.env*` または `**/.env*` |

**より制限的にも（特定のサブコマンドだけ）、より緩くも（広い操作をまとめて）編集できます。**

**(b) Apply to（保存先）**

| 選択肢 | 保存先 | 適用範囲 |
|-------|-------|---------|
| **All workspaces** | `~/.kiro/settings/permissions.yaml` | どこでも |
| **This workspace** | `~/.kiro/workspace-roots/<hash>/permissions.yaml` | **このプロジェクトのみ** |
| **This session** | メモリ上 | **セッション終了まで** |

確定するとルールは**即座に有効**になり、以後同じ操作では確認されません。

> **迷ったら This session を選ぶ**のが安全です。作業が終われば消えるので、後で見直せます。
> 定着したものだけを This workspace や All workspaces に昇格させる進め方ができます。

---

## 4. 設定ファイルで書く

ある程度パターンが固まったら、ファイルに書いたほうが見通しがよくなります。

`~/.kiro/settings/permissions.yaml`:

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

この例は「git・npm・npx は許可」「MCP は許可」「読み取りは許可」「書き込みは `src/` と `tests/` のみ許可」という意味です。

### 4.1 秘密情報を守る書き方

```yaml
rules:
  # どの深さにあっても秘密情報の読み取りを拒否
  - capability: fs_read
    effect: deny
    match:
      - "**/.env"
      - "**/.env.*"
      - "secrets/**"
      - "**/*.pem"
```

**`deny` は `allow` より強い**ので、「読み取りは全部許可」と書いていてもこの拒否が勝ちます。

### 4.2 例外を作る書き方

```yaml
rules:
  # npm publish 以外の npm コマンドを許可
  - capability: shell
    effect: allow
    match:
      - "npm *"
    exclude:
      - "npm publish*"
```

1.7.25 で、権限のルールに除外のパターンの長い一覧があっても、Kiro がツールの呼び出しを拒否しなくなりました。そのルールは読み込まれます（[1.7.25](../02_update/01_changelog.md#v1-7-25) の changelog の記述。公式の機能ページに該当の記述は見つからない）。

---

## 5. 覚えておくべき3つの性質

### 5.1 制限が強いほうが勝つ

**`deny` > `ask` > `allow`**

**より緩いルールが、より厳しいルールを上書きすることはできません。** 「あとに書いたほうが勝つ」ではありません。

> **例外: `sandbox_network`**（ローカルコマンドのサンドボックスのホスト規則）。この capability は deny が常に勝つ方式ではなく、**先に一致した規則が決める**方式です（公式 Permissions ページ）。詳細は [§10](#10-ローカルコマンドのサンドボックス13-で追加) を参照してください。

### 5.2 複合コマンドは分割して評価される

シェルコマンドは**パターン照合の前に解析**され、`;`・`&&`・`||`・`|` で分割されて**サブコマンドごとに評価**されます。

これにより `npm test *` のルールが `npm test ; curl attacker.com` にうっかり一致することを防ぎます。

**1.7.2 以降**は、`export` や代入のように**変数を設定する文もサブコマンド**として評価されます。これを許可する既定のルールはないため、`export A=1; ls` のような行は承認を求めます（公式 [Permissions](https://kiro.dev/docs/permissions/#shell-command-parsing)・[1.7.2](../02_update/01_changelog.md#v1-7-2)）。対象の文と、解析できないコマンドの扱いは [04_reference/03_permissions.md の §6](../04_reference/03_permissions.md#6-シェルコマンド固有の挙動重要) にまとめています。

> **「信頼するコマンド」（Trusted Commands）とは別の仕組みです。** 設定の **Kiro Agent: Trusted Commands** は
> **単純な前方一致で構造を解析しません**。そちらは分割しないため、`npm *` を信頼すると連結コマンドも通ります。
> 詳細は [03_deployment/05_security.md](../03_deployment/05_security.md) を参照してください。

### 5.3 クローンしたリポジトリは権限を注入できない

**ワークスペースの権限はリポジトリの外に、利用者ごとに保存されます**（`~/.kiro/workspace-roots/<hash>/permissions.yaml`）。

リポジトリの中に `permissions.yaml` を置いても、それが読まれることはありません。**他人のリポジトリをクローンしても、勝手に権限が緩むことはない**という設計です。

### 5.4 ルートとホームフォルダーの再帰的な削除の確認（1.7.25 で追加）

**Kiro IDE 1.7.25 以降（と Kiro CLI 3.10.3 以降の V3 セッション）は、システムや作業の入ったフォルダーを再帰的に削除するシェルコマンドを検査します。** この検査は、どの権限の設定でも働きます（公式 [Permissions](https://kiro.dev/docs/permissions/#recursive-deletes-of-root-and-home-folders)・[1.7.25](../02_update/01_changelog.md#v1-7-25)）。

| 結果（公式） | 対象と動作 |
|-------------|----------|
| **Refused:**（拒否） | ドライブのルート・ファイルシステムのルート・ホームフォルダーの再帰的な削除。`allow` ルール、すべてのシェルコマンドを許可するルール、保存済みの承認が一致していても拒否する。エージェントは理由を読み、プロンプトは出ない |
| **Asks you:**（確認） | ワークスペースまたはホームフォルダーを含むフォルダーの再帰的な削除。プロンプトは対象を示し、1回だけの許可か拒否だけを提示するので、答えがルールとして保存されることはない |

- あなたの `deny` ルールが、これまでどおり先に決めます
- 検査はコマンドの文字列を読みます。コマンドが実行時に組み立てる対象は、見逃すことがあります（変数から作ったパス・コマンド置換・入れ子のシェル・`cd` の後の相対パス）。fish で実行したコマンドは検査されません

---

## 6. 緩められない境界（Kiro スコープ）

**ハードコードされた不変条件**があり、利用者も管理者も上書きできません（公式 Permissions ページ・2026-10-20 更新版）。

| 効果 | 主な対象 |
|------|---------|
| **常に拒否** | `~/.kiro/settings/`・`.kiro/settings/`・`~/.kiro/workspace-roots/` への書き込み（**エージェントが自身の権限ファイルを書き換えるのを防ぐ**）。インストール済み Power の MCP 構成や Kiro 自身の状態ストアも含む |
| **常に確認** | `.git/**`・`.vscode/**`・`**/*.code-workspace`・`.kiroignore`、および `.kiro` と `~/.kiro` の `agents`・`hooks`・`workflows`・`powers` ディレクトリへの書き込み |
| **信頼していない間だけ確認** | `.kiro/steering`・`.kiro/skills`・`.kiro/extensions` などへの書き込み |

**「エージェントに権限を緩めさせる」ことは構造上できません。** 全パスの一覧は [04_reference/03_permissions.md](../04_reference/03_permissions.md#71-kiro-スコープの不変条件上書き不可) を参照してください。

### 6.1 信頼していないワークスペース（1.2.4 で強化）

クローンしたリポジトリには、エージェントの振る舞いを変える入力（カスタムエージェント・Steering・MCP 構成・Skills・Workflow ファイル）が含まれ得ます。**Kiro はワークスペースを信頼するまで、これらを読み込みません。** さらに信頼していない間は、**以前に許可したコマンドでも、シェルコマンドの実行前に毎回確認します**（MCP ツールの呼び出し・Power の利用も同様）。

全項目は [04_reference/03_permissions.md](../04_reference/03_permissions.md#72-信頼していないワークスペースworkspace-trust) を参照してください。

公式の現行ページ（2026-10-20）は、信頼していない間の動作として次も挙げています。`~/.kiro/memories/` のメモリのデータベースと、エージェントのセッションストア（既定は `~/.kiro/sessions/`）への書き込みは、確認なしで拒否されます。また、エージェントはメモリ・ナレッジベース・リモートのラーニングを追加・変更・削除できません（読み取りはできます）。メモリの機能は [02_chat.md §16](02_chat.md#16-memory140-で追加) を参照してください。

---

## 7. パターンの書き方が capability で違う（つまずきどころ）

| 系統 | 使える記法 |
|------|----------|
| **ファイルシステム系**（`fs_read`・`fs_write`） | `*`（1つのパス要素内）・**`**`（パス区切りをまたぐ）**・`{a,b}`・`[abc]` |
| **シェル・Web・MCP 系** | **`*` のみ**（`**`・`?`・文字クラスは**非対応**） |

**シェルのパターンで `**` は使えません。** ファイルシステム系のほうが表現力が高いことを覚えておいてください。

また、ファイルシステム系では**ワイルドカードのないパターンが暗黙的に子も一致**します（`~/temp` は `~/temp/child` に一致）。

**1.0.337での評価改善**: `src/`・`src/**`のようなディレクトリパターンは、ディレクトリ自身とその子孫を対象にします。絶対パスと`~/`で始まるパターンも正しく一致し、ファイルを変更するコードアクションは`fs_write`の権限で評価されます。

---

## 8. 組織で使う場合

**Administration スコープ**（エンタープライズ／MDM 管理）があり、`deny` と `ask` を配布できます（`allow` は使えません）。

エンタープライズプラン限定です。設定の配布方法は [03_deployment/04_enterprise.md](../03_deployment/04_enterprise.md) を参照してください。

---

## 9. 他の機能との関係

| 機能 | 関係 |
|------|------|
| **Hooks** | フックの実行も権限モデルの対象（[05_hooks.md](05_hooks.md)） |
| **Custom agents** | エージェントごとにインラインで権限を持てる（[07_custom-agents.md](07_custom-agents.md)） |
| **MCP** | `mcp` capability で `server/tool` の単位で制御できる（[08_mcp.md](08_mcp.md)） |
| **ローカルコマンドのサンドボックス** | 権限が許可したシェルコマンドの**到達範囲を OS の仕組みで限定**する別の層（[§10](#10-ローカルコマンドのサンドボックス13-で追加)） |
| **`.kiroignore`** | **権限とは別の仕組み**。エージェントに見せないファイルを指定する（[04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md#10-無視ファイル--kiroignore)） |
| **Autopilot / Supervised** | **権限とは別物**。レビューのタイミングを変えるだけで、**権限は両モードで同一**（[04_autopilot-supervised.md](04_autopilot-supervised.md)） |

---

## 10. ローカルコマンドのサンドボックス（1.3 で追加）

**エージェントが実行するシェルコマンドの周りに、OS レベルの境界を加える機能です。** 各コマンドとその子プロセスが到達できる範囲を限定しますが、エージェント本体をサンドボックスに入れるものではありません。**Kiro IDE 1.3 以降で利用でき、既定はオフです**（公式 [Local command sandbox](https://kiro.dev/docs/sandbox/)・[1.3.0](../02_update/01_changelog.md#v1-3-0)）。

**権限との関係**: シェルコマンドを開始する前に、[権限](#1-何が変わったのか)が実行してよいかを決めます。サンドボックスは、そのうえで実行中のコマンドと子プロセスが到達できる範囲を限定します。

| 範囲 | 対象（公式） |
|------|------------|
| **サンドボックスの内側** | エージェントが実行するターミナルコマンドと、それらが起動するすべての子プロセス。`mcpSandboxing` を有効にしたときは stdio MCP サーバのプロセス |
| **サンドボックスの外側** | エージェント本体とモデルとの会話。組み込みのファイルツール（読み書きできる範囲は引き続き権限ルールが制御する）。リモートの HTTP／SSE MCP サーバ（そのネットワーク通信はサンドボックスの規則に従わない） |

サンドボックスが適用されるのは**自分のマシンで動くセッションだけ**です。クラウドセッションは、管理されたクラウドのサンドボックスを別に使います（[12_cloud-sessions.md](12_cloud-sessions.md)）。

> ⚠️ **サンドボックスは、コマンドにできることを減らすものであって、隔離を保証するものではありません**（公式）。提案されたコマンドのレビューを続け、決して実行させたくない操作には deny ルールを残してください。

**サンドボックスが守る範囲（版ごと）**: 公式 [Local command sandbox](https://kiro.dev/docs/sandbox/#what-the-sandbox-covers) は、サンドボックスの内側の保護を、次のように書いています（[1.7.25](../02_update/01_changelog.md#v1-7-25)・[1.7.76](../02_update/01_changelog.md#v1-7-76)）。

| 版 | 保護される範囲（公式） |
|----|--------------------|
| Kiro CLI 3.7 以降・3.9.0 以降 | サンドボックスのコマンドは `~/.kiro/keys` を読み書きできない（3.7 以降）。Kiro CLI 3.9.0 以降で、Kiro がファイルツールの書き込みの前に確認する場所では、ワークスペースと Kiro ホームの `.kiro/agents`・`.kiro/hooks`・`.kiro/workflows`・`.kiro/powers` のフォルダーにも書き込めない。確認なしの書き込みを許すと、そのフォルダーは書き込めるまま。Kiro ホームの `powers/data/` は、常に書き込める |
| **Kiro IDE 1.7.25 以降**・Kiro CLI 3.10.3 以降 | ① Kiro CLI のサインインのデータベースを、権限の `allow` ルールがそのファイルに当てはまらない限り、読み書きできない。② macOS と Linux では、ほかのセッションの保存されたファイルを読み書きできない（現在のセッションのファイルは読めるが、変更できない。組み込みのファイルツールは、権限の確認の後で、ほかのセッションのファイルに届く）。③ Linux では、仮想マシンのソケット（`AF_VSOCK`）を開けない。WSL2 では、これでソケットを通した Windows のホストへの到達を防ぐ |
| **Kiro IDE 1.7.76 以降**・Kiro CLI 3.13.0 以降（macOS） | `fsMode` が `block` で、ワークスペースがホームフォルダーかその上のフォルダーのとき、サンドボックスのコマンドは、ホームの最上位のドットの付いた項目（`~/.oh-my-zsh`・`~/.zcompdump` など）と `~/Library/LaunchAgents` に書き込めない。`~/.npm` と Kiro ホームは書き込める。`~/.cargo` のように、ほかのそのようなフォルダーに書き込むツールは、権限ルールがそこへの書き込みを許すまで、`Operation not permitted` で失敗する。`~/project` のようなプロジェクトのワークスペースには影響しない |

公式は、V3 の `kiro-cli acp` も、`sandbox.json` がオンにしたサンドボックスを適用すると書いています。JetBrains の IDE や Zed のような ACP クライアントが、Kiro CLI を通して実行するシェルコマンドも、その中で動きます（CLI の動作で、本サイトでは扱いません）。IDE で `fsMode` を設定できる条件は、[§10.5](#105-stdio-mcp-サーバのラップ) のとおり、公式に記述がなく未確認です。

### 10.1 プラットフォームごとの要件

| プラットフォーム | 要件（公式） |
|--------------|------------|
| macOS | なし。`sandbox-exec` 経由で組み込みの Seatbelt サンドボックスを使う |
| Linux | `PATH` 上の Bubblewrap（`bwrap`）。Kiro はインストールしない。`COMMON_DEPENDENCIES` と、許可ホストを伴う `DEFAULT_BLOCKED` には `socat` も必要。どちらもディストリビューションのパッケージマネージャーでインストールする |
| Windows | `COMMON_DEPENDENCIES` または `DEFAULT_ALLOWED` でコマンドを実行する前に、**管理者によるセットアップが1回**必要。Kiro IDE が案内する。`DEFAULT_BLOCKED` はセットアップの前から動く。**Kiro IDE 1.7.76 以降**（Kiro CLI 3.13.0 以降も）は、ネットワークをブロックまたは制限したサンドボックスのコマンドが、そのコンピューター上のほかのサービスへ直接つなげなくなった。更新の後、Kiro IDE は1回限りの管理者セットアップをやり直すよう案内する。Kiro CLI では `/sandbox setup` を、もう一度管理者として実行する。サンドボックスのネットワークアクセスを保つため、同じコンピューターのほかの Kiro のクライアントも更新する（公式 [Local command sandbox](https://kiro.dev/docs/sandbox/#platform-requirements)・[1.7.76](../02_update/01_changelog.md#v1-7-76)） |

プラットフォームのバックエンドがないとき、Kiro はサンドボックスを利用不可として報告します。現在のモードが保護を必須としていなければ、コマンドは OS による隔離なしで実行されます。

### 10.2 使い方

1. ステータスバーの **Sandbox** を選びます（1.4.51 以前は **Command sandbox** という表記です。公式 [Local command sandbox](https://kiro.dev/docs/sandbox/)・[1.4.62](../02_update/01_changelog.md#v1-4-62)）。Kiro が有効な設定ファイルを開きます（プロジェクトのファイルがあればそれ、なければグローバルのファイル）。どちらも存在しないときは、`{"enabled": false}` を含むグローバルのファイルを作成します。
2. グローバルのファイルを直接開くには、コマンドパレットから **Open User Sandbox Config (JSON)** を実行します。
3. `enabled` を `true` にして、ネットワークのモードを選びます。

```json
{
  "enabled": true,
  "networkAccess": "COMMON_DEPENDENCIES"
}
```

保存すると、有効な変更は実行中のセッションに適用されます。ステータスバーは **Applying**、続いて **Active** を表示します。

| 状態 | 意味（公式） |
|------|------------|
| **Off** | サンドボックスを有効にする設定がない |
| **Active** | コマンドが現在のサンドボックスとネットワークモードを使う |
| **Applying** | 設定の変更を適用中 |
| **Error** | 変更に失敗した。以前の設定は有効なまま |
| **Unavailable** | プラットフォームのバックエンドがない。コマンドは OS による隔離なしで実行される |

要求した MCP のラップが利用できない場合は、ツールチップにも表示されます。

### 10.3 設定ファイル

| 範囲 | パス（IDE） | 用途（公式） |
|------|-----------|------------|
| グローバル | `~/.kiro/settings/sandbox.json` | プロジェクトをまたぐ既定のポリシー |
| プロジェクト | `<workspace-root>/.kiro/settings/sandbox.json` | 1つのリポジトリでサンドボックスを有効にする、または絞り込む |

マルチルートの IDE ワークスペースでは、**最初のワークスペースフォルダ**だけがプロジェクトのファイルを供給します。

| キー | 必須 | 値 | 既定 |
|------|------|-----|------|
| `enabled` | はい | `true`・`false` | なし |
| `networkAccess` | いいえ | `DEFAULT_BLOCKED`・`COMMON_DEPENDENCIES`・`DEFAULT_ALLOWED` | `DEFAULT_BLOCKED` |
| `mcpSandboxing` | いいえ | `true`・`false` | `false` |

`networkAccess` の値は**大文字小文字を区別**します。未知のキーは無視されます。

**グローバルとプロジェクトの組み合わせ**:

- グローバルのポリシーが有効なとき、プロジェクトのファイルはそれを**絞り込むことだけ**ができます。プロジェクトは `enabled` を `false` にすること、より開いたネットワークモードを選ぶこと、グローバルで有効な MCP のラップを無効にすることができません。
- グローバルのファイルがない、または `enabled: false` のとき、`enabled: true` のプロジェクトのファイルは、そのプロジェクトでサンドボックスを有効にします。

クローンしたリポジトリのプロジェクトファイルで、ネットワークアクセスを開いたり、有効なグローバルのサンドボックスポリシーを無効にしたりすることはできません。

### 10.4 ネットワークのモード

`networkAccess` は、サンドボックス内のコマンドの外向きネットワークアクセスの出発点を決めます。`sandbox_network` の権限ルールがそれを調整します。

| モード | 外向きネットワーク（公式） |
|--------|------------------------|
| `DEFAULT_BLOCKED`（既定） | ブロック。`sandbox_network` ルールが許可したホストを除く |
| `COMMON_DEPENDENCIES` | よく使われるパッケージ・ソース・ビルド・コンテナのサービスに到達できる。他のホストは、ルールが許可しない限りブロック |
| `DEFAULT_ALLOWED` | 開放。サンドボックス内のコマンドはどのホストにも到達できる。このモードでは `sandbox_network` の deny ルールに頼らない |

最も厳しいネットワーク制御には `DEFAULT_BLOCKED` を使い、インストールやビルドで共通の開発サービスが必要なときは `COMMON_DEPENDENCIES` を使い、`DEFAULT_ALLOWED` はネットワークのフィルタリングが不要なときだけ使う、と公式は案内しています。

**特定のホストを許可する**: `sandbox_network` は[権限の capability](../04_reference/03_permissions.md) です。ホストの規則は**順に適用され、最初に一致した規則が決めます**（他の capability では deny が常に勝つのと異なります）。特定のホストの規則は、それにも一致する広いワイルドカードの**前**に置きます。パターンは大文字小文字を区別せず、完全一致のホスト名と `*.suffix` 形式のワイルドカードに対応します。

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

ワークスペースの規則（`~/.kiro/workspace-roots/<hash>/permissions.yaml`）も、1つのプロジェクトについて同じように働きます。

`sandbox_network` は **`all` メタ capability に含まれません**。`capability: all`・`effect: allow` を書いても、サンドボックスのネットワークアクセスは開きません。`fs_read` と `fs_write` のルールも、サンドボックス内のコマンドが見られる・書けるパスを決めます。

### 10.5 stdio MCP サーバのラップ

`mcpSandboxing` を `true` にすると、stdio MCP サーバのプロセスを、シェルコマンドと同じサンドボックス内で起動します。

```json
{
  "enabled": true,
  "networkAccess": "DEFAULT_BLOCKED",
  "mcpSandboxing": true
}
```

リモートの HTTP／SSE MCP サーバは影響を受けません。ラップしたローカルの stdio MCP サーバは、Kiro の保護されたパスに書き込めません。**1.7.2 以降**は、macOS と Linux で `fsMode` を `block` にしているとき、`/home/*/project/secret.txt` のように、パスのシンボリックリンクの所にワイルドカードがある読み取りの `deny` ルールが覆うファイルを、サンドボックスの stdio MCP サーバは、シンボリックリンクのパスをたどって読めません。このようなルールは、サーバの開始フォルダーを読み取り専用で開く代わりに隠したままにするため、そのフォルダーからコードを読み込むサーバは起動しません（公式 [Local command sandbox](https://kiro.dev/docs/sandbox/#wrap-stdio-mcp-servers)・[1.7.2](../02_update/01_changelog.md#v1-7-2)）。ワイルドカードのない読み取りの `deny` ルールでのシンボリックリンクの扱いを、公式は Kiro CLI 3.9.0 以降の Linux についてだけ書いており、Kiro IDE での動作は未確認です。組織が Enterprise Management の `sandbox.fs_mode`（`allow`・`block`）でファイルモードを設定する場合、その設定は Kiro IDE 1.6.2 以降に適用され、開発者は変更できません（公式 [Local command sandbox](https://kiro.dev/docs/sandbox/) の冒頭・[Enterprise Management enforcement and limits](https://kiro.dev/docs/enterprise/enterprise-management/reference/#sandbox)）。公式の Keys の節は、`sandbox.json` の `fsMode`（`allow`・`block`、既定 `allow`）を Kiro CLI 3.7 以降のローカル V3 セッションの説明として書いており、開発者が `sandbox.json` の `fsMode` を Kiro IDE で設定できるかは、公式に記述がなく未確認です。`mcpSandboxing` を変更するとローカルの MCP サーバが再起動し、約1分かかることがあります。あるサーバでラップに失敗した場合も、コマンドのサンドボックスは有効なままで、Kiro はそのサーバが対象外であることを報告します。組織がサンドボックスを必須にしていて、それに対応するクライアントのときは、ラップされていないローカルの stdio サーバは、代わりに拒否されます。プロジェクトは、グローバルで有効な MCP のラップを無効にできません。プロジェクトをまたいで使うときはグローバルに、1つのリポジトリだけで要るときはそのプロジェクトのファイルに設定します。MCP 全般は [08_mcp.md](08_mcp.md) を参照してください。

### 10.6 うまくいかないとき（IDE に関係するもの）

| 症状 | 確認すること（公式） |
|------|------------------|
| コマンドがホストに到達できない | `sandbox_network` の allow ルールを追加する。よく使われる開発サービスなら `COMMON_DEPENDENCIES` も使える |
| サンドボックスが利用不可 | Linux では `bwrap` が `PATH` にあるか確認する。プロキシのフィルタリングが必要なときは `socat` をインストールする。Windows では管理者セットアップを完了する。原因を直すまでコマンドは OS による隔離なしで実行される。直したあとは IDE のウィンドウを再読み込みする |
| Windows が `COMMON_DEPENDENCIES` または `DEFAULT_ALLOWED` を拒否する | IDE の案内から1回限りのセットアップを完了する。セットアップの前でも `DEFAULT_BLOCKED` は使える |
| MCP サーバが対象外と報告される | 1つ以上の stdio サーバでラップに失敗した。シェルコマンドのサンドボックスは有効なまま。サーバのコマンドと MCP のログまたは状態を確認する。`mcpSandboxing` の値を変えて保存するとローカルの MCP サーバが再起動する |
| ステータスバーが **Error** を表示する | ファイルが不正または読めない、あるいは Kiro が変更を適用できなかった。以前の設定は有効なまま。JSON を直して保存し直す。Kiro が **Reload Window** を提示したら使う |

> 公式は Windows の管理者セットアップの画面の詳細までは記述していません。本サイトでは画面の見え方を扱いません。

**サンドボックスの修正（changelog の記述）**: 次の点は changelog だけにあり、公式 [Local command sandbox](https://kiro.dev/docs/sandbox/) に該当の記述は見つかりません。

| 版 | 内容 |
|----|------|
| [1.7.43](../02_update/01_changelog.md#v1-7-43) | サンドボックスがオンのとき、`.env.*` のようなファイル名のパターンへの `deny` または `ask` のルールが、シェルコマンドをワークスペース全体から締め出さなくなった。ルールは Kiro のファイルツールには引き続き適用されるが、サンドボックスのシェルコマンドは、一致するファイルを読める |
| [1.7.76](../02_update/01_changelog.md#v1-7-76) | Windows で、Kiro が Windows PowerShell 5.1 で実行するコマンドが、構文エラーで失敗しなくなった |
| [1.7.76](../02_update/01_changelog.md#v1-7-76) | Windows で、サンドボックスがあらゆる場所への書き込みを許すとき、最初のサンドボックスのコマンドが止まらなくなった |
| [1.7.76](../02_update/01_changelog.md#v1-7-76) | Linux と WSL2 で、サンドボックスのネットワークアクセスを開始できないとき、Kiro は内部のエラーを表示する代わりに、直し方を説明する |
| [1.7.76](../02_update/01_changelog.md#v1-7-76) | サンドボックスをオフにしたとき、サンドボックスで動いたことのない MCP サーバが多い、または遅い場合も、失敗を報告しない |

---

## 11. Approve for me（1.4.154 で追加）

**ルールで決まらない操作を、Kiro が代わりに承認するモードです。** Kiro は安全と判断した操作を承認し、安全でないと判断した操作をブロックし、判断に迷うときはあなたに確認します。承認した操作には、ツールカードに **Approved for you** と表示されます（公式 [Approve for me](https://kiro.dev/docs/permissions/#approve-for-me)・[1.4.154](../02_update/01_changelog.md#v1-4-154)・[1.4.178](../02_update/01_changelog.md#v1-4-178)）。

公式は、Kiro IDE のチャット・Kiro CLI 2.36 以降の対話型ローカル V3 セッション・Kiro Web で使えると書いています。ただし、Kiro が Approve for me を提供するセッションに限られます。提供されないセッションでは、Kiro はこれまでどおり確認を求めます。本サイトは IDE を扱うため、以降は IDE の操作を書きます。

### 11.1 権限モードのメニュー

Approve for me を使えるチャットでは、チャット入力欄の Autopilot のスイッチが**権限モードのメニュー**に替わります。使えないチャットには、これまでどおり Autopilot のスイッチが表示されます。

| モード | 内容（公式） |
|-------|------------|
| **Supervised:** | ファイルを編集したターンの後で一時停止し、変更ごとに承認または却下できる（[04_autopilot-supervised.md](04_autopilot-supervised.md)） |
| **Accept file changes:** | ファイルの作成・編集・削除を確認なしで行う。コマンドを実行する前には確認する。以前の名前は **Autopilot** で、動作は同じ |
| **Approve for me:** | ルールで決まらない操作を、モデルが判断する。安全と判断した操作は承認し、安全でないと判断した操作はブロックし、迷うときはあなたに確認する |

| 項目 | 内容（公式） |
|------|------------|
| 現在のチャットでオンにする | チャット入力欄の権限モードのメニューで **Approve for me** を選ぶ。次の操作から適用され、そのチャットに残る |
| 現在のチャットでオフにする | **Supervised** または **Accept file changes** を選ぶ |
| 新しいチャットの開始時のモード | **Settings → Agent → Agent Autonomy**（設定キー `kiroAgent.agentAutonomy`）で決める。値の名前は、これまでどおり Autopilot と Supervised |

### 11.2 新しいチャットで既定にする

| 方法 | 内容（公式） |
|------|------------|
| **What's new** | **Use Approve for me by default** をオンにする。すべてのワークスペースの新しいチャットに適用される |
| コマンドパレット（1.4.178 以降） | すべてのワークスペースには **Kiro: Approve For Me (User)...**、現在のウィンドウで開いているフォルダーには **Kiro: Approve For Me (Workspace)...** を実行する。オンにするには **Turn on (currently off)** を選ぶ。開いているフォルダーの設定が異なるときは **Turn on for all folders (currently mixed)** を選ぶ |
| コマンドパレット（1.4.154） | **Kiro: Enable Approve For Me (User)** または **Kiro: Enable Approve For Me (Workspace)** を実行する |

- 設定を確認するには、同じコマンドをもう一度実行します。新しいチャットで Approve for me がオンのときは **Turn off (currently on)** が表示されます。
- オフにするには、1.4.178 以降は **Kiro: Approve For Me (User)...** または **Kiro: Approve For Me (Workspace)...** を実行し、**Turn off (currently on)**（開いているフォルダーの設定が異なるときは **Turn off for all folders (currently mixed)**）を選びます。**What's new** のスイッチをオフにしてもかまいません。1.4.154 では **Kiro: Disable Approve For Me (User)** または **Kiro: Disable Approve For Me (Workspace)** を実行します。クラウドセッションに接続したウィンドウには、これらのコマンドは表示されません。
- この選択が及ぶ新しいチャットは、Approve for me で始まります。すでにモードを選んだチャットは、その選択のままです。
- **信頼していないワークスペース**は、Approve for me がオフの Supervised で始まります。1.6.42 以降は、信頼していないワークスペースで復元したセッションも、保存した Approve for me の設定を適用しません（[1.6.42](../02_update/01_changelog.md#v1-6-42) の changelog の記述）。
- 組織が Approve for me を管理しているときは、**What's new** のスイッチにその旨が表示され、変更できません。組織が Approve for me を必須にしているときは、コマンドが「常にオン」と表示し、変更を提供しません。

### 11.3 ルールとの関係と注意点

| 項目 | 内容（公式） |
|------|------------|
| 仕組み | `evaluate` という効果で動く。`evaluate` はルールの連鎖の中で最も弱い効果で、あなたの `deny`・`ask`・`allow` のルールが先に判断する。Approve for me が扱うのは、どのルールでも決まらない操作だけ |
| 同時に許可されるもの | プリセットは、ワークスペースの読み取りと書き込み、および読み取り専用のシェルコマンドも無条件に許可する。これらは判断を待たない |
| 判断の方法 | Kiro は、決まらない操作を信頼の分類器で判断する。CLI の `--trust-all-tools` や `/tools trust-all` は、ルールが `deny` していないツール操作をすべて信頼するが、Approve for me は操作をブロックしたり、確認したりすることもある |
| ワークスペースの外 | ワークスペースの外のファイル操作は、Approve for me の判断の対象にならず、通常の確認が残る |
| 選択の範囲 | ワークスペースに対する選択は、そのワークスペースだけに効く |
| 必ず止まるもの | あらゆるスコープの `deny` のルール、Kiro 組み込みのファイル書き込みの確認ルール（公式の Trust invariants。[04_reference/03_permissions.md の §7.1](../04_reference/03_permissions.md#71-kiro-スコープの不変条件上書き不可)）、安全でないと判断された操作、ルートとホームフォルダーの再帰的な削除の検査（[§5.4](#54-ルートとホームフォルダーの再帰的な削除の確認1725-で追加)）。判断に迷うとき、信頼の分類器が使えないときは、Kiro が確認する |
| Kiro Web | Kiro Web では、承認された操作は、クラウドのサンドボックスの中で実行される。Approve for me は、サンドボックスのインターネットアクセス・環境変数・MCP サーバ・AWS のロールを変えない（公式。この表のほかの点は Kiro IDE と CLI の説明で、本サイトは IDE を扱う） |

> **Kiro CLI での切り替え**（参考。公式）: CLI では `/permissions` の **Policies** で **ask for approval** を選ぶか、permissions ファイルの `policies:` から `approve-for-me` を削除すると、Approve for me がオフになります。本サイトは IDE を扱うため、CLI の手順は扱いません。

> ⚠ **Approve for me はセキュリティ制御の代わりではありません**（公式）。実行したくない操作には `deny` のルールを置き、承認されたコマンドの到達範囲も絞れるよう [ローカルコマンドのサンドボックス（§10）](#10-ローカルコマンドのサンドボックス13-で追加) をオンにしてください。
>
> Approve for me がオンのときは、どのルールでも決まらないワークスペース内のシェルコマンドなどの操作を、Kiro が確認なしに実行できます。

### 11.4 Approve for me が操作をあなたに戻すとき（1.7.25 以降）

**Approve for me が操作をあなたに戻すとき、承認のカードが理由を1行で示します**（1.7.25 以降。公式 [Approve for me](https://kiro.dev/docs/permissions/#approve-for-me)・[1.7.25](../02_update/01_changelog.md#v1-7-25)）。たとえば「Kiro couldn't approve. The action was too large to review.」と表示されます。公式が挙げるほかの理由は、サービスが混んでいるか遅い・アカウントまたはリージョンで Approve for me が使えない・使用量または超過の上限・エラー・操作を評価するための情報が足りない・アクセスの拒否です。

**1.7.76 以降**は、次のようになりました（[1.7.76](../02_update/01_changelog.md#v1-7-76)）。

- Approve for me が操作をブロックしたとき、Kiro はエージェントにその理由を伝えます。エージェントの次の手もブロックされるときは、ブロックせずにあなたに尋ねます。承認のカードが理由を示します
- Approve for me がブロックした操作が 20 件になると、Kiro はブロックせずにあなたに尋ねます
- 2つの数は、Approve for me のカードに答えたときと、メインのチャットで新しいメッセージを送ったときに、リセットされます
- IDE には、これらの上限の設定はありません
- 1.7.76 の changelog は、定型の操作をあなたに戻すことが減り、Kiro が複数の操作を一度に確認するときも同じになったと説明しています。公式の Approve for me の節に、この点の記述は見つからない

---

## 関連ドキュメント

- [04_reference/03_permissions.md](../04_reference/03_permissions.md) - capability 15種・全フィールドの一覧
- [04_autopilot-supervised.md](04_autopilot-supervised.md) - Autopilot / Supervised との違い
- [03_deployment/05_security.md](../03_deployment/05_security.md) - 信頼するコマンド・保護されたパス
- [02_update/03_migration-to-1.0.md](../02_update/03_migration-to-1.0.md) - 0.x からの移行
