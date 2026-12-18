# 個人開発のアプリに Google ログインを付ける方法

個人で作る Web アプリに「Google でログイン」を付けるとき、認証をどこに任せるかを比べる。
候補は **Google OAuth をアプリから直接使う**、**Firebase Authentication**、**Amazon Cognito**、**Auth0**、**Supabase Auth**、**Cloudflare Access** の六つである。

どの構成でも、Google Cloud のプロジェクトで OAuth クライアント（Client ID と Client Secret）を本番では自分で発行するところは同じである（Firebase だけは Google ログインを有効にすると自動で作られ、Auth0 は開発中に限って Auth0 の開発用キーで代用できる）。
違いは、Google から返ってきた結果を受け取り、ユーザーを管理し、セッションを発行する役目を、誰が受け持つかにある。

本ファイルは [README](../README.md) の「クラウドごとの構成」の代わりに、六つの構成を並べる。

## 1. 解きたい課題と前提

Google ログインを付けるときに決めることは、主に次の三つである。

- Google から返ってきた認可コードを、どこでトークンに交換し、ID トークンを検証するか。
- ログインしたユーザーの一覧（ユーザー ID、メールアドレス、最終ログイン日時など）を、どこに持つか。
- アプリの API が「このリクエストは誰からか」を何で確かめるか（Cookie のセッションか、JWT か）。

前提は次のとおりとする。

- 個人開発で、利用者は自分だけか、一般に公開しても多くて数万人とする。
- ログイン方法は Google が主で、あとから GitHub や Apple を足すかもしれない程度とする。メールアドレスとパスワードでのログインは必須にしない。
- Google に求めるスコープは `openid`、`email`、`profile` だけとする。この三つは Google の審査が要らないスコープで、Drive や Gmail などの API を呼ぶ場合は対象外とする。
- Google の OAuth 同意画面は、公開ステータスを「本番環境」にしておく。「テスト」のままだと、登録したテストユーザー（100 人まで）しかログインできない。ロゴを表示するにはブランドの確認が要るので、急ぐならロゴなしで公開する。
- 料金は 2026 年 12 月時点の公開価格で、為替は考えない。

## 2. 構成

<!-- 図は draw.io で images/google-login-*.drawio.svg を開けば編集できる -->

### A. Google OAuth をアプリから直接使う

![Google OAuth を直接使う構成図](images/google-login-a.drawio.svg)

- アプリ（Next.js、Hono など）に **Auth.js（NextAuth）** や **Better Auth** などのライブラリを入れ、Google を OAuth 2.0 / OpenID Connect のプロバイダーとして設定する。
- Google の OAuth クライアントのリダイレクト URI は、アプリ自身のパス（例: `https://<アプリのドメイン>/api/auth/callback/google`）になる。
- 認可コードの交換、ID トークンの検証、セッション Cookie の発行はライブラリがアプリの中で行う。ユーザーとセッションはアプリの DB に保存する（Auth.js は DB を使わず JWT のセッションだけで動かすこともできる）。
- Cloudflare Workers の上でも動く。Better Auth や Auth.js は D1（Cloudflare の SQLite 互換 DB）をユーザーの保存先にでき、Workers と D1 だけで完結する。
- 外部の認証サービスへの依存がなく、料金もかからない。その代わり、ライブラリの更新、セッションの失効、アカウントの紐付け（同じメールアドレスで GitHub からも来たときの扱い）は自分で受け持つ。

### B. Firebase Authentication

![Firebase Authentication の構成図](images/google-login-b.drawio.svg)

- Firebase プロジェクトで Google ログインを有効にすると、Google の OAuth クライアントが自動で作られる。リダイレクト先は `https://<プロジェクト ID>.firebaseapp.com/__/auth/handler` になる。
- ブラウザで Firebase の SDK（`signInWithPopup` など）を呼ぶと、ログイン後に Firebase の ID トークン（JWT）が手に入る。アプリの API は Admin SDK か公開鍵でこの JWT を検証する。
- Firestore や Cloud Storage を使うなら、セキュリティルールで `request.auth.uid` を使ってユーザーごとに読み書きを制限できる。
- Identity Platform（Google Cloud 側の同じ仕組み）にアップグレードした場合の料金表では、Google などのソーシャルログインは 50,000 MAU まで無料、それを超えると 1 MAU あたり 0.0055 USD から[^firebase-price]。
- アカウント選択画面には `<プロジェクト ID>.firebaseapp.com` が出る。独自ドメインにするには、Firebase Hosting に独自ドメインを付け、SDK の `authDomain` をそのドメインにしたうえで、Google の OAuth クライアントのリダイレクト URI に `https://<独自ドメイン>/__/auth/handler` を足す。

### C. Amazon Cognito

![Amazon Cognito の構成図](images/google-login-c.drawio.svg)

- Cognito のユーザープールを作り、Google をソーシャル ID プロバイダーとして登録する。Google 側のリダイレクト URI は `https://<ドメイン>.auth.<リージョン>.amazoncognito.com/oauth2/idpresponse` になる。
- ログイン画面は Cognito がホストする。**Essentials** 以上のプランではマネージドログイン（画面をビジュアルエディタで調整でき、パスキーにも対応する）、**Lite** プランでは旧来のホスト UI が使える[^cognito-plan]。
- ログイン後に Cognito の ID トークンとアクセストークン（JWT）が発行される。API Gateway の Cognito オーソライザーにそのまま渡せ、ALB でも Cognito 認証アクション（ALB がログインを代行する）や JWT の検証機能と組み合わせられるので、バックエンドが AWS にある場合はつなぎやすい。
- 料金は、Google などのソーシャルログインでサインインするユーザーが AWS アカウント（または AWS Organizations の組織）ごとに Lite と Essentials を合わせて 10,000 MAU まで無料で、この無料枠は 12 か月で切れない。超えた分は Lite が 1 MAU あたり 0.0055 USD から、Essentials が 0.015 USD である[^cognito-price]。
- 独自ドメインにするには、`us-east-1` の ACM 証明書を用意してユーザープールにカスタムドメインを付ける。

### D. Auth0

![Auth0 の構成図](images/google-login-d.drawio.svg)

- Auth0 のテナントを作り、Google の Social Connection を有効にする。開発中は Auth0 の開発用キーで Google ログインを試せるが、本番では自分の Google OAuth クライアントの Client ID と Client Secret を設定する[^auth0-devkeys]。リダイレクト URI は `https://<テナントのドメイン>/login/callback`（例: `https://<テナント>.us.auth0.com/login/callback`。独自ドメインを付けたらそのドメイン）になる。
- ログイン画面は Universal Login（Auth0 がホストする画面）を使う。Actions（ログイン時に実行する JavaScript）でトークンに独自の値を足したり、特定のメールアドレスだけを通したりできる。
- 無料プランは 25,000 MAU まで使え、独自ドメインも 1 個付けられる（クレジットカードの確認が要る）。ただし MFA は無料プランでは使えず、ログの保持は 1 日である[^auth0-price]。
- 有料プランは B2C Essentials が 500 MAU で月 35 USD からで、MAU に応じて段階的に上がる[^auth0-price]。無料プランの 25,000 MAU を超えた途端にこの料金表に移り、30,000 MAU で月 2,100 USD、50,000 MAU で月 3,500 USD になる。段階の途中の MAU は、一つ上の段階の料金で請求される。

### E. Supabase Auth

![Supabase Auth の構成図](images/google-login-e.drawio.svg)

- Supabase のプロジェクトで Google プロバイダーを有効にし、自分で発行した Google OAuth クライアントを設定する。リダイレクト URI は `https://<プロジェクト ref>.supabase.co/auth/v1/callback` になる。
- ユーザーは同じプロジェクトの Postgres の `auth.users` テーブルに入る。アプリのテーブルから外部キーで参照でき、行レベルセキュリティ（RLS）のポリシーで `auth.uid()` を使えば、ブラウザから直接 DB を読み書きさせても他人の行は見えない。
- 料金は無料プランで 50,000 MAU まで、Pro プラン（月 25 USD から）で 100,000 MAU までが含まれ、超えた分は 1 MAU あたり 0.00325 USD である[^supabase-price]。
- 無料プランのプロジェクトは 1 週間アクセスがないと一時停止し、作れるプロジェクトは 2 個までである[^supabase-price]。独自ドメインは有料のアドオンになる。

### F. Cloudflare Access

![Cloudflare Access の構成図](images/google-login-f.drawio.svg)

- Cloudflare Zero Trust の Access で、アプリのホスト名を保護する。ログイン方法として Google を登録し、ポリシーで通してよいメールアドレスを列挙する。Google 側のリダイレクト URI は `https://<チーム名>.cloudflareaccess.com/cdn-cgi/access/callback` になる。
- アプリ（Workers、Pages、Cloudflare Tunnel の先の自宅サーバーなど）に届くリクエストには、`Cf-Access-Jwt-Assertion` ヘッダーに Access が署名した JWT が付く。アプリは `https://<チーム名>.cloudflareaccess.com/cdn-cgi/access/certs` の公開鍵で署名を検証し、`aud` がそのアプリの AUD タグと一致することを確かめたうえで、`email` クレームでユーザーを見分ける。`aud` を見ないと、同じチームの別のアプリ向けに発行された JWT も通ってしまう。
- アプリにログイン画面もユーザーテーブルも作らなくてよい。保護はアプリの手前で効くので、ログインしていない人にはアプリのコードが一切届かない。
- 無料プランは 50 ユーザーが上限で、それを超えるならアカウントごと有料プラン（1 ユーザーあたり月 7 USD）に切り替える[^cf-access]。Google Workspace のアカウントでなくても、個人の Google アカウントで使える[^cf-google]。
- 「許可した人だけ使うアプリ」のための仕組みで、誰でもサインアップできる一般公開のアプリには向かない。Cloudflare には、Cognito や Auth0 にあたる一般の利用者向けの認証サービスがない。Cloudflare の上で一般公開のアプリに Google ログインを付けるなら、A を Workers と D1 で組むことになる。

## 3. トレードオフ

### 機能の差

| 観点                       | A: 直接                                                        | B: Firebase                                     | C: Cognito                                                                  | D: Auth0                              | E: Supabase                                   | F: Cloudflare Access                                |
| -------------------------- | -------------------------------------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------- | --------------------------------------------- | --------------------------------------------------- |
| ユーザーの置き場所         | アプリの DB                                                    | Firebase（Identity Platform）                   | Cognito ユーザープール                                                      | Auth0 のテナント                      | 自分のプロジェクトの Postgres（`auth.users`） | 持たない（Access のユーザー一覧はあるが席の管理用） |
| アプリが受け取るもの       | セッション Cookie                                              | Firebase の ID トークン（JWT）                  | Cognito の ID / アクセストークン（JWT）                                     | Auth0 の ID / アクセストークン（JWT） | Supabase の JWT                               | `Cf-Access-Jwt-Assertion` の JWT                    |
| ログイン画面               | 自分で作る（ライブラリの既定画面もある）                       | 自分で作る（ボタンから SDK を呼ぶ）             | ホストされた画面（Lite は旧ホスト UI、Essentials 以上はマネージドログイン） | ホストされた画面（Universal Login）   | 自分で作る（ボタンから SDK を呼ぶ）           | Access の画面                                       |
| Google 以外の IdP を足す   | ライブラリのプロバイダーを足す。アカウントの紐付けは自分で設計 | Apple、GitHub、Microsoft などを画面で有効にする | Apple、Facebook、Amazon を画面で足す。汎用の OIDC / SAML も可               | 多数のソーシャル接続を画面で足す      | 多数のプロバイダーを画面で有効にする          | GitHub、ワンタイム PIN などを足す                   |
| 誰でもサインアップできるか | できる                                                         | できる                                          | できる                                                                      | できる                                | できる                                        | できない（許可した人だけ）                          |
| 動く場所の制約             | なし（Workers でも動く）                                       | なし（SDK を呼べればよい）                      | なし。AWS の API Gateway、ALB とはつなぎやすい                              | なし                                  | なし。DB も Supabase に寄せると効果が大きい   | アプリのホスト名を Cloudflare に置く必要がある      |

### 運用負荷

- A はライブラリの更新とセッション管理を自分で持つ。Auth.js や Better Auth は破壊的な変更を伴うメジャーバージョンが出るので、放置したアプリほど更新がつらくなる。
- B〜E はユーザー管理の画面（一覧、無効化、削除）が最初からあり、パスワードの漏えい対策や総当たり対策をサービスが受け持つ。Google ログインだけならパスワードを持たないので、この差はメールアドレスとパスワードのログインを足したときに効いてくる。
- F は認証の仕組みをアプリに一切持たない。運用はポリシーのメールアドレスを足し引きするだけである。ただし、Access を通らずにアプリに届く経路（Workers の `*.workers.dev` の URL、オリジンサーバーの IP アドレスへの直接アクセス）を閉じておかないと、保護が素通りになる。
- MFA は、Google ログインだけなら Google アカウント側の 2 段階認証に任せられる。ただし有効にするかどうかは利用者次第で、アプリからは強制できない。それで足りるなら、Auth0 の無料プランで MFA が使えないことも問題にならない。

### OAuth クライアントの作成と Terraform での自動化

Google の OAuth クライアントと同意画面は、Google Cloud のコンソールで手で作るしかない。
普通の Web アプリ向けのクライアントを作る公開 API がなく、Terraform の Google プロバイダーにもそのリソースがないためである。
唯一あった `google_iap_brand` と `google_iap_client` は IAP（Identity-Aware Proxy）用で、組織内向けの同意画面しか作れなかった。裏の IAP OAuth Admin API は 2026 年 3 月 19 日に停止し、二つのリソースも Google プロバイダーの 8.0.0（2026 年 8 月）で削除された[^iap-oauth-api]。
`gcloud iam oauth-clients`（Terraform では `google_iam_oauth_client`）は名前が似ているが、Workforce Identity 連携のためのもので、Google ログインには使えない。

| 構成                 | Google の OAuth クライアント                             | Google 側に登録するリダイレクト URI        | Google 以外の設定を Terraform で書くリソース                                                 |
| -------------------- | -------------------------------------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------- |
| A: 直接              | 手で作る                                                 | アプリの URL（アプリごと）                 | なし（アプリの設定ファイルと環境変数）                                                       |
| B: Firebase          | コンソールで Google ログインを有効にすると自動で作られる | 自動で登録される（独自ドメインは手で足す） | `google_identity_platform_default_supported_idp_config`（Client ID と Secret が必須）        |
| C: Cognito           | 手で作る                                                 | Cognito のドメイン                         | `aws_cognito_identity_provider`                                                              |
| D: Auth0             | 開発中は Auth0 の開発用キーで代用できる。本番は手で作る  | Auth0 のドメイン                           | Auth0 プロバイダーの `auth0_connection`（`strategy = "google-oauth2"`）                      |
| E: Supabase          | 手で作る                                                 | Supabase のドメイン                        | Supabase プロバイダーの `supabase_settings`（`auth` に設定の JSON を渡す）[^supabase-config] |
| F: Cloudflare Access | 手で作る                                                 | `<チーム名>.cloudflareaccess.com`          | `cloudflare_zero_trust_access_identity_provider`（`type = "google"`）                        |

- 本番まで含めて Google Cloud のコンソールを一度も開かずに済むのは B だけである（独自ドメインを使わない場合）。ただしそれは Firebase コンソールで Google ログインを有効にした場合で、Terraform で同じ設定をするときは Client ID と Secret を渡す必要があり、どこかで作ったクライアントが要る。B を選ぶなら、Google ログインの有効化だけはコンソールで行い、残り（Firestore のルール、Hosting など）を Terraform や Firebase CLI で管理するのが手間が少ない。
- B 以外は、Google のクライアントを最初の 1 回だけ手で作り、Client ID と Secret を Secret Manager や SSM Parameter Store に入れて、残りを Terraform で書く形になる。手で作る部分は数分で終わる。
- C〜F は Google 側に認証サービスのドメインを一つ登録すれば済み、同じユーザープール、テナント、プロジェクト、チームを使う限り、アプリを足しても Google 側の設定を変えなくてよい。ステージごとにユーザープールやテナントを分けるなら、その数だけリダイレクト URI を足す。A はアプリやステージを増やすたびに、Google のクライアントにリダイレクト URI を足す。
- 個人のアプリが複数あるなら、一つのクライアントにリダイレクト URI を並べて使い回すこともできる。その場合は同意画面のアプリ名も共通になるので、特定のアプリ名ではない名前にしておく。

### コスト

認証サービスそのものの月額を、MAU（その月にログインしたユーザー数）ごとに並べる。
F は MAU ではなくユーザー数で数え、有料プランの料金は 1 ユーザーあたり月 7 USD で計算した。

| MAU     | A: 直接 | B: Firebase | C: Cognito Lite | C: Cognito Essentials | D: Auth0                           | E: Supabase           | F: Cloudflare Access      |
| ------- | ------- | ----------- | --------------- | --------------------- | ---------------------------------- | --------------------- | ------------------------- |
| 50      | 0       | 0           | 0               | 0                     | 0                                  | 0                     | 0                         |
| 1,000   | 0       | 0           | 0               | 0                     | 0                                  | 0                     | 約 7,000 USD              |
| 10,000  | 0       | 0           | 0               | 0                     | 0                                  | 0                     | 約 70,000 USD（向かない） |
| 50,000  | 0       | 0           | 約 220 USD      | 約 600 USD            | 約 3,500 USD（B2C Essentials）     | 0（無料プランの上限） | 向かない                  |
| 100,000 | 0       | 約 275 USD  | 約 495 USD      | 約 1,350 USD          | 料金表で確認（3,500 USD より高い） | 25 USD（Pro）         | 向かない                  |

- A は認証サービスの料金がかからないが、ユーザーとセッションを置く DB とアプリのホスティングの料金はかかる（D1 や Supabase の無料枠に収まることが多い）。
- C は 10,000 MAU を超えた分に課金される。50,000 MAU なら 40,000 MAU 分で、Lite は 40,000 × 0.0055 = 220 USD、Essentials は 40,000 × 0.015 = 600 USD である。
- B は 50,000 MAU を超えた分に 0.0055 USD がかかり、100,000 MAU で 50,000 × 0.0055 = 275 USD である。
- D は 25,000 MAU までは無料で、超えると B2C Essentials などの有料プランに移る。50,000 MAU で月 3,500 USD と、ほかの構成より一桁高い。25,000 MAU を超えそうなアプリでは、これが一番の判断材料になる。
- E は 50,000 MAU までは無料プランで済むが、無料プランは 1 週間アクセスがないと止まる。止まってほしくないアプリは、MAU が少なくても月 25 USD の Pro にすることになる。
- 個人開発の規模（数千 MAU まで）では、F で 50 人を超える場合を除いて、どれを選んでも認証の料金はほぼかからない。料金で差がつくのは数万 MAU からである。

### ロックイン

- B〜E を選ぶと、アプリが扱うユーザー ID はそのサービスが発行した ID（Firebase の `uid`、Cognito の `sub`、Auth0 の `user_id`、Supabase の `auth.users.id`）になる。移行するときは、この ID を新しいサービスの ID に付け替える必要がある。
- Google ログインだけならパスワードのハッシュを持ち出す必要がないので、移行は比較的楽である。Google の `sub`（Google アカウントごとに変わらない ID）とメールアドレスを書き出しておけば、移行先で同じ Google アカウントでログインしたときに元のユーザーに紐付けられる。Cognito はパスワードのハッシュを書き出せないので、パスワードのログインを足したあとに移行するのは難しくなる。
- 移行に備えるなら、アプリのテーブルには自前のユーザー ID を主キーとして持ち、認証サービスの ID と Google の `sub` は別の列に持っておく。こうしておけば、認証サービスを替えるときに書き換えるのは対応表だけで済む。
- E はユーザーが自分のプロジェクトの Postgres に入っているので、`pg_dump` でそのまま持ち出せる。ただし RLS のポリシーが `auth.uid()` に依存していると、Supabase の外では書き直しになる。
- F はユーザーの一覧を持たないので、ロックインは小さい。アプリがメールアドレスでユーザーを見分けていれば、A に移ってもメールアドレスで紐付けられる。ただし利用者が Google アカウントのメールアドレスを変えると別人として扱われるので、A に移るときは Google の `sub` を持つようにしておく。

## 4. 選ぶ基準

まず、誰が使うアプリかで分かれる。

### 自分と身内だけが使う

- **F（Cloudflare Access）** を選ぶ。ログイン画面もユーザーテーブルも作らずに済み、50 ユーザーまでは無料である。
- 自宅サーバーで動かしているツールを外から使えるようにしたいときも、Cloudflare Tunnel と組み合わせれば同じ形で守れる。

### 一般に公開する

- バックエンドが AWS にあり、API Gateway や ALB で JWT を検証したい → **C（Cognito）**。ログイン画面の見た目にこだわらなければ Lite で足りる。
- フロントエンド中心で、Firestore や Cloud Storage も使う → **B（Firebase）**。セキュリティルールと認証がそのままつながる。
- Google Cloud のコンソールで OAuth クライアントを作りたくない → **B（Firebase）**。Firebase コンソールで Google ログインを有効にするだけでクライアントが自動で作られる（Terraform で設定する場合は、結局クライアントが要る）。
- DB も含めて一つのサービスに任せたい、RLS でブラウザから直接 DB を触りたい → **E（Supabase）**。止まってほしくないなら Pro にする前提で考える。
- Google 以外の IdP をたくさん足す予定がある、B2B 向けに組織ごとのログインを付けたい → **D（Auth0）**。25,000 MAU を超える見込みがあるなら、有料プランの料金を先に確かめておく。
- 外部の認証サービスに依存したくない、Cloudflare の上で完結させたい → **A（直接）**。Workers、D1、Better Auth（または Auth.js）で組む。ライブラリの更新を自分で追う覚悟が要る。

迷ったら、使っているクラウドに合わせるのがよい。
AWS なら C、Google Cloud や Firebase なら B、Cloudflare なら A か F である。
認証の料金は数千 MAU まではほぼかからないので、料金よりもアプリの残りの部分とのつなぎやすさで決めてよい。

[^firebase-price]: [Firebase Pricing](https://firebase.google.com/pricing)、[Identity Platform pricing](https://cloud.google.com/identity-platform/pricing)。50,000〜99,999 MAU が 0.0055 USD、100,000〜999,999 MAU が 0.0046 USD。SAML / OIDC のログインは 50 MAU まで無料で、超えると 0.015 USD。

[^cognito-plan]: [User pool feature plans - Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-sign-in-feature-plans.html)

[^cognito-price]: [Amazon Cognito Pricing](https://aws.amazon.com/cognito/pricing/)。Lite の 0.0055 USD は 100,000 MAU までの段階で、その先は 0.0046 USD。Plus プランには無料枠がない。2024 年 11 月 22 日以前に作った Lite のユーザープールには 50,000 MAU の無料枠が残っている。汎用の SAML / OIDC で連携するユーザーは、プランにかかわらず 50 MAU まで無料で、超えると 0.015 USD。

[^auth0-devkeys]: [Test Social Connections with Auth0 Developer Keys](https://auth0.com/docs/authenticate/identity-providers/social-identity-providers/devkeys)。開発用キーでは同意画面に Auth0 の名前が出て、独自ドメインも使えない。

[^auth0-price]: [Auth0 Pricing](https://auth0.com/pricing)

[^supabase-price]: [Supabase Pricing](https://supabase.com/pricing)。Pro の月 25 USD には Micro インスタンス 1 台分のコンピュートクレジット（月 10 USD）が含まれる。

[^iap-oauth-api]: [Migrate from the IAP OAuth Admin API](https://docs.cloud.google.com/iap/docs/deprecations/migrate-oauth-client)、[IAP deprecations](https://docs.cloud.google.com/iap/docs/deprecations)。新しいプロジェクトでは 2026 年 1 月 19 日に先に使えなくなった。リソースの削除は [terraform-provider-google の CHANGELOG](https://github.com/hashicorp/terraform-provider-google/blob/main/CHANGELOG.md) の 8.0.0 を参照。

[^supabase-config]: `supabase_settings` の `auth` は Management API の [Update a project's auth config](https://supabase.com/docs/reference/api/v1-update-auth-service-config)（`PATCH /v1/projects/{ref}/config/auth`）と同じ JSON を受け取る。Google ログインには `external_google_enabled`、`external_google_client_id`、`external_google_secret` を設定する。

[^cf-access]: [Zero Trust Plans | Cloudflare](https://www.cloudflare.com/plans/zero-trust-services/)。有料プランの 7 USD は年払いの場合。

[^cf-google]: [Google · Cloudflare One docs](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/google/)
