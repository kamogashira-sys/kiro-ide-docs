# Hooks（イベント駆動の自動化）

**ファイル保存やツール呼び出しなどのイベントで、自動的に処理を走らせる仕組みです。**

- **一次情報**: [Hooks](https://kiro.dev/docs/hooks/)（公式ページ更新日: 2026-10-10）・[Hook types](https://kiro.dev/docs/hooks/types/)（公式ページ更新日: 2026-12-22。§2.4 の Post Tool Use と §2.5 の Session Start は、この更新版で確認。§2 の IDE の対応の数（13種）は、この更新版の表で確認。§2.3 の Permission Request は 2026-11-30 の版で、§2 の Pre Compaction・Post Compaction は 2026-11-17 の版で確認。ほかの節は 2026-10-10 の版で確認）・[Hook actions](https://kiro.dev/docs/hooks/actions/)・[Hook management](https://kiro.dev/docs/hooks/management/)（公式ページ更新日: 2026-08-21）・[What's new in IDE 1.0: Hooks](https://kiro.dev/docs/ide/whats-new-v1/hooks/)（公式ページ更新日: 2026-08-21）
- **ファイル形式**: [04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md#5-フック--kirohooksjson)
- **1.0 で形式が変わりました**（`.hook` → **v1 JSON**）。移行は [02_update/03_migration-to-1.0.md](../02_update/03_migration-to-1.0.md)

> ⚠️ **公式の記述に食い違いがあります。** [IDE 0.x reference](https://kiro.dev/docs/ide/0x-reference/)（2026-08-21）が載せる 0.x のトリガー一覧（11種）と `when`／`then` のスキーマは、[Hook types](https://kiro.dev/docs/hooks/types/)（2026-11-30）の IDE 対応13種、および [Hooks](https://kiro.dev/docs/hooks/)（2026-10-10）の `trigger`／`matcher`／`action` を使う形式と異なります。以前は他の3ページの間にも食い違いがありましたが、現行では整合しています（本サイトの再確認結果。公式ページの更新日付き）:
>
> **以前は、[Hooks](https://kiro.dev/docs/hooks/) ページがトリガー一覧を10種で示して manual フックが manual ステアリングファイルに置き換わったと書き、[Hook types](https://kiro.dev/docs/hooks/types/)・[Hook management](https://kiro.dev/docs/hooks/management/)・[IDE 0.x reference](https://kiro.dev/docs/ide/0x-reference/) が「Manual Trigger」を IDE のトリガーとして載せていたため、公式ページ間で食い違っていました。**
>
> **現行の公式ページでは、そのうち3ページが整合しています。**
>
> | 公式ページ（更新日） | 現行の記述 |
> |-------------------|-----------|
> | [Hooks](https://kiro.dev/docs/hooks/)（2026-10-10） | トリガーの一覧は載せず、[Hook types](https://kiro.dev/docs/hooks/types/) を「the authoritative trigger list」（権威ある一覧）と案内している。以前の版にあった「Manual hooks from earlier IDE versions have been replaced by manual steering files.」の文は、現行ページに見当たらない |
> | [Hook types](https://kiro.dev/docs/hooks/types/)（2026-11-30） | 「Availability by surface」の表で、IDE の対応は Prompt Submit・Agent Stop・Session Start・Pre Compaction・Post Compaction・Pre Tool Use・Permission Request・Post Tool Use・File Create・File Save・File Delete・Pre Task Execution・Post Task Execution の**13種**（Pre Compaction・Post Compaction は 1.4.121、Permission Request は 1.4.236 で加わった。2026-10-10 の版は、この3種を除く10種）。Manual は CLI V3 が一覧に載せるだけ（`/hooks` に実行の操作なし）で、IDE は「Legacy manual Hooks (IDE only)」として別に扱う |
> | [Hook management](https://kiro.dev/docs/hooks/management/)（2026-08-21） | 「Run legacy manual hooks」節。IDE 0.x で作った manual フックは legacy ラベル付きで Agent Hooks パネルに残り、有効なら `▷`（Quick run）または Hook view の `Start Hook` で実行できる |
>
> **この3ページと [What's new in IDE 1.0: Hooks](https://kiro.dev/docs/ide/whats-new-v1/hooks/)（2026-08-21）は一致して、`userTriggered` に v1 のトリガー相当がなく、IDE では manual トリガーのフックを新規作成できない（新しいオンデマンドの作業には manual ステアリングファイルを使う）と説明しています。**
>
> **食い違いが残っているのは次のページです。** [IDE 0.x reference](https://kiro.dev/docs/ide/0x-reference/)（2026-08-21）は、同ページ冒頭で 0.x の挙動を記述するページと説明したうえで、次を載せています。
>
> | 該当節 | 記述 |
> |--------|------|
> | 「Available triggers（**unchanged from 0.x**）」 | `userTriggered`（"Triggered manually by user"）を含む**11種**を `when.type` の値（`sessionStart`・`fileEdited` など）で掲載 |
> | 「Current format (1.0)」 | `when`／`then` を使う JSON 例を v1 形式として掲載。Hooks ページと What's new in IDE 1.0 の `trigger`／`matcher`／`action`（PascalCase）とは、スキーマの記述が異なる |
> | 「Legacy manual Hooks in 1.0」 | 既存の `userTriggered` フックは legacy ラベル付きで残り実行できる。1.0 では新規作成できない（上の3ページと一致） |
>
> **本ページのトリガー一覧（第2節）は、Hook types の IDE 対応（13種）と What's new in IDE 1.0 の表に従っています。表に載せるのは、v1 JSON の `trigger` フィールドの値が確認できる10種です。Compaction の2種と Permission Request は、公式が v1 JSON の値を示していないため、§2.2・§2.3 に分けて書いています。**
> **manual トリガーは v1 JSON にありません。** 新規のオンデマンド実行には manual ステアリングファイルを使います（[06_steering.md](06_steering.md)）。
> IDE 0.x で作った manual フックは、legacy として残り、有効なものは実行できます（第5節）。

---

## 1. 何ができるか

公式が挙げるイベント:

- **ファイルの保存・作成・削除**
- **ユーザーのプロンプト送信**と**エージェントのターン完了**
- **ツール呼び出しの前後**
- **spec タスク実行の前後**

これらにフックを設定することで、次のことができます。

| 目的 |
|------|
| **一貫したコード品質を保つ** |
| **セキュリティ上の脆弱性を防ぐ** |
| **手作業の負担を減らす** |
| **チームのプロセスを標準化する** |

### 1.1 仕組みは2段階

| 段階 | 内容 |
|------|------|
| **1. イベント検出** | IDE 内の特定のイベントを監視する |
| **2. 自動アクション** | イベントが起きたら、**エージェントプロンプト**または**シェルコマンド**を実行する |

---

## 2. トリガーの一覧（13種）

**v1 JSON の `trigger` フィールドに書く値**です（下の表の10種）。IDE の対応は、これに [§2.2 の Compaction の2種](#22-compaction-のフック14121-で追加)と [§2.3 の Permission Request](#23-permission-request-のフックで権限の確認に答える14236-で追加)を加えた13種です。

| トリガー | 発火するとき | `matcher` の対象 | **ブロックできるか** |
|---------|------------|---------------|-----------------|
| `SessionStart` | セッション開始時 | — （1.7.76 以降は、`matcher` に `session_type` を書けます。§2.5） | ❌ |
| `Stop` | **エージェントがターンを完了したとき** | — | ❌ |
| **`PreToolUse`** | **ツール実行の前** | **ツール名（ツール ID・カテゴリ・セレクタ・正規表現。§2.1）** | **✅ できる** |
| `PostToolUse` | ツール実行の後 | ツール名（§2.1 と同じ） | ❌（実行の後なので、ツールの呼び出しは取り消せません。1.7.25 以降は、所見を返せます。§2.4） |
| **`PreTaskExec`** | spec タスクの開始前 | — | **✅ できる** |
| `PostTaskExec` | spec タスクの終了後 | — | ❌ |
| **`UserPromptSubmit`** | **ユーザーがプロンプトを送信したとき** | — | **✅ できる** |
| `PostFileCreate` | **エージェントが**ファイルを作成した後 | ファイルパス（正規表現） | ❌ |
| **`PostFileSave`** | **エージェントが**ファイルを保存した後 | ファイルパス（正規表現） | ❌ |
| `PostFileDelete` | **エージェントが**ファイルを削除した後 | ファイルパス（正規表現） | ❌ |

**上の表でブロックできるのは3種のみ**（`PreToolUse`・`PreTaskExec`・`UserPromptSubmit`）です。事前に止められるトリガーだけがブロック可能という素直な設計になっています。このほか、Pre Compaction は compaction を中止できます（§2.2）。

> **ファイル系トリガーは「エージェントによる」変更で発火します。** 1.0.116（2026-07-09）で
> 「エージェントが書き込み・作成・削除したときにも発火する」ようになりました。
> それ以前は手動保存が主な契機でした。**format-on-save や review-on-create のフックが
> エージェント起点の変更にも自動的に効きます。**

### 2.1 `matcher` の書き方（ツール名の指定）

`PreToolUse` / `PostToolUse` では**ツール名**で絞り込みます。IDE のエディタでは **Tool name pattern** 欄に、正確なツール ID・組み込みカテゴリ・ソースセレクタ・正規表現のいずれかを指定します。複数のエントリを指定できます（公式 [Hook types](https://kiro.dev/docs/hooks/types/#pre-tool-use)・2026-10-10）。

**組み込みのカテゴリ**:

| 指定 | 内容 |
|------|------|
| `read` | 組み込みのファイル読み取りツールすべて |
| `write` | 組み込みのファイル書き込みツールすべて |
| `shell` | 組み込みのシェルコマンド関連ツールすべて |
| `web` | 組み込みの Web ツールすべて |
| `spec` | 組み込みの spec ツールすべて |

**ソースセレクタ**（ツールの出自で絞る）:

| セレクタ | 内容 |
|---------|------|
| `@mcp` | すべての MCP ツール |
| `@powers` | すべての **Powers** ツール（Powers = MCP サーバ・ステアリング・フックのバンドルを動的に読み込む仕組み。[0.7 の導入時の説明](../02_update/02_changelog-0x.md#powers)・公式 [`/docs/powers`](https://kiro.dev/docs/powers/)） |
| `@builtin` | すべての組み込みツール |
| `@<server>` | 1つの MCP サーバのすべてのツール（例: `@postgres`） |
| `@<server>/<tool>` | 1つの MCP サーバの1つのツール（例: `@postgres/query`） |

**照合のしかた**（公式）:

- IDE のエディタは、各エントリを**正規表現**としてツール ID に照合します。このため `read` のような単純な名前は、そのテキストを含む任意のツール ID に一致し得ます。
- **欄を空にすると、すべてのツールに一致**します。
- Hook JSON ファイルでは**ワイルドカード**も使えます。`*` は任意の文字数に、`?` は1文字に一致します。IDE のエディタはこれらを無効な正規表現として拒否するため、使うときは Hook JSON ファイルを直接編集します。

> **1.2.56 で追加されたセレクタ**: 1.2.56 の changelog は、`PreToolUse`・`PostToolUse` のフックで、ツール ID を1つずつ挙げる代わりに、カテゴリとセレクタ（`shell`・`read`・`write`・`@builtin`・`@mcp`・`@server`・`@server/tool`）でツールのグループを指定できるようになったと説明しています（[1.2.56](../02_update/01_changelog.md#v1-2-56)）。
>
> ⚠️ **公式の記述に食い違いがあります。** 1.2.56 の changelog は、カテゴリとセレクタを7種（`shell`・`read`・`write`・`@builtin`・`@mcp`・`@server`・`@server/tool`）だけ挙げています。Hook types ページ（2026-10-10）は、これに加えて `web`・`spec` のカテゴリと `@powers` のセレクタを載せています。**読み方**: 本ページは両方を載せ、Hook types ページの記述を詳細の出典としています。
>
> **使えるツール名は Kiro に聞けます**（公式の案内）。

**Pre Tool Use のフックによる入力の書き換え**（1.4.236 以降）: **Run Command** のフックは、`hookSpecificOutput.updatedInput` を返して、ツールの入力オブジェクト**全体**を置き換えられます。すべての引数を写し、変えたい値だけを変えて、完全なオブジェクトを返します。Kiro は置き換えを検証し、通常の権限の確認を保ちます。承認を求めるときは、最終的な引数を表示します（公式 Hook types の Pre Tool Use 節）。

### 2.2 Compaction のフック（1.4.121 で追加）

**Kiro が会話を自動で要約（compaction）する前後に、フックを実行できます。** Hook エディタのトリガー一覧に、**Compaction Hooks** のグループが加わりました（公式 [Hook types](https://kiro.dev/docs/hooks/types/#pre-compaction)・[1.4.121](../02_update/01_changelog.md#v1-4-121)）。IDE の compaction は自動で、セッションがモデルのコンテキストの上限に近づいたときに実行されます（[02_chat.md の §6](02_chat.md#6-コンテキストウィンドウと自動要約)）。どちらのトリガーも `matcher` を取りません。

| トリガー | 発火するとき | 終了コードと出力（公式） |
|---------|------------|---------------------|
| **Pre Compaction** | 要約を書く**前** | **`0`**: compaction は続く。コマンドの標準出力は、要約を作る側への指針として渡される。**`2`**: compaction を中止する。`stderr` が理由として表示され、コンテキストがほぼいっぱいでない限り、compaction せずにターンが続く |
| **Post Compaction** | 要約が古い履歴に置き換わった**後** | フックの出力が会話に追加される。要約が省いた内容を、エージェントが保持できる |

**公式の記述の形**: Hook types ページは、Pre Compaction に **Exit Code Behavior:**（終了コードごとの挙動。上の表）と **Use Cases:**（用途。下の例）を載せ、Post Compaction には **Use Cases:** を載せています。IDE の compaction は自動のみで、手動で起動する `/compact` はありません（公式 [Compaction](https://kiro.dev/docs/compaction/)）。Kiro CLI 3.1.0 以降の V3 では、`/compact` の実行・自動要約の開始・コンテキストあふれからの復旧・別のモデルへの引き継ぎのときにも、compaction のフックが走ります（本サイトは IDE を扱うため、CLI の詳細は扱いません）。

**用途の例**（公式）: Pre Compaction は、古い履歴が要約される前に作業のスナップショットを保存する、Kiro の外で管理しているタスクが未完了のうちは compaction を断る。Post Compaction は、compaction の後にタスク固有の指針を戻す、要約を保管してレビューできるようにする、長いセッションをいつ compaction したか・要約が何を残したかを記録する。

> ⚠ **v1 JSON の `trigger` の値は未確認です。** 公式 Hook types ページは、IDE については Hook エディタのトリガー一覧のグループ名（**Compaction Hooks**）と表示名（**Pre Compaction**・**Post Compaction**）だけを示し、`.kiro/hooks/*.json` に書く値を示していません。`PreCompact`・`PostCompact` は、同ページが Kiro CLI 3.1.0 以降の V3 のトリガー名として示すものです。IDE の JSON の値として使えるかは確認できていないため、IDE ではエディタの一覧から選んでください。

### 2.3 Permission Request のフックで権限の確認に答える（1.4.236 で追加）

**Permission Request のフックは、Kiro がツール呼び出しの承認をあなたに尋ねる直前に、コマンドを実行します。** 誰も見ていないセッションで、定型の確認にスクリプトが答えられます。Hook エディタで **Tool Hooks** の下の **Permission Request** を選び、**Run Command** を選びます（公式 [Hook types](https://kiro.dev/docs/hooks/types/#permission-request)・[1.4.236](../02_update/01_changelog.md#v1-4-236)）。

| 項目 | 内容（公式） |
|------|------------|
| 発火するとき | Kiro が権限のポリシーを評価した**後**で、ツール呼び出しが確認を出す**直前**。ポリシーがすでに許可または拒否している呼び出し、または Pre Tool Use のフックがすでに許可した呼び出しでは**実行されない** |
| 使えるアクション | **コマンドのアクションだけ**。`matcher` の欄は Pre Tool Use と同じように働く |
| 対応するバージョン | Kiro IDE 1.4.236 以降と Kiro CLI 3.4.0 以降。Kiro CLI 2.x に同等のものはない |
| 入力（公式の **Hook Event:**） | `hook_event_name`（`PermissionRequest`。小文字始まりの別名 `permissionRequest` も受け付ける）・`cwd`・`session_id`・`tool_name`・`tool_input`・`permission`。`tool_input` は、Pre Tool Use による書き換えの後の**実効の入力**。`permission` には、その呼び出しに当てはまる `capability`・`resource`・`command`・`paths` が入る |
| 答え方 | 標準出力に JSON を1つ返す。許可は `{"hookSpecificOutput": {"decision": {"behavior": "allow"}}}`、拒否は `{"hookSpecificOutput": {"decision": {"behavior": "deny", "message": "…"}}}` |

**終了コードと出力**（公式）:

| 結果 | 動作 |
|------|------|
| `0` で allow の答え | 確認なしでツール呼び出しが実行される |
| `0` で deny の答え | ツール呼び出しはブロックされ、`message` がエージェントに返る |
| `2` | ツール呼び出しを拒否する |
| `0` で有効な答えがない、または公式が **Other** と書く、それ以外の終了コード | Kiro は、これまでどおり確認を表示する |

- `decision.behavior` が受け付けるのは `allow` と `deny` だけです。ほかの `hookSpecificOutput` は、Pre Tool Use の `permissionDecision`・`permissionDecisionReason` を含めて、答えとして扱われず、確認が表示されます。
- 複数のフックが走るとき、どれかの deny または終了コード `2` が、allow に勝ちます。
- 確かめるには（公式）: `^read_file$` を `matcher` にして、allow の答えを出力するコマンドを実行する Permission Request のフックを保存し、`read_file` の allow ルールがない V3 のセッションで、ワークスペースの外のファイルを Kiro に読ませる。確認なしで読み込みが実行され、Hook のカードに決定が表示される。この手順の「V3 のセッション」は Kiro CLI V3 のセッションです。IDE で同じ手順が使えるかは、公式に記述がなく未確認です
- 用途（公式）: 無人のセッションで定型の確認をスクリプトから承認する／チームの検査に通らない呼び出しを、エージェントが従える `message` 付きで拒否する／セッションが出したはずの確認をすべて記録する。

**安全上の注意**（公式の Security and trust）: 答えが効くのは**その1回のツール呼び出しだけ**で、Kiro はルールとして保存しません。フックは、ポリシーの deny を上書きできず、ツールの入力を変えられず、保護されたパス・組織・管理の確認、そのほか人を必要とする確認には答えられません。それらの確認は、これまでどおりあなたを待ちます。フックの答えをやめさせるには、フックの定義を無効にするか削除します。答える範囲を狭めるには、`matcher` を絞ります。

> ⚠ **v1 JSON の `trigger` の値は未確認です。** 公式 Hook types ページは、IDE については Hook エディタの **Permission Request** の選択と、Hook Event の `hook_event_name` だけを示し、`.kiro/hooks/*.json` に書く `trigger` の値を示していません。IDE ではエディタの一覧から選んでください。

> **SubagentStop について**: 1.5.11（[1.5.11](../02_update/01_changelog.md#v1-5-11)）の changelog は、「SubagentStop hooks now run when a dispatched subagent stops」（SubagentStop のフックが、起動したサブエージェントが止まったときに実行されるようになった）と書いています。一方、公式 Hook types ページ（2026-11-30）の「Availability by surface」の表は、Subagent Stop の IDE を「—」（対応なし）、Kiro CLI を V3 としています。**IDE のトリガーとしては載せません。** 食い違いの存在を、ここに記録します。

### 2.4 Post Tool Use のフックで所見を返す（1.7.25 で追加）

**Post Tool Use のフックは、エージェントがツールを呼び出した後に実行され、ツールの結果を使えます。** 1.7.25 以降の Kiro IDE では、終了コード `0` で終わる **Run Command** のフックが、ツールの実行後に、標準出力へ JSON を1つ出力して所見を報告できます（公式 [Hook types](https://kiro.dev/docs/hooks/types/#post-tool-use)・[1.7.25](../02_update/01_changelog.md#v1-7-25)）。

```json
{"decision": "block", "reason": "Fix the invalid JSON in config.json.", "systemMessage": "config.json failed validation."}
```

| フィールド | 内容（公式） |
|-----------|------------|
| `reason` | ツールの結果の隣でエージェントに届く。エージェントは所見に対応できる。Kiro が `reason` を読むのは、`decision` が `block` のときだけ |
| `systemMessage` | あなたに向けて、Hook のカードに表示される。エージェントには届かない |

`block` の判断を使わずに、エージェントに文脈を渡すには、代わりに `{"hookSpecificOutput": {"hookEventName": "PostToolUse", "additionalContext": "Use npm test to check this file."}}` を出力します。`block` の判断は、ツールの呼び出しを取り消しません。ツールはすでに実行されているためです。

用途（公式）: 監査のためにツールの呼び出しを記録する／「書き込み」のツールの後に、更新されたファイルを整形または確認する／ツールの応答に加えて、追加の指示をエージェントに与える。

### 2.5 Session Start のフックを実行するセッションを選ぶ（1.7.76 で追加）

**`SessionStart` のフックは、`matcher` がないと、メインのセッションだけで実行されます**（Kiro IDE 1.7.76 以降・Kiro CLI 3.12.0 以降。公式 [Hook types](https://kiro.dev/docs/hooks/types/#select-sessions-for-session-start-and-session-end-hooks)・[1.7.76](../02_update/01_changelog.md#v1-7-76)）。以前は、サブエージェントのセッションとワークフローのステップでも実行されていました。既存のフックをそこでも実行し続けるには、そのセッションの種類を指定する `matcher` を足します。選んだ種類のセッションで実行するには、`session_type` の `matcher` を使います。

```json
{
  "matcher": {
    "session_type": ["main", "subagent"]
  }
}
```

- 有効な値は `main`・`subagent`・`workflow_step` です。`SessionStart` または `SessionEnd` のフックの定義に足します（`SessionEnd` は Kiro CLI V3 のトリガーで、IDE が実行するのは Session Start のフックだけです）
- 1つの種類だけで実行したいときは、値を1つだけ書いてもかまいません
- 文字列の `matcher` は、これらのフックが実行されるセッションを変えません
- `session_type` に無効な値があると、そのファイルのフックはすべてスキップされます
- IDE では、フックの `.kiro/hooks/` のファイルに `matcher` を足します。Hook エディタには、この `matcher` の欄がありませんが、フックを保存しても残ります。エディタでフックのトリガーを変えると、取り除かれます

---

## 3. アクションの2種類

トリガーを決めたら、何をするかを選びます。

### 3.1 Agent Prompt（エージェントプロンプト／「Ask Kiro」）

フックが発火するたびに**エージェントに送るプロンプト**を定義します。エージェントは、チャットパネルで渡されたプロンプトと同じように応答・行動します。

> **`UserPromptSubmit` トリガーの場合、このアクションは「Add to prompt」と呼ばれます。**
> フックに書いたプロンプトが**ユーザーのプロンプトに追記され**、結合されたプロンプトがエージェントに送られます。
>
> **1.4.178 以降、Prompt Submit のフックがプロンプトに追加した指示は、ウィンドウを再読み込みしても、そのプロンプトに残ります**（[1.4.178](../02_update/01_changelog.md#v1-4-178)。公式 Hook types ページには、この点の記述が見つからず、changelog に基づきます）。

### 3.2 Shell Command（シェルコマンド）

フックが発火するたびに**シェルコマンドを実行**します。

| 終了コード | 挙動 |
|----------|------|
| **`0`**（成功） | **`stdout` の出力がエージェントのコンテキストに追加される** |
| **`2`** | **実行をブロックする**（`PreToolUse`・`UserPromptSubmit`・`PreTaskExec` のみ。Pre Compaction は compaction を中止する。§2.2）。**`stderr` がエージェントに返される** |
| **その他** | **利用者に警告が表示される。ツールの実行は続行される** |

タイムアウトを指定できます。**既定は 60 秒**、**`0` で無効化**できます。

> **終了コード `2` が特別**です。「失敗したら止まる」ではなく「**`2` を返したときだけ止まる**」という設計です。
> それ以外の非ゼロは警告どまりで処理は進みます。

> **1.4.121 以降、`PreToolUse` のフックが終了コード `2` で終わると、`stderr` に何も書かなくてもツール呼び出しをブロックします**（[1.4.121](../02_update/01_changelog.md#v1-4-121)）。公式 Hook types ページには、この点の記述がなく、1.4.121 の changelog に基づきます。

### 3.3 どちらを使うか（公式の指針）

| 使うとき | アクション |
|---------|----------|
| トリガーイベントに応じて、**自然言語でコンテキストに基づいた作業**をエージェントに指示したい | **Agent Prompt** |
| **特定のコマンドを走らせたい**、あるいは**エージェントの現在のコンテキストに依存しない決定的な処理**をしたい | **Shell Command** |

**コストと速度の違い（重要）**:

| | クレジット消費 | 速度 |
|-|------------|------|
| **Agent Prompt** | **消費する**（新しいエージェントループを起動するため） | 遅い |
| **Shell Command** | **消費しない** | **速い**（ローカルで実行され LLM を使わない） |

**決定的な処理は Shell Command にする**のが基本です。

### 3.4 `Stop` トリガーの確認プロンプト（`confirm`）

**`Stop` トリガーの Shell Command は、実行前に確認を求められます。** `confirm` ブロックに質問文と選択肢を書きます。

```json
{
  "version": "v1",
  "hooks": [
    {
      "name": "submit-session-results",
      "trigger": "Stop",
      "action": { "type": "command", "command": "./submit.sh" },
      "confirm": {
        "question": "このセッションの結果を送信しますか？",
        "options": [
          { "id": "submit", "label": "はい、送信する", "run": true },
          { "id": "dismiss", "label": "今回はしない", "run": false }
        ]
      }
    }
  ]
}
```

各選択肢は `id`・ボタンに表示する `label`・選んだときにコマンドを実行するかを決める `run` フラグを持ちます。

#### 3.4.1 動的な確認オプション（`confirmCommand`、1.0.288 で追加）

**実行時に何を尋ねるかを動的に決めたい場合**、`confirm` ブロックに任意で `confirmCommand` を追加します。プロンプトが表示される前にこのコマンドが実行され、その `stdout` が JSON としてプロンプトを制御します。

| `stdout` の JSON | 効果 |
|-----------------|------|
| `{ "skip": true }` | プロンプトを抑制し、このターンはフックをスキップする |
| `{ "question": "...", "options": [...] }` | 静的な `question`・`options` を置き換える |

```json
{
  "confirm": {
    "question": "このセッションの結果を送信しますか？",
    "confirmCommand": "./confirm-options.sh",
    "options": [
      { "id": "submit", "label": "はい、送信する", "run": true },
      { "id": "dismiss", "label": "今回はしない", "run": false }
    ]
  }
}
```

`confirmCommand` が**非ゼロで終了・タイムアウト・不正な JSON を出力**した場合、静的な `question`・`options` がフォールバックとして使われます。「今回のセッションでは二度と聞かない」というオプションでマーカーファイルを書き、次のターンから `{ "skip": true }` を返す、といった条件付きの確認に使えます。

---

## 4. フックの作り方（3通り）

### 4.1 JSON ファイルを直接書く

`.kiro/hooks/*.json`:

```json
{
  "version": "v1",
  "hooks": [
    {
      "name": "lint-on-save",
      "trigger": "PostFileSave",
      "matcher": "\\.ts$",
      "action": { "type": "command", "command": "npm run lint" },
      "timeout": 30,
      "enabled": true
    }
  ]
}
```

フィールドの一覧は [04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md#5-フック--kirohooksjson) を参照してください。

### 4.2 チャットで作らせる（Ask Kiro to create a hook）

| 順 | 操作 |
|----|------|
| 1 | Kiro パネルの **Agent Hooks** セクションで **`+`** ボタンを押す |
| 2 | 表示される**2つの選択肢**（§4.3）から **Ask Kiro to create a hook** を選ぶ |
| 3 | **チャット入力欄にプロンプトが事前入力される**（Kiro にフックの機能概要を尋ねる内容） |
| 4 | 作りたいことを自然言語で説明し、**会話しながら設定を詰める**（例: 「ファイルを保存するたびにテストを走らせて」） |
| 5 | 生成されたフックは **`.kiro/hooks/` の JSON ファイルとして保存される** |

### 4.3 `+` ボタンの2つの選択肢

| 選択肢 | 内容 |
|-------|------|
| **Manually create a steering file** | **`/<ファイル名>` スラッシュコマンドとして呼び出す Markdown のステアリングファイル**を自分で書く |
| **Ask Kiro to create a hook** | チャットにプロンプトが事前入力され、会話でフック設定を作る（§4.2） |

> **「Manually create a steering file」がフック作成の選択肢に並んでいる理由**: **manual フックの後継が
> manual ステアリングファイル**だからです（冒頭の食い違い注記・[06_steering.md](06_steering.md)）。

### 4.4 0.x のフォーム UI は 1.0 で削除された

**0.x には「Manually create a hook」のフォーム UI がありました**（Title・Description・Event・Tool name・
File pattern・Action・Instructions/Command の各欄を埋める形式）。**1.0 でこのフォームは会話フローに置き換えられ、
`+` を押すとチャットにプロンプトが事前入力される形になりました。**

コマンドパレットの `Kiro: Open Kiro Hook UI` も 0.x のフォーム UI を開くためのものでした。

> 出典: [IDE 0.x reference](https://kiro.dev/docs/ide/0x-reference/) の
> 「Hook creation UI (**removed in 1.0**)」節。0.x から上げた方は操作が変わった点に注意してください。

---

## 5. フックの管理

Kiro パネルの **Agent Hooks** セクションから操作します。

| 操作 | 方法 |
|------|------|
| **有効・無効の切り替え**（削除せず） | Agent Hooks パネルでフックの隣の**目のアイコン**をクリック／フックを選んで右上の **Hook Enabled** スイッチ |
| **編集** | パネルでフックを選び、トリガー・ファイルパターン・指示・説明などを変更する。**更新は即座に反映される** |
| **削除** | フックを選び、下部の **Delete Hook** → **delete**。**この操作は取り消せません** |
| **legacy manual フックの実行** | IDE 0.x で作った manual フック（`userTriggered`）は **legacy ラベル付き**で Agent Hooks パネルに残ります。**有効なものは**、パネルでフック名の隣の **`▷`（Quick run）**、またはフックを選んで右上の **Start Hook** で実行できます（公式 [Hook management](https://kiro.dev/docs/hooks/management/) の「Run legacy manual hooks」）。**IDE では manual トリガーのフックを新規作成できません。** 新しいオンデマンドの作業には manual ステアリングファイルを使います（冒頭の注記） |

> JSON ファイルの `enabled` を `false` にしても同じことができます（[04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md#5-フック--kirohooksjson)）。

---

## 6. スコープ（ワークスペースとグローバル）

| スコープ | 場所 | 適用範囲 |
|---------|------|---------|
| **ワークスペース** | `.kiro/hooks/*.json` | そのプロジェクトのみ。**バージョン管理でチーム共有できる** |
| **グローバル** | `~/.kiro/hooks/*.json` | **すべてのワークスペース** |

> **グローバルフックは 1.0.182（2026-07-20）で追加されました。** フォーマットやリントのような
> **プロジェクト横断の自動化**に使えます。
>
> 公式 [Hooks](https://kiro.dev/docs/hooks/) ページ（2026-10-10）の「File naming and location」は、グローバルの場所を「Global location (CLI V3): `~/.kiro/hooks/`」と記載しています。IDE のグローバルフックについては、このページに記述がありません。本ページの IDE のグローバルフックの記述は、1.0.182 の changelog が根拠です。

マルチルートワークスペースでは、各ルートフォルダの `.kiro` からフックが集められ、**Agent Hooks** に統合表示されます（[04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md#11-マルチルートワークスペースでの扱い)）。

---

## 7. 用途の例（公式のユースケースから）

| トリガー | 用途 |
|---------|------|
| `UserPromptSubmit` | プロンプトに関連する**追加のコンテキストをエージェントに渡す**／内容に応じて**特定のプロンプトをブロックする**／全プロンプトを中央に記録する |
| `Stop` | **コードをコンパイルして失敗をエージェントに報告する**／エージェントが生成したコードを整形・レビューする／変更をレビューして追加の指示を出す |
| `PreToolUse` | **特定のツール呼び出しをブロックする**／ツール呼び出し前にエージェントへ追加の指示を出す |
| `PostToolUse` | **監査のためにツール呼び出しを記録する**／write 系の呼び出し後にファイルを整形・レビューする |
| `PostFileCreate` | 新しいコンポーネントの**ボイラープレートを生成する**／新規ファイルに**ライセンスヘッダを付ける**／実装ファイル作成時にテストファイルを用意する |
| `PostFileSave` | **リントと整形を走らせる**／関連ファイルを更新する／ドキュメントを生成する／変更されたファイルのテストを走らせる |
| `PostFileDelete` | 関連ファイルを片付ける／他ファイルの import 参照を更新する |
| `PreTaskExec` | タスク実行前に**セットアップスクリプトや環境準備**を走らせる／**前提条件が満たされているか検証する**／タスク開始を記録する |
| `PostTaskExec` | **タスク完了後にテストを走らせて正しさを検証する**／変更ファイルにリント・整形をかける／完了分のドキュメントを生成する／外部システムに完了を通知する |
| Pre Compaction（§2.2） | 古い履歴が要約される前に**作業のスナップショットを保存する**／Kiro の外で管理しているタスクが未完了のうちは **compaction を断る** |
| Post Compaction（§2.2） | compaction の後に**タスク固有の指針を戻す**／要約を**保管してレビューできるようにする**／長いセッションをいつ compaction したか、要約が何を残したかを記録する |

---

## 8. 制約と注意点

| # | 注意点 |
|---|-------|
| 1 | **サブエージェント内ではフックは発火しません**（[02_chat.md](02_chat.md#subagent-capabilities)） |
| 2 | **`.kiro/hooks/**` への書き込みは、エージェントに対して常に確認が求められます**（Kiro スコープの不変条件・上書き不可。[04_reference/03_permissions.md](../04_reference/03_permissions.md#71-kiro-スコープの不変条件上書き不可)） |
| 3 | **Agent Prompt アクションはクレジットを消費します。** 高頻度のトリガー（`PostFileSave` など）に付けると消費が増えます |
| 4 | **`timeout` は agent アクションでは無視されます**（command アクションのみ有効） |
| 5 | **v1 JSON に manual トリガーはありません。** IDE 0.x で作った manual フックは legacy として残り、有効なものは実行できますが、新規には作れません。新しいオンデマンドの作業は manual ステアリングファイルで行います（[06_steering.md](06_steering.md)） |
| 6 | **`~/.kiro/hooks/` への書き込みも常に確認が求められます**（公式 Permissions ページの 2026-10-20 更新版では、ワークスペースの `.kiro` と `~/.kiro` の両方の `hooks` ディレクトリが対象） |
| 7 | **1.7.25 の変更**（[1.7.25](../02_update/01_changelog.md#v1-7-25) の changelog の記述。公式 Hook types ページに該当の記述は見つからない）: ① ホームフォルダーがワークスペースで、シンボリックリンクを通して届くとき、`~/.kiro/hooks` のフックが2回実行されなくなった。② **Restricted Mode** ではフックを実行しない。そこでフックを実行しようとすると、ワークスペースを信頼するよう求めるメッセージが出る |
| 8 | **1.7.76 で、Hook エディタでフックを保存するとき、フォームに表示されない設定（確認のプロンプトやコマンドのタイムアウトなど）が残る**ようになりました（[1.7.76](../02_update/01_changelog.md#v1-7-76) の changelog の記述） |
| 9 | **1.7.76 で、自分で書いたサブエージェントが、ツールの呼び出しで、そのエージェントのプロファイルのフックを実行する**ようになりました。呼び出したエージェントのフックではありません。上の 1 の「発火しません」は、この場合を除きます（[1.7.76](../02_update/01_changelog.md#v1-7-76) の changelog の記述。公式 Hook types ページに、この点の記述は見つからない） |

### 8.1 1.1 での信頼性の改善

| 内容 |
|------|
| **プロセスがすぐに終了しても、フックの出力が保持される** |
| **正当なフックの出力が、プロンプトインジェクションと誤認されずに受け付けられる** |
| **`SessionStart` フックのコンテキストが、すべてのターンで一貫して使えるようになった** |
| **`UserPromptSubmit` フックが、ユーザーのメッセージ・フックの指示・環境コンテキストを重複してモデルに送る問題**が修正された |

### 8.2 1.2.56 での改善

| 内容 |
|------|
| **`PreToolUse`・`PostToolUse` のフックで、カテゴリとセレクタによるツールのグループ指定ができる**（§2.1） |
| **`UserPromptSubmit` フックとクライアント側で実行されるコマンドフックの出力が、セッションの再読み込み後にモデルのコンテキストから落ちる問題**が修正された |

---

## 関連ドキュメント

- [06_steering.md](06_steering.md) - manual トリガーの新規作成の代わりになるスラッシュコマンド
- [01_specs.md](01_specs.md) - `PreTaskExec` / `PostTaskExec` が対象にする spec タスク
- [03_permissions.md](03_permissions.md) - フック実行と権限の関係
- [04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md) - v1 JSON の全フィールド
- [02_update/03_migration-to-1.0.md](../02_update/03_migration-to-1.0.md) - `.hook` からの移行手順
