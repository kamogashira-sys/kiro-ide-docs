# Custom Agents（カスタムエージェント）

**目的に特化したエージェントを Markdown ファイル1枚で作り、チームで共有できます。1.0 で導入されました。**

- **一次情報**: [Custom agents](https://kiro.dev/docs/custom-agents/)（公式ページ更新日: 2026-08-04）・[Creating custom agents](https://kiro.dev/docs/custom-agents/creating/)・[Agent configuration reference](https://kiro.dev/docs/custom-agents/configuration-reference/)（公式ページ更新日: 2026-12-22。§7.1 の `file://` リソースと §7.2 の `resources` の書き方は、この更新版で確認）
- **ファイルの置き場所**: [04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md#6-カスタムエージェント--kiroagentsmd)
- **導入バージョン**: **1.0**（2026-06-25）

> **これは何か**: Markdown ファイルを書き、`read`・`write`・`shell` のような**タグ**で使えるツールの
> カテゴリを宣言し、MCP サーバと権限ルールをインラインに埋め込んで、**バージョン管理でチームに共有**します。
> **保存した瞬間にエージェントセレクタに現れます。**
>
> **Kiro CLI 版との共通ページ**: [`docs/custom-agents/configuration-reference`](https://kiro.dev/docs/custom-agents/configuration-reference/)（IDE 1.0 と Kiro CLI V3 の両方のエージェント設定を扱う。`docs/cli/v3/agent-config` はここへの移転スタブ）。
> **CLI 2.x は JSON 形式**の別仕様です。

---

## 1. Markdown 形式

**設定は YAML front matter に、システムプロンプトは本文に書きます。**

```markdown
---
description: Backend development agent
model: claude-sonnet-4
tools: [read, write, shell, web]
mcpServers:
  postgres:
    command: npx
    args: ["-y", "@modelcontextprotocol/server-postgres"]
    env:
      DATABASE_URL: "${DATABASE_URL}"
permissions:
  rules:
    - capability: shell
      effect: allow
      match:
        - "npm *"
        - "node *"
---

You are a backend developer focused on Node.js and TypeScript.
Always use async/await. All database queries must be parameterized.
```

**1つのファイルにプロンプト・ツール・MCP サーバ・権限がすべて入る**のが特徴です。ファイルを渡せばエージェントを丸ごと共有できます。

---

## 2. ツールのタグ

`tools` フィールドは**カテゴリのタグ**を受け取り、そのカテゴリのツールをすべて含めます。

| タグ | 含まれるもの |
|------|-----------|
| **`read`** | ファイル読み取り・ディレクトリ一覧・検索 |
| **`write`** | ファイル書き込み・編集・削除 |
| **`shell`** | **コマンド実行とプロセス管理** |
| `web` | Web の取得 |
| `subagent` | サブエージェントへの委譲 |
| `context` | コンテキストとステアリングのツール |
| `@mcp` | **`mcp.json` のすべての MCP ツール** |
| `@builtin` | すべての組み込みツール |
| **`*`** | **すべて** |

> **カテゴリに新しいツールが追加されると、エージェントは自動的にそれを取り込みます。**
> ツール名を1つずつ列挙する方式より保守が楽になります。

---

## 3. ファイルの置き場所

| スコープ | 場所 | 特徴 |
|---------|------|------|
| **ワークスペース** | `.kiro/agents/` | **バージョン管理でチーム共有できる** |
| **ユーザー** | `~/.kiro/agents/` | すべてのプロジェクトで使える |

**ネストしたディレクトリに対応**します。エージェント名は agents ディレクトリからの相対パス（拡張子なし）です。

| ファイル | エージェント名 |
|---------|-------------|
| `~/.kiro/agents/team/planner.md` | **`team/planner`** |

> ⚠️ **ワークスペースのエージェントは、そのワークスペースが信頼されている場合のみ読み込まれます。**
> `.kiro/agents/` を持つワークスペースを初めて開くと、Kiro が信頼するかを確認します。
> **クローンしてきたリポジトリのエージェントが黙って動くことはありません。**

---

## 4. 権限をプロファイルに埋め込む

権限ルールを**エージェントプロファイルに直接**書けます。

```yaml
permissions:
  rules:
    - capability: builtin
      effect: allow
    - capability: shell
      effect: deny
      match:
        - "rm *"
        - "sudo *"
    - capability: filesystem
      effect: deny
      match:
        - ".env"
        - "secrets/**"
```

| 規則 | 内容 |
|------|------|
| **一致するルールがないとき** | **既定は `ask`** |
| **効果の解決** | **`deny` > `ask` > `allow`**（グローバルの権限と同じ） |

権限モデルの詳細は [03_permissions.md](03_permissions.md) と [04_reference/03_permissions.md](../04_reference/03_permissions.md) を参照してください。

> **エージェントごとに権限を絞れる**のが実用上の価値です。たとえば「レビュー専用エージェントは
> 読み取りだけ」「デプロイ用エージェントは特定のコマンドだけ」といった設計ができます。

---

## 5. MCP サーバをインラインで定義する

**エージェントプロファイルを完全に自己完結**させられます。

```yaml
mcpServers:
  local-server:
    command: npx
    args: ["-y", "@org/mcp-server"]
    env:
      API_KEY: "${API_KEY}"
    requestTimeout: 180000
  remote-server:
    url: https://api.example.com/mcp
    headers:
      Authorization: "Bearer ${TOKEN}"
```

| 項目 | 内容 |
|------|------|
| **環境変数** | **`${...}` 構文**で書き、**実行時に展開される** |
| **stdio サーバのタイムアウト** | `timeout`（接続のハンドシェイク・**既定 60 秒**）と `requestTimeout`（呼び出しごと・**既定 120 秒**） |
| **HTTP サーバ** | 認証が必要なエンドポイント用に **`headers`** に対応 |

MCP の詳細は [08_mcp.md](08_mcp.md) を参照してください。

### 5.1 Kiro CLI 形式のフックも受け入れる（1.0.288 で追加）

**カスタムエージェントプロファイルが、Kiro CLI の形式で書かれたフックを受け付けるようになりました。** Kiro CLI 用に作られたエージェントプロファイルを、フックを書き換えずに IDE でもそのまま読み込めます。IDE と CLI でエージェント定義を共有しやすくなりました。

---

## 6. エージェントの切り替え（Agent selector）

**会話履歴を失わずに、セッション内でエージェントを切り替えられます。**

セレクタは**チャット入力欄の行**（モデルピッカーの隣）にあり、**現在有効なエージェントの名前**を表示します。クリックするとドロップダウンが開きます。

### 6.1 出自でグループ分けされる

| グループ | 内容 |
|---------|------|
| **Built-in** | **Default・Spec・Quick Spec・Bug Fix・Plan** |
| **User** | `~/.kiro/agents/` のカスタムエージェント |
| **Workspace** | プロジェクトの `.kiro/agents/` のカスタムエージェント |

**組み込みエージェントは5種**です。Spec・Quick Spec・Bug Fix は [01_specs.md](01_specs.md) のワークフローに対応します。

選ぶと**次のメッセージから即座に**そのエージェントの設定に切り替わります。

### 6.2 切り替えたときに何が変わるか

| 対象 | 挙動 |
|------|------|
| **システムプロンプト** | 新しいエージェントのプロンプトに変わる |
| **使えるツール** | 新しいエージェントの `tools` 設定に切り替わる |
| **権限** | **ユーザーとワークスペースの権限は維持される** |
| **MCP サーバ** | **エージェントが定義したサーバが読み込まれ、共有サーバはそのまま残る** |
| **会話履歴** | **保持される。エージェントは以前のメッセージを見られる** |

> **履歴が引き継がれる**ので、「広く始めて、必要になったところで専門エージェントに絞り込む」
> という進め方ができます（公式が挙げる使い方）。

### 6.3 既定のエージェントを変える

選んだエージェントはそのセッションで有効になります。**常に特定のエージェントで新しいセッションを始めたい場合は、セレクタから既定に設定**できます。**この選択は再起動をまたいで保持され**、新しいチャットセッションは組み込みの既定ではなく好みのエージェントで開きます。

### 6.4 切り替えられないとき

> ⚠️ **エージェントが多段階のワークフローを実行中は、セレクタが無効になります。**
> **エージェントがアイドルで次のメッセージを待っているときだけ**切り替えられます。

---

## 7. サブエージェントとしての利用

**カスタムエージェントはサブエージェントとしても使えます。** Kiro はサブエージェントを起動するとき、**`description` フィールドをもとに適切な設定を自動選択**します。

| 呼び出し方 | 例 |
|----------|-----|
| 自動選択に任せる | （Kiro が `description` で判断する） |
| 自然言語で指定 | "Use the code-reviewer subagent to find performance issues in my code" |
| **スラッシュコマンド** | **`/code-reviewer find performance issues in my code`** |

サブエージェント固有の属性（`includeMcpJson`・`includePowers` など）と制約は [02_chat.md](02_chat.md#7-サブエージェント並列実行と委譲) にまとめています。

> **サブエージェント内では Specs にアクセスできず、Hooks も発火しません。**
> ステアリングと MCP はメインエージェントと同じように動きます。
>
> 1.7.76 以降は、自分で書いたサブエージェントが、ツールの呼び出しで、そのエージェントのプロファイルのフックを実行します（[1.7.76](../02_update/01_changelog.md#v1-7-76) の changelog の記述。[05_hooks.md の §8](05_hooks.md#8-制約と注意点)）。

> **Workflows を有効にした場合（1.2.4 以降）**: メインセッションの委譲は Workflows（`run_workflow`）経由になり、
> 1つのカスタムエージェントをバックグラウンドで動かすときは `run_workflow(agent://<name>)` を使います。
> Workflow の各ステップにもカスタムエージェントを指定できます（公式 [Workflows](https://kiro.dev/docs/workflows/)・公式ページ更新日: 2026-10-02）。
> 詳細は [02_chat.md](02_chat.md#13-workflows124-で追加) を参照してください。

> **信頼していないワークスペースでは、ワークスペースのカスタムエージェント（`.kiro/agents/`）は読み込まれません**（1.2.4。[04_reference/03_permissions.md](../04_reference/03_permissions.md#72-信頼していないワークスペースworkspace-trust)）。
> また、`.kiro/agents/` と `~/.kiro/agents/` へのエージェントの書き込みは常に確認が求められます。


### 7.1 `file://` リソースの上限と、サブエージェントでの扱い（1.4.86 で追加）

**エージェントの `resources` に `file://` で書いたファイルは、エージェントの開始時にコンテキストへ直接読み込まれます。** 1.4.86 以降の IDE には、読み込みの上限があります（公式 [Agent configuration reference](https://kiro.dev/docs/custom-agents/configuration-reference/#file-resources)・公式ページ更新日: 2026-11-06・[1.4.86](../02_update/01_changelog.md#v1-4-86)）。

| 項目 | 内容（公式） |
|------|------------|
| 件数と合計 | `file://` のリソースは最大 **32 ファイル**、合計 **100,000 文字** |
| 1ファイル | **1 MiB** かつ **50,000 文字**まで |
| 1 MiB を超えるファイル | 読み込まない。代わりにファイル名を示す目印が入る |
| 50,000 文字を超えるファイル | 収まるように切り詰め、末尾に切り詰めたことを示す目印が付く |
| 32 件または 100,000 文字に達したとき | 収まらない最初のファイルで止まり、残りのリソースを読み込まない。残りを読み込まなかったことを説明する目印が入る |
| 目印の役割 | どの目印も、続きを見るにはファイルを直接読むようエージェントに伝える |

**サブエージェントとして動くカスタムエージェント**が自分の `file://` リソースを宣言しているときは、親エージェントの `file://` リソースの代わりに、その宣言したファイルを読み込みます。`file://` リソースを宣言しないサブエージェントは、これまでどおり親エージェントの `file://` リソースを引き継ぎます。

> 公式は、同じ上限を Kiro CLI 3.1.0 以降にも書いています（数値は同じ）。本サイトは IDE を扱うため、CLI の記述は取り上げません。

### 7.2 `resources` に書けるもの（ホームフォルダーの書き方は 1.7.76 で追加）

**`resources` は、エージェントが使えるローカルのリソースを決めるフィールドです。** リソースには、ファイル・スキル・ナレッジベースがあります（公式 [Agent configuration reference](https://kiro.dev/docs/custom-agents/configuration-reference/#resources-field)・公式ページ更新日: 2026-12-22）。

```json
{
  "resources": [
    "file://README.md",
    "file://.kiro/steering/**/*.md",
    "skill://.kiro/skills/**/SKILL.md"
  ]
}
```

| URI スキーム（公式） | 内容 |
|--------------------|------|
| `file://` | 開始時にコンテキストへ直接読み込まれるファイル（上限は §7.1） |
| `skill://` | 開始時には名前と説明だけを読み込み、全文はエージェントが必要と判断したときに読み込むスキル |

どちらのスキームでも、次の書き方ができます。

- 特定のパス: `file://README.md` や `skill://my-skill.md`
- glob パターン: `file://.kiro/**/*.md` や `skill://.kiro/skills/**/SKILL.md`
- 絶対パスまたは相対パス
- `~` で始まるパス。ホームフォルダーから解決されます。**Kiro IDE 1.7.76 以降は、`$HOME` または `${HOME}` で始まるパスも、ホームフォルダーから解決されます**（公式の同じ節・[1.7.76](../02_update/01_changelog.md#v1-7-76)）

スキルのファイルは、`name` と `description` を持つ YAML front matter で始める必要があります。エージェントが全文を読み込むかどうかを確実に判断できるよう、説明は具体的に書きます。

**ナレッジベースのリソース**: 公式は、同じ節に、インデックスしたドキュメントをエージェントが検索できる `knowledgeBase` のリソースを書いています。公式の記述には、この種類を使える製品の限定がなく、Kiro IDE で使えるかは、本サイトでは確認できていません（未確認）。公式の **Fields:** は次のとおりです。

| フィールド | 必須 | 内容（公式） |
|-----------|------|------------|
| `type` | 必須 | `"knowledgeBase"` にする |
| `source` | 必須 | インデックスするパス。ローカルのパスには `file://` を付ける |
| `name` | 必須 | ナレッジベースの表示名 |
| `description` | 任意 | 内容の短い説明 |
| `indexType` | 任意 | インデックスの方式。`"best"`（既定。品質が高い）または `"fast"`（インデックスが速い） |
| `autoUpdate` | 任意 | エージェントが起動するとき、インデックスし直す。既定は `false` |

公式の **Use cases:** は、チームのドキュメントをエージェント間で共有する、仕様・決定事項・議事録のようなプロジェクト固有の文脈をエージェントに渡す、大きなコードベースとドキュメントをインデックスする、`autoUpdate: true` でエージェントの知識を最新に保つ、です。

---

## 8. 作る手順の例

「コードレビュー専用エージェント」を作る場合:

| 順 | 操作 |
|----|------|
| 1 | `~/.kiro/agents/code-reviewer.md` を作る（全プロジェクトで使う場合） |
| 2 | front matter に `description` を書く（**サブエージェントの自動選択に使われる**ので具体的に） |
| 3 | `tools` を絞る（レビューなら `[read, context]` など） |
| 4 | 必要なら `permissions` で書き込みを拒否する |
| 5 | 本文にシステムプロンプトを書く |
| 6 | 保存する（**即座にエージェントセレクタに現れます**） |

チームで共有したい場合は `~/.kiro/agents/` ではなく **`.kiro/agents/`** に置いてコミットします。

---

## 9. 名前の長さと安定性（1.0.288 で改善）

| # | 内容 |
|---|------|
| 1 | **エージェント名が長いと、以前は spec タスクとサブエージェントの dispatch が `Invalid tool use format` で失敗することがありました。** 現在は、長い名前のプロファイルは**警告付きで短縮された名前で登録される**ため、この問題は起きません |
| 2 | **要求したエージェントが使用できない場合、Kiro は「見つからない」ではなく理由を示すようになりました。**（例: front matter の設定エラーなど） |

---

## 関連ドキュメント

- [02_chat.md](02_chat.md) - サブエージェント（`tools` の全指定・属性の一覧）
- [03_permissions.md](03_permissions.md) - 権限モデル
- [08_mcp.md](08_mcp.md) - MCP サーバの設定
- [01_specs.md](01_specs.md) - 組み込みの Spec / Quick Spec / Bug Fix エージェント
- [04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md) - `.kiro/agents/` の仕様
- [02_update/03_migration-to-1.0.md](../02_update/03_migration-to-1.0.md) - 1.0 での導入
