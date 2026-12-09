# Cloud Sessions（クラウドサンドボックスで動くセッション）

**ローカルマシンではなく管理されたクラウドサンドボックスでエージェントを実行し、IDE・CLI・Web・Mobile のどこからでも同じセッションを継続できる仕組みです。1.0.293 で導入されました。**

- **一次情報**: [Cloud sessions](https://kiro.dev/docs/cloud-sessions/)（公式ページ更新日: 2026-11-20）・[Open Cloud Sessions in the IDE](https://kiro.dev/docs/ide/remote-development/cloud-sessions/)（公式ページ更新日: 2026-11-20。§4.4）・[Configuration Sync](https://kiro.dev/docs/web/cloud-configuration/)（公式ページ更新日: 2026-10-21）
- **導入バージョン**: **1.0.293**（2026-08-11）
- **位置づけ**: 1.0.293 の changelog は**プレビュー**として導入したと説明しています。現行の公式 Cloud sessions ページ（2026-11-20）には、この機能を「プレビュー」と位置づける記述がありません。現在の位置づけは、公式の記述からは確認できません（未確認）
- **Kiro CLI 版の対応ページ**: 共通仕様。CLI からの作成・接続には **Kiro CLI 2.17 以降**が必要（[`docs/cloud-sessions/`](https://kiro.dev/docs/cloud-sessions/) が正。CLI 固有の個別ページはない）

> IDE からの作成・接続には **Kiro IDE 1.0.293 以降**が必要です（公式 Cloud sessions ページ）。**Kiro のプロファイルが Europe (Frankfurt) の場合は、Kiro IDE 1.4.215 以降**が必要です（Kiro CLI は 3.4.0 以降。[1.4.215](../02_update/01_changelog.md#v1-4-215)）。

> **これは何か**: **セッションを実行する場所を、自分のマシンからクラウドのサンドボックスに移します。** セッションは特定のアプリではなく Kiro アカウントに属します。
> ブラウザでセッションを始めて長いタスクを渡し、ノートパソコンを閉じても、後でスマートフォン・ターミナル・IDE から様子を確認できます。
> **接続の有無にかかわらず、サンドボックス内でエージェントは動作し続けます。**

---

## 1. Kiro Web・Mobile を支える実行環境

**Cloud Sessions は [Kiro Web](https://kiro.dev/docs/web/) と Mobile の背後にある実行環境そのものです。** IDE と CLI も同じセッションを作成・接続できます。すべてのサーフェスが同じプロトコルで同じエージェントハーネスと通信するため、Cloud Session は他の Kiro セッションと同じように振る舞います（同じ steering・同じ permissions・同じツール）。**唯一の違いは、作業が実行される場所です。**

---

## 2. 動作の仕組み

Cloud Session を作成すると、Kiro は分離されたサンドボックスを準備し、IDE・CLI でローカルに動くのと同じエージェントハーネスを起動します。

| 項目 | 内容 |
|------|------|
| リポジトリの取得 | リポジトリを紐づけると、**サーバー側で**接続済みのソースプロバイダ経由でクローンされる。**ローカルの作業コピーはアップロードされない** |
| 実行場所 | エージェントはサンドボックス内でファイルの読み取り・編集・ビルド・シェルコマンドの実行を行う |
| 結果の返却 | ソースプロバイダ経由（通常はプルリクエスト）または会話内で直接返される |

**セッション自体は、クライアントとは別の「クラウドセッションストア」に存在します:**

| 特性 | 内容 |
|------|------|
| **クライアントは着脱可能** | Web・Mobile・IDE・CLI はすべて同じセッションを映すビュー。クライアントの切断はエージェントを止めない。実行中のタスクは動き続ける |
| **状態はマシンをまたいで残る** | 会話履歴・紐づけたリポジトリ・サンドボックスのファイル状態はクラウドに保持される。どのサーフェスから再接続しても、トランスクリプトは中断箇所から再生される |
| **承認はユーザーを待つ** | 誰も接続していない間にエージェントが権限を必要とした場合、リクエストは保留され、次に接続したクライアントに提示される |
| **Workflows は親セッションの中で動ける** | 宣言的な[ワークフロー](https://kiro.dev/docs/workflows/)は、独自の入れ子のステップセッションと永続的なグラフを持ち、クラウドの親の会話は利用できる状態のまま。進捗と結果は親セッションに返る（[02_chat.md §13](02_chat.md#13-workflows124-で追加)） |

サンドボックス自体（ネットワークアクセス・環境変数・環境設定）の詳細は公式 [Sandbox](https://kiro.dev/docs/web/sandbox/) ドキュメントを参照してください。

---

## 3. 前提条件

| # | 条件 |
|---|------|
| 1 | **Pro・Pro+・Pro Max・Power** のいずれかのサブスクリプション。Cloud Sessions は既存のクレジットの仕組みを使い、クラウドの計算に別の料金はかからない |
| 2 | リポジトリで作業する場合は、接続済みの GitHub または GitLab アカウント |
| 3 | **AWS IAM Identity Center 組織の場合**: 管理者が Kiro の設定先 AWS アカウントの **Settings > Kiro Settings** で **Cloud Sessions** を有効化する必要がある。Cloud Sessions は Kiro のプロファイルの AWS リージョンで実行される。**US East (N. Virginia) `us-east-1`** または **Europe (Frankfurt) `eu-central-1`**（Frankfurt は 1.4.215 以降の IDE。[1.4.215](../02_update/01_changelog.md#v1-4-215)。本サイトの 1.4.178 対応版までの本ページは、`us-east-1` でのみ実行されると書いていた）。モデルがリクエストをどこで処理するかは、モデルによって決まる（公式 [Cloud sessions](https://kiro.dev/docs/cloud-sessions/) の Prerequisites と Inference endpoint regions） |
| 4 | **外部 ID プロバイダ（IdP）として Okta または Microsoft Entra ID を使う組織の場合**: 管理者が Cloud Sessions を有効にし、既存の Kiro OIDC アプリケーションに `https://app.kiro.dev/signin/oauth` を追加する必要がある。ユーザーが `eu-central-1.app.kiro.dev` に直接サインインする場合は、`https://eu-central-1.app.kiro.dev/signin/oauth` も追加する。手順は公式の [Okta のリダイレクト URI の設定](https://kiro.dev/docs/enterprise/identity-provider/okta/#create-new-app-integration)と [Microsoft Entra ID のリダイレクト URI の設定](https://kiro.dev/docs/enterprise/identity-provider/microsoft-entra/#add-a-redirect-uri)を参照 |

**利用の上限**: 同時に実行できる Cloud Session は**最大 10 個**です（公式）。

---

## 4. IDE での使い方

**IDE では、Cloud Sessions は [Agent Focus Mode](09_agent-focus-mode.md) の中にあります。** IDE 右上から Agent Focus を開くと、セッションレールにローカルのプロジェクトと並んで **Cloud Sessions** セクションが表示されます。このセクションは、アカウントで Cloud Sessions が利用可能な場合に現れます。

### 4.1 Cloud Session を開始する

| 順 | 操作 |
|----|------|
| 1 | Cloud Sessions セクションのヘッダーで **＋**（**New Cloud Session**）を選ぶ。これはドラフトを開くだけで、まだクラウドには何も作成されない |
| 2 | 任意で、コンポーザー下部の **Select repos** から接続済みのソースプロバイダのリポジトリを1つ以上紐づける。選んだリポジトリは削除可能なピルとして表示される |
| 3 | モデル・エージェントまたはワークフロー・自律レベルを選ぶ。Cloud Sessions では **Autopilot** と **Autonomous** が選べる（Autonomous を選ぶとモードとモデルの選択もエージェントに委ねられる） |
| 4 | 最初のプロンプトを入力して送信する。Kiro がサンドボックスを準備し、選んだリポジトリをクローンしてプロンプトを送る。セットアップ中はコンポーザーがロックされる |

セッション開始後、紐づけたリポジトリはチャット入力の下に表示され続けます。**リポジトリは作成時に選ぶ**ため、別のリポジトリで作業したい場合は新しい Cloud Session を開始します。

**VPC の接続の詳細（1.4.236 以降）**: Cloud Session のサンドボックスが VPC 接続で動いているとき、コンポーザーの横に、地球儀のアイコンの **VPC configuration** ボタンが表示されます。カーソルを合わせると、接続の名前・VPC ID・リージョン・接続 ID が見えます。この情報は読み取り専用です。管理者は Cloud Session を VPC に接続し、プロファイル全体の既定を Controls で設定できます（公式 Cloud sessions ページ・[1.4.236](../02_update/01_changelog.md#v1-4-236)）。

> **1.6.42・1.7.2 の修正**（changelog の記述）: 1.6.42 で、cloud session と cloud configuration は、HTTPS の Kiro のアドレスにだけ接続するようになりました（[1.6.42](../02_update/01_changelog.md#v1-6-42)）。1.7.2 で、VPC に接続した cloud session のターミナルが、シェルのプロファイルが遅いときや終了したときも、プライベートなホストに届き続けるようになりました（[1.7.2](../02_update/01_changelog.md#v1-7-2)）。公式 Cloud sessions ページ（2026-11-20 更新）には、この2点の記述がありません。

### 4.2 Cloud Session の管理

セッションのコンテキストメニューから:

| 操作 | 内容 |
|------|------|
| **Pin Session** | セクションの先頭に固定する |
| **Open in Kiro Web** | ブラウザで同じセッションを継続する |
| **Open in IDE**（1.5.11 以降） | セッションを、新しい Kiro ウィンドウで、ファイル・ターミナル・チャットとともに開く（[§4.4](#44-cloud-session-を-ide-のウィンドウで開く1511-で追加)） |
| **Open with Kiro CLI** | ターミナルから接続する（**Kiro CLI 2.17 以降**が必要。Frankfurt のプロファイルは **3.4.0 以降**。公式 Cloud sessions ページ） |
| **Delete Session** | セッションとそのサンドボックスを完全に削除する |

### 4.3 ローカルセッションと違う点（重要）

セッションのファイルはワークスペースではなくサンドボックスにあるため、**ローカルファイルを操作する機能は Cloud Session では使えません**:

| 使えない機能 |
|------------|
| エディタでのファイル・差分表示 |
| チェックポイントと巻き戻し |
| `#File`・`#Folder`・`#Terminal`・`#Problems` のコンテキストピッカー |
| フック設定へのリンク |
| クリック可能な spec タスクのアクション |

プロンプトへの添付（画像・文書）は使えます（内容はセッションに送信されます）。**Cloud Session のリネームと Supervised モードはまだ利用できません。**

> **Effort（1.2.37）**: モデルパネルの Effort は、適用されない Agent Focus のドラフトとクラウドセッションでは**表示されません**（[1.2.37](../02_update/01_changelog.md#v1-2-37)・[04_reference/05_models.md](../04_reference/05_models.md)）。現行の公式 Cloud sessions ページ（2026-11-20）には、Effort についての記述がありません。

### 4.4 Cloud Session を IDE のウィンドウで開く（1.5.11 で追加）

**1.5.11 以降、Cloud Session を、Kiro IDE の別ウィンドウにリモートのワークスペースとして開けます。** ファイルツリー・エディタ・ターミナル・Kiro のチャットが、Cloud Session のクラウド環境と、すでにある会話につながります。Kiro が管理する計算環境を使いたいときの道です。自分で管理する Linux ホストやコンテナを使うときは、[リモート開発（SSH・Dev Containers）](10_editor.md#10-リモート開発1511-で追加)を使います（公式 [Open Cloud Sessions in the IDE](https://kiro.dev/docs/ide/remote-development/cloud-sessions/)・[1.5.11](../02_update/01_changelog.md#v1-5-11)）。

| 項目 | 内容（公式） |
|------|------------|
| 前提 | Cloud Sessions を使える Kiro のプランとアカウント・そのアカウントでサインインした Kiro IDE・既存の Cloud Session（または作成できること）。**SSH ホスト・SSH キー・ローカルのコンテナエンジンは要らない** |

| 順 | 操作（公式） |
|----|------------|
| 1 | Kiro IDE で **Agent Focus** を開く |
| 2 | **Cloud Sessions** の下で、既存のセッションを選ぶ。セッションを作って最初のプロンプトを送ってもよい |
| 3 | セッションのアクションのメニューを開く |
| 4 | **Open in IDE** を選ぶ |
| 5 | Kiro が別のリモートウィンドウを開くのを待つ |

- Kiro はエディタを Cloud Session のワークスペースにつなぎ、そのウィンドウの Kiro チャットは、セッションにすでにある会話に接続する
- **確かめる**: 統合ターミナルで `hostname` と `pwd` を実行し、クラウド環境で動いていることを見る。プロジェクトのファイルを開いて変更し、Kiro に同じファイルを読ませる
- **閉じても戻れる**: リモートの IDE ウィンドウを閉じても、Cloud Session は止まらず、エージェントはクラウド環境で作業を続ける。Agent Focus の **Cloud Sessions** で同じセッションを探し、もう一度 **Open in IDE** を選ぶ。開き直しても、別の Cloud Session は作られない
- **信頼の境界**: Cloud Session のファイルとコマンドは、Kiro が管理するサンドボックスで動く。プロンプト・添付・関係するコードのコンテキストは Kiro のサービスに送られ、接続したリポジトリは、接続したソースプロバイダ経由でクラウド環境に clone される

> [§4.3](#43-ローカルセッションと違う点重要) の「使えない機能」は、Agent Focus の Cloud Session のチャットの制限です。**Open in IDE** のウィンドウがそれらをどう扱うかは、公式の機能ページに記述が見つからないため、未確認です。

---

## 5. 実行される場所（ローカル vs サンドボックス）

| 項目 | ローカルマシン | クラウドサンドボックス |
|------|--------------|---------------------|
| プロンプトと添付ファイル | ここで作成 | セッションに送信される（添付の内容はアップロードされる） |
| リポジトリのコード | **アップロードされない** | ソースプロバイダ連携経由でサーバー側でクローン |
| エージェントのファイル読み書き | — | サンドボックス内で実行 |
| シェルコマンドとビルド | — | サンドボックス内で実行 |
| プロジェクト設定（リポジトリ内の `.kiro/`） | — | リポジトリのクローンとともに届く |
| 個人設定（`~/.kiro/`） | ローカルに留まる | **自動適用されない**（§6 参照） |

---

## 6. クラウドでの設定

設定は他の場所と同じ[スコープ](../04_reference/01_kiro-directory.md)に従いますが、次の点に注意してください。

> **Cloud Session と「個人の Cloud configuration」は別のものです。** どちらもアカウントに紐づく仕組みですが、**Cloud Session は「エージェントがどこで動くか」**を決め、**個人の Cloud configuration は「アカウントレベルのどの設定を各サーフェスで使えるようにするか」**を決めます。

| 種別 | 挙動 |
|------|------|
| **プロジェクト設定** | リポジトリ内の `.kiro/` にコミットされた steering・spec・カスタムエージェント・フック・MCP サーバは、サンドボックスがリポジトリをクローンするため**自動的に適用される** |
| **個人設定** | `~/.kiro/` ディレクトリはローカルに留まり、Cloud Session には**自動適用されない**。個人の設定を持ち込むには、Kiro Web の **Agent Config > Cloud Config** でアップロードする。クラウド側の写しは機能ごとの設定ページで管理し、アカウントに紐づく Powers は **Agent Config > Powers & MCP** で扱う（対応フォルダとアップロード手順は公式の [Configuration Sync](https://kiro.dev/docs/web/cloud-configuration/) を参照） |
| **サンドボックス環境** | インターネットアクセス・環境変数・セットアップコマンドは Sandbox ドキュメントで扱う |

### 6.1 IDE の各面に現れるクラウドの個人設定（1.0.437）

**Kiro IDE 1.0.437 以降**では、アカウントで Cloud configuration が有効で、**かつクラウド管理の項目が実際に供給されている**場合、個人の **Steering・カスタムエージェント・Skills・Powers・フック**を、それぞれ通常の IDE の画面から利用できます。

| 挙動 | 内容 |
|------|------|
| **クラウドインジケータ** | Kiro Web で管理されている項目にはクラウドを示すインジケータが付く |
| **読み取り専用プレビュー** | クラウドの Steering・Skills・フックは読み取り専用のプレビューとして開き、**Edit in web** アクションで Kiro Web 側の編集に移る。**IDE 側では編集しない** |
| **Agent Focus** | [Agent Focus](09_agent-focus-mode.md) の**設定**でも、同じクラウドの出所と Kiro Web での管理リンクが表示される |
| **クラウド項目が無い場合** | Cloud configuration が有効でも、アカウントがクラウド項目を供給していなければ、インジケータも管理操作も現れず、IDE の各面は変わらない |

また、Configuration Sync のページで **Apply your cloud configuration to local sessions** を有効にすると、**新しく開始したローカルセッション**でもクラウドの Steering・カスタムエージェント・Skills・Powers・フックが読み込まれます。このトグルは**ローカルの `.kiro` ディレクトリに書き込まず、既存のローカルファイルを置き換えません**（公式はこの適用先を IDE と CLI の両方として説明しています）。

### 6.2 MCP サーバーの扱い（4つのスコープ）

MCP サーバーは他の設定と扱いが異なります。**「Cloud configuration は MCP サーバーを扱わない」わけではなく、行き先が別**です。

| スコープ | MCP サーバーの扱い |
|---------|-----------------|
| **IDE の個人 Cloud configuration** | **単独の MCP サーバは含まれない**。IDE のクラウド個人設定の面には現れない |
| **Configuration Sync でアップロードした `settings/mcp.json`** | **Kiro Web サンドボックスの MCP サーバー設定**に送られる。IDE のクラウド管理 MCP サーバーになるわけではない |
| **Power に束ねられた MCP 構成** | その [Power](11_powers.md) に付随し、**Power が有効になったときに使える**。単独の同期 MCP サーバではない |
| **プロジェクトの `.kiro/settings/mcp.json`** | プロジェクト設定のままリポジトリとともに移動する |

> 1.0.437 では、個人の Cloud configuration に MCP サーバーが含まれないにもかかわらず、Agent Focus が **MCP Servers** タブに Cloud configuration の通知を表示していた問題が修正されました。

### 6.3 Configuration Sync でアップロードできるフォルダ

公式 [Configuration Sync](https://kiro.dev/docs/web/cloud-configuration/)（2026-10-21）によると、Kiro Web の **Agent Config > Cloud Config** で、ローカルの `.kiro` ディレクトリの最上位のフォルダを**1回に1つ**アップロードできます。対応するフォルダは次の7つです。

| フォルダ | アップロードされるもの | クラウド側の写しの管理先 |
|---------|------------------|-------------------|
| `steering/` | Markdown の Steering ファイル | **Agent Config > Steering** |
| `agents/` | カスタムエージェントの定義と補助ファイル | **Agent Config > Agents** |
| `hooks/` | フックの定義ファイル | **Agent Config > Hooks** |
| `skills/` | `SKILL.md` と補助のテキストファイル | **Agent Config > Skills** |
| `powers/` | インストール済みの Power | **Agent Config > Powers & MCP** |
| `settings/` | `mcp.json` の MCP サーバー | **Agent Config > Powers & MCP**（MCP サーバー設定） |
| `workflows/` | `.workflow.json`・`.workflow.yaml`・`.workflow.yml` のレシピ | **Agent Config > Workflows** |

`.kiro` の最上位にあるそれ以外（セッション状態・キャッシュ・実行時のフォルダなど）は拒否されます。アップロードは**ローカルからクラウドへの一方向**で、Kiro Web の設定で行った変更はマシンに書き戻されません。

> **画面名の変化**: 本サイトのこれまでの記述は、アップロードの画面を **Settings > Sync**、Powers の管理画面を **Settings > Powers** と書いていました。現行の公式 Cloud sessions ページ（2026-11-20）と Configuration Sync ページ（2026-10-21）は、**Agent Config > Cloud Config**・**Agent Config > Powers & MCP** と書いています。本サイトは現行の公式の表記に従います。

---

## 7. サーフェス間の移動

**Cloud Session は1つのセッションであり、どのアプリで見るかが違うだけです。**

| 移動元 | 移動先 | 方法 |
|-------|-------|------|
| Web / Mobile | CLI | `kiro-cli --resume-id <session-id>` |
| IDE（Agent Focus） | Web | セッションメニューの **Open in Kiro Web** |
| IDE（Agent Focus） | CLI | セッションメニューの **Open with Kiro CLI** |
| IDE（Agent Focus） | IDE の別ウィンドウ | セッションメニューの **Open in IDE**（1.5.11 以降。公式 Open Cloud Sessions in the IDE） |
| CLI | Web | `app.kiro.dev` でセッションを開く |
| いずれか | Mobile | Mobile アプリのセッション一覧に表示される |

---

## 8. 現在の制限事項

| # | 制限（公式 Cloud sessions ページ・2026-11-20） |
|---|------|
| 1 | **同時実行数の上限**: 並列に実行できる Cloud Session は最大 10 個 |
| 2 | **Supervised モード不可**: Cloud Session は Autopilot または Autonomous でのみ動作し、変更ごとの承認はできない |
| 3 | **リネーム不可**: IDE・CLI からリネームできない |
| 4 | **サーフェスごとの機能差**: 各サーフェスで使えないコマンド・機能があり、この差はサーフェスとリリースによって異なることがある |
| 5 | **リポジトリの組み合わせは作成時に決まる**（IDE のタブの記述）: 別のリポジトリで作業するには新しい Cloud Session を開始する |

> **サーフェスごとの記述の違い**（公式 Cloud sessions ページ・2026-11-20）: CLI タブには、起動後に `/repo` で複数選択のリポジトリピッカーを開く、または `/repo owner/repository` のようにリポジトリを名前で指定してリポジトリを追加できる記述があります（Attach repositories after startup）。IDE タブの記述は「リポジトリは作成時に選ぶ」で、起動後の追加手順は書かれていません。
>
> ブランチについては、Web タブに GitHub／GitLab のリポジトリごとのブランチセレクタ（既定ブランチ以外を clone する）の記述があります。IDE タブにはリポジトリ紐づけ時にブランチを選ぶ操作の記述がなく、本サイトのこれまでの記述にあった「セッション開始後にエージェントへチェックアウト・作成を依頼する」も現行の公式ページに記述がありません。IDE でのブランチ選択が現在もそのとおりかは未確認です。

---

## 9. 対応状況（公式の Capability 表）

| Capability | IDE | CLI | Web | Mobile |
|-----------|-----|-----|-----|--------|
| Create a cloud session | ✓ | ✓ | ✓ | ✓ |
| Resume and steer an existing cloud session | ✓ | ✓ | ✓ | ✓ |
| Autonomous mode | ✓ | ✓ | ✓ | ✓ |
| Declarative workflows | ✓ | ✓ | ✓ | —（2026-11-20 の公式ページ。本サイトの 1.4.178 対応版までの本ページは Not documented と書いていた） |
| Scheduled tasks | — | — | ✓ | — |

---

## 関連リンク

- [公式ドキュメント](https://kiro.dev/docs/cloud-sessions/)
- [09_agent-focus-mode.md](09_agent-focus-mode.md) - IDE での Cloud Sessions の表示場所
- [11_powers.md](11_powers.md) - 同時期に導入された新機能
- [02_chat.md](02_chat.md) - チェックポイント・サブエージェントなどローカルセッションの機能

---

**最終更新**: 2026-09-13
**対象バージョン**: Kiro IDE 1.0.293+（§6.1・§6.2 のクラウド個人設定は 1.0.437 以降）
