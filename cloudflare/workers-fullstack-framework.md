# Workers でフルスタックのアプリを何で組むか

Cloudflare Workers の上で、画面の描画（SSR）、API、DB（D1）、ストレージ（R2）までを一つのアプリとして作るとき、何で組むかを比べる。
候補は、Next.js のコードを動かす **vinext** と **OpenNext**、Cloudflare の Vite プラグインで動かす **React Router** と **TanStack Start**、そして **Void** を単体で使う形と、ほかのフレームワークの上に載せる形の六つである。

Void は VoidZero が作る、Workers 向けのフルスタックのフレームワークで、SDK、CLI、デプロイ基盤からなる。
D1 や R2 の用意、マイグレーション、認証、デプロイまでを受け持つ。
ページとルーティングを Void で書く（**Void 単体**）こともでき、TanStack Start などの上に載せて、リソースの用意とデプロイだけを任せる（**Void を載せる**）こともできる[^void-readme]。
そのため、選ぶことは二つある。ページとルーティングを何で書くかと、リソースの用意とデプロイを Void に任せるか、Cloudflare の Vite プラグインと Wrangler で自分でつなぐかである。

本ファイルは [README](../README.md) の「クラウドごとの構成」の代わりに、六つを並べる。

## 1. 解きたい課題と前提

Workers でフルスタックのアプリを作るときに決めることは、主に次の三つである。

- 画面とサーバーの処理を何で書くか。Next.js のコードをそのまま使いたいか、Workers に合わせて作られたフレームワークにするか。
- D1、KV、R2、Queues などのリソース（Workers からはバインディングという名前付きの接続で使う）を、誰がどう用意して、アプリからどう呼ぶか。
- 開発中のサーバーを、本番と同じ Workers の実行環境（workerd）で動かせるか。Node.js で動かすと、本番でしか起きない差（使えない Node.js の API など）に気づくのが遅れる。

前提は次のとおりとする。

- 個人開発か小さなチームのアプリで、画面は React（Void は Vue や Svelte なども可）で書く。
- DB は D1、ファイルは R2 を使う。外の DB（Postgres など）につなぐ場合は Hyperdrive を挟むが、ここでは比べない。
- Workers の Paid プラン（アカウントあたり月 5 USD から）を使う。Free プランは CPU 時間がリクエストあたり 10 ms（I/O の待ちは含まない）で、重い SSR では足りないことがある[^workers-pricing]。
- Next.js を Cloudflare で動かす方法そのもの（Cloudflare Containers で `next start` を動かす方法を含む）は、[Next.js を Cloudflare でどう動かすか](nextjs-on-workers.md) で詳しく比べる。本ファイルでは vinext と OpenNext を、ほかのフレームワークと並べるのに要る範囲で扱う。
- 版や体制は 2026 年 12 月時点のものとする。

## 2. 構成

### A. vinext

- Next.js の API（App Router、Pages Router、React Server Components、Server Actions、Route Handlers、Middleware と `proxy.ts`、ISR）を、Vite の上で作り直した Vite プラグイン。`next build` は呼ばず、アプリのコードは `next/*` の import のまま動く[^vinext-readme]。Cloudflare が開発している。
- Cloudflare の公式の Next.js ガイドは、Workers で Next.js を動かす既定の方法として vinext を勧めている[^cf-nextjs]。
- 2026 年 2 月に発表され、9 月に 1.0 が出て、Cloudflare のブログでは本番で使えるとした[^vinext-1]。一方、Workers のドキュメントには今もベータと書かれており、表記が揃っていない[^cf-nextjs]。
- 互換性ダッシュボードでは、Next.js 16.2 のテストのうち vinext が対応を表明した範囲の通過率は 99.7%、テスト全体の通過率は 96.4% である（2026 年 12 月 10 日の実行）[^vinext-compat]。Cache Components と PPR、ビルド時の画像とフォントの最適化は未完成である[^vinext-readme]。
- Cloudflare の計測では、33 ルートの App Router のアプリで、本番ビルドが Next.js 16.1.6 の 7.38 秒に対し 1.67 秒（Vite 8 の場合）、クライアントの JavaScript（gzip 後）が 168.9 KB に対し 72.9 KB だった。Next.js 側の型チェックと ESLint を止めた条件で、本番の配信性能は測っていない[^vinext-blog]。
- ISR とデータのキャッシュの保存先は既定でメモリで、本番では KV や Workers Cache のアダプターに差し替える。パスやタグでの無効化にも対応する[^vinext-readme]。
- デプロイは `npx @vinext/cloudflare deploy` で Workers に出す。Nitro を経由すれば Vercel、Netlify、Node.js のサーバーなどにも出せる[^vinext-readme]。

### B. OpenNext（`@opennextjs/cloudflare`）

- 本物の Next.js で `next build` した出力を、Workers で動く形に変換するアダプター。Next.js 16 のすべてのマイナーバージョンと、Next.js 15 の最新のマイナーバージョンに対応する[^opennext]。
- Next.js そのものを動かすので、互換性は vinext より高い。PPR や `'use cache'` にも対応し、画像の最適化は Cloudflare Images を使う[^opennext]。
- ISR を使うと、ページとデータの保存先に R2、時間ベースの再検証のキューに Durable Objects、`revalidateTag` 用のタグに D1（大規模なら Durable Objects）を用意することになる。KV は結果整合性なので非推奨とされている[^opennext-cache]。
- 開発中は `next dev` を Node.js で動かし、バインディングは Wrangler の仕組み（`getPlatformProxy`）で再現する。本番の Workers の実行環境とは違う環境で開発することになる。
- 1.0 は 2025 年 5 月に出た。Cloudflare の公式ガイドでは、互換性の問題で vinext にまだ移れない既存のアプリ向けという位置づけになった[^cf-nextjs]。vinext の README も、成熟度では OpenNext のほうが安全な選択だと書いている[^vinext-readme]。

### C. React Router

- React Router（2026 年 6 月から v8）のフレームワークモードを、Cloudflare の Vite プラグイン（`@cloudflare/vite-plugin`）で動かす。アダプターを挟まず、開発中もサーバーのコードが Workers の実行環境で動く[^cf-react-router]。
- データは `loader` で読み、フォームの送信は `action` で受ける。バインディングは `context.cloudflare.env` から使う。
- Worker のエントリ（`workers/app.ts`）を自分で持つので、Durable Objects や Workflows などを同じ Worker から export できる[^cf-react-router]。
- ビルド時のプリレンダリングは v8 で対応した。SPA モードは Cloudflare の Vite プラグインでは使えない[^cf-react-router]。
- 開発しているのは、Shopify に属する Remix のチームである。

### D. TanStack Start

- TanStack Router の上に SSR とサーバー関数（`createServerFn`）を足したフレームワーク。React Router と同じく Cloudflare の Vite プラグインで動かす[^cf-tanstack]。
- バインディングはサーバー関数の中で `import { env } from "cloudflare:workers"` で使い、`npm run cf-typegen` で型を生成する。ルートのパスやパラメーター、検索パラメーターまで型が付くのが特徴である。
- カスタムのエントリを作れば、Queues、Cron、Durable Objects、Workflows も足せる[^cf-tanstack]。
- 版は 1.x で、細かいリリースが頻繁に出る。Rsbuild には対応しておらず、Vite で使う[^cf-tanstack]。

### E. Void 単体

- VoidZero が作る、Workers 向けのフルスタックのフレームワーク。VoidZero は 2026 年 6 月に Cloudflare に買収された[^voidzero]。版は 1.14.0（2026 年 12 月 9 日）で、ライセンスは MIT である[^void-readme]。
- ページは `pages/` に置いたファイルがそのままルートになる（`[id]` の動的ルート、`layout.tsx` によるネストしたレイアウトも使える）。画面は React、Vue、Svelte、Solid から選ぶ[^void-pages]。
- データは、ページの隣に置く `*.server.ts` の `loader` で読み、フォームの送信は `action` で受ける。React Router とほぼ同じ形である。最初のリクエストは SSR で HTML を返し、そのあとはブラウザの中でページを切り替える。ページ単位で SSR を止めたり（`ssr = false`）、ビルド時にプリレンダリングしたりもできる[^void-pages]。
- API は `routes/` に置き、`GET` や `POST` を export して書く。入力の検証には Zod や Valibot などを使え、ミドルウェアには Hono のものも使える。ブラウザからは `void/client` の `fetch` で呼び、戻り値の型がサーバー側の定義から付く[^void-routing]。
- 公開ページの HTML は、Void がキャッシュして、決めた間隔で作り直す（`routing.revalidate` やページの `export const revalidate`）。古くなったら古いページを返しつつ裏で作り直し、`revalidate({ paths })` でパスごとに消せる。タグでの無効化は書かれていない。デプロイするとキャッシュは消える[^void-revalidation]。
- リソースは、ソースから使い方を推測し、D1、KV、R2、Workers AI、Queues のバインディングをデプロイ時に用意する。Drizzle のスキーマで DB に型を付け、デプロイのときにマイグレーションを適用する[^void-readme][^void-frameworks]。
- SDK からは、Better Auth による認証、Cron、Queues の受け口、Workflows、機能フラグも使える[^void-readme][^void-releases]。DB の型が `loader`、ページの props、API の呼び出しまで一続きでつながる。
- 開発中は、Vite が Cloudflare の実行環境でアプリを動かす[^void-guide]。
- デプロイ先は、公式のドキュメントでは、自分の Cloudflare アカウントと、チームで自分の Cloudflare アカウントに入れる Void Platform の二つである[^void-deploy]。リリースノートには、VoidZero が運営する Void Cloud にも出せると書かれている[^void-releases]。Cloudflare は Void Platform をいずれオープンソースにすると表明している[^voidzero]。
- `target` を `node`、`bun`、`deno` にすれば、Node.js、Bun、Deno 向けにもビルドできる。ルーティング、ページ、SSR、型付きの `fetch` は同じように動くが、DB、KV、ストレージ、認証、AI などの SDK と `void deploy`、Cron、キャッシュの作り直しは使えない[^void-node]。
- 公式の情報に、アルファやベータといった成熟度の表記と、Void Cloud の料金が見当たらない。版は短い間隔で上がっており、1.12.1 から 1.14.0 までが約 2 週間だった[^void-releases]。ストリーミング SSR と画像の最適化（リサイズや形式の変換。画像の生成とは別）への対応は書かれていない。Node.js は 24.22 以上か 26.12 以上が要る[^void-readme]。
- Cloudflare は、Vite を自社の CLI の土台にし、`cf dev` を `vite dev` の上位互換にする方針を示している。Void はその試験場という位置づけで、Void で得た知見を Vite と自社の CLI に移すとしている[^voidzero]。

### F. Void を載せる

- ページとルーティングはほかのフレームワークで書き、リソースの用意、マイグレーション、認証、デプロイだけを Void に任せる。Void の SDK の機能は E と同じものを使える[^void-frameworks]。
- 上に載せられるフレームワークは TanStack Start、React Router v7、SvelteKit、Nuxt、Analog、Astro（7 以上）である。React Router は v7 までで、v8 は対応表に載っていない。Next.js は対応表になく、vinext のアプリについては環境変数やキューの使い方の説明が一部にある[^void-frameworks]。
- 公式のドキュメントは、Nuxt や TanStack Start などをすでに使っているなら、それぞれの連携のガイドから始めるよう書いている[^void-guide]。E と F のどちらを勧めるかは書いていない。

## 3. トレードオフ

### 機能と性能の差

| 観点                   | A: vinext                              | B: OpenNext                       | C: React Router               | D: TanStack Start             | E: Void 単体                           | F: Void を載せる                                                         |
| ---------------------- | -------------------------------------- | --------------------------------- | ----------------------------- | ----------------------------- | -------------------------------------- | ------------------------------------------------------------------------ |
| 書くコード             | Next.js                                | Next.js                           | React Router                  | TanStack Start                | Void（pages、routes、loader / action） | 選んだフレームワーク + Void SDK                                          |
| Workers で動かす仕組み | Vite プラグイン（Next.js の再実装）    | `next build` の出力を変換         | Cloudflare の Vite プラグイン | Cloudflare の Vite プラグイン | Void の Vite プラグイン                | 選んだフレームワークの方法                                               |
| 開発中の実行環境       | workerd                                | Node.js（バインディングだけ再現） | workerd                       | workerd                       | Cloudflare の実行環境（公式の表記）    | 選んだフレームワークと同じ                                               |
| Next.js との互換性     | 対応範囲で 99.7%、全体で 96.4%         | 高い（Next.js そのもの）          | 該当しない                    | 該当しない                    | 該当しない                             | 該当しない                                                               |
| バインディングの用意   | Wrangler の設定を自分で書く            | Wrangler の設定を自分で書く       | Wrangler の設定を自分で書く   | Wrangler の設定を自分で書く   | ソースから推測してデプロイ時に用意     | ソースから推測してデプロイ時に用意                                       |
| DB のマイグレーション  | 自分で（Wrangler や Drizzle）          | 自分で                            | 自分で                        | 自分で                        | デプロイ時に適用                       | デプロイ時に適用                                                         |
| 認証                   | 自分で（Better Auth など）             | 自分で                            | 自分で                        | 自分で                        | Better Auth の連携が組み込み           | Better Auth の連携が組み込み                                             |
| ISR やキャッシュ       | あり（KV や Workers Cache に差し替え） | あり（R2 + Durable Objects + D1） | 自分で（Cache API など）      | 自分で                        | あり（間隔で作り直し、パスで無効化）   | 公開ページの HTML は Void がキャッシュ。データは選んだフレームワーク次第 |
| 成熟度                 | 1.0（ドキュメントにはベータの表記）    | 安定（1.0 は 2025 年 5 月）       | 安定                          | 安定（1.x）                   | 成熟度の表記なし                       | 成熟度の表記なし                                                         |

- ブラウザに送る JavaScript は、A、C、D と、React で書いた E は、React のアプリとして動くぶんの量になる。A は Cloudflare の計測で Next.js の半分以下になっている。
- ビルドが遅いのは、Next.js のビルドの上に変換が載る B である。ほかは Vite でビルドする。
- 開発中のサーバーが本番と同じ workerd で動かないのは B だけである。B では、Node.js では動くが Workers では動かないコードに、デプロイして初めて気づくことがある。
- バインディング、マイグレーション、認証を自分で組まなくてよいのは、Void を使う E と F だけである。A〜D では、Wrangler の設定ファイルにバインディングを書き、`wrangler d1 migrations apply` などを CI に組み込み、認証のライブラリを入れるところまで自分で行う。
- Next.js の ISR のような「時間が経ったらページを作り直す」仕組みが組み込みなのは A と B と、Void を使う E と F（公開ページの HTML）である。C と D は、Workers の Cache API や `Cache-Control` ヘッダーで自分で組む。

### 計測: E（Void 単体）と A（vinext）

同じ中身のアプリを E と A で作り、ビルド、ブラウザに送るもの、本番の Worker の CPU 時間と応答時間を測った（2026 年 12 月 11 日）。

- アプリ: D1 の `posts` テーブル（100 件）を読む一覧ページ `/`、詳細ページ `/posts/1`、JSON の API `/api/posts` の三つ。画面は React 19.3.1 で、CSS は付けない。DB の読み出しはどちらも Drizzle 0.45.4 を使う。
- 版: Void 1.14.0、vinext 1.4.8（`@vinext/cloudflare` 1.5.1）、Vite 8.4.2、Node.js 24.24.0。どちらも雛形（`void init` と `create-vinext-app`）の設定のまま使ったので、次の差がある。E は React Compiler が有効で、`compatibility_date` は 2026-03-24。A は `nodejs_compat` が有効で、`compatibility_date` は 2026-12-10。
- キャッシュ: どちらも使わない。A はページに `dynamic = "force-dynamic"` を付けた。E は `revalidate` を設定しておらず、レスポンスにもキャッシュを示すヘッダーはなかった。毎回 D1 を読んで描画する。
- デプロイ: E は `void deploy`、A は `npx @vinext/cloudflare deploy` で同じアカウントの workers.dev に出した。D1 はどちらも APAC に置かれた。
- 本番の負荷: 東京から同時接続 5 で、20 秒のウォームアップのあと 20 秒ずつ測った。CPU 時間は、計測の 20 秒間の `wrangler tail` の記録から集計した。tail はサンプリングされるので、使えたのはパスごとに 85〜114 件（全リクエストの数 % 程度）である。
- ローカル: M3 Pro の `wrangler dev`（workerd）で、同時接続 10 で 15 秒ずつ、2 回測った。ローカルの数字は二つを比べるための相対値である。
- サイズ: 「HTML が参照する JavaScript」は、`/` の HTML の `src` と `href` にある `.js`（`modulepreload` を含む）の合計で、あとから動的に読み込む分は含まない。gzip 後のサイズは手元で圧縮して求めた値で、実際の転送（Brotli の場合がある）とは違う。

ビルドとサイズ:

| 指標                                                  | E: Void 単体         | A: vinext             |
| ----------------------------------------------------- | -------------------- | --------------------- |
| 本番ビルドの時間（10 回の中央値、`npx` の起動を含む） | 1.54 秒              | 3.17 秒               |
| Worker のアップロード（gzip 後）                      | 105 KiB              | 325 KiB               |
| `/` の HTML が参照する JavaScript（gzip 後）          | 86 KiB（2 ファイル） | 151 KiB（7 ファイル） |
| `/` の HTML（gzip 後）                                | 2.2 KiB              | 3.9 KiB               |

本番の CPU 時間（ミリ秒、中央値 / 90 パーセンタイル / 平均）:

| パス         | E: Void 単体 | A: vinext      |
| ------------ | ------------ | -------------- |
| `/`          | 3 / 10 / 5.0 | 11 / 32 / 17.7 |
| `/posts/1`   | 1 / 2 / 1.7  | 5 / 11 / 9.6   |
| `/api/posts` | 0 / 1 / 0.7  | 3 / 23 / 9.2   |

本番の応答時間（ミリ秒、手元から計測、中央値 / 99 パーセンタイル）と、ローカルの 1 秒あたりのリクエスト数（2 回の幅）:

| パス         | E: 本番 | A: 本番  | E: ローカル | A: ローカル |
| ------------ | ------- | -------- | ----------- | ----------- |
| `/`          | 28 / 67 | 36 / 109 | 279〜323    | 149〜178    |
| `/posts/1`   | 23 / 59 | 28 / 58  | 427〜486    | 196〜225    |
| `/api/posts` | 21 / 51 | 24 / 77  | 433〜551    | 364〜373    |

- 本番の `/posts/1` の 99 パーセンタイル（ほぼ同じ）を除いて、どの指標でも E が軽かった。
- CPU 時間の差は、絶対値では `/` が最も大きく、中央値で 8 ms、平均で 13 ms の差がある。A は React Server Components の描画と、HTML への RSC のデータの埋め込みを毎回行うので、そのぶん CPU 時間と HTML が増える。描画のない `/api/posts` でも、90 パーセンタイルと平均で差が開いている。A のルーティングの層の処理や、バンドルが約 3 倍あることによる起動時の処理が効いている可能性があるが、確かめていない。
- 応答時間の差は、`/` の中央値で 8 ms と、絶対値では CPU 時間の差と同じくらいである。応答時間の大半は D1 の読み出しとネットワークの待ちなので、比で見ると差は小さい（`/` で約 1.3 倍）。
- CPU 時間の差は、料金よりも Free プランの上限に効く。Free プランの CPU 時間はリクエストあたり 10 ms で、A は `/` の中央値（11 ms）で上限を超え、E は 90 パーセンタイル（10 ms）で上限に届く[^workers-pricing]。
- Paid プランでは、月 3,000 万 CPU ミリ秒が料金に含まれる。`/` だけのアプリなら、平均の CPU 時間から計算して、含まれる分を使い切るのは A が月約 170 万リクエスト、E が月約 600 万リクエストである。含まれる 1,000 万リクエストまで使うと、CPU 時間の超過料金は A が約 2.9 USD、E が約 0.4 USD になる。
- Worker の起動時間は比べられなかった。A はデプロイ時の表示で 21 ms だったが、E は `wrangler check startup` でプロファイルが取れなかった。
- 小さなアプリでの一回の計測で、機能をそろえた比較でもない。A は Server Actions や ISR など Next.js の機能を広く再実装しており、その重さも含んだ数字である。キャッシュを使えば、どちらも SSR のページの CPU 時間は大きく下がる。

### 運用負荷

- B は ISR を使うと R2、Durable Objects、D1 の三つのリソースを抱える。Next.js 本体の更新に OpenNext が追いつくまで待つこともある。
- A は Next.js の新しい機能に追いつくまでに時間がかかる。Next.js のマイナーバージョンが上がったら、互換性ダッシュボードで差を確かめてから上げる運用になる。
- C と D は Cloudflare の公式のプラグインの上で素直に動くので、Workers との間で困ることが少ない。その代わり、リソースの用意、マイグレーション、認証は自分で持つ。
- E は道具が一つで済み、フレームワークと Void の組み合わせの相性を気にしなくてよい。ただし成熟度の表記がなく、短い間隔で版が上がっている。困ったときに見つかる情報も、React Router などより少ない。
- F は E と同じく用意やデプロイの手間を減らすが、上に載せるフレームワークの新しいメジャーバージョン（React Router v8 など）への Void の対応を待つことがある。

### コスト

- フレームワークと Void の SDK、CLI はどれも無料のオープンソースで、かかるのは Workers と使ったリソースの料金である。Workers の Paid プランは月 5 USD で、1,000 万リクエストと 3,000 万 CPU ミリ秒を含み、静的アセットへのリクエストは無料である[^workers-pricing]。
- 差がつくのはリソースの数である。B の ISR は R2、Durable Objects、D1 を使い、それぞれの料金がかかる（小さなアプリなら無料枠や Paid プランの込みの分に収まることが多い）。
- E と F で Void Cloud を使う場合の料金は、公式の情報に見当たらなかった。自分の Cloudflare アカウントに直接デプロイすれば、Workers とリソースの料金だけで済む。

### ロックイン

- A と B は Next.js のコードなので、Vercel や自前のサーバーに移すときにアプリのコードを書き直さなくてよい。Cloudflare に固有なのは、キャッシュの保存先とバインディングの呼び方だけである。ただし A は Next.js の再実装なので、Next.js 本体との動きの差は残る。
- C と D は、バインディングを使う部分（`context.cloudflare.env` や `cloudflare:workers`）が Workers に固有である。D1 や R2 の呼び出しを一つのモジュールに閉じ込めておけば、Node.js のサーバーに移すときに書き換えるのはそこだけで済む。
- E は六つの中でロックインが最も強い。ルーティング、ページ、データの読み書きまで Void の書き方になる。ページとルートは Node.js などにも出せるが、SDK（DB、ストレージ、認証）に頼る部分は Cloudflare から出られない。Void そのものから出るときは、アプリのほぼ全体を書き直すことになる。DB は Drizzle のスキーマなので持ち出しやすく、画面のコンポーネント（React など）もそのまま使える。
- F は Void SDK の API（DB、ストレージ、認証、キュー）にアプリのコードが依存する。Void を外すときは、ページとルーティングはそのままで、バインディングの用意とデプロイの仕組みを自分で作り直せばよい。
- 開発元は、A（vinext）が Cloudflare で、E と F の Void と土台の Vite は Cloudflare に買収された VoidZero である。B は OpenNext のコミュニティ（Cloudflare も参加）、C は Shopify の Remix チーム、D は TanStack のコミュニティである。

## 4. 選ぶ基準

まず、手元に Next.js のコードがあるかで分かれる。

### Next.js のアプリを Workers に載せる

- 新しく作る、またはビルドの速さと JavaScript の小ささを取りたい → **A（vinext）**。Cloudflare の公式の推奨でもある。
- 既存のアプリで `npx vinext check` が通らない、Cache Components や PPR を使っている → **B（OpenNext）**。Next.js そのものを動かすので、互換性で困りにくい。
- どちらも同じ Next.js のコードなので、B で動かしておき、vinext が使っている機能に対応したら A に移ることもできる。

### 新しく作る（Next.js にこだわらない）

- 画面が中心の Web アプリ（管理画面、SaaS など）で、Workers の機能（Durable Objects、Queues、Workflows）も同じ Worker で使いたい → **C（React Router）** か **D（TanStack Start）**。ルートや検索パラメーターまで型を付けたいなら D、実績と情報の多さを取るなら C である。
- 個人のアプリや試作で、Cloudflare から出ないと割り切れ、配線の手間を最小にしたい → **E（Void 単体）**。道具が一つで済み、DB から画面まで型がつながる。
- D1、R2、認証、マイグレーション、デプロイの手間は減らしたいが、ページとルーティングは移しやすいフレームワークで書いておきたい → D か React Router v7 の上に **F（Void を載せる）**。
- E と F は成熟度の表記がないので、止まると困るアプリでは、C か D を Wrangler で自分でつなぐ形にしておくほうが安全である。

迷ったら、新しいアプリは C（React Router）を Cloudflare の Vite プラグインで動かす形が無難である。
開発中も本番と同じ Workers の実行環境で動き、Workers の機能を同じ Worker で使え、Cloudflare 以外の開発元のフレームワークなので偏りも小さい。
最初から Void を載せるつもりなら、Void の対応表が v8 に追いつくまでは、D（TanStack Start）で始めるのが手間が少ない。

[^workers-pricing]: [Pricing · Cloudflare Workers docs](https://developers.cloudflare.com/workers/platform/pricing/)、[Limits · Cloudflare Workers docs](https://developers.cloudflare.com/workers/platform/limits/)。Paid プランの CPU 時間は、既定で 1 リクエスト 30 秒、設定で最大 5 分。超過分はリクエストが百万件あたり 0.30 USD、CPU 時間が百万ミリ秒あたり 0.02 USD。

[^vinext-readme]: [cloudflare/vinext](https://github.com/cloudflare/vinext)

[^vinext-blog]: [How we rebuilt Next.js with AI in one week](https://blog.cloudflare.com/vinext/)。2026 年 2 月 24 日の発表。エンジニア 1 名が AI を使って約 1 週間で作り、Next.js のテストを移植して互換性を確かめたとしている。

[^vinext-1]: [Next.js applications, powered by Vite: introducing Vinext 1.0](https://blog.cloudflare.com/vinext-nextjs-on-vite/)

[^cf-nextjs]: [Next.js · Cloudflare Workers docs](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)

[^vinext-compat]: [vinext compatibility](https://vinext.dev/compatibility)。対応を表明した範囲（Supported surface）は Next.js のテストの 93.9%。

[^opennext]: [Cloudflare · OpenNext](https://opennext.js.org/cloudflare)

[^opennext-cache]: [Caching · OpenNext](https://opennext.js.org/cloudflare/caching)。ISR を使わない SSG だけのアプリなら、静的アセットを読み取り専用のキャッシュとして使え、キューもタグも要らない。

[^cf-react-router]: [React Router · Cloudflare Workers docs](https://developers.cloudflare.com/workers/framework-guides/web-apps/react-router/)。v7 でプリレンダリングを使うには 7.13.1 以上と future フラグが要る。

[^cf-tanstack]: [TanStack Start · Cloudflare Workers docs](https://developers.cloudflare.com/workers/framework-guides/web-apps/tanstack-start/)

[^voidzero]: [VoidZero is joining Cloudflare](https://blog.cloudflare.com/voidzero-joins-cloudflare)、[VoidZero is Joining Cloudflare](https://voidzero.dev/posts/voidzero-cloudflare)

[^void-readme]: [voidzero-dev/void](https://github.com/voidzero-dev/void)

[^void-guide]: [Introduction · Void](https://void.cloud/guide/)

[^void-pages]: [Pages routing · Void](https://void.cloud/guide/pages-routing/overview)

[^void-routing]: [Server routing · Void](https://void.cloud/guide/server-routing)、[Quickstart · Void](https://void.cloud/guide/quickstart)

[^void-revalidation]: [Revalidation · Void](https://void.cloud/guide/edge/revalidation)、[Prerendering · Void](https://void.cloud/guide/edge/prerendering)。`/api` 配下はキャッシュしない。フレームワークの上に載せた場合も、公開ページの HTML のレスポンスは Void がキャッシュする。

[^void-deploy]: [Deployment · Void](https://void.cloud/guide/deployment)

[^void-node]: [Node.js, Bun, and Deno · Void](https://void.cloud/integrations/nodejs-bun-deno)

[^void-frameworks]: [Frameworks overview · Void](https://void.cloud/integrations/frameworks/overview)

[^void-releases]: [Releases · voidzero-dev/void](https://github.com/voidzero-dev/void/releases)。v1.13.0 で Workflows と画像生成、v1.14.0 で Cloudflare Flagship を使う機能フラグが入った。
