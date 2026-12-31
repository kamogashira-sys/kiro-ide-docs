# MCP（Model Context Protocol）

**外部のサーバに接続して、ツール・プロンプト・リソースを Kiro に追加する仕組みです。**

- **一次情報**: [MCP](https://kiro.dev/docs/mcp/)（公式ページ更新日: 2026-11-27。§1.3 のインストールリンクと §8 の 6 は、この更新版で確認。ほかの節は 2026-10-02 の版で確認）・[Tool Search](https://kiro.dev/docs/mcp/tool-search/)（公式ページ更新日: 2026-10-15）・[Local command sandbox](https://kiro.dev/docs/sandbox/)（公式ページ更新日: 2026-10-15）・[Configuration](https://kiro.dev/docs/mcp/configuration/)（公式ページ更新日: 2026-12-25。§2.4 のスコープ（IDE が要求するスコープと Microsoft Entra ID の背後のサーバ）と §2.11 のツール呼び出しの上限は、この更新版で確認。§2.4 の `oauth.clientSecret`、§2.9 のクライアントシークレット、§2.10 のサーバの宣言ごとのサインイン、§2.7 の IDE で入力したシークレットの行は、2026-12-09 の版で確認。§2.4 の `oauth.redirectUri`・`oauth.oauthScopes`・`oauth.mode`・セッション中のトークン期限切れ、§2.7 のほかの行・§2.8 は、2026-11-27 の版で確認）・[Tools](https://kiro.dev/docs/mcp/usage/)・[Best practices（security）](https://kiro.dev/docs/mcp/security/)
- **設定ファイル**: [04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md#8-mcp-サーバ定義--kirosettingsmcpjson)

> **これは何か**: MCP は Kiro が外部サーバと通信して、専門的なツール・プロンプト・リソースにアクセスするためのプロトコルです。
> 公式の例: **AWS Documentation MCP サーバ**は、AWS のドキュメントを Kiro 内で検索・読み取り・推薦するツールを提供します。

**MCP でできること（公式）**:

- 専門的な知識ベースとドキュメントにアクセスする
- 外部のサービスや API と統合する
- ドメイン固有のツールで Kiro の能力を拡張する
- **サーバが提供するプロンプトテンプレートとリソーステンプレート**を、チャットの `#` メンション経由で使う
- **サーバの elicitation 要求に応答する**（ツール実行中に追加の入力が必要になったとき）
- 自分のワークフロー向けのカスタムツールを作る

---

## 1. 使い始める

### 1.1 前提

| # | 条件 |
|---|------|
| 1 | 最新版の Kiro がインストールされている |
| 2 | 使いたい MCP サーバごとの前提条件（各サーバのドキュメントに記載） |

### 1.2 MCP を有効化する

設定ファイルを作ったあと、次の操作が必要です。

| 順 | 操作 |
|----|------|
| 1 | 設定を開く（`Cmd+,` / `Ctrl+,`） |
| 2 | **"MCP"** を検索する |
| 3 | **MCP サポートの設定を有効にする** |

### 1.3 インストールリンクから追加する（1.5.49 で追加）

サーバのディレクトリや Web サイトには、`kiro://` の URL スキームを使う、ワンクリックのインストールリンクを出すものがあります。**リンクを開いても、すぐには設定が変わりません。** 設定に何かを書き込む前に、Kiro が確認ダイアログを表示します（公式 [MCP](https://kiro.dev/docs/mcp/#installing-from-an-install-link)・[1.5.49](../02_update/01_changelog.md#v1-5-49)）。

| 項目 | 内容（公式） |
|------|------------|
| ローカルサーバのダイアログ | 実行されるコマンド・その引数・環境変数とその**値**・作業ディレクトリを一覧する |
| リモートサーバのダイアログ | URL と、ヘッダーの**名前**を一覧する |
| 設定の全体が収まるとき（1.5.49 以降） | **Install** を選ぶ |
| 設定が長すぎてダイアログに収まらない、またはヘッダーの値を持つとき（1.5.49 以降） | ダイアログには **Review Full Config** だけが出る。これを選ぶと、すべての値を省略せずに示す、読み取り専用のエディタが開く。値には API キーやトークンが含まれることがあるので、ほかの人から画面が見えない場所で確認する。そこから追加するには、エディタのツールバーの **Install MCP Server** を選んで確認する |
| やめるとき | どの段階でも **Cancel** を選べば、設定は変わらない |

> ⚠ 公式の **Warning** は、**信頼できる提供元の MCP サーバだけをインストールする**よう求めています（公式の Security best practices を参照するよう案内）。

> **1.6.32・1.6.42 のインストールリンクの修正**（changelog の記述）: 1.6.32 で、設定が正しい JSON オブジェクトではないインストールリンクを、Kiro が拒否するようになりました（[1.6.32](../02_update/01_changelog.md#v1-6-32)）。1.6.42 で、確認するには大きすぎる設定を持つインストールリンクも拒否するようになりました（[1.6.42](../02_update/01_changelog.md#v1-6-42)）。公式 MCP ページ（2026-11-27 更新）には、この2点の記述がありません。

> **1.7.25 のインストールリンクの修正**（changelog の記述）: 設定に `&`（シェルの `&&` など）を含む MCP のインストールリンクが、無効な JSON として失敗せず、インストールされるようになりました。VS Code の MCP 形式のリンク（`kiro:mcp/install` など）は、Kiro が起動しない設定にサーバを保存しなくなり、Kiro は無視します。`kiro://kiro.mcp/add` のリンクは、これまでどおりサーバをインストールします。ファイル名・MCP サーバ・`kiro://` のリンクに由来する、通知とエラーメッセージの中の文字列は、クリックできるコマンドのリンクにならなくなりました（[1.7.25](../02_update/01_changelog.md#v1-7-25)。公式の機能ページに該当の記述は見つからない）。

---

## 2. 設定ファイル

### 2.1 置き場所

| 階層 | 場所 | 適用範囲 |
|------|------|---------|
| **ワークスペース** | `.kiro/settings/mcp.json` | 現在のワークスペースのみ |
| **ユーザー** | `~/.kiro/settings/mcp.json` | すべてのワークスペース |

> **両方が存在する場合、設定はマージされ、ワークスペース側が優先されます。**

**作り方**:

| 方法 | 操作 |
|------|------|
| **コマンドパレット** | `Cmd+Shift+P` / `Ctrl+Shift+P` → **Kiro: Open workspace MCP config (JSON)** または **Kiro: Open user MCP config (JSON)** |
| **Kiro パネル** | **Open MCP Config** アイコンを選ぶ |

### 2.2 形式

```json
{
  "mcpServers": {
    "local-server-name": {
      "command": "command-to-run-server",
      "args": ["arg1", "arg2"],
      "env": {
        "ENV_VAR1": "hard-coded-variable",
        "ENV_VAR2": "${EXPANDED_VARIABLE}"
      },
      "disabled": false,
      "autoApprove": ["tool_name1", "tool_name2"],
      "disabledTools": ["tool_name3"]
    },
    "remote-server-name": {
      "url": "https://endpoint.to.connect.to",
      "headers": {
        "HEADER1": "value1",
        "HEADER2": "value2"
      },
      "oauth": {
        "clientId": "your-app-client-id"
      },
      "oauthScopes": ["scope1", "scope2"],
      "disabled": false,
      "autoApprove": ["tool_name1", "tool_name2"],
      "disabledTools": ["tool_name3"]
    }
  }
}
```

### 2.3 ローカルサーバのプロパティ

| プロパティ | 型 | 必須 | 内容 |
|-----------|----|-----|------|
| **`command`** | String | **必須** | MCP サーバを起動するコマンド |
| **`args`** | Array | **必須** | コマンドに渡す引数 |
| `env` | Object | 任意 | サーバプロセスの環境変数 |
| `disabled` | Boolean | 任意 | サーバを無効にするか（既定 `false`） |
| **`autoApprove`** | Array | 任意 | **確認なしで自動承認するツール名**（`"*"` で全ツール） |
| **`disabledTools`** | Array | 任意 | **エージェント呼び出し時に除外するツール名** |

### 2.4 リモートサーバのプロパティ

| プロパティ | 型 | 必須 | 内容 |
|-----------|----|-----|------|
| **`url`** | String | **必須** | リモート MCP サーバの **HTTPS** エンドポイント（localhost の場合は HTTP も可） |
| `headers` | Object | 任意 | 接続時に渡すヘッダ |
| `env` | Object | 任意 | サーバプロセスの環境変数 |
| `oauth` | Object | 任意 | 事前登録クライアントが必要なサーバ向けの OAuth 設定 |
| `oauth.clientId` | String | 任意 | **動的クライアント登録（DCR）に対応しないサービス**向けの、事前登録された OAuth クライアント ID |
| `oauth.clientSecret` | String | 任意 | シークレットを求めるサーバ向けのクライアントシークレット。`clientId` と組み合わせたときだけ意味を持つ。公式は、CLI では `oauth` オブジェクトに両方を書き、IDE では `clientId` を書いてからシークレットを **Set OAuth Client Secret...** で入力すると書いている。IDE での入力は 1.7.2 で加わった（[§2.9](#29-ide-でクライアントシークレットを入力する172-で追加)・[1.7.2](../02_update/01_changelog.md#v1-7-2)） |
| `oauth.redirectUri` | String | 任意 | OAuthコールバック用のカスタムloopback redirect URI。hostは`127.0.0.1`または`localhost`、schemeは`http`。完全URL（例: `"http://localhost:7778/oauth/callback"`）・hostとport（`127.0.0.1:7778`）・portのみ（`:7778`）を指定でき、省略時はOSが空きportを割り当てる。pathは、完全URLで指定しないとき `/oauth/callback`。**Kiro が代わりにサインインするとき**のpathは、1.4.215〜1.5.37 では `/kiro-mcp/oauth/callback`、1.5.44 以降は `/oauth/callback`（[§2.7](#27-oauth-ブロックなしのサインイン14178-で追加)） |
| `oauth.clientMetadataUrl` | String | 任意 | ホストされたClient ID Metadata Documentの**HTTPS URL**。設定すると、Kiroはクライアントを登録する代わりにそのURLをクライアントIDとして認証する |
| `oauth.oauthScopes` | Array | 任意 | 認可サーバに要求する OAuth スコープ。最上位の `oauthScopes` も設定したときにどちらが使われるかは、下の「スコープの優先順位」を参照 |
| `oauth.mode` | String | 任意 | IDE（1.4.236 以降）がサーバのトークンを得る方法。`browser`（既定）・`enterprise`・`auto`（[§2.8](#28-組織のサインインを-mcp-サーバで共有する14236-で追加)） |
| `oauthScopes` | Array | 任意 | 認可時に要求する OAuth スコープ。`oauth.oauthScopes` との優先順位は下の「スコープの優先順位」を参照 |
| `disabled` | Boolean | 任意 | サーバを無効にするか（既定 `false`） |
| `autoApprove` | Array | 任意 | 自動承認するツール名 |
| `disabledTools` | Array | 任意 | 除外するツール名 |

**スコープの優先順位**（公式 [MCP Configuration](https://kiro.dev/docs/mcp/configuration/#scopes)・[1.4.215](../02_update/01_changelog.md#v1-4-215)）: 最上位の `oauthScopes` と `oauth.oauthScopes` の両方を設定したとき、どちらが使われるかはクライアントによって違います。

| クライアント | 優先されるもの |
|------------|--------------|
| Kiro IDE 1.4.215 以降 | 最上位の `oauthScopes` |
| Kiro CLI V3 3.4.0 以降 | 最上位の `oauthScopes` |
| Kiro CLI V2 | `oauth.oauthScopes` |

最上位の `oauthScopes` を設定していないときだけ、`oauth.oauthScopes`、次に `oauth.scopes` の順に読みます。Kiro CLI V3 の 3.4.0 より前は、入れ子の値を無視していました。どのクライアントでも同じスコープを要求したいときは、2つのうち1つだけを設定します（公式の説明）。どちらも指定しないときは、既定のスコープ（`openid`・`email`・`profile`・`offline_access`）を要求します。どの値が使われたかは、Kiro が開く認可 URL の `scope` パラメータで確かめます。

**IDE は、設定したスコープを要求します（1.7.43 以降）**: IDE では、サーバがメタデータやサインインの要求（challenge）で別のスコープを挙げても、Kiro は設定したスコープを要求します（公式 [MCP Configuration](https://kiro.dev/docs/mcp/configuration/#scopes)・[1.7.43](../02_update/01_changelog.md#v1-7-43)）。

**Microsoft Entra ID の背後のサーバ（1.7.76 以降）**: Kiro IDE 1.7.76 以降と Kiro CLI 3.14.0 以降（V3 のセッション）では、`oauth.clientId` に登録したクライアントアプリケーションを設定し、最上位の `oauthScopes` に `api://<app-id>/.default` のような API のスコープを設定します。すると Kiro は `resource` パラメータを付けません。Entra ID は、スコープの App ID URI ではない `resource` を拒否するためです。Kiro CLI の V3 のセッションでは、同意が足りない、リダイレクト URI を誤ったプラットフォームに登録した、のように、直せる設定の問題で Entra ID がサインインを断ったとき、サーバのエラーは Entra のメッセージを残し、何を直すかを示す1文を足します（公式の同じ節・[1.7.76](../02_update/01_changelog.md#v1-7-76)）。複数のテナントを受け入れる Microsoft Entra ID の権限の背後にある MCP サーバへのサインインは、1.7.43 で完了するようになり、一部のテナントが断る同意の画面を、Kiro が強制しなくなりました（[1.7.43](../02_update/01_changelog.md#v1-7-43) の changelog の記述）。

**セッション中にトークンが期限切れになったとき**（公式 Configuration の Mid-session token refresh の節）: 更新トークンがない状態で OAuth のトークンが期限切れになると、Kiro が新しいブラウザの認証フローを自動で始めます。セッションを再起動する必要はなく、MCP サーバは新しいトークンで再接続します。IDE では、トークンの期限切れ時に MCP パネルへ警告のインジケーターと **Re-authenticate** ボタンが表示されます。

### 2.5 エンタープライズで固定したOAuthクライアントIDを使う（1.0.395）

Dynamic Client Registrationを使えない環境では、ホストしたClient ID Metadata DocumentのURLと固定したloopback redirect URIを組み合わせられます。`oauth.clientMetadataUrl`を使う設定では、`oauth.clientId`との置換・併用関係を推測せず、組織が提供するmetadata文書を指定してください。

```json
{
  "mcpServers": {
    "enterprise-server": {
      "url": "https://mcp.example.com",
      "oauth": {
        "clientMetadataUrl": "https://login.example.com/kiro-client-metadata.json",
        "redirectUri": "http://localhost:7778/oauth/callback"
      }
    }
  }
}
```

この例の`redirectUri`は、事前登録されたcallbackのportとpathを固定する完全URLです。公式が示す範囲では、hostは`127.0.0.1`または`localhost`、schemeは`http`です。

### 2.6 環境変数

多くの MCP サーバは認証や設定のために環境変数を必要とします。**`${...}` 構文で実行時に展開されます。**

```json
{
  "mcpServers": {
    "server-name": {
      "env": {
        "API_KEY": "${YOUR_API_KEY}",
        "DEBUG": "true",
        "TIMEOUT": "30000"
      }
    }
  }
}
```

**設定例**（Brave Search）:

```json
{
  "mcpServers": {
    "web-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-bravesearch"],
      "env": {
        "BRAVE_API_KEY": "${BRAVE_API_KEY}"
      }
    }
  }
}
```

> ⚠️ **API キーを設定ファイルに直接書かないでください**（公式のセキュリティ指針）。
> 環境変数として渡します。**`mcp.json` はバージョン管理に入る可能性がある**ためです。

### 2.7 oauth ブロックなしのサインイン（1.4.178 で追加）

**リモートサーバの OAuth サインインで Kiro がどのクライアントとして認証するかは、`oauth` の設定によって決まります。** 1.4.178 では、条件を満たすサーバなら `oauth` ブロックを書かずに追加できるようになりました（公式 [MCP Configuration](https://kiro.dev/docs/mcp/configuration/#how-it-works)・[1.4.178](../02_update/01_changelog.md#v1-4-178)）。

| 設定の状態（公式の表記） | Kiro の動作（公式） |
|----------------------|------------------|
| **No clientId or clientMetadataUrl set** | サーバに Dynamic Client Registration（DCR）を試みる。DCR が失敗したら、既定のクライアント構成に切り替える。**1.4.178 以降**は、認可サーバが Client ID Metadata Documents に対応し、登録エンドポイントを提供しないとき、Kiro が自分でホストする文書でサインインする |
| **clientId set (without clientSecret)** | DCR を省き、登録済みのクライアント ID を使う公開 OAuth クライアントとして認証する |
| **clientId and clientSecret both set (CLI only)** | 公式は CLI のみと書いている。DCR を省き、シークレットをトークンエンドポイントに送る機密クライアントとして認証する。同じページの OAuth の注記は、IDE では `clientId` を設定し、シークレットを **Set OAuth Client Secret...** で入力すると書いている（次の行と §2.4 の `oauth.clientSecret` の行） |
| **clientId set and a secret entered in the IDE** | **Set OAuth Client Secret...** で入力したシークレットで、機密クライアントとして認証する（1.7.2 以降。[§2.9](#29-ide-でクライアントシークレットを入力する172-で追加)・[1.7.2](../02_update/01_changelog.md#v1-7-2)） |
| **clientMetadataUrl set (without clientId)** | DCR を省き、メタデータ文書の URL をクライアントの識別として示す（認可サーバが対応するとき）。§2.5 を参照 |

**oauth ブロックなしでサインインできる条件**（1.4.178 以降。公式 Client ID Metadata Documents の節）は、次の3つがすべて成り立つことです。

- 認可サーバが Client ID Metadata Documents に対応している
- 認可サーバが登録エンドポイントを提供していない（DCR を提供するサーバは、これまでどおり DCR を使い続ける）
- 認可サーバが `localhost` のコールバックの**任意のポート**を受け付ける

このとき Kiro は、自分でホストする文書 `https://kiro.dev/oauth/client-metadata.json` でサインインします。コールバックは `/oauth/callback` を使います。文書のリダイレクト URI は、ポートなしで、`localhost` と `127.0.0.1` それぞれの `/oauth/callback` と、古い `/kiro-mcp/oauth/callback` の4つです（公式 Configuration の Client ID Metadata Documents の節。本サイトの 1.4.178 対応版までの本節は、`/oauth/callback` の2つだけを書いていた）。ポートを厳密に照合するサーバは、Kiro のコールバックが使うランダムなポートを拒否します。設定した `clientId` または `clientMetadataUrl` は、これまでどおり優先されます。公式は例として Tableau のホスト型 MCP を挙げています。

**コールバックの path（1.4.215〜1.5.44）**（公式 [MCP Configuration](https://kiro.dev/docs/mcp/configuration/#redirect-uri-formats)・[1.4.215](../02_update/01_changelog.md#v1-4-215)・[1.5.44](../02_update/01_changelog.md#v1-5-44)）:

| 版 | Kiro が代わりにサインインするときのコールバックの path |
|----|--------------------------------------------------|
| 1.4.215〜1.5.37 | `/kiro-mcp/oauth/callback` |
| **1.5.44 以降** | `/oauth/callback`。**`/oauth/callback` だけを許可する ID プロバイダーを使うサーバも、サインインを完了できる**（1.5.44 の修正） |

- 設定した値は、Kiro が送る `redirect_uri` とそのとおりで、Kiro のローカルサーバーが答える唯一のエンドポイントです。同じ値をプロバイダーに登録します（`localhost` と `127.0.0.1` は、多くの認可サーバーで同じ扱いになりません）
- `clientId`・`clientMetadataUrl`・`redirectUri` のどれも設定しないとき、Kiro は Dynamic Client Registration か、自分でホストする Client ID Metadata Document でサインインを手配します。コールバックは `/oauth/callback` を使い、Kiro のローカルサーバーはその path にだけ答えます
- **1.4.215 以降**は、以前の版が Dynamic Client Registration で登録したクライアントは、次に必要になるブラウザでのサインインで登録し直されます。その間も、トークンの更新は動き続けます
- 設定した `redirectUri` が Kiro で扱えないときは、無視されず、サーバの構成エラーとして示されます。ポートがあり 1〜65535 であること、host が `127.0.0.1` か `localhost` であること、scheme が `http` であること、クエリ文字列とフラグメントを含まないことが条件です
- 1.4.215 では、トークンのエンドポイントからの**同一オリジンの HTTP 307・308 のリダイレクト**に従って、MCP のサインインのトークンを更新します（以前は、以降の更新がすべて失敗した）。そのほかのリダイレクトの応答は、これまでどおり失敗します。1.5.11 では、サインイン中により広いアクセスを求める MCP サーバでも、認可を完了できるようになりました（[1.5.11](../02_update/01_changelog.md#v1-5-11)。どちらも changelog の記述で、公式の機能ページに該当の記述は見つからない）

**自前の ID プロバイダー（IdP）を使う場合**（公式の同じ節）: MCP サーバは、RFC 8414 の well-known URL で認可サーバのメタデータを提供し、IdP の JWKS に照らして Bearer トークンを検証する必要があります。パスのない発行者 `https://auth.example.com` のメタデータは `https://auth.example.com/.well-known/oauth-authorization-server` にあります。パスを含む発行者 `https://auth.example.com/tenant1` では、well-known のサフィックスがパスの前に入り、`https://auth.example.com/.well-known/oauth-authorization-server/tenant1` になります。

### 2.8 組織のサインインを MCP サーバで共有する（1.4.236 で追加）

**1.4.236 以降、条件を満たす HTTP の MCP サーバは、サーバごとにサインインする代わりに、組織の ID プロバイダー（IdP）を通した1回のサインインを共有できます**（公式 [MCP Configuration](https://kiro.dev/docs/mcp/configuration/#organization-sign-in)・[1.4.236](../02_update/01_changelog.md#v1-4-236)）。Kiro CLI 3.5.0 以降も使えます（本サイトは IDE を扱うため、CLI の操作は書きません）。Kiro CLI V2 のセッションは、`identityProvider` と `oauth.mode` を無視します。

| 役割 | すること（公式） |
|------|--------------|
| 管理者（公式の **Administrator:**） | ID プロバイダーに Kiro を登録する。利用者に、発行者（issuer）の URL とクライアント ID を伝え、組織の MCP レジストリがそのサーバを管理しているかも伝える |
| 利用者（公式の **User:**） | 渡されたプロバイダーの情報を保存し、使うサーバごとに印を付けて、Kiro IDE の MCP Servers ビューでサインインする（Kiro CLI では `/mcp` の **org sign-in** の行） |
| レジストリが管理するサーバ（公式の **Registry-managed server:**） | `oauth.mode` を設定しない。OAuth の構成はレジストリが与える |

**サインインのモード**（サーバごとに `oauth.mode` で選ぶ）:

| モード | 動作（公式） | ブラウザを開くか |
|--------|------------|----------------|
| `browser`（既定） | そのサーバに、ブラウザでサインインする | 開く |
| `enterprise` | 組織のサインインだけを使う。`identityProvider` を設定するまで失敗する | 開かない |
| `auto` | サーバが対応していれば組織のサインインを使い、対応していなければそのサーバにブラウザでサインインする | フォールバックのときだけ |

公式の使い分けは、サーバが組織のサインインを受け付けると管理者が確かめ、サーバごとのブラウザの確認を出したくないなら `enterprise`、受け付けるか分からない、または受け付けるサーバと受け付けないサーバを1つの設定で持つなら `auto`、組織の外のサーバなら `browser` です。

**設定の手順**（IDE。ユーザーレベルの `~/.kiro/settings/mcp.json` を使う。Kiro CLI も同じファイルを読む）:

| 順 | 操作（公式） |
|----|------------|
| 1 | コマンドパレットで **Open User MCP Config (JSON)** を実行する。設定の前にサインインが必要なサーバは、MCP Servers ビューに **No organization sign-in set up** と表示され、同じファイルを開く **Open MCP Config** ボタンが出る |
| 2 | 最上位に `identityProvider` のブロックを加え、管理者から渡された発行者の URL とクライアント ID を書く。印を付けるサーバに `oauth.mode` を設定する |
| 3 | 保存する。Kiro は再起動せずに読み込み直す |
| 4 | Kiro パネルの MCP Servers ビューで、**Organization sign-in** の行の **Sign in** を選び、ブラウザでサインインを終える。`enterprise` か `auto` のモードのサーバは、サインインするまで接続されない |
| 5 | 確かめる。サインインの後、**Organization sign-in** の行が `<name> · Signed in` と読め、それを使う各サーバが、ツールの数とともに `Connected · via <name>` と読める。`identityProvider` のブロックが無効なら、行は **Invalid setting** と読み、カーソルを合わせると理由が、選ぶとファイルが開く |

```json
{
  "identityProvider": {
    "issuer": "https://idp.example.com",
    "clientId": "<client-id>"
  },
  "mcpServers": {
    "<server>": {
      "url": "https://mcp.example.com/mcp",
      "oauth": {
        "mode": "enterprise"
      }
    }
  }
}
```

サインアウトするには、**Organization sign-in** の行を右クリックして **Sign out of organization for MCP** を選びます。組織のサインインをやめるには、`~/.kiro/settings/mcp.json` から `identityProvider` のブロックを削除します（`enterprise` のサーバは、設定し直すまで失敗します）。

| `identityProvider` のプロパティ | 型 | 必須 | 内容（公式） |
|-------------------------------|----|-----|------------|
| `issuer` | String | 必須 | ID プロバイダーの発行者の URL。`https`、またはループバックの URL（`localhost`・`127.0.0.1`・`[::1]`）に限って `http` |
| `clientId` | String | 必須 | 管理者がそのプロバイダーに Kiro のために登録したクライアント ID |
| `name` | String | 任意 | MCP Servers ビューに表示する名前。既定は発行者のホスト |
| `authorizationEndpoint` | String | 任意 | ディスカバリのメタデータを持たないプロバイダー向けの認可エンドポイント。URL の規則は `issuer` と同じ |
| `tokenEndpoint` | String | 任意 | ディスカバリのメタデータを持たないプロバイダー向けのトークンエンドポイント。URL の規則は `issuer` と同じ |

**安全上の注意**（公式の Security and trust）:

- Kiro は `identityProvider` を、**ユーザーレベルの `~/.kiro/settings/mcp.json` からだけ**読む。ワークスペースの `mcp.json` にある写しは無視される
- 組織のサインインは、ID トークンとプロバイダーの更新トークンを、設定した発行者とエンドポイントに送る。そのため、すべての URL は `https` でなければならない（自分のマシンへの `http` だけが例外）
- `enterprise` のサーバはブラウザを開かない。`identityProvider` を設定するまで、`No identity provider is available for enterprise sign-in.` で失敗する
- 設定しただけでは何も許可されない。アクセスは組織とサーバが決め、Kiro は自分では再確認しない。組織が許可していないサーバは **Not granted by your organization** と表示される。管理者が許可した後は、その行の **Check access again** を選ぶ
- **Organization sign-in** の行からサインアウトすると、それを使うすべてのサーバが再接続し、もう一度尋ねる
- 組織の MCP レジストリがサーバを管理しているとき、レジストリの項目がそのサーバの OAuth を決め、`--oauth-mode` と `--oauth-client-id` は拒否される

### 2.9 IDE でクライアントシークレットを入力する（1.7.2 で追加）

**`oauth.clientId` を設定したリモートサーバには、IDE からクライアントシークレットを渡せます。** IDE がシークレットを保存し、Kiro はそれを1つの認可サーバにだけ送ります。Figma のように、機密クライアント（`clientId` と `clientSecret`）にだけトークンを出すサーバで使います（公式 [MCP Configuration](https://kiro.dev/docs/mcp/configuration/#enter-a-client-secret-in-the-ide)・[1.7.2](../02_update/01_changelog.md#v1-7-2)）。

| 順 | 操作（公式） |
|----|------------|
| 1 | Kiro パネルの MCP Servers ビューで、サーバを右クリックして **Set OAuth Client Secret...** を選ぶ。シークレットが要るためにサインインがすでに失敗しているときは、サーバの行の **Set OAuth Client Secret...** も選べる |
| 2 | Kiro が示す認可サーバを読む。知っているサーバのときだけ **Enter Secret** を選ぶ |
| 3 | パスワードの入力欄にシークレットを入力して Enter を押す。Kiro はそれを保存し、サインインを始める |

シークレットがすでに保存されているときは、**Set OAuth Client Secret...** が **Replace client secret…** と **Remove client secret** を出します。削除すると、そのシークレットでサインインしたサーバはサインアウトします。

### 2.10 サーバの宣言ごとの OAuth のサインイン（1.7.2 以降）

**Kiro IDE 1.7.2 以降と Kiro CLI V3 のセッション（3.10.0 以降）では、サーバの宣言ごとに OAuth のサインインを持ちます。** 宣言は、サーバの名前と、それを宣言している場所の組です。同じ URL を使うほかのサーバは、そのサインインを使ったり、置き換えたり、消したりできません（公式 [MCP Configuration](https://kiro.dev/docs/mcp/configuration/#oauth-authentication)・[1.7.2](../02_update/01_changelog.md#v1-7-2)）。

| サーバを宣言している場所 | 更新の後（公式） |
|----------------------|----------------|
| `~/.kiro/settings/mcp.json`、またはホームフォルダーのエージェント | サインインしたまま |
| ワークスペースの `.kiro/settings/mcp.json`、ワークスペースのエージェント、Power | もう一度サインインを求める。ワークスペースのサーバは、同じ URL のホームのサーバのサインインを使わなくなるため、自分のサインインが要る |

サーバの名前を変えたときも、もう一度サインインを求めます。

### 2.11 ツール呼び出しの時間の上限（1.7.43 で追加）

**Kiro IDE 1.7.43 以降と Kiro CLI 3.12.0 以降では、MCP のツール呼び出しは、2つの上限の下で実行されます**（公式 [MCP Configuration](https://kiro.dev/docs/mcp/configuration/#tool-call-limits)・[1.7.43](../02_update/01_changelog.md#v1-7-43)）。応答しなくなった呼び出しは、ターンを止め続けず、エラーで終わり、サーバは接続されたままです。

| 上限（公式） | 内容 |
|------------|------|
| **Total:**（合計） | 呼び出しが実行できる最長の時間。Kiro が呼び出しを送ったときから数え、サーバが進捗を報告している時間と、サーバの質問にあなたが答えている時間を含む。`requestTimeout` で決める。`requestTimeout` がないときの合計は 24 時間。24 時間を超える `requestTimeout` は 24 時間に下げられる |
| **Idle:**（無応答） | サーバが、応答も進捗の更新もなしでいられる最長の時間。`requestTimeout` がないときは、リモートサーバが 5 分、ローカルサーバが 30 分。`requestTimeout` を設定すると、無応答の上限は合計と同じになる。サーバの質問にあなたが答えている時間は数えない |

| `requestTimeout` | リモートサーバ | ローカルサーバ |
|------------------|--------------|--------------|
| **Not set**（未設定） | 無応答 5 分・合計 24 時間 | 無応答 30 分・合計 24 時間 |
| `600000` | 無応答も合計も 10 分 | 無応答も合計も 10 分 |
| `0` | 上限なし | 上限なし |

どちらかの上限を超えると、Kiro はサーバに呼び出しのキャンセルを頼み、上限の名前を示すエラーをエージェントに返します。次の呼び出しは、これまでどおり実行されます。MCP Tasks に対応するサーバへの呼び出しには、無応答の上限がなく、合計だけが適用されます。サンドボックスがオンで、Power のツールがそれを通して実行されるときは、Power 自身の `requestTimeout` は効かず、**Not set** の行の上限が使われます。

---

## 3. サーバとツールの管理

### 3.1 MCP servers タブ

Kiro パネルの **MCP servers** タブで確認できます。

| 表示されるもの |
|-------------|
| 設定済みのすべての MCP サーバ |
| **接続状態のインジケータ** |
| サーバのツールへの素早いアクセス |

アクティビティバーの Kiro アイコン → **MCP servers** タブで開きます。**ツール名をクリックすると、チャットにプレースホルダのプロンプトが挿入されます。**

### 3.2 ツール単位の有効・無効

**サーバ全体に影響を与えずに、特定のツールだけを無効化できます。**

**パネルから**:

| 順 | 操作 |
|----|------|
| 1 | Kiro パネルで MCP servers へ移動する |
| 2 | サーバを展開してツール一覧を見る |
| 3 | ツールをクリックして **Enable** / **Disable** を選ぶ |

無効化されたツールには **"Disabled"** ラベルが付き、Kiro から使えなくなります。

**JSON から**（恒久的に無効化）:

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "ghcr.io/github/github-mcp-server"],
      "disabledTools": ["delete_repository", "force_push", "merge_pull_request"]
    }
  }
}
```

**`disabledTools` が有用な理由（公式）**:

| 目的 | 内容 |
|------|------|
| **危険な操作を封じる** | 削除や force push など |
| **ツールの散らかりを減らす** | 使わないツールを隠す |
| **性能を上げる** | Kiro が検討するツールを絞る |
| **チームのポリシーを強制する** | ワークスペース設定を共有するとき |

### 3.3 サーバ単位の操作

MCP パネルでサーバを**右クリック**すると使えます。

| 操作 | 内容 |
|------|------|
| **Reconnect** | サーバへの接続を再起動する |
| **Disable** | サーバ全体を一時的に無効化する |
| **Disable All Tools** | このサーバのすべてのツールを一括で無効化する |
| **Enable All Tools** | 無効化していたツールをすべて再有効化する |
| **Show MCP Logs** | トラブルシューティング用の詳細ログを見る |

---

## 4. ツールの承認

**Kiro が MCP ツールを使おうとすると、まず承認を求めます。**

| 順 | 内容 |
|----|------|
| 1 | ツールとその目的を説明するプロンプトが出る |
| 2 | ツールの詳細とパラメータを確認する |
| 3 | **Approve**（実行を許可）または **Deny**（防ぐ）を選ぶ |

### 4.1 自動承認（`autoApprove`）

信頼するツールの繰り返しの確認を避けられます。

```json
{
  "mcpServers": {
    "aws-docs": {
      "autoApprove": [
        "mcp_aws_docs_search_documentation",
        "mcp_aws_docs_read_documentation"
      ]
    }
  }
}
```

保存（`Cmd+S`）すると自動的に反映されます。

**自動承認してよいツールの条件（公式）**:

| # | 条件 |
|---|------|
| 1 | **機密システムへの書き込み権限を持たない** |
| 2 | **信頼できる出所**で、コードが検証されている |
| 3 | ワークフローで**頻繁に使う** |
| 4 | **アクセスできる範囲が限定的**である |

**承認時に確認すること（公式）**: 各ツール要求を注意深くレビューする／**渡されるパラメータを確認する**／承認前にそのツールが何をするか理解する／**現在の作業と合わない不審な要求は拒否する**。

> **権限モデルからも制御できます。** `mcp` capability は `server/tool` の形式でパターン指定でき、
> `deny` で特定のサーバやツールを拒否できます（[04_reference/03_permissions.md](../04_reference/03_permissions.md)）。
> `autoApprove` は MCP 側の仕組み、権限は Kiro 全体の仕組みです。

---

## 5. `#` から使える3つのもの

MCP サーバはツール以外も提供できます。いずれも**チャットの `#` メンション一覧に MCP アイコン付きで現れます**（[04_reference/04_context-providers.md](../04_reference/04_context-providers.md)）。

### 5.1 MCP プロンプト（プロンプトテンプレート）

サーバが提供する**再利用可能なプロンプトテンプレート**です。引数を埋めてカスタマイズできます。

| 順 | 操作 |
|----|------|
| 1 | チャット入力欄で **`#`** を打つ |
| 2 | 接続済みサーバの MCP プロンプトが一覧に現れる |
| 3 | プロンプトを選んでメッセージに挿入する |

**引数がない場合**は解決された内容が直接挿入されます。**引数が必要な場合**はインラインのフォームが現れ、パラメータを埋めてから追加されます（公式の例: `code_review` プロンプトに必須の `code` 引数と任意の `language` 引数）。

> **プロンプトは常に利用者が起点です。** Kiro が利用者の選択なしにサーバへプロンプトを送ることはありません。
> **利用可能なプロンプトの一覧は、サーバが追加・削除すると自動更新されます。**

### 5.2 MCP リソーステンプレート

**パラメータ化された URI テンプレート**で、特定の内容に解決されます。

| 順 | 操作 |
|----|------|
| 1 | チャット入力欄で **`#`** を打つ |
| 2 | リソーステンプレートが一覧に現れる |
| 3 | テンプレートを選んで引数のフォームを見る |
| 4 | パラメータを入力して送信すると、**Kiro が URI を解決**して内容をコンテキストに含める |

### 5.3 MCP elicitation（実行中の追加入力）

**ツール実行中にサーバが追加の情報を必要とする場合**、失敗したり推測したりせずに**利用者に直接尋ねます**。

**フォーム形式**:

| フィールド型 | 表示 |
|-----------|------|
| Text | テキスト入力（email や date などの形式ヒントが付くことがある） |
| Number | 数値入力 |
| Yes/No | チェックボックス |
| Choice | 選択ドロップダウン |

必須フィールドには印が付き、サーバが既定値を提供した場合は事前入力されます。**送信・拒否・却下**が選べます。拒否・却下した場合、**サーバがどう進めるかを決めます**（代替を提示するか、その段階を飛ばすか）。

**URL 形式**: サーバが外部 URL の訪問を要求する場合（OAuth 認可フローの完了など）、Kiro は実行タイムラインに URL と **Open** ボタンを表示します。外部の操作を終えるとツールの実行が続きます。

> ⚠️ **セキュリティ上の注意**（公式）: Kiro は**どのサーバがどんなデータを要求しているか**を常に表示します。
> **いつでも拒否できます。**
> **サーバは elicitation でパスワードのような機密情報を要求すべきではありません**
> — そのような要求を見たら、そのサーバを信頼できるか考えてください。

---

## 6. ワークスペース分離（推奨される構成）

**プロジェクト固有の MCP サーバはワークスペースレベルで設定します。**

```
project-a/
├── .kiro/
│   └── settings/
│       └── mcp.json  # プロジェクト A 固有のサーバ
project-b/
├── .kiro/
│   └── settings/
│       └── mcp.json  # プロジェクト B 固有のサーバ
```

これにより次のことが保証されます（公式）:

| 効果 |
|------|
| **関連するプロジェクトで作業しているときだけ MCP サーバが動く** |
| **トークンと設定がプロジェクト間で分離される** |
| **セキュリティリスクが特定のワークスペースに封じ込められる** |

---

## 7. 組織で制限する

管理者は MCP を**完全に無効化**するか、**MCP レジストリで審査済みサーバの許可リスト**を指定できます。組織レベルで設定し、アカウント単位で上書きできます。

詳細は [03_deployment/04_enterprise.md](../03_deployment/04_enterprise.md#4-ガバナンス利用できる機能の制限) を参照してください。

---

## 8. 覚えておくべき点

| # | 注意点 |
|---|-------|
| 1 | **`mcp.json` は保護されたパス**です。エージェントが書き換えようとすると必ず確認が求められます（ベース名の完全一致） |
| 2 | **MCP はサブエージェント内でもメインエージェントと同じように動きます**（[02_chat.md](02_chat.md#subagent-capabilities)） |
| 3 | **カスタムエージェントのプロファイルに MCP サーバをインラインで書けます**（[07_custom-agents.md](07_custom-agents.md#5-mcp-サーバをインラインで定義する)） |
| 4 | **1.0.116（2026-07-09）で MCP の遅延認証が入りました**（認証が必要なサーバは使うまで認証を求めない） |
| 5 | ファイアウォール環境では `github.com` と `raw.githubusercontent.com` の許可が必要な場合があります（[03_deployment/05_security.md](../03_deployment/05_security.md#45-機能を使う場合だけ必要な-url)） |
| 6 | **`kiro://` リンクからの MCP 導入は書き込み前に確認ダイアログが表示されます（1.0.288）**。本サイトの 1.4.178 対応版までの本ページは、このダイアログが**値を隠す**と書いていた。公式 [MCP](https://kiro.dev/docs/mcp/#installing-from-an-install-link)（2026-11-27）は、ローカルサーバのダイアログが環境変数を**値とともに**一覧し、リモートサーバのダイアログが URL とヘッダーの**名前**を一覧すると書いている。1.5.49 以降の確認の流れは [§1.3](#13-インストールリンクから追加する1549-で追加) |
| 7 | **MCP サーバの接続に失敗した場合、具体的な理由が MCP 出力チャンネルとサーバのツールチップに表示されます（1.0.288）**。以前は単に「Connection Failed」とだけ表示されていました |
| 8 | **User-Agent ヘッダーを要求する CDN・ファイアウォールの背後にあるエンタープライズ MCP レジストリで HTTP 403 が発生する問題は 1.0.309 で修正されました** |
| 9 | **1.0.395はMCP protocol revision `2026-07-28`に対応し、OAuthまたはenterprise registry経由で提供される資格情報を使うサーバーのサインイン・接続の信頼性を改善しました** |
| 10 | **1.0.395では低速または到達不能なMCPサーバーがセッション開始を妨げなくなりました** |
| 11 | **1.0.395ではホストしたClient ID Metadata Documentを`oauth.clientMetadataUrl`に指定し、固定した`oauth.redirectUri`と組み合わせてDCRを使わずに認証できます** |
| 12 | **1.1 から、ツールを一覧できない MCP サーバは「ツール 0 件の接続済み」ではなく「失敗」として表示されます** |
| 13 | **1.1 から、MCP のツールアノテーションが既定の権限判断に使われます** |
| 14 | **1.2.4 で、`oauth.redirectUri` にドキュメント記載の完全な URL 形式またはポートのみの形式を使うと OAuth サインインが失敗する問題が修正されました**。設定した値がそのまま使われ、使えない値はランダムなポートにフォールバックせず構成エラーとして表示されます |
| 15 | **信頼していないワークスペースでは、ワークスペースの MCP サーバ構成が読み込まれず、MCP ツールを呼び出す前に毎回確認が求められます**（保存済みのルールや `autoApprove` が許可していても同じ。[04_reference/03_permissions.md](../04_reference/03_permissions.md#72-信頼していないワークスペースworkspace-trust)） |
| 16 | **1.2.56 で、キャンセルした stdio MCP サーバの接続が、プロセスを残したり、あとで起動してしまったりすることがある問題が修正されました。** あわせて、プロンプトの開始中（たとえば MCP サーバの起動中）に Stop を押しても、モデルに届くまで止まらない問題も修正されました（[1.2.56](../02_update/01_changelog.md#v1-2-56)） |
| 17 | **1.3.0 で、ストリーム可能な HTTP サーバがセッションを落としたあとも、その MCP ツールが使えるように**なりました（[1.3.0](../02_update/01_changelog.md#v1-3-0)） |
| 18 | **1.4.5 で、macOS と Linux では、サーバの資格情報を含み得る MCP 構成ファイルが、利用者の OS アカウントだけに限定される**ようになりました。以前の版のファイルは、次の起動時に保護されます（[1.4.5](../02_update/01_changelog.md#v1-4-5)） |
| 19 | **1.4.10 で、固定した `oauth.redirectUri` のポートを使う MCP サーバに、2つ目の Kiro セッションがアドレス使用中のエラーで接続できない問題が修正されました。** サインインが必要でない場合も発生していました（[1.4.10](../02_update/01_changelog.md#v1-4-10)） |
| 20 | **1.4.10 で、Power の MCP サーバが接続できなくても、ターンはそのサーバなしで実行され、チャットはエラーカードではなく警告を表示する**ようになりました。サインインが必要なサーバは、従来どおり確認します（[11_powers.md](11_powers.md)） |
| 21 | **1.4.215 で、レジストリからインストールしたコンテナベースの MCP サーバが Kiro に接続できる**ようになりました（[1.4.215](../02_update/01_changelog.md#v1-4-215)。公式の機能ページに該当の記述は見つからない） |
| 22 | **1.5.49 で、MCP の JSON の構文エラーが、行と列を示し、ファイルの内容を表示しなくなりました**（[1.5.49](../02_update/01_changelog.md#v1-5-49)。公式の機能ページに該当の記述は見つからない） |
| 23 | **1.6.32 で、正しくない MCP サーバの URL のエラーが URL を含まなくなりました。** URL に含まれる資格情報が、MCP のログ・通知・Ask Kiro のプロンプトに出ません（[1.6.32](../02_update/01_changelog.md#v1-6-32)。公式の機能ページに該当の記述は見つからない） |
| 24 | **1.7.25 で、dev container のウィンドウから MCP サーバにサインインすると、完了する**ようになりました。転送されたポートは、そのポート番号が空いていれば、自分のマシンでもコンテナのポート番号のままです（[1.7.25](../02_update/01_changelog.md#v1-7-25)。公式の機能ページに該当の記述は見つからない） |
| 25 | **1.7.43 の MCP の修正**（[1.7.43](../02_update/01_changelog.md#v1-7-43) の changelog の記述。公式の機能ページに該当の記述は見つからない）: ① MCP サーバが保存したサインインをもう受け付けないとき、Kiro はサインインを求める。② ターンを止めると、実行中のツールの呼び出しをキャンセルするよう、MCP サーバにも伝える。③ Power の MCP サーバがツールの呼び出しの途中で求めるフォームとリンクが、キャンセルされずに表示される。④ 入力のスキーマが複数の形を組み合わせた MCP ツールが、すべてのチャットのリクエストを失敗させなくなった。⑤ パッケージのバージョンを挙げるレジストリの MCP サーバは、そのバージョンで起動する。⑥ チャットのエージェントが再起動した後に、MCP の質問のカードが開いたまま残らず、新しい質問のフォームに前のツールの呼び出しの値が出ない |
| 26 | **1.7.54 で、1つのチャットで複数の MCP サーバの質問が待っているとき、Kiro は1つずつ順に表示する**ようになりました（[1.7.54](../02_update/01_changelog.md#v1-7-54)。公式の機能ページに該当の記述は見つからない） |
| 27 | **1.7.76 の MCP の修正**（[1.7.76](../02_update/01_changelog.md#v1-7-76) の changelog の記述。公式の機能ページに該当の記述は見つからない）: ① 許可リストの項目が、2つのサーバが共有する MCP ツールの名前だけを挙げると、どちらのサーバのツールも許可しない。1つだけを許可するには、サーバの名前も書く。② 期限切れのサインインに 403 のスコープのエラーで答える MCP サーバでは、ツールの呼び出しを失敗させる代わりに、サインインを更新する。③ 組織の MCP レジストリで、使えないイメージの参照を持つコンテナイメージの項目は、起動せずに、未解決として一覧される。④ サンドボックスをオフにしても、サンドボックスで動かなかった MCP サーバが多い、または遅いとき、失敗を報告しない。⑤ 信頼していないワークスペースでは、自分の設定・Power・自分のエージェントの MCP サーバも、信頼するまで開始しない（[04_reference/03_permissions.md の §7.2](../04_reference/03_permissions.md#72-信頼していないワークスペースworkspace-trust)） |

---

## 9. Tool Search（MCP ツールの定義をオンデマンドで読み込む・1.3.0 で追加）

**使っていない MCP ツールの定義を、各リクエストに入れないようにする仕組みです。** モデルのコンテキストを作業に多く残しながら、Kiro は必要なツールを読み込みます（公式 [Tool Search](https://kiro.dev/docs/mcp/tool-search/)・[1.3.0](../02_update/01_changelog.md#v1-3-0)）。

| 項目 | 内容（公式） |
|------|------------|
| 有効になる条件 | **Kiro IDE 1.3 以降は自動で Tool Search を使う**。設定は不要。[MCP サーバ](https://kiro.dev/docs/mcp/configuration/)を1つも構成していないときは、効果がない |
| 確認のしかた | Tool Search が有効なとき、IDE のアクティビティで MCP ツールの `tool_call` の前に `tool_load` が表示されることがある |

**しくみ**:

| 段階 | 内容 |
|------|------|
| 索引 | 接続した MCP サーバのツールの名前と説明を索引にする |
| 遅延カタログ | モデルには、すべてのツール定義の代わりに、簡潔な一覧を渡す |
| 定義の読み込み | 必要になったツールの完全な説明と入力スキーマを読み込む（`tool_load` が正確なツール ID を読み込む） |
| ツールの呼び出し | 読み込んだツールを、権限とフックの確認を経由して呼び出す（`tool_call`） |

---

## 10. stdio MCP サーバのサンドボックス（1.3.0 で追加）

ローカルコマンドのサンドボックスで `mcpSandboxing` を `true` にすると、**stdio MCP サーバのプロセス**を、シェルコマンドと同じサンドボックス内で起動できます。リモートの HTTP／SSE MCP サーバはサンドボックスの外側に残り、そのネットワーク通信はサンドボックスの規則に従いません。設定ファイルとキー・サーバが対象外になったときの扱いは [03_permissions.md の §10](03_permissions.md#10-ローカルコマンドのサンドボックス13-で追加) を参照してください。

---

## 関連ドキュメント

- [07_custom-agents.md](07_custom-agents.md) - エージェントプロファイルへの MCP のインライン定義
- [02_chat.md](02_chat.md) - サブエージェントでの MCP
- [03_permissions.md](03_permissions.md) - `mcp` capability による制御
- [04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md) - `mcp.json` の置き場所
- [04_reference/04_context-providers.md](../04_reference/04_context-providers.md) - `#mcp` での参照
- [03_deployment/04_enterprise.md](../03_deployment/04_enterprise.md) - MCP ガバナンス
