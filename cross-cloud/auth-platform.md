# 自社サービスの利用者認証をどの基盤に任せるか

自社で提供する Web サービスや SaaS の利用者（顧客）のログインを、どの認証基盤に任せるかを比べる。
候補はマネージドの **Auth0**、**Google Cloud Identity Platform**、**Amazon Cognito** と、OSS をセルフホストする **Keycloak**、**ZITADEL**、**Ory（Kratos + Hydra）** の六つである。

個人開発で Google ログインを付けるだけなら、[個人開発のアプリに Google ログインを付ける方法](google-login.md) で足りる。
本ファイルはその先の、メールアドレスとパスワードのログイン、MFA、法人顧客ごとの SSO（SAML / OIDC）、移行のしやすさまで含めて基盤を選ぶ場面を扱う。
社員向けの ID 管理（Google の Cloud Identity、Entra ID、Okta Workforce など）は対象外とする。

本ファイルは [README](../README.md) の「クラウドごとの構成」の代わりに、六つの構成を並べる。

## 1. 解きたい課題と前提

認証基盤を選ぶときに決めることは、主に次の四つである。

- ユーザーの一覧とパスワードのハッシュを、誰のどこに置くか。
- ログイン画面を、基盤がホストする画面で済ませるか、自分で作るか。
- 法人顧客ごとのログイン（顧客企業の IdP との SAML / OIDC 連携、組織ごとの MFA の強制など）を、どの単位で分けるか。
- 将来ほかの基盤に移るとき、ユーザーとパスワードのハッシュを持ち出せるか。

前提は次のとおりとする。

- 利用者は数千から数十万人の規模とする。B2C（一般の消費者）と B2B（法人顧客の社員）の両方を考える。
- ログイン方法は、メールアドレスとパスワード、Google などのソーシャルログイン、法人顧客の IdP との SAML / OIDC 連携とする。
- アプリの API は、基盤が発行した JWT（アクセストークン）を検証して利用者を見分ける。
- OSS は Kubernetes か、コンテナを動かせるマネージドサービス（ECS、Cloud Run など）で動かし、DB はマネージドの PostgreSQL を使う。
- マネージドのサービスは新規に契約し、ユーザープールなども新しく作るものとする。
- 料金は 2026 年 12 月時点の公開価格（USD）で、為替と税は考えない。

## 2. 構成

<!-- 図は draw.io で images/auth-platform-*.drawio.svg を開けば編集できる -->

### A. Auth0

![Auth0 の構成図](images/auth-platform-a.drawio.svg)

- Okta が提供する認証サービスである。テナントを作り、ログイン画面は Universal Login（Auth0 がホストする画面）を使う。
- テナントを作るときにデータの置き場所のリージョンを選べ、日本（`*.jp.auth0.com`）も選択肢にある。ただし日本を選べるプランは確認できなかった[^auth0-region]。
- ログイン時に Actions（JavaScript の関数）を実行して、トークンに独自の値を足したり、条件によってログインを拒んだりできる。
- B2B 向けに **Organizations** があり、顧客企業ごとに Enterprise 接続（SAML / OIDC / Entra ID などの顧客の IdP との連携）、ブランディング、メンバーの招待を分けられる。
- 料金は B2C と B2B で別の料金表になっている。無料プランは 25,000 MAU まで使えるが、Enterprise 接続は 1 個、Organizations は 5 個まで、ログの保持は 1 日、SLA はない[^auth0-price]。
- 既存ユーザーの一括インポートでパスワードのハッシュを持ち込め、bcrypt のほか argon2、scrypt、pbkdf2、sha 系などに対応する[^auth0-import]。持ち出しは Management API ではできず、有料プランでサポートに依頼する[^auth0-export]。

### B. Google Cloud Identity Platform

![Identity Platform の構成図](images/auth-platform-b.drawio.svg)

- Firebase Authentication と同じ仕組みを、Google Cloud のサービスとして SLA 付きで使えるようにしたものである。
- ログイン画面のホストはなく、ブラウザやアプリから SDK（または FirebaseUI）を呼んで、画面は自分で作る。ログインすると Identity Platform の ID トークン（JWT）が手に入り、API はこれを公開鍵で検証する。
- **マルチテナンシー**（テナント）があり、テナントごとにユーザー、ログイン方法、SAML / OIDC の連携先を分けられる。ただしアカウントリンクの無効化やテナント単位のブロッキング関数など、テナントで使えない機能がある[^gip-tenant]。
- ブロッキング関数（`beforeCreate`、`beforeSignIn`）で、ユーザー作成やログインの前に独自の処理を挟める。7 秒以内に応答しないとログインが失敗する[^gip-blocking]。
- MFA は SMS と TOTP に対応する。SMS は 1 通ごとに課金され、日本宛ては 1 通 0.03 USD である[^gip-price]。パスキーへの対応は、公式ドキュメントで確認できなかった。
- パスワードのハッシュは、Firebase CLI の `firebase auth:export` で Firebase 独自の scrypt のまま書き出せる。scrypt のパラメータはプロジェクトの設定画面で確かめる[^gip-export]。インポートは bcrypt、scrypt、pbkdf2、HMAC 系などに対応し、初回ログイン時に scrypt に再ハッシュされる[^gip-import]。

### C. Amazon Cognito

![Amazon Cognito の構成図](images/auth-platform-c.drawio.svg)

- AWS のユーザープールに利用者を置く。東京リージョンで作れる。
- プランは **Lite**、**Essentials**、**Plus** の三つで、ユーザープールごとに選ぶ。パスキー、メールの OTP によるパスワードレス、マネージドログイン（ビジュアルエディタで調整でき、日本語を含む 12 言語に対応する画面）は Essentials 以上、侵害されたパスワードの検出やリスクに応じた追加認証は Plus である[^cognito-plan]。
- API Gateway の Cognito オーソライザーや ALB の認証アクションにそのまま組み込める。Lambda トリガーで、ログインの前後やトークンの発行時に処理を挟める。
- マルチテナントの専用の仕組みはなく、ユーザープールを顧客ごとに分ける、アプリクライアントを分ける、グループやカスタム属性で見分ける、などの方式から選ぶ[^cognito-mt]。ユーザープールを分けるとテナントごとに設定を変えられるが、運用の手間が増える。ユーザープールは 1 リージョンに既定で 1,000 個まで作れる[^cognito-quota]。
- 同じユーザープールのマネージドログインのセッション Cookie は、全アプリクライアントで共有される。テナントごとにアプリクライアントを分けても、Cookie だけで別のテナントのアプリにログインできてしまうので、厳密に分けたいならユーザープールを分ける[^cognito-mt]。
- パスワードのハッシュは書き出せず、ハッシュの持ち込みもできない[^cognito-password]。他から移ってくるときは、ユーザー移行の Lambda トリガーで、初回ログイン時に旧基盤でパスワードを確かめて取り込む[^cognito-migration]。

### D. Keycloak

![Keycloak の構成図](images/auth-platform-d.drawio.svg)

- Red Hat が中心に開発する Java（Quarkus）製の OSS で、CNCF のインキュベーションプロジェクトである。ライセンスは Apache 2.0 で、2026 年 12 月時点の最新は 26.8.2 である[^keycloak-release]。
- DB は PostgreSQL、MySQL、MariaDB、Oracle、SQL Server から選ぶ[^keycloak-db]。セッションはメモリ上のキャッシュ（Infinispan）に持ち、公式のサイジングでは 1 Pod あたりメモリ 1,250 MB、1 vCPU でパスワードログイン毎秒 15 回が目安である[^keycloak-sizing]。
- OIDC、OAuth 2.0、SAML 2.0（IdP としても SP としても使える）、LDAP / Active Directory との連携、パスキーに対応する。SCIM は 26.8 で正式にサポートされた[^keycloak-release]。
- テナントの分け方は二つある。完全に分ける単位の **realm** と、26 で入った **Organizations** である。Organizations は一つの realm の中で、顧客企業ごとにメンバー、メールドメイン、IdP を分ける[^keycloak-release]。
- ログイン画面は Freemarker のテーマで作り替える。React などで書きたい場合は Keycloakify（サードパーティ）を使う。独自の処理は SPI（Java のプラグイン）で足し、JAR を置いて再ビルドする[^keycloak-spi]。
- パスワードのハッシュを他の形式のまま持ち込む公式の手順はなく、bcrypt などを扱う SPI を自作するか、サードパーティの拡張を使う。
- マイナーバージョンはおおむね 3 か月ごとに出る。マイナー間でも挙動の変わる変更があり、26.8.2 のように「全ノードを同時に止めて上げる」必要がある版もある[^keycloak-upgrade]。

### E. ZITADEL

![ZITADEL の構成図](images/auth-platform-e.drawio.svg)

- スイスの ZITADEL 社が開発する OSS である。2026 年 12 月時点の最新は v4.22.0 である。v3 からライセンスが Apache 2.0 から **AGPL 3.0** に変わり、ログイン画面（`apps/login/`）だけは MIT である[^zitadel-license]。
- DB は PostgreSQL だけで、v3 で CockroachDB への対応をやめた[^zitadel-db]。
- 1 インスタンスに **Organizations** を複数持ち、組織ごとにユーザー、IdP、パスワードの規則、MFA、ブランディングを分けられる。マルチテナントの B2B を最初から想定した作りで、プロジェクトのロールを取引先の組織に委ねる仕組み（Project grant）もある[^zitadel-org]。
- OIDC、OAuth 2.0、SAML 2.0、パスキー、TOTP、メール / SMS の OTP、LDAP、SCIM 2.0 に対応する[^zitadel-readme]。
- ログイン画面は Login UI v2（Next.js 製）で、fork して自分で作り替えてデプロイできる[^zitadel-login]。独自の処理は Actions v2 で、外部の HTTP エンドポイントを呼び出す形で足す[^zitadel-actions]。
- パスワードのハッシュは bcrypt、scrypt、pbkdf2、argon2、md5 系などを検証でき、初回ログイン時に再ハッシュする。ただし bcrypt 以外は管理者が有効にする必要があり、Firebase 独自の scrypt は扱えない[^zitadel-hash]。
- 公式のマネージド版 **ZITADEL Cloud** があり、セルフホストと同じものを使える。料金は MAU ではなく DAU（その日にログインしたユーザー数）で数え、Pro プランは月 100 USD で 25,000 DAU を含む[^zitadel-price]。

### F. Ory（Kratos + Hydra）

![Ory の構成図](images/auth-platform-f.drawio.svg)

- ドイツの Ory 社が開発する Go 製の OSS 群で、ライセンスは Apache 2.0 である。役割ごとに分かれており、ユーザーとログインの流れは **Kratos**、OAuth 2.0 / OIDC のトークン発行は **Hydra** が受け持つ。権限の判定は Keto、SAML と SCIM は Polis が受け持つ[^ory-products]。2026 年 12 月時点の最新は Kratos と Hydra ともに v26.2.0 である。
- DB は PostgreSQL、MySQL、CockroachDB から選ぶ。
- Kratos は画面を持たない（ヘッドレス）。ログイン画面は自分で作り、Kratos の API を呼ぶ。React 用の部品 `@ory/elements-react` を使うと手間が減る[^ory-elements]。
- SAML と SCIM を受け持つ Polis は、OSS 版で使える範囲について公式の記述が食い違っており、確認できなかった。法人顧客の SSO が要るなら、採用前に確かめる。
- 自分で作るぶん画面の自由度は一番高いが、OAuth 2.0 / OIDC の IdP として他のアプリにトークンを発行するには、Hydra を組み合わせ、ログインと同意の画面をつなぐ部分も自分で作る。
- パスワードのハッシュの持ち込みは六つの中で一番幅広く、bcrypt、argon2、scrypt、pbkdf2、Firebase 独自の scrypt などに対応する[^ory-import]。
- **B2B の Organizations とマルチテナンシーは OSS 版になく、有償の Ory Enterprise License（OEL）でしか使えない**。Ory Network でも、価格ページではマルチテナントの本番環境は Enterprise プラン限定になっている。Kratos の Webhook のうち、ログイン失敗時に呼ぶものなども OEL と Ory Network 限定である[^ory-oel]。
- 公式のマネージド版 **Ory Network** があり、本番で使える Production プランは年 770 USD に加え、aDAU（日ごとのアクティブユーザー数の月平均）1 人あたり月 0.14 USD がかかる[^ory-price]。

## 3. トレードオフ

### 機能の差

| 観点                        | A: Auth0                                      | B: Identity Platform                     | C: Cognito                                                             | D: Keycloak                        | E: ZITADEL                                 | F: Ory                                               |
| --------------------------- | --------------------------------------------- | ---------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------- | ------------------------------------------ | ---------------------------------------------------- |
| ログイン画面                | ホストされた画面（Universal Login）           | 自作（SDK / FirebaseUI）                 | ホストされた画面（Lite は旧型の画面のみ。Essentials 以上で日本語も可） | ホストされた画面（テーマで変える） | ホストされた画面（Next.js を fork できる） | 自作（OSS）／Ory Network は用意された画面あり        |
| 法人顧客ごとの分離          | Organizations（B2B プランで数は無制限）       | テナント                                 | 専用の仕組みなし（ユーザープールを分けるなど）                         | realm と Organizations             | Organizations                              | OEL か Ory Network の Enterprise のみ                |
| 顧客の IdP との SAML / OIDC | B2B Essentials で 3 個、追加は 1 個月 100 USD | 50 MAU を超えると 1 MAU 0.015 USD        | 50 MAU を超えると 1 MAU 0.015 USD                                      | 追加料金なし                       | 追加料金なし                               | Polis で対応（OSS で使える範囲は要確認）             |
| パスキー                    | 対応                                          | 公式ドキュメントで確認できない           | Essentials 以上                                                        | 対応                               | 対応                                       | 対応（パスワードレスとして）                         |
| SCIM                        | Enterprise 接続で受け付け（プランは要確認）   | なし                                     | なし                                                                   | 26.8 で正式対応                    | 対応                                       | Polis で対応                                         |
| 独自の処理を足す方法        | Actions（JavaScript）                         | ブロッキング関数（HTTP、7 秒以内）       | Lambda トリガー                                                        | SPI（Java の JAR）                 | Actions v2（HTTP）                         | Webhook（一部は OEL 限定）                           |
| ハッシュの持ち込み          | bcrypt、argon2、scrypt、pbkdf2 など           | bcrypt、scrypt、pbkdf2、HMAC 系など      | できない（移行 Lambda で初回ログイン時に取り込む）                     | 公式の手順なし（SPI を自作）       | bcrypt、scrypt、pbkdf2、argon2 など        | bcrypt、argon2、scrypt、pbkdf2、Firebase scrypt など |
| ハッシュの持ち出し          | サポートに依頼（有料プラン）                  | `firebase auth:export` で可              | できない                                                               | 自分の DB にある                   | 自分の DB にある                           | 自分の DB にある                                     |
| データの置き場所            | 日本リージョンあり（プランは要確認）          | リージョンを選べるとの記載は見当たらない | 東京リージョン                                                         | 自由                               | 自由（Cloud はリージョンを選ぶ）           | 自由                                                 |
| SLA                         | Enterprise プランのみ 99.99%                  | 99.95%                                   | 99.9%（Plus は 99.99%）                                                | なし（自分で持つ）                 | Cloud の Pro は SLA が月 999 USD の追加    | Ory Network の有料プランで要確認                     |

### 運用負荷

- A〜C は、基盤そのもののパッチ当て、スケール、冗長化、パスワードの総当たり対策をサービスが受け持つ。運用するのはテナントやユーザープールの設定と、Actions、ブロッキング関数、Lambda トリガーなどの独自の処理だけである。
- B は画面を持たないので、ログイン、サインアップ、パスワードの再設定、MFA の登録の画面を全部自分で作る。A と C より初期の実装量が多い。
- D〜F は、認証基盤のサーバーと DB を自分で動かす。認証が止まると全部のサービスにログインできなくなるので、冗長化、バックアップ、監視、脆弱性が出たときの即日のアップデートを自分で受け持つ。少なくとも 2 台以上で動かし、DB はマネージドの PostgreSQL に任せるのが現実的である。
- D は機能が一番多いぶん、設定項目も多い。マイナーバージョンが 3 か月ごとに出て、上げるたびにアップグレードガイドの破壊的変更を確かめる作業が要る。SPI で足した Java のコードも、Keycloak の版に合わせて直し続ける。
- E は ZITADEL 本体（Go）とログイン画面（Next.js）の 2 つのコンテナと PostgreSQL で動く。キャッシュのクラスタを組む必要がなく、Java の拡張を抱えないぶん D より身軽だが、動かすコンテナの数は D と大差ない。ただし AGPL なので、ZITADEL のコードを改変して外部に提供する場合はソースの公開義務がかかりうる。そのまま使うだけなら問題になりにくいが、法務に確認しておく。
- F は Kratos、Hydra、自作のログイン画面と、動かすものが一番多い。部品ごとに置き換えられる自由さと引き換えに、組み合わせる設計と運用を自分で持つ。

### コスト

メールアドレスとパスワード、またはソーシャルログインで入る利用者の、認証基盤の月額を MAU ごとに並べる。
SAML / OIDC で入る法人顧客の利用者、SMS の送信、M2M のトークンは含めない。

| MAU     | A: Auth0（B2C Essentials）  | B: Identity Platform | C: Cognito Lite | C: Cognito Essentials | C: Cognito Plus | D〜F: セルフホスト |
| ------- | --------------------------- | -------------------- | --------------- | --------------------- | --------------- | ------------------ |
| 1,000   | 70 USD（無料プランなら 0）  | 0                    | 0               | 0                     | 20 USD          | インフラ代のみ     |
| 10,000  | 700 USD（無料プランなら 0） | 0                    | 0               | 0                     | 200 USD         | インフラ代のみ     |
| 50,000  | 3,500 USD                   | 0                    | 約 220 USD      | 約 600 USD            | 約 1,000 USD    | インフラ代のみ     |
| 100,000 | 料金表で問い合わせ          | 約 275 USD           | 約 495 USD      | 約 1,350 USD          | 約 2,000 USD    | インフラ代のみ     |

- A は MAU が増えると一番高くなる。B2C Essentials は 1,000 MAU で月 70 USD、10,000 MAU で月 700 USD と、MAU にほぼ比例する。B2B Essentials はさらに高く、1,000 MAU で月 300 USD、10,000 MAU で月 2,100 USD である[^auth0-price]。無料プランは 25,000 MAU まで 0 だが、MFA の一部の要素や SLA がない。
- B は 50,000 MAU まで無料で、超えた分に 1 MAU 0.0055 USD がかかる。100,000 MAU で 50,000 × 0.0055 = 275 USD である[^gip-price]。
- C は 10,000 MAU を超えた分に、Lite は 0.0055 USD、Essentials は 0.015 USD がかかる。Plus には無料枠がなく、全 MAU に 0.02 USD がかかる[^cognito-price]。
- B と C は、顧客の IdP との SAML / OIDC で入る利用者に 50 MAU を超えると 1 MAU 0.015 USD がかかる。無料の 50 MAU は、B はプロジェクトごと、C は AWS アカウント（または Organizations の組織）ごとに数える。法人顧客の社員が 1 万人ログインすれば、それだけで月約 150 USD である。
- D〜F は利用者数に比例する料金がない。かかるのはコンテナと PostgreSQL のインフラ代と、運用する人の時間である。冗長化した最小構成でも、マネージドの PostgreSQL を含めると月数百 USD はかかり、運用する人の人件費まで入れると、数万 MAU の規模ではマネージドの方が安く済むことが多い（B と C の Lite は 10,000〜50,000 MAU まで無料）。
- E と F のマネージド版は DAU で数えるので、MAU の表とは単純に比べられない。毎日ログインする業務アプリと、月に 1 回しか来ない B2C のサービスとでは、同じ MAU でも料金が大きく変わる。

### ロックイン

- 移行で一番困るのはパスワードのハッシュである。持ち出せなければ、移行先で全員にパスワードを再設定してもらうか、旧基盤を残したまま初回ログイン時に一人ずつ移す（Cognito の移行 Lambda や Ory のパスワード移行 Webhook のような仕組み）しかない。
- C はハッシュを書き出せないので、六つの中で一番出にくい。Cognito から出るときは、Cognito を残したまま移行先で一人ずつ移す。
- A はサポート経由で書き出せるが、時期の保証はない。B は Firebase 独自の scrypt のまま書き出せ、F は Firebase の scrypt をそのまま読める。B から F へは、パスワードの再設定なしで移れる。
- D〜F はハッシュが自分の DB にあるので、形式さえ移行先が読めれば持ち出せる。
- ユーザー ID も基盤が発行したもの（Auth0 の `user_id`、Cognito の `sub` など）になる。アプリのテーブルには自前のユーザー ID を主キーとして持ち、基盤の ID は別の列に持っておくと、移行時に書き換えるのが対応表だけで済む。
- 独自の処理も移行の対象になる。Auth0 の Actions、Cognito の Lambda トリガー、Keycloak の SPI はそれぞれの API に依存するので、移行先で書き直す。ZITADEL の Actions v2 と Ory の Webhook は HTTP で呼ばれる外部の処理なので、比べると書き直しは少ない。

## 4. 選ぶ基準

まず、認証基盤を自分で運用できる体制があるかで分かれる。

### 運用を持ちたくない（マネージド）

- バックエンドが AWS にあり、API Gateway や ALB で JWT を検証したい → **C（Cognito）**。パスキーや日本語のログイン画面が要るなら Essentials にする。ただしハッシュを持ち出せないので、出るときの手間は覚悟しておく。
- 利用者が多い B2C で、料金を抑えたい、画面は自分で作る → **B（Identity Platform）**。50,000 MAU まで無料で、無料枠が一番大きい。
- B2B で、顧客企業ごとの SSO、招待、組織ごとの設定を早く揃えたい → **A（Auth0）**。機能と画面の完成度は一番高い。ただし MAU が増えると料金が一番高くなるので、数万 MAU を超える B2C には向かない。

### 運用を持てる（セルフホスト）

- 機能の多さと実績を重視する、SAML や LDAP との連携が多い → **D（Keycloak）**。Java の SPI を書ける人がいて、3 か月ごとのアップグレードを回せることが前提になる。
- B2B のマルチテナントを、少ない部品で動かしたい → **E（ZITADEL）**。AGPL に問題がないかを先に確かめる。運用を持ちきれなくなったら、同じものを ZITADEL Cloud に移せる。
- ログイン画面を完全に自分のデザインで作りたい、Firebase など他の基盤からパスワードを持ち込みたい → **F（Ory）**。B2B の組織管理が要るなら OEL か Ory Network の Enterprise が前提になるので、OSS だけで済むかを先に確かめる。

迷ったら、使っているクラウドのサービス（AWS なら C、Google Cloud なら B）から始め、移行に備えてアプリ側で自前のユーザー ID を持っておくのがよい。
セルフホストは、データの置き場所の要件や、MAU に比例する料金が許容できない規模になってから検討しても遅くない。

[^auth0-region]: [Create Tenants - Auth0 Docs](https://auth0.com/docs/get-started/auth0-overview/create-tenants)、[Auth0 FAQ](https://auth0.com/faq)。日本リージョンを使えるプランは確認できなかった。

[^auth0-price]: [Auth0 Pricing](https://auth0.com/pricing)。B2B は 30,000 MAU 以上が問い合わせ。無料プランのログ保持 1 日、Organizations の上限（無料 5 個、B2C 10 個、B2B は無制限）、MFA の要素の制限もこのページによる。Enterprise 接続は B2C の Essentials / Professional では使えず、B2B Professional は 5 個。

[^auth0-import]: [Bulk User Imports](https://auth0.com/docs/manage-users/user-migration/bulk-user-imports)、[Bulk User Import Database Schema and Examples](https://auth0.com/docs/manage-users/user-migration/bulk-user-import-database-schema-and-examples)。`password_hash` に直接入れられるのは bcrypt だけで、ほかは `custom_password_hash` で指定する。

[^auth0-export]: [Export Data - Auth0 Docs](https://auth0.com/docs/troubleshoot/customer-support/manage-subscriptions/export-data)。無料プランでは依頼できない。

[^gip-tenant]: [Multi-tenancy - Identity Platform](https://docs.cloud.google.com/identity-platform/docs/multi-tenancy)、[Quotas and limits](https://docs.cloud.google.com/identity-platform/quotas)。テナントは請求先アカウントがないと 2 個まで。

[^gip-blocking]: [Customizing the authentication flow using blocking functions](https://docs.cloud.google.com/identity-platform/docs/blocking-functions)

[^gip-price]: [Identity Platform pricing](https://cloud.google.com/identity-platform/pricing)。50,000〜99,999 MAU が 0.0055 USD、100,000〜999,999 MAU が 0.0046 USD。SAML / OIDC はプロジェクトごとに 50 MAU まで無料。SMS は 1 日 10 通まで無料。

[^gip-export]: [Firebase CLI: auth:export](https://firebase.google.com/docs/cli/auth)

[^gip-import]: [Import users - Firebase Admin SDK](https://firebase.google.com/docs/auth/admin/import-users)。Argon2 は Java の Admin SDK でのみ指定できる。

[^cognito-plan]: [User pool feature plans - Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-sign-in-feature-plans.html)、[Managed login](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-managed-login.html)

[^cognito-mt]: [Multi-tenant application best practices](https://docs.aws.amazon.com/cognito/latest/developerguide/multi-tenant-application-best-practices.html)

[^cognito-quota]: [Quotas in Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/quotas.html)。引き上げると 10,000 個まで。

[^cognito-password]: [Managing user passwords](https://docs.aws.amazon.com/cognito/latest/developerguide/managing-users-passwords.html)、[Approaches for migrating users to Amazon Cognito user pools](https://aws.amazon.com/blogs/security/approaches-for-migrating-users-to-amazon-cognito-user-pools/)

[^cognito-migration]: [Importing users with a user migration Lambda trigger](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-import-using-lambda.html)。移行中はアプリクライアントで `USER_PASSWORD_AUTH` を有効にする必要があり、イベントをそのままログに出すとパスワードが CloudWatch Logs に残る。

[^cognito-price]: [Amazon Cognito Pricing](https://aws.amazon.com/cognito/pricing/)。US East の単価。Lite の 0.0055 USD は 100,000 MAU までで、その先は 0.0046 USD。M2M のトークン発行は 1 回 0.00225 USD。2024 年 11 月 22 日より前に作った Lite のユーザープールには 50,000 MAU の無料枠が残る。

[^keycloak-release]: [Keycloak 26.8.2](https://github.com/keycloak/keycloak/releases/tag/26.8.2)、[Release notes](https://www.keycloak.org/docs/26.8.0/release_notes/)、[Downloads](https://www.keycloak.org/downloads)

[^keycloak-db]: [Configuring the database - Keycloak](https://www.keycloak.org/server/db)

[^keycloak-sizing]: [Concepts for sizing CPU and memory resources](https://www.keycloak.org/high-availability/single-cluster/concepts-memory-and-cpu-sizing)。メモリは 10,000 セッションをキャッシュした場合の値。

[^keycloak-spi]: [Server Developer Guide](https://www.keycloak.org/docs/latest/server_development/)、[Keycloakify](https://docs.keycloakify.dev/)

[^keycloak-upgrade]: [Upgrading Guide](https://www.keycloak.org/docs/latest/upgrading/index.html)。26.8.2 は管理 API の audience の検査や SAML の entityID の検証などが変わり、ローリングアップグレードができない。

[^zitadel-license]: [ZITADEL v4.22.0](https://github.com/zitadel/zitadel/releases/tag/v4.22.0)、[LICENSING.md](https://github.com/zitadel/zitadel/blob/main/LICENSING.md)、[Apache to AGPL](https://zitadel.com/blog/apache-to-agpl)。AGPL を避けたい場合は商用ライセンスがある。

[^zitadel-db]: [Database - ZITADEL Docs](https://zitadel.com/docs/self-hosting/manage/database)、[Move to PostgreSQL](https://zitadel.com/blog/move-to-postgresql)

[^zitadel-org]: [Organizations - ZITADEL Docs](https://zitadel.com/docs/concepts/structure/organizations)

[^zitadel-readme]: [zitadel/zitadel](https://github.com/zitadel/zitadel)

[^zitadel-login]: [Fork and deploy the login app](https://zitadel.com/docs/guides/integrate/login-ui/fork-and-deploy-login-app)

[^zitadel-actions]: [Actions v2 - ZITADEL Docs](https://zitadel.com/docs/concepts/features/actions_v2)

[^zitadel-hash]: [Secrets - ZITADEL Docs](https://zitadel.com/docs/concepts/architecture/secrets)、[Migrate users](https://zitadel.com/docs/guides/migrate/users)。ZITADEL Cloud では argon2 を使えない。

[^zitadel-price]: [ZITADEL Pricing](https://zitadel.com/pricing)。Free プランは 100 DAU まで。Pro の 25,000 DAU を超えた分の単価は掲載されていない。SLA はサポートと合わせたアドオンで月 999 USD。

[^ory-products]: [Ory products overview](https://www.ory.com/docs/products/products-overview)、[Kratos v26.2.0](https://github.com/ory/kratos/releases/tag/v26.2.0)、[Hydra v26.2.0](https://github.com/ory/hydra/releases/tag/v26.2.0)

[^ory-elements]: [ory/elements](https://github.com/ory/elements)。旧 `@ory/elements` はメンテナンスモード。

[^ory-import]: [Import user accounts and identities](https://www.ory.com/docs/kratos/manage-identities/import-user-accounts-identities)。取り込めない形式は `use_password_migration_hook` で Webhook に検証させられる。

[^ory-oel]: [Ory Enterprise License](https://www.ory.com/docs/self-hosted/oel)、[Configure hooks](https://www.ory.com/docs/kratos/hooks/configure-hooks)

[^ory-price]: [Ory Pricing](https://www.ory.com/pricing)。無料の Developer プランは本番環境を作れない。Production プランは年 770 USD で aDAU 0.14 USD（月 21 USD 分のクレジットを含む）。Growth プランは年 9,350 USD で aDAU 0.12 USD。
