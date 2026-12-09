# 静的サイトをどのジェネレーターで作るか

ブログ、ドキュメント、LP（ランディングページ）などの静的サイトを作るとき、HTML を生成するツール（静的サイトジェネレーター、SSG）に何を使うかを比べる。
候補は **Astro**、**Hugo**、**Next.js の static export**、**Eleventy（Build Awesome）**、**VitePress**、**Docusaurus** の六つである。

どのツールも、最後に出てくるのは HTML、CSS、JavaScript、画像を並べたディレクトリで、置き場所（Cloudflare、S3 と CloudFront、Firebase Hosting、GitHub Pages など）は選ばない。
違いは、ページを何で書くか（テンプレート言語か、React や Vue のコンポーネントか）、ブラウザにどれだけ JavaScript を送るか、ドキュメント向けの機能をどこまで最初から持っているかにある。

本ファイルは [README](../README.md) の「クラウドごとの構成」の代わりに、六つのツールを並べる。

## 1. 解きたい課題と前提

静的サイトのツールを選ぶときに決めることは、主に次の三つである。

- 記事やページを何で書くか（Markdown だけか、MDX のように Markdown の中にコンポーネントを置くか）と、レイアウトを何で書くか（Go のテンプレート、Nunjucks、React、Vue など）。
- ブラウザに JavaScript をどれだけ送るか。HTML だけで済ませるか、ページ全体を React や Vue のアプリとして動かすか、必要な部品だけ動かすか。
- サイドバー、全文検索、バージョン切り替え、多言語化などのドキュメント向けの機能を、ツールに任せるか自分で作るか。

前提は次のとおりとする。

- 用途はブログ、技術ドキュメント、LP や企業サイトのいずれかで、ページ数は数十〜数千とする。数万ページを超えるサイトは、ビルド時間の差が大きくなるので別に考える。
- サイトはビルド時にすべて HTML にする。ログインやリクエストごとに中身が変わるページ（SSR）は持たない。ただし、あとから SSR を足すかもしれない場合の移りやすさは比べる。
- 記事の原稿は Git で管理する。ヘッドレス CMS（Contentful、microCMS など）から取り込む場合も、ビルド時に取り込めればよい。
- ツールはどれも無料で使えるオープンソースなので、ツール自体の料金は比べない。ホスティング先は相性に触れるだけにする。
- 版や体制は 2026 年 12 月時点のものとする。

## 2. 構成

### A. Astro

- コンテンツ中心のサイト向けのフレームワーク。ページは `.astro` ファイル（HTML に近い書き方に、ビルド時に動く JavaScript を足したもの）か Markdown / MDX で書く。
- 既定ではブラウザに JavaScript を送らない。カルーセルや検索ボックスなど動かしたい部品だけを、React、Vue、Svelte、Solid などのコンポーネントとして置き、`client:visible` などの指定でその部品だけを動かす（Islands アーキテクチャ）。複数の UI フレームワークのコンポーネントを同じサイトに混ぜられる。
- Content Collections で、Markdown のフロントマター（記事の先頭に書くタイトルや日付）に Zod のスキーマで型を付けられる。フロントマターの書き間違いがビルド時に分かる。
- ドキュメントサイトには公式のテーマ **Starlight** があり、サイドバー、全文検索（Pagefind）、多言語化が最初から入っている。
- アダプターを足せば、一部のページだけ SSR にできる。静的サイトから始めて、あとからフォームの受け口やログインを足す道がある。
- 2026 年 1 月に、開発元の The Astro Technology Company が Cloudflare に加わった。ライセンスは MIT のままで、Cloudflare 以外のデプロイ先も引き続きサポートすると表明している[^astro-cf]。
- 2026 年 3 月の Astro 6 で Node.js 22 以上が必須になった[^astro-6]。続く 6 月の Astro 7 で、`.astro` のコンパイラが Go から Rust に書き直され、Vite 8（Rolldown）に移った。Markdown と MDX の既定の処理も、remark / rehype（unified）から Rust 製の Sätteri に変わった。remark や rehype のプラグインに頼っているなら、`markdown.processor: "unified"` で元の処理に戻せる[^astro-7]。

### B. Hugo

- Go で書かれた SSG。配布物は単一のバイナリで、Node.js も `npm install` も要らない。
- ビルドが六つの中で最も速い。数千ページのサイトでも数秒で終わることが多く、記事を保存してから開発サーバーに反映されるまでの待ちもほぼない。
- レイアウトは Go の `html/template` で書く。`{{ range .Pages }}` のような書き方に慣れが要り、エラーメッセージも分かりやすいとは言えない。React や Vue のコンポーネントをそのまま使う仕組みはない。
- Markdown の中で使う部品はショートコード（`{{< youtube id >}}` のような記法）で作る。画像のリサイズや WebP への変換、Sass や JavaScript のバンドル（esbuild）がバイナリに入っている。
- テーマが多く、ブログやドキュメント（Docsy、Hextra など）のテーマを Hugo Modules で取り込める。
- 版は今も `0.x` で、マイナーバージョンでも非互換の変更が入る。2026 年の v0.170.0 で extended 版がなくなり、バイナリが一つにまとまった。その代わり LibSass が外れ、Sass を使うなら Dart Sass を別に入れる必要がある[^hugo-170]。CI では Hugo の版を固定しておく。

### C. Next.js の static export

- React のフレームワークである Next.js を、`next.config` に `output: 'export'` を書いてビルドし、`out/` に静的ファイルを出す[^next-export]。
- ページは React のコンポーネントで書く。Markdown は `@next/mdx` や `next-mdx-remote` などで取り込む。記事の一覧やフロントマターの読み込みは自分で書くことになり、ブログやドキュメントの仕組みは最初からは入っていない。
- 生成した HTML に加えて、React の実行環境とページ遷移用のデータ（RSC ペイロード）が送られ、クライアントコンポーネントがブラウザで動き出す（ハイドレーション）。ページ遷移は速いが、ほぼ文字だけのページでも React の実行環境（数十 KB 以上の JavaScript）が送られる。
- static export では、サーバーが要る機能が使えない。画像の最適化（`next/image` の既定のローダー）、Proxy（Next.js 15 までの Middleware）、`next.config` の rewrites / redirects / headers、ISR（あとからページを作り直す仕組み）、Server Actions、Draft Mode、Cookie やヘッダーを読む処理は使えず、動的なルートは `generateStaticParams` でビルド時にすべての URL を列挙する必要がある。Next.js 16 の Cache Components と Partial Prefetching も static export では無効にする[^next-export]。
- 同じコードのまま `output: 'export'` を外して、開発元の Vercel などにデプロイすれば SSR になる。アプリの一部としてマーケティングページやドキュメントを置く場合や、すでに Next.js に慣れたチームには向く。

### D. Eleventy（Build Awesome）

- JavaScript で書かれた、仕組みの少ない SSG。設定ファイル（`eleventy.config.js`）一つと、入力のディレクトリがあれば動く。
- テンプレート言語を選ばない。Nunjucks、Liquid、WebC、JavaScript、Markdown などを混ぜて使え、既存の HTML のサイトに少しずつ足していくこともできる。
- 既定ではブラウザに JavaScript を送らない。クライアント側の動きを足すなら、自分でスクリプトを置くか、Islands 用のプラグイン（`<is-land>`）を使う。
- 機能は最小限で、画像の変換（Image プラグイン）や構文の色付けなどは公式プラグインで足す。CSS や JavaScript をページごとに連結する仕組み（Bundle プラグイン）はあるが、npm のモジュールを解決するバンドラーは持たないので、要るなら Vite や esbuild と組み合わせる。
- 2026 年 3 月に、名前が **Build Awesome** に変わった。安定版は今も `@11ty/eleventy` の 3.x で、次の v4 は `@awesome.me/buildawesome` という別のパッケージ名でアルファ版が出ている段階である[^eleventy-rename]。既存の設定やプラグインは引き続き使えるとされているが、パッケージ名とドキュメントの移行がしばらく続く。

### E. VitePress

- Vue のチームが作る、ドキュメント向けの SSG。Markdown を書けば、サイドバー、目次、前後のページへのリンク、ダークモード、ローカルの全文検索（MiniSearch）が付いた既定のテーマで表示される。
- 最初のページは HTML で返し、そのあとは Vue の SPA として動いてページを切り替える。Markdown の中に Vue のコンポーネントを書ける。
- 設定が少なく、`docs/` に Markdown を置いて設定ファイルにサイドバーを書くだけで形になる。ブログの仕組みはなく、記事の一覧は自分で作る。
- 安定版は 1.6 系で、2.0 は 2026 年 12 月時点でもアルファ版のままである[^vitepress]。
- 土台の Vite を開発する VoidZero は、2026 年 6 月に Cloudflare に買収された。Vite、Vitest、Rolldown、Oxc は MIT ライセンスのまま、特定のベンダーに寄らない形で開発を続けると表明している[^voidzero]。

### F. Docusaurus

- Meta が開発する、React ベースのドキュメント向けの SSG。ドキュメント、ブログ、固定ページのプラグインが最初から入っている。
- ドキュメントのバージョン切り替え（v1 と v2 の両方の版を並べる）と多言語化（Crowdin などと連携）が組み込みで、OSS や製品のドキュメントでよく使われる。
- Markdown は MDX として扱われ、React のコンポーネントを置ける。Admonition（注意書きの囲み）やタブなどの部品が用意されている。
- 全文検索は Algolia DocSearch（OSS なら無料で申し込める）か、コミュニティのローカル検索プラグインで足す。
- ブラウザでは React の SPA として動くので、送る JavaScript は六つの中で多いほうである。
- ビルドを Rspack と SWC に置き換える Docusaurus Faster が 3.10（2026 年 4 月）で安定版になり、ビルドが速くなった。3.10 は v3 の最後のリリースで、v4 の非互換の変更を先に試す `future.v4` のフラグがある[^docusaurus-310]。

## 3. トレードオフ

### 機能と性能の差

| 観点                      | A: Astro                                        | B: Hugo                                   | C: Next.js export                 | D: Eleventy                      | E: VitePress                     | F: Docusaurus                        |
| ------------------------- | ----------------------------------------------- | ----------------------------------------- | --------------------------------- | -------------------------------- | -------------------------------- | ------------------------------------ |
| レイアウトを書くもの      | `.astro`、React / Vue / Svelte など             | Go のテンプレート                         | React                             | Nunjucks、Liquid、WebC、JS など  | Vue                              | React                                |
| Markdown の中の部品       | MDX のコンポーネント                            | ショートコード                            | MDX のコンポーネント              | ショートコード（JS の関数）      | Vue のコンポーネント             | MDX のコンポーネント                 |
| ブラウザに送る JavaScript | 既定で 0。動かす部品の分だけ                    | 既定で 0                                  | React の実行環境とページの JS     | 既定で 0                         | Vue の実行環境（SPA として動く） | React の実行環境（SPA として動く）   |
| ビルドの速さ              | 中                                              | 最速                                      | 遅め                              | 速い                             | 速い                             | 中（Faster を有効にした場合）        |
| 実行に要るもの            | Node.js 22 以上                                 | Hugo のバイナリ（Sass なら Dart Sass も） | Node.js                           | Node.js                          | Node.js                          | Node.js                              |
| ドキュメント向けの機能    | Starlight を入れれば揃う                        | テーマ次第                                | 自分で作る                        | 自分で作る                       | 最初から揃う                     | 最初から揃う（バージョン切り替えも） |
| 全文検索                  | Starlight なら Pagefind が組み込み              | テーマ次第（Pagefind を足す例が多い）     | 自分で足す                        | 自分で足す（Pagefind など）      | ローカル検索が組み込み           | Algolia DocSearch かプラグイン       |
| ブログの仕組み            | テンプレートがある（一覧は Collections で書く） | 組み込み（セクション、タグ、RSS）         | 自分で作る                        | 自分で作る（コレクションで一覧） | なし                             | 組み込み（タグ、RSS）                |
| あとから SSR を足す       | アダプターを足せば一部のページだけ SSR にできる | できない                                  | `output: 'export'` を外せばできる | できない                         | できない                         | できない                             |

- 送る JavaScript の量は、表示の速さ（特に回線や端末が遅い利用者）に効く。文字が中心のサイトなら、A、B、D は何もしなくても JavaScript がほぼゼロになる。C、E、F はページを開いたあとに実行環境を読み込むが、そのぶんページの切り替えは速い。
- ドキュメントを作るなら、E と F、あるいは A に Starlight を入れたものが、サイドバーや検索を自分で作らずに済む。バージョン切り替えまで要るなら F が一番手間が少ない。
- B は Node.js の依存がないので、`node_modules` の更新や `npm audit` の警告に付き合わなくてよい。その代わり、テンプレートの書き方は六つの中で最も癖が強い。

### ホスティング先との相性

どのツールも静的ファイルのディレクトリを出すので、置き場所は自由に選べる。
相性の差が出るのは、URL の末尾とディレクトリの扱いである。
VitePress の出力先は、ソースのディレクトリ（例: `docs/`）の下の `.vitepress/dist/` になる。

| ツール            | 出力するディレクトリ | `/about` のページの出力（既定） | URL の形を変える設定                                       |
| ----------------- | -------------------- | ------------------------------- | ---------------------------------------------------------- |
| A: Astro          | `dist/`              | `about/index.html`              | `build.format`、`trailingSlash`                            |
| B: Hugo           | `public/`            | `about/index.html`              | `uglyURLs`                                                 |
| C: Next.js export | `out/`               | `about.html`                    | `trailingSlash: true`                                      |
| D: Eleventy       | `_site/`             | `about/index.html`              | 各テンプレートの `permalink`                               |
| E: VitePress      | `.vitepress/dist/`   | `about.html`                    | `cleanUrls`（出力はそのままで、リンクから `.html` を外す） |
| F: Docusaurus     | `build/`             | `about/index.html`              | `trailingSlash`                                            |

- **Cloudflare（Workers の静的アセット、Pages）**: 既定の設定のまま、`about.html` は `/about` で、`about/index.html` は `/about/` で返し、末尾のスラッシュが合わないアクセスは正しい形へリダイレクトする。どちらの出力も設定を変えずに置ける。静的アセットへのリクエストは無料である[^cf-assets]。新しく作るなら、Cloudflare は Pages よりも Workers の静的アセットを勧めている（Pages の提供は続いている）。A は公式の Cloudflare アダプターがあり、開発元も Cloudflare の傘下なので、Workers の上で SSR に広げやすい。
- **S3 と CloudFront**: CloudFront のデフォルトルートオブジェクトは一番上の `/` にしか効かず、`/about/` で `about/index.html` を返してくれない。`about/index.html` を出すツール（A、B、D、F）では、CloudFront Functions でリクエストの URI に `index.html` を足す処理が要る。`about.html` を出すツール（C、E）では、拡張子なしの URI に `.html` を足す処理が要る。
- **Firebase Hosting**: `firebase.json` の `cleanUrls` と `trailingSlash` で、どちらの出力にも合わせられる。
- **GitHub Pages**: `about/index.html` は `/about/` で、`about.html` は `/about` で返るので、どちらの出力でもそのまま置ける。E は `cleanUrls` を有効にしないとサイト内のリンクが `/about.html` になるので、URL を揃えたいなら有効にする。プロジェクトサイト（`https://<ユーザー>.github.io/<リポジトリ>/`）に置くなら、サブパスを各ツールに教える設定が要る（Astro は `base`、Hugo は `baseURL`、Next.js は `basePath`、Eleventy は `pathPrefix`、VitePress は `base`、Docusaurus は `baseUrl`）。
- C の static export では `next.config` の redirects と headers が効かないので、リダイレクトやセキュリティヘッダーはホスティング先の設定（Cloudflare の `_redirects` と `_headers`、CloudFront のレスポンスヘッダーポリシーなど）で書く。

### 運用負荷

- B はバイナリを一つ入れ替えるだけで更新できる。ただし `0.x` のマイナーバージョンでテンプレートの関数が廃止されることがあり、テーマが追従していないと動かなくなる。版を固定して、まとめて上げるときにリリースノートを読む運用になる。
- A、C、D、E、F は npm の依存を抱える。Renovate や Dependabot で更新を回し、メジャーバージョンのたびに移行ガイドを読む。A は Astro 6 で Node.js 22 以上が必須になり、Astro 7 で Markdown の既定の処理が変わったように、メジャーバージョンごとに手を入れる箇所が出る。
- C は Next.js 本体の変更が速く、App Router のキャッシュの仕組みなど SSR 向けの変更に static export が追従しきれないことがある。static export だけで使うなら、使わない機能の変更にも付き合うことになる。
- D はプラグインも依存も少なく、放置しても壊れにくい。ただし改名の移行期にあたり、v4 で新しいパッケージ名に移る作業が待っている。
- E は 2.0 のアルファ版が長く続いている。1.x のまま使い続けても困らないが、新しい機能は 2.0 側に入る。

### ロックイン

- 原稿が素の Markdown なら、どのツールにも持っていける。持ち出しにくくなるのは、Markdown の中に書いたツール固有の部品である。B と D のショートコード、E の Vue のコンポーネントは、移行先で書き直しになる。A、C、F の MDX のコンポーネントも、MDX を扱えないツールへ移るときは書き直しになる。
- フロントマターのキー名（`date`、`tags`、`draft` など）もツールやテーマごとに違う。移行のときにスクリプトで一括変換できるよう、キーは少なく保っておく。
- A、C、F の MDX は、React のコンポーネント（A は React 以外も可）を使っている限り、MDX を扱えるツールの間では比較的移しやすい。
- 開発元の偏りも考えておく。A と、A や E の土台である Vite は、2026 年にどちらも Cloudflare の傘下になった。C は Vercel、F は Meta、D は Font Awesome の支援を受けて開発されている。B は特定の企業に属さず、コミュニティで開発されている。どれもオープンソースで、すぐに困ることはないが、開発元の方針が変わったときの影響は受ける。

## 4. 選ぶ基準

まず、何のサイトかで分かれる。

### 技術ドキュメント

- OSS や製品のドキュメントで、版ごとのドキュメントを並べたい、多言語化したい → **F（Docusaurus）**。React で部品を作れるチームなら、さらに扱いやすい。
- 版の切り替えは要らず、とにかく早く形にしたい → **E（VitePress）**。Vue の知識がなくても、Markdown と設定ファイルだけで済む。
- ドキュメントと LP やブログを同じサイトにまとめたい、JavaScript を減らしたい → **A（Astro）に Starlight**。

### ブログや個人サイト

- 表示の速さとデザインの自由度を両立したい、React や Vue の部品も少し使いたい → **A（Astro）**。
- Node.js の依存を持ちたくない、記事が数千本あってビルドを速くしたい → **B（Hugo）**。テンプレートの癖は、既存のテーマを使えばあまり触らずに済む。
- 仕組みの少ないものを長く放置して使いたい、テンプレート言語を自分で選びたい → **D（Eleventy）**。

### LP や企業サイト

- 静的なページが中心で、問い合わせフォームなどをあとから足すかもしれない → **A（Astro）**。アダプターで一部のページだけ SSR にできる。
- 本体のアプリが Next.js で、同じコードベースに置きたい、いずれ SSR にする → **C（Next.js の static export）**。最初から SSR が要るなら、static export にせず Vercel などに置く。

迷ったら、A（Astro）を選ぶのが無難である。
ブログ、ドキュメント、LP のどれにも使え、既定で JavaScript を送らず、あとから SSR も足せる。
ただし Cloudflare の傘下になったので、開発元の偏りを避けたいなら、ドキュメントは F、ブログは B か D、Next.js のアプリに付ける LP は C と、用途ごとに選び分ける。

[^astro-cf]: [The Astro Technology Company joins Cloudflare](https://astro.build/blog/joining-cloudflare/)、[Astro is joining Cloudflare](https://blog.cloudflare.com/astro-joins-cloudflare/)

[^astro-6]: [Astro 6.0](https://astro.build/blog/astro-6/)。開発サーバーが Vite の Environment API の上に作り直された。

[^astro-7]: [Astro 7.0](https://astro.build/blog/astro-7/)、[Upgrade to Astro v7](https://docs.astro.build/en/guides/upgrade-to/v7/)。新しいコンパイラは不正な HTML を自動で直さないので、Astro 6 までビルドできていたテンプレートがエラーになることがある。

[^hugo-170]: [Releases · gohugoio/hugo](https://github.com/gohugoio/hugo/releases) の v0.170.0。`hugo_extended_*` のアーカイブと `extended_withdeploy` のビルドも配布されなくなった。

[^next-export]: [How to create a static export of your Next.js application](https://nextjs.org/docs/app/guides/static-exports)。Route Handlers は `export const dynamic = 'force-static'` を付けたものだけがビルド時に書き出される。

[^eleventy-rename]: [Eleventy is now Build Awesome](https://www.11ty.dev/blog/build-awesome/)。有料の Build Awesome Pro も発表されたが、Build Awesome（Eleventy）を使うのに Pro は要らないとされている。

[^vitepress]: [vuejs/vitepress](https://github.com/vuejs/vitepress)。2.0 は Node.js 22 以上が必須で、`npm install vitepress@next` で入る。

[^voidzero]: [VoidZero is joining Cloudflare](https://blog.cloudflare.com/voidzero-joins-cloudflare)、[VoidZero is Joining Cloudflare](https://voidzero.dev/posts/voidzero-cloudflare)

[^docusaurus-310]: [Docusaurus 3.10](https://docusaurus.io/blog/releases/3.10)。v4 では Docusaurus Faster が既定で有効になる予定。

[^cf-assets]: [Migrate from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/)、[Workers vs. Pages (compatibility matrix)](https://developers.cloudflare.com/workers/static-assets/compatibility-matrix/)
