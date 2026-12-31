# セキュリティとデータの扱い

**エージェントに何がどこまで許されるか・ネットワークで許可すべき URL・データがどこに保存されるかを扱います。**

- **一次情報**: [Privacy and security](https://kiro.dev/docs/privacy-and-security/)・[Configuring a firewall, proxy server, or data perimeter](https://kiro.dev/docs/privacy-and-security/firewalls/)（公式ページ更新日: 2026-11-18。第4.2節の全製品で必須の URL の表と、第4.3節のテレメトリの行は、この更新版で確認。ほかの節は 2026-10-16 の版で確認）・[Data protection](https://kiro.dev/docs/privacy-and-security/data-protection/)・[Code references](https://kiro.dev/docs/privacy-and-security/code-references/)
- **追記分の一次情報**: [Web tools](https://kiro.dev/docs/tools/web/)（公式ページ更新日: 2026-12-22。第8節の取得のモードは、この更新版で確認。ほかは 2026-10-09 の版で確認）・[Local command sandbox](https://kiro.dev/docs/sandbox/)（公式ページ更新日: 2026-10-15。第7.2節）・公式 changelog [1.2.37](https://kiro.dev/changelog/ide/1-2/)・[1.2.56](https://kiro.dev/changelog/ide/1-2-56/)・[1.4.5](https://kiro.dev/changelog/ide/1-4/)（第5.6節・第8節）・[1.4.121](https://kiro.dev/changelog/ide/1-4-121/)・[1.4.154](https://kiro.dev/changelog/ide/1-4-154/)（第5.5節・第8.3節）

> **本ページの範囲**: これらの公式ページは **IDE/CLI 共有**ですが、内容は URL ツリーごとに描画が変わります。
> 本ページの記述は **IDE ツリー（`/docs/privacy-and-security/...`）の表示内容**に基づいています。

---

## 1. まず押さえること: Supervised モードはセキュリティ機構ではない

Kiro には **Autopilot** と **Supervised** の2つのモードがあります。公式が警告として明記している点:

> **Supervised モードはコードレビューのワークフローであり、セキュリティ制御ではありません。**
> エージェントが生成した変更をレビュー・承認するためのものです。**サンドボックス・分離境界・アクセス制御機構としては機能しません。**

**両モードでエージェントの権限は同一です。** 違いは「レビューのタイミング」だけです。

| 能力 | Autopilot | Supervised |
|------|-----------|------------|
| ファイルを読む | できる | できる |
| ファイルをディスクに書く | できる | **できる** |
| コマンドを実行する | できる（信頼するコマンドのポリシーに従う） | できる（同じ） |
| 変更適用前のレビュー | **なし**（即時適用） | **あり**（差分を見て承認/却下） |
| 巻き戻し | 手動（**Revert all changes** またはチェックポイント） | 却下時に自動。手動も可 |
| 保護されたパスへの書き込みを承認なしに防ぐ | **する** | する |

**エージェントのアクセス範囲を絞るには**、保護されたパス・信頼するコマンド・ワークスペースの分離・資格情報のスコープ設定を使います（§2・§3）。capability ベースの権限設定は [04_reference/03_permissions.md](../04_reference/03_permissions.md) にまとめています。

### 1.1 Supervised モードの動き

**どちらのモードでも、エージェントはツール実行中にファイル変更をディスクへ書きます。** Supervised モードではその書き込みにレビュー用のタグが付き、エージェントのターンが終わった時点で承認/却下を求められます。却下するとファイルはターン開始前の状態に戻ります。

**必ずレビュー対象になるファイル操作（7種）**:

| 操作 | 内容 |
|------|------|
| ファイル作成・上書き | 新規作成、内容の置き換え |
| テキスト置換 | ファイル内の特定のテキストを置換 |
| 内容の追記 | ファイル末尾への追加 |
| ファイル削除 | ワークスペースからの削除 |
| コード編集 | ファイル内のコードの変更 |
| シンボルのリネーム | 変数・関数・クラスを横断的にリネーム |
| ファイルの移動 | 移動と参照の更新 |

**このレビューは Kiro のワークフローに組み込まれており、AI モデルがスキップすることはできません。**

**承認の粒度**: Supervised では**ハンク単位**で個別に承認/却下できます。連続する同一ファイルへの編集はまとめられることがあります（中断を減らすため）。

### 1.2 Supervised モードの限界（公式明記）

- レビュー対象は **Kiro のファイル編集操作を通じた変更のみ**
- 信頼するコマンド一覧に入れたシェルコマンドは**別の承認経路**に従う
- **エージェントがどのファイルを読めるか・どんなコマンドを提案できるか・どんなネットワークアクセスを持つかは制限しない**

### 1.3 モードの選び方

| 状況 | 推奨 |
|------|------|
| 作業範囲を信頼していて中断されたくない | **Autopilot** |
| 変更を1つずつ確認したい | **Supervised** |
| 公式が挙げる Supervised 向きの場面 | 不慣れなコードベース・重要な経路の変更・エージェント支援に慣れていない新メンバーのオンボーディング |

どちらのモードでも、**Chat** モジュールの **View all changes** で変更を確認でき、**Revert all changes** またはチェックポイントで元に戻せます。

---

## 2. 信頼するコマンド（Trusted commands）

**既定ではすべてのコマンドが承認を求めます。** 設定で **Kiro Agent: Trusted Commands** を検索すると、自動的に信頼するコマンドの一覧を作れます。

**マッチ方式は単純な前方一致（文字列の先頭比較）です。**

| 方式 | 例 |
|------|-----|
| 完全一致 | `npm install` |
| ワイルドカード | `npm *`（すべての npm コマンドを信頼する） |
| 全許可 | `*` 単独（**すべてのコマンドを信頼する。極めて慎重に**） |

公式の警告:

> システムはコマンド全体を1つの文字列として扱い、信頼するパターンで始まるかだけを見ます。
> **コマンドの構造・連結・特殊文字を解析しません。** 慎重にパターンを設定する責任はすべて利用者にあります。

> **具体的に何が危ないか**: `npm *` を信頼すると、前方一致なので `npm install && rm -rf /` のような
> 連結コマンドも「`npm ` で始まる」と判定されます。構造を見ていないためです。
> **信頼する一覧は最小限にし、広いワイルドカードは避けてください**（公式も繰り返し推奨しています）。

---

## 3. 保護されたパス（Protected paths）

Kiro は特定のパスへの書き込みに明示的な承認を求めます。**Autopilot と Supervised の両モードで有効**です。エージェントが該当パターンに一致するファイルを作成・変更しようとすると確認プロンプトが出て、承認するまで変更は適用されません。断ると、エージェントはその書き込みをスキップして残りの作業を続けます。

| パターン | マッチ方式 | 対象 |
|---------|----------|------|
| `.vscode/` | パスに含む | VS Code のワークスペース設定 |
| `vscode~` | パスに含む | VS Code のバックアップ・復旧ファイル |
| `.git/` | パスに含む | `.git` ディレクトリ内のファイル |
| `git~` | パスに含む | Git のロック・バックアップファイル |
| `.code-workspace` | パスに含む | マルチルートワークスペースファイル |
| `.git` | ベース名の完全一致 | `.git` ディレクトリまたはサブモジュールファイルそのもの |
| `mcp.json` | ベース名の完全一致 | MCP サーバ設定 |
| `.kiroignore` | ベース名の完全一致 | Kiro の無視ルール |

**マッチ方式の違い**:

| 方式 | 意味 |
|------|------|
| **パスに含む** | パス中のどこかにパターンが現れれば一致。`.vscode/` は `.vscode/settings.json` にも `.vscode/extensions.json` にも一致する |
| **ベース名の完全一致** | ファイル名（パスの最後の部分）がパターンと完全に等しいときだけ一致。`mcp.json` は `project/mcp.json` に一致するが **`mcp.json.bak` には一致しない** |

---

## 4. ファイアウォールで許可する URL

ファイアウォール・プロキシ・データ境界がある環境では、Kiro が backend に到達できるよう URL を許可リストに入れる必要があります。

### 4.1 通信の2系統

| 系統 | 内容 | プロキシ設定 |
|------|------|------------|
| **IDE の通信** | チャット・補完・テレメトリ・更新・拡張機能 | **IDE のプロキシ設定に従う** |
| **ブラウザの通信** | サインイン（既定のブラウザが開く） | **OS のネットワークスタックを使い IDE のプロキシ設定を通らない** |

**ファイアウォールでは両方をネットワークレベルで許可する必要があります。**

### 4.2 全製品で必須の URL

| URL | 用途 |
|-----|------|
| `app.kiro.dev` | サインインポータル |
| `eu-central-1.app.kiro.dev` | Kiro のプロファイルが Europe (Frankfurt) の Cloud Sessions（[12_cloud-sessions.md](../01_features/12_cloud-sessions.md)・[1.4.215](../02_update/01_changelog.md#v1-4-215)） |
| `assets.app.kiro.dev` | アプリケーションのアセット |

### 4.3 すべての Kiro インストールで必要な URL（IDE）

| URL | 用途 |
|-----|------|
| `prod.us-east-1.auth.desktop.kiro.dev` | トークンの交換・更新・ログアウト |
| `prod.us-east-1.telemetry.desktop.kiro.dev` | テレメトリ（US East）。公式の表記は「Kiro 1.4.61 and earlier only」で、Kiro 1.4.61 以前だけで必要 |
| `prod.eu-central-1.telemetry.desktop.kiro.dev` | テレメトリ（Europe）。公式の表記は「Kiro 1.4.61 and earlier only」で、Kiro 1.4.61 以前だけで必要 |
| `prod.download.desktop.kiro.dev` | **自動更新**・Powers レジストリ・アイコン |
| `q.us-east-1.amazonaws.com` | Kiro サービス（US East） |
| `q.eu-central-1.amazonaws.com` | Kiro サービス（Europe） |
| `runtime.us-east-1.kiro.dev` | Kiro サービス（US East） |
| `runtime.eu-central-1.kiro.dev` | Kiro サービス（Europe） |
| `management.us-east-1.kiro.dev` | 設定・アクセス管理（US East） |
| `management.eu-central-1.kiro.dev` | 設定・アクセス管理（Europe） |
| `telemetry.us-east-1.kiro.dev` | テレメトリ（US East） |
| `telemetry.eu-central-1.kiro.dev` | テレメトリ（Europe） |

> **`q.<region>.amazonaws.com` は旧来のエンドポイントです。** 公式は、将来のリリースで廃止予定だが、廃止が完了するまでは `runtime`・`management`・`telemetry` のエンドポイントと並べて許可リストに残す必要がある、と説明しています（公式ページ更新日: 2026-10-16）。

> **`prod.download.desktop.kiro.dev` は更新の入口です。** [04_enterprise.md](04_enterprise.md) の
> バージョン固定を確実にするには、この URL を**遮断**して自社の更新エンドポイントのみ許可します。

### 4.4 認証方式ごとに追加で必要な URL

**ソーシャルサインイン（Google・GitHub）**:

| URL | 用途 |
|-----|------|
| `cognito-identity.us-east-1.amazonaws.com` | ソーシャルサインインのフェデレーテッド ID |
| `*.awswaf.com` | GitHub サインインの CAPTCHA |

GitHub のサインインは `*.awswaf.com` から AWS WAF の CAPTCHA を読み込みます。**ファイアウォールやプロキシがこのドメインを遮断すると、GitHub のサインインは失敗します**（公式）。ワイルドカードを1段のサブドメインにしか一致させないファイアウォールやプロキシでは、`*.captcha.awswaf.com` と `*.token.awswaf.com` も許可します。

> **公式ページの記述が変わった点**: 以前の本ページは、Cognito のエンドポイントを「ソーシャルサインイン（GitHub・Google・AWS Builder ID）」の項に載せていました。現行のページ（公式ページ更新日: 2026-10-16）は、Cognito のエンドポイントを Google または GitHub でサインインする場合の項に載せており、AWS Builder ID が Cognito のエンドポイントを必要とするかどうかは、この項に書かれていません（**未確認**）。AWS Builder ID が現れるのは、次の「サブスクリプション管理」の Stripe の項です。

**IAM Identity Center**（`<...>` の部分は環境ごとの値に置き換え）:

| URL | 用途 |
|-----|------|
| `<region>.signin.aws` | AWS サインイン |
| `<sso-region>.signin.aws.amazon.com` | AWS サインイン（別形式） |
| `<idc-directory-id-or-alias>.awsapps.com` | IAM Identity Center ポータル |
| `portal.sso.<sso-region>.amazonaws.com` | SSO ポータル |
| `assets.sso-portal.<sso-region>.amazonaws.com` | SSO ポータルのアセット |
| `oidc.<sso-region>.amazonaws.com` | OIDC のトークン交換 |

**外部 ID プロバイダ**（IAM Identity Center と組み合わせる外部 ID プロバイダを使う場合、サインインの流れが ID プロバイダのドメインを経由するため、そのドメインも許可します）:

| ID プロバイダ | 許可するドメイン |
|-------------|--------------|
| Microsoft Entra ID | `login.microsoftonline.com` |
| Okta | `<your-org>.okta.com` |

どの ID プロバイダが設定されているか分からないときは、正確なドメインを ID チームに確認するよう、公式は案内しています。

**AWS GovCloud (US)** を使う場合は、組織が使うリージョンごとに、次の FIPS エンドポイントを許可します（公式ページ更新日: 2026-10-16）。

| URL | 用途 |
|-----|------|
| `runtime-fips.us-gov-east-1.kiro.dev` | Kiro サービス（AWS GovCloud (US-East)） |
| `runtime-fips.us-gov-west-1.kiro.dev` | Kiro サービス（AWS GovCloud (US-West)） |
| `management-fips.us-gov-east-1.kiro.dev` | 設定・アクセス管理（AWS GovCloud (US-East)） |
| `management-fips.us-gov-west-1.kiro.dev` | 設定・アクセス管理（AWS GovCloud (US-West)） |

**これらは、既存の `q` または `q-fips` のルールと並べて追加します。** 古い Kiro クライアントのバージョンは、引き続きそれらの Q エンドポイント（`q-fips.us-gov-east-1.amazonaws.com`・`q-fips.us-gov-west-1.amazonaws.com`）を必要とすることがある、と公式は説明しています。

> **公式ページの記述が変わった点**: 以前の本ページは、GovCloud では商用の Kiro サービスエンドポイントの**代わりに** `q-fips.*.amazonaws.com` を許可し、「GovCloud リージョンは `kiro.dev` の DNS 名に対応していない」と書いていました。現行のページ（公式ページ更新日: 2026-10-16）は、上の `runtime-fips`・`management-fips`（`kiro.dev` 配下）の 4 つを挙げており、`q-fips` を置き換えず併記するよう案内しています。GovCloud の `kiro.dev` の DNS 名に関する以前の記述は、現行のページと一致しません。

**サブスクリプション管理**（Google・GitHub・AWS Builder ID でサインインする場合。Stripe を使用）:

| URL | 用途 |
|-----|------|
| `billing.stripe.com` | 有料プランの請求ポータル |
| `checkout.stripe.com` | プランのアップグレード |

> エンタープライズで IAM Identity Center を使う場合、これらの Stripe ドメインは不要です。

### 4.5 機能を使う場合だけ必要な URL

| URL | 機能 | 用途 |
|-----|------|------|
| `open-vsx.org` | 拡張機能 | 検索とメタデータ |
| `openvsx.eclipsecontent.org` | 拡張機能 | アイコンと VSIX のダウンロード |
| `github.com` | Powers / MCP | リポジトリのクローン |
| `raw.githubusercontent.com` | Powers / MCP | 設定ファイルと readme の画像 |

### 4.6 プロキシの設定

Kiro は IDE の全通信で標準のプロキシ環境変数を尊重します。

- `HTTP_PROXY`
- `HTTPS_PROXY`
- `NO_PROXY`

Kiro 内の **Settings > Proxy** でも設定できます。

> **サインインはプロキシ設定を回避します。** サインイン時、Kiro は既定のブラウザで `app.kiro.dev` を開きます。
> この通信は OS のネットワークスタックを使うため、IDE のプロキシ設定に関わらず
> **IAM Identity Center の URL と `app.kiro.dev` をネットワークレベルで許可する**必要があります。

### 4.7 ワイルドカードでの簡略化（Wildcard rules）

ネットワークのポリシーがワイルドカードのルールを許すなら、許可リストを簡略化できます（公式 [Configuring a firewall, proxy server, or data perimeter](https://kiro.dev/docs/privacy-and-security/firewalls/)・公式ページ更新日: 2026-10-16）。

| ワイルドカード | 対象（公式） |
|--------------|------------|
| `*.kiro.dev` | 1 段のサブドメインの Kiro のドメインすべて |
| `*.app.kiro.dev` | アプリケーションと CDN のアセット |
| `*.kiro.aws.dev` | テレメトリのエンドポイント |
| `*.amazonaws.com` | AWS のサービスのエンドポイントすべて（Kiro サービス・RUM・OIDC・SSO・Cognito） |
| `*.awswaf.com` | GitHub サインインの AWS WAF CAPTCHA |
| `*.captcha.awswaf.com` | GitHub サインインの入れ子の CAPTCHA ホスト（ワイルドカードを 1 段にしか一致させないファイアウォールで追加） |
| `*.token.awswaf.com` | 同上 |
| `*.shortbread.aws.dev` | Cookie の同意 |
| `*.signin.aws` | IAM Identity Center のサインイン |

- ワイルドカードを 1 段のサブドメインにしか一致させないファイアウォールでは、`*.kiro.dev` は `app.kiro.dev` を含みますが `assets.app.kiro.dev` を含みません。その場合は `*.app.kiro.dev` も追加するか、複数段のサブドメインを個別に挙げます（公式）
- 一部のユーザーだけが接続できないときは、公式のトラブルシューティングの「Network connectivity issues」（TLS インスペクションが原因のことがある）を参照してください（[IDE Troubleshooting](https://kiro.dev/docs/ide/troubleshooting/)・公式ページ更新日: 2026-10-20。[02_authentication.md](02_authentication.md) 第5節に症状をまとめています）
- AWS のデータ境界を使っている場合は、このページに挙げたエンドポイントへ Kiro のサービスプリンシパルが到達できるようにポリシーを調整します。VPC レベルの制御は公式の VPC endpoints (AWS PrivateLink) のページにあります（公式）

> **公式ページの記述が変わった点**: 以前の本ページは、ワイルドカード一覧表が「Kiro Web 向けの表示にのみ現れ、IDE ツリーの表示には節そのものが存在しない」と書いていました。現行のページ（公式ページ更新日: 2026-10-16）は、`/docs/privacy-and-security/firewalls/` の同じページに「Wildcard rules」の節を持ち、上の表を載せています。

---

## 5. データはどこに保存され、どう扱われるか

### 5.1 保存されるもの

Kiro は質問・応答・コードなどの追加コンテキスト・リクエストのメタデータを保存します。プロンプトログや日次利用レポートを有効にした場合は、レポート発行とイベント記録に必要なデータも保存されます。

### 5.2 保存されるリージョン

| 利用者の種別 | コンテンツの保存先 |
|------------|----------------|
| **Free Tier・個人サブスクライバー** | **US East (N. Virginia) リージョン** |
| **エンタープライズ利用者** | **プロファイルを設定したリージョン**（サービス提供・維持のため。サービス改善には使われない） |

### 5.3 リージョン間推論（Cross-region inference）

Kiro は Amazon Bedrock を基盤とし、**リージョン間推論**でトラフィックを分散して推論性能と信頼性を高めています。

**リージョン間推論はデータの保存先を変えません。** 処理が行われるのは、データが保存されている地理的範囲内の別リージョンです。

| 地理的範囲 | 推論が行われうるリージョン |
|-----------|----------------------|
| **United States** | US East (N. Virginia) `us-east-1` / US West (Oregon) `us-west-2` / US East (Ohio) `us-east-2` / AWS GovCloud (US-East) / AWS GovCloud (US-West) |
| **Europe** | Europe (Frankfurt) `eu-central-1` / Europe (Ireland) `eu-west-1` / Europe (Paris) `eu-west-3` / Europe (Stockholm) `eu-north-1` / Europe (Milan) `eu-south-1` / Europe (Spain) `eu-south-2` |

> **実験的機能は例外です（重要）**: 実験的タグの付いたモデル・機能では**グローバルなリージョン間推論**が使われ、
> **Kiro プロファイルのリージョン外を含む世界中の商用 AWS リージョンで処理される可能性があります**。
> データの保存先は変わりませんが、処理場所に制約がある組織では実験的機能の扱いを検討する必要があります。

### 5.4 暗号化

| 区分 | 内容 |
|------|------|
| **転送中** | 利用者と Kiro の間、および Kiro と下流の依存先の間のすべての通信を **TLS 1.2 以上**で保護 |
| **保管時** | AWS KMS の **AWS 所有キー**で暗号化（利用者側の操作は不要） |
| **保管時（エンタープライズ）** | 管理者が**カスタマー管理キー**を作成して使える。**対称キーのみ対応**。作成後、Kiro コンソールでキーを指定する |

### 5.5 サービス改善への利用とオプトアウト

| 利用者の種別 | サービス改善への利用 |
|------------|-----------------|
| **Free Tier・個人サブスクライバー** | **利用される場合がある**（質問・入力・生成された応答とコード。より良い回答の提供・運用上の問題の修正・デバッグ・**モデルの学習**などに使われる） |
| **エンタープライズ利用者** | **利用されない**（テレメトリとコンテンツ収集から自動的にオプトアウトされる） |
| Amazon Q Developer Pro サブスクリプション経由 | 利用されない |

**IDE でオプトアウトする手順**:

| 順 | 操作 |
|----|------|
| 1 | Kiro で **Settings** を開く |
| 2 | **User** サブタブに切り替える |
| 3 | **Application** → **Telemetry and Content** を選ぶ |
| 4 | テレメトリを止める: **Data Sharing and Prompt Logging: Usage Analytics And Performance Metrics** のチェックを外す<br>コンテンツ収集を止める: **Data Sharing and Prompt Logging: Content Collection for Service Improvement** のチェックを外す |

> **Free Tier では、サービス改善のオプトアウトをしても不正利用検知のための入力保存は止まりません**（公式明記）。
> Free Tier の入力は不正利用検知の目的で**最大60日間**保存される場合があります。
> OpenAI の GPT モデルでは、分類器がフラグを立てたトラフィックが**最大30日間**保持されます
> （保持先は推論が行われたリージョン）。

> **1.4.154 以降、Content Collection for Service Improvement の設定を変えると、ウィンドウを再読み込みしなくても、すぐにチャットに適用されます**（[1.4.154](../02_update/01_changelog.md#v1-4-154)）。この動作は、公式の Privacy and security ページ（2026-08-04）に記述が見つからず、changelog に基づきます。

**収集されるテレメトリの種類**:

| 種別 | 内容 |
|------|------|
| **利用データ** | Kiro のバージョン・OS（Windows / Linux / macOS）・**匿名のマシン ID** |
| **性能メトリクス** | 機能ごとのリクエスト数・エラー・レイテンシ（ログイン / タブ補完 / コード生成 / Steering / Hooks / Spec 生成 / ツール / MCP） |

### 5.6 ローカルに保存される状態の保護（1.2.37・1.4.5）

> 出典: 公式 changelog（[1.2.37](../02_update/01_changelog.md#v1-2-37)・[1.4.5](../02_update/01_changelog.md#v1-4-5)）。この項に対応する公式の機能ページは、ここで確認できていません（**未確認**）。

| 版 | 対象 | 内容（changelog） |
|----|------|----------------|
| 1.2.37 | ローカル状態と保存済みの IDE セッション | macOS と Linux で、Kiro はこれらを OS のアカウントに限定する |
| 1.4.5 | MCP 構成ファイル（サーバーの資格情報を含むことがある） | macOS と Linux で OS のアカウントに限定する。以前のバージョンのファイルは、次に Kiro を起動したときに保護される |

changelog は、Windows についてこの保護を説明しておらず、Windows での扱いは公式の記述を確認できていません（**未確認**）。

---

## 6. コードリファレンス（公開コードとの類似の通知）

Kiro はオープンソースプロジェクトからも学習しているため、提案が公開コードに似ることがあります。**コードリファレンス**は、その提案の生成に使われた出典の情報です。

| 項目 | 内容 |
|------|------|
| **既定** | **無効**（disabled by default） |
| 有効化 | **Settings** → **User** サブタブ → **Kiro** → **Code References: Reference Tracker** の「Allow Kiro to generate code with references」をチェック |
| ログの参照 | ステータスバーの **Output** タブ → ドロップダウンで **code-references** を選ぶ（有効かつリファレンス付きコードが生成されたときだけ現れる） |
| エンタープライズ | **管理者が全利用者に対してオプトアウトできる**。この設定は管理者が制御し、**利用者側では上書きできない** |

---

## 7. 公式が挙げるベストプラクティス

GitHub や Google の認証で Kiro を使う場合、エージェントは利用者のローカル環境で動作し、次のものにアクセスしうることに注意が必要です。

- ローカルのファイルとリポジトリ
- 環境変数
- **環境に保存された AWS の資格情報**
- 機密情報を含むその他の設定ファイル

公式の推奨（4項目）:

| # | 項目 | 内容 |
|---|------|------|
| 1 | **ワークスペースの分離** | 機密プロジェクトは別ワークスペースに置く／`.gitignore` で機密ファイルへのアクセスを防ぐ／IDE のワークスペーストラスト機能を検討する |
| 2 | **クリーンな環境を使う** | Kiro 専用のユーザーアカウントやコンテナ環境の作成を検討する／現在のプロジェクトに必要なリポジトリとリソースだけにアクセスを限定する |
| 3 | **AWS 資格情報を慎重に扱う** | 適切な権限を持つ一時的な資格情報を使う／名前付きプロファイルで Kiro のアクセスを分離する／機密作業では**必要ないときは環境から AWS 資格情報を外す** |
| 4 | **リポジトリのアクセス制御** | GitHub 認証時に Kiro がアクセスできるリポジトリを確認する／可能ならリポジトリ固有のアクセストークンを使う／権限を定期的に監査する |

> **エージェントに見せないファイルを指定するには** `.kiroignore` を使います（[04_reference/01_kiro-directory.md](../04_reference/01_kiro-directory.md)）。
> `.gitignore` と同じ書き方のパターンでアクセスを制御できます。

### 7.1 リモート拡張機能の注意

公式の警告:

> リモート拡張機能を使うとローカルマシンとリモートマシンの間に接続が開きます。
> **信頼できる相手が所有する、安全なリモートマシンにのみ接続してください。**
> 侵害されたリモートは、その接続を使ってローカルマシン上でコードを実行しうります。

サードパーティ拡張機能（リモート拡張機能を含む）は Kiro が開発・保守・管理しているものではなく、安定性・互換性・継続的なサポートは保証されません。

### 7.2 ローカルコマンドのサンドボックス（1.3.0）

> 出典: [Local command sandbox](https://kiro.dev/docs/sandbox/)（公式ページ更新日: 2026-10-15）・[1.3.0](../02_update/01_changelog.md#v1-3-0)

エージェントが実行するシェルコマンドと、その子プロセスが到達できる範囲を OS の境界で限定する機能です（Kiro IDE 1.3 以降・既定はオフ）。**エージェント本体と組み込みのファイルツール（読み書きできる範囲は権限ルールが決める）は、サンドボックスの外側です。** 公式は、**コマンドにできることを減らすものであって、隔離を保証するものではない**と明記しており、提案されたコマンドのレビューを続け、決して実行させたくない操作には `deny` ルールを残すよう案内しています。

上の「Supervised モードはセキュリティ機構ではない」（§1）と同じく、これだけでエージェントのアクセス範囲が閉じるわけではありません。設定方法は [01_features/03_permissions.md](../01_features/03_permissions.md#10-ローカルコマンドのサンドボックス13-で追加)、ネットワークの規則は [04_reference/03_permissions.md](../04_reference/03_permissions.md) の `sandbox_network` を参照してください。

---

## 8. URL の取得（`web_fetch`）について

チャットで URL を貼ると、その内容を取得してコンテキストとして使えます。公式は「**取得する URL の内容について、およびその利用が第三者の規約や法令に準拠していることについては利用者に責任がある**」と明記しています。

Web ツールは組織側で無効化できます（[04_enterprise.md](04_enterprise.md) §4）。

> 出典: [Web tools](https://kiro.dev/docs/tools/web/)（公式ページ更新日: 2026-12-22。取得のモードは、この更新版で確認。ほかは 2026-10-09 の版で確認）・[1.2.56](../02_update/01_changelog.md#v1-2-56)

### 8.1 URL の扱い（IDE）

公式の URL handling は、IDE の `web_fetch` について次のように説明しています。

- URL のクエリ文字列とフラグメントを**保持**する
- 取得の前に、HTTP の URL を **HTTPS に上げる**
- URL にユーザー名またはパスワードが含まれているときは、その認証情報を**削除**し、変更したことを結果に注記する

1.2.56 の changelog は、`web_fetch` が URL のクエリ文字列とフラグメントを落とす問題を修正し、埋め込まれた資格情報も除去するようになったと説明しています。

### 8.2 通信の出どころとプロキシ

- ローカルの IDE セッションでは、`web_fetch` は**自分のマシンから**実行され、標準のプロキシ環境変数（`HTTP_PROXY`・`HTTPS_PROXY`・`ALL_PROXY`・`NO_PROXY`）に従います
- Kiro Web・Mobile・クラウドセッション（IDE または CLI）では、管理されたサンドボックス内で実行され、サンドボックスのインターネットアクセス設定に従います
- ローカルのファイアウォールの設定は第4節を参照してください

### 8.3 取得の上限（公式）

| 項目 | 値 |
|------|-----|
| 最大ページサイズ | 10 MB |
| `selective` モードの最大出力 | 8,000 文字 |
| タイムアウト | 30 秒 |
| 最大リダイレクト数 | 10 |
| コンテンツタイプ | text/HTML のみ |

取得のモードは `selective`（検索語に一致した箇所の周辺を最大 8,000 文字）・`truncated`（既定。先頭 8,192 文字）・`full`（全体。最大 10 MB）です。特定の内容を求めないときは `truncated` になります（公式 [Web tools](https://kiro.dev/docs/tools/web/)・公式ページ更新日: 2026-12-22）。本サイトの 1.7.2 対応版までの本ページは、`selective` を既定、`truncated` を先頭 8,000 文字と書いていました。1.7.76 の changelog は、`web_fetch` の `truncated` のモードが、長いページの先頭 8,192 文字を返すようになった（以前は 4,096 文字で止まっていた）と説明しています（[1.7.76](../02_update/01_changelog.md#v1-7-76)）。

**1.4.121・1.4.154 での変更**（公式 Web tools ページ（2026-10-09）には記述が見つからず、各版の changelog に基づきます）:

| 版 | 内容（changelog） |
|----|------------------|
| [1.4.121](../02_update/01_changelog.md#v1-4-121) | Kiro は Web ページを取得するとき、サイトに Markdown または HTML を求める。Markdown を提供するサイトでは、コードブロックとリンクが保たれる |
| [1.4.154](../02_update/01_changelog.md#v1-4-154) | 10 MB の取得上限より大きいページを、ネットワークエラーではなく「大きすぎる」と報告する。ページのダウンロードも2回ではなく1回になる |

### 8.4 エージェントごとに無効にする

公式は、エージェント単位で Web ツールを使えなくする方法として、`web` タグの除外（エージェント設定の `excludedTools` を使う JSON の例）と、権限での `web_fetch`・`web_search` への `deny` の2つを挙げています。権限の書き方は [04_reference/03_permissions.md](../04_reference/03_permissions.md) を参照してください。前者の JSON の例が IDE のエージェント定義（Markdown 形式）にそのまま当てはまるかは、公式の記述を確認できていません（**未確認**）。

管理者が Kiro コンソールで Web ツールを無効にした場合の制限は、クライアント側で強制されます。公式は、利用者が回避できる可能性があると警告しています。

---

## 関連ドキュメント

- [04_enterprise.md](04_enterprise.md) - 組織側の制御（ガバナンス・バージョン固定・プロンプトログ）
- [02_authentication.md](02_authentication.md) - 認証方式とデータ利用の関係
- [04_reference/03_permissions.md](../04_reference/03_permissions.md) - capability ベースの権限モデル
- [01_features/04_autopilot-supervised.md](../01_features/04_autopilot-supervised.md) - 2つのモードの使い方
