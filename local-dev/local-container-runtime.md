# Mac のローカルコンテナ環境を何で動かすか

Apple silicon の Mac で Docker のコンテナを動かすとき、どのツールを使うかを比べる。
候補は **Docker Desktop**、**Lima**、**Colima**、**OrbStack** の四つである。

コンテナは Linux カーネルの機能で動くので、macOS の上ではどのツールも Linux の VM を立て、その中で Docker Engine を動かす。
違いは、VM の作り方、Mac のフォルダを VM に見せる方法、ライセンスにある。

本ファイルは [README](../README.md) の「クラウドごとの構成」の代わりに、四つの構成を並べる。

## 1. 解きたい課題と前提

ローカルのコンテナ環境を選ぶときに効いてくるのは、主に次の四つである。

- 会社の業務で使えるライセンスと料金か。
- ソースコードを bind mount（Mac のフォルダをコンテナに直接見せる方法）したときに、遅すぎないか。
- amd64 のイメージを実用的な速さで動かせるか。
- コンテナを使っていないときに、Mac のメモリを占有し続けないか。

前提は次のとおりとする。

- Apple silicon の Mac を使い、`docker` と `docker compose` で開発する。
- 料金と仕様は 2027 年 1 月 1 日に確認した。
- Podman Desktop、Rancher Desktop、Apple の `container` は対象外とする。Podman は Docker Engine を使わず、Rancher Desktop は Kubernetes の管理を主眼に含み、`container` は macOS 26 以降が前提で[^apple-container]、計測に使った macOS 14 では動作の対象外のためである。

## 2. 構成

<!-- 図は draw.io で images/local-container-runtime-*.drawio.svg を開けば編集できる -->

### A. Docker Desktop

![Docker Desktop の構成図](images/local-container-runtime-a.drawio.svg)

- Docker 社の公式アプリである。GUI、`docker` CLI、Compose、Buildx、Kubernetes がまとめて入る。
- VM の方式を選べる。計測した 4.103.0 を新しく入れると **Docker VMM** が選ばれていた。ほかに Apple Virtualization framework も選べる。
- Docker VMM は、使っていないメモリを Mac に返し、ファイル共有も速い。ただし Rosetta に対応しておらず、amd64 のイメージは遅い[^docker-vmm]。
- 従業員 250 人未満で、かつ年間売上が 1,000 万 USD 未満の会社、個人利用、教育、非商用の OSS では無料である。それ以外の業務利用と政府機関では有償の契約が要る[^docker-license]。

### B. Lima

![Lima の構成図](images/local-container-runtime-b.drawio.svg)

- Mac の上に Linux の VM を作る CLI で、CNCF の Incubating プロジェクトである[^lima-cncf]。コンテナ専用ではない。
- VM の中身は YAML のテンプレートで決まる。`limactl start template:docker-rootful` で Docker Engine 入りの VM ができる。root を使わない `template:docker` や、k3s、Podman のテンプレートもある。
- `docker` CLI は別に入れ、接続先（`DOCKER_HOST` か docker context）も自分で設定する。
- ディストリビューション、カーネル、起動時のスクリプトまで YAML に書けるので、自由度は四つの中で最も高い。その分、組み合わせの不具合も自分で直すことになる。

### C. Colima

![Colima の構成図](images/local-container-runtime-c.drawio.svg)

- Lima を内部で使い、コンテナ用の設定を済ませてくれる CLI である。Lima の競合ではなく、Lima の上に載る道具にあたる[^colima-lima]。
- `colima start` だけで VM と Docker Engine が立ち上がり、docker context も切り替わる。`docker` CLI は別に入れる。
- 実行環境は Docker、containerd、Incus から選べ、`--kubernetes` で Kubernetes も動く。
- 既定の VM は 2 CPU、メモリ 2 GiB と小さい[^colima-readme]。Rosetta を使うには `--vm-type vz --vz-rosetta` を付ける。

### D. OrbStack

![OrbStack の構成図](images/local-container-runtime-d.drawio.svg)

- Mac 専用の商用アプリである。GUI、`docker` CLI、Compose、`kubectl` が付き、Ubuntu などの Linux 環境（Linux machine）も同じ VM の中に作れる。
- ファイル共有は VirtioFS を土台に、独自のキャッシュを足している。amd64 のイメージには Rosetta を使う[^orb-arch]。
- 個人の非商用利用は無料である。フリーランス、営利と非営利の団体、政府機関での利用は 1 ユーザーあたり月 8 USD（年払い）の Pro が要る。会社の規模による免除はない[^orb-license]。
- 2.3.0 から macOS 15 以上が必須になった。macOS 14 では 2.2.5 を使い続けることになる[^orb-release]。

## 3. トレードオフ

### 性能の計測条件

1 台の Mac で、四つのツールに同じ処理をさせて測った。

| 項目       | 内容                                                                                                                                           |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Mac        | M3 Pro（11 コア）、メモリ 36 GB、macOS 14.6.1、AC 電源                                                                                         |
| VM         | 4 CPU、メモリ 8 GiB に統一                                                                                                                     |
| 版         | Docker Desktop 4.103.0、Lima 2.3.2（`docker-rootful`）、Colima 0.10.3、OrbStack 2.2.5                                                          |
| 共通の設定 | Lima と Colima は VM の方式を `vz`、ファイル共有を virtiofs にし、Rosetta を有効にした                                                         |
| 進め方     | 計測中は 1 ツールだけを動かし、順番を逆にして 2 周した。Docker Desktop の AVF だけは 1 周                                                      |
| 集計       | 起動時間は各周の実測値、ほかは全試行の中央値（コンテナの起動は各周の初回を除く）。I/O の合計は試行ごとの合計の中央値で、各行の和とは少しずれる |

表の「AVF」は、Docker Desktop の VM の方式を Apple Virtualization framework に切り替え、Rosetta を有効にした構成を指す。
OrbStack は macOS 14 で動く最後の版なので、最新の 2.3 系の性能とは異なる可能性がある。
Docker Desktop の対応範囲は最新の macOS とその前の 2 世代なので[^docker-install]、macOS 14 はすでに対象から外れていると見られる。計測した版は問題なく動いたが、以後の版で動く保証はない。

### 起動とファイル I/O

| 観点                                      | A: Docker Desktop（既定） | A: Docker Desktop（AVF） | B: Lima   | C: Colima  | D: OrbStack |
| ----------------------------------------- | ------------------------- | ------------------------ | --------- | ---------- | ----------- |
| 停止状態からの起動（秒、1 周目 / 2 周目） | 2.0 / 2.5                 | 1.8                      | 6.7 / 6.6 | 9.1 / 10.5 | 1.1 / 2.5   |
| コンテナの起動と終了（ミリ秒）            | 119                       | 138                      | 127       | 140        | 159         |
| bind mount: 作成（ミリ秒）                | 729                       | 1,923                    | 2,213     | 2,078      | 508         |
| bind mount: stat（ミリ秒）                | 53                        | 275                      | 197       | 212        | 27          |
| bind mount: 読み込み（ミリ秒）            | 855                       | 919                      | 1,315     | 1,208      | 1,252       |
| bind mount: 削除（ミリ秒）                | 435                       | 804                      | 767       | 773        | 380         |
| bind mount: 合計（ミリ秒）                | 2,065                     | 3,898                    | 4,466     | 4,273      | 2,153       |
| volume: 合計（ミリ秒）                    | 94                        | 129                      | 111       | 111        | 110         |

ファイル I/O は、4 KiB のファイル 5,000 個を 1 個ずつ順に処理した時間である。

- bind mount の合計は、Docker Desktop の既定と OrbStack がほぼ並び、Lima と Colima はその約 2 倍かかる。Lima と Colima の差は小さい。どちらも Lima の上で `vz` と virtiofs を使うためと考えられる（VM のイメージとカーネルの版は異なる）。
- OrbStack は作成、stat、削除が速く、Docker Desktop の既定は読み込みが速い。OrbStack の読み込みは周によって 0.9〜1.4 秒とばらついた。
- volume（VM の中のディスクに置く方法）なら、どのツールでも差はほとんどない。bind mount との差は約 20〜40 倍あり、ツールを替えるより、`node_modules` のような小さいファイルの多いフォルダを volume に移すほうが効く。
- コンテナの起動と終了は 119〜159 ミリ秒で、体感できる差はない。

### amd64 のイメージの実行

同じ計算（Node.js での整数演算、SHA-256、ソート）を arm64 と amd64 のイメージで動かした。

| 構成                      | arm64（ミリ秒） | amd64（ミリ秒）                         | 倍率   | 変換の方式         |
| ------------------------- | --------------- | --------------------------------------- | ------ | ------------------ |
| A: Docker Desktop（既定） | 756             | 4,346                                   | 5.7 倍 | Rosetta を使わない |
| A: Docker Desktop（AVF）  | 763             | 2,113                                   | 2.8 倍 | Rosetta            |
| B: Lima                   | 769             | 起動に失敗（カーネル 6.8 なら約 1,210） | -      | Rosetta            |
| C: Colima                 | 759             | 1,207                                   | 1.6 倍 | Rosetta            |
| D: OrbStack               | 753             | 2,195                                   | 2.9 倍 | Rosetta            |

- Docker Desktop は、ファイル I/O が速い Docker VMM と、amd64 が速い AVF のどちらかを選ぶことになる。AVF にすると bind mount の合計は約 1.9 倍に延びる。
- Lima の失敗は、`docker-rootful` の既定である Ubuntu 26.04 の標準カーネル（7.0）と、macOS 14 の Rosetta の組み合わせで起きた。amd64 のコンテナは `Failed to find vdso DT_HASH` で落ちる。VM のイメージを Ubuntu 24.04（カーネル 6.8）に替えると約 1,210 ミリ秒で動き、Colima と同じ速さになった。カーネル 6.11 以降で同じエラーになるという報告が Apple の開発者フォーラムにある[^rosetta-kernel]。macOS 15 以降で直っているかは確かめていない。
- OrbStack（カーネル 7.2）と Docker Desktop の AVF（カーネル 7.0）は、新しいカーネルでも Rosetta で動いた。どちらも独自にビルドしたカーネルなので、対処が入っている可能性がある。
- Colima の VM は Ubuntu 24.04（カーネル 6.8）なので、この問題に当たらなかった。
- この計測は短い計算だけなので、倍率をそのままビルド時間などに当てはめることはできない。

### メモリ

Mac 側で見た、各ツールのプロセスが使うメモリの合計（MB、概数）である。
Docker Desktop は GUI のプロセスを含む。OrbStack は GUI を閉じた状態で測った。
4 GB を確保する計測は各構成で 1 回だけ行った。

| 状態                                   | A: Docker Desktop（既定） | A: Docker Desktop（AVF） | B: Lima | C: Colima | D: OrbStack |
| -------------------------------------- | ------------------------- | ------------------------ | ------- | --------- | ----------- |
| 起動直後                               | 1,220                     | 1,290                    | 1,410   | 1,180     | 830         |
| コンテナが 4 GB を確保して終了した直後 | 4,860                     | 5,540                    | 5,300   | 5,190     | 4,680       |
| その 30 秒後                           | 1,340                     | 5,540                    | 5,300   | 5,190     | 800         |

- Docker Desktop の既定と OrbStack は、使い終わったメモリを 30 秒以内に Mac に返した。
- Lima、Colima、Docker Desktop の AVF は返さなかった。一度膨らんだメモリは、30 秒の時点では VM が持ち続けている。取り戻すには VM を再起動するのが確実で、VM に割り当てるメモリの上限を控えめにしておく必要がある。

### 機能の差

| 観点                      | A: Docker Desktop          | B: Lima                          | C: Colima                        | D: OrbStack            |
| ------------------------- | -------------------------- | -------------------------------- | -------------------------------- | ---------------------- |
| GUI                       | あり                       | なし                             | なし                             | あり                   |
| `docker` CLI と Compose   | 付属                       | 別に入れる                       | 別に入れる                       | 付属                   |
| Kubernetes                | kubeadm か kind            | テンプレート（k3s など）         | `--kubernetes`                   | 単一ノード             |
| 複数の環境を分ける        | 一つの VM                  | VM をいくつでも作れる            | プロファイルごとに VM を作る     | Linux machine を作れる |
| コンテナ以外の Linux 環境 | 想定していない             | 主な用途の一つ                   | Incus で作れる                   | Linux machine          |
| 設定をコードで管理する    | 設定ファイル（GUI が中心） | YAML                             | YAML                             | `orb config`           |
| macOS の対応範囲          | 最新と、その前の 2 世代    | macOS 13 以降（`vz` を使う場合） | macOS 13 以降（`vz` を使う場合） | 2.3 系は macOS 15 以上 |

### 運用負荷

- Docker Desktop と OrbStack は、更新も含めてアプリが面倒を見る。その代わり、インストールすると手元の設定を書き換える。
  - Docker Desktop は `~/.zprofile` に `PATH` を足し、`~/.docker/config.json` の接続先を自分に切り替え、`~/.docker/cli-plugins` の Buildx と Compose を自分のものに置き換えた。
  - OrbStack は `~/.zprofile` と `~/.ssh/config` に読み込みの行を足した。
- Homebrew で Docker Desktop を消すときに `--zap` を付けると、`~/.docker` がまるごとゴミ箱に移る。ほかのツールで使っている認証情報や context も一緒に消えるので、付けないほうがよい。
- Lima と Colima は Homebrew で更新する。Lima の既定のイメージでは、カーネルが新しいために amd64 が動かない例があった。チームで使うなら、動作を確かめたイメージの版を Lima の YAML で固定しておく。
- シェルの設定で `DOCKER_HOST` を指定していると、docker context を切り替えても無視される。ツールを乗り換えるときは、先にこの行を消す。

### コスト

| 構成              | 個人の非商用利用 | 業務利用                                                                                                                       |
| ----------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| A: Docker Desktop | 無料             | 従業員 250 人未満かつ売上 1,000 万 USD 未満なら無料。どちらかを外れる場合と政府機関は有償で、Teams が 1 ユーザー月 15 USD から |
| B: Lima           | 無料             | 無料（Apache License 2.0）                                                                                                     |
| C: Colima         | 無料             | 無料（MIT License）                                                                                                            |
| D: OrbStack       | 無料             | 1 ユーザー月 8 USD（年払いで 96 USD）。最初の 30 日は試用できる                                                                |

- 20 人で使うと、OrbStack は年 1,920 USD、Docker Desktop の Teams は月 15 USD で計算して年 3,600 USD になる[^docker-price]。OrbStack は年払いの価格、Docker は表示の最低価格なので、支払い条件はそろっていない。
- Docker の SSO と SCIM は Teams には含まれず、見積もりが要る Custom 契約になる。OrbStack の SAML SSO も Enterprise（要見積もり）だけである[^orb-license]。
- 無料で使える小さな会社では、逆に Docker Desktop が無料で OrbStack が有料になる。

### ロックイン

- どのツールも中身は Docker Engine なので、`Dockerfile` と `compose.yaml` はそのまま使い回せる。乗り換えは難しくない。
- イメージと volume はツールごとの VM の中にあり、自動では移らない。開発用の DB など、消えて困る volume は書き出してから移す。
- OrbStack の `*.orb.local` のドメインや、Docker Desktop の拡張機能に頼ると、ほかのツールの人と手順を共有できなくなる。チームで道具がそろっていないなら、`localhost` とポート番号で書いておく。

## 4. Lima を Docker 専用に絞る構成

Docker を動かす以外に VM を使わないなら、Lima の弱点の一部は設定で補える。
B の構成から、次の二点を変える。

- VM の OS を Alpine にし、メモリの上限を 2 GiB に下げる。
- ソースコードは bind mount せず、Mutagen で VM の中のディスクに同期する。コンテナには同期先のフォルダを見せる。

[Mutagen](https://mutagen.io/) は、二つの場所のフォルダを双方向に同期し続けるツールである。

### 計測結果

「3. トレードオフ」と同じ Mac で、同じ処理をさせた。
VM は Alpine 3.25（カーネル 7.3）、4 CPU、メモリ 2 GiB、Mutagen は 0.18.1 である。
bind mount と比べるため、下の設定例に Mac のフォルダの共有と Rosetta を足した VM で測った。
比較のため、`docker-rootful` テンプレートの OS を Ubuntu 24.04（カーネル 6.8）に替え、CPU とメモリを同じにした VM も測った。

| 観点                                               | Alpine 3.25（2 GiB） | Ubuntu 24.04（2 GiB） | B: Lima（Ubuntu 26.04、8 GiB） | D: OrbStack（8 GiB） |
| -------------------------------------------------- | -------------------- | --------------------- | ------------------------------ | -------------------- |
| 起動直後のメモリ（MB）                             | 636                  | 848                   | 1,410                          | 830                  |
| コンテナの起動と終了（ミリ秒）                     | 116                  | 157                   | 127                            | 159                  |
| 停止状態からの起動（秒）                           | 10.2〜11.6           | 7.6〜8.2              | 6.6〜6.7                       | 1.1〜2.5             |
| ソースコードの読み書き: bind mount（ミリ秒）       | 4,401                | 4,744                 | 4,466                          | 2,153                |
| ソースコードの読み書き: Mutagen の同期先（ミリ秒） | 96                   | -                     | -                              | -                    |
| amd64 のイメージ                                   | 落ちる               | 動く                  | 落ちる                         | 動く                 |

- 上限をそろえた Alpine と Ubuntu 24.04 の差は、OS と Docker の入れ方の違いによる。Alpine はメモリが約 210 MB 少なく、コンテナの起動も速い。Ubuntu 24.04 は VM の起動が速く、amd64 のイメージも動く。
- 同じ Ubuntu でも、上限が 2 GiB の 24.04 は 848 MB で、上限が 8 GiB の B より小さかった。OS の版なども違うので、上限を下げた効果がどれだけかは分からない。
- 2 GiB の二つは、メモリを交互に 3 回、起動を Alpine で 6 回、Ubuntu 24.04 で 4 回測った。ほかは 1 周だけの計測なので（B と D は 2 周）、小さい差は誤差の可能性がある。メモリは、2 GiB の二つは Docker が応答してから 15 秒後、B と D は 5 秒後の値で、Mutagen が使う分は含まない。
- 同期先での読み書きは、VM の中のディスクを使うので volume と同じ速さになる。OrbStack の bind mount の約 20 分の 1 の時間で済む。速さの理由は Lima や Alpine ではなく bind mount をやめたことにあるので、ほかのツールでも同期や volume を使えば同じ水準になると見込める。Mac に届くまでの時間は含まない。
- VM を小さくしても、bind mount の速さは変わらなかった。
- Alpine の起動は Ubuntu より遅い。最初は約 20 秒かかり、うち約 10 秒はブートローダーの待ち時間だったので、下の設定で 1 秒に縮めた。
- 使い終わったメモリを返さない点は変わらない。上限が 2 GiB なので、膨らむ量がそこで頭打ちになるだけである。大きなビルドではメモリが足りなくなることがある。

Lima には、使い終わったメモリを返すための変更が提案されている[^lima-balloon]。
macOS 27 以降が前提で、実際に減るのは Mac がメモリを必要としたときである。2027 年 1 月 1 日の時点では取り込まれていない。

### 変更が届くまでの時間

同期では、片方での変更がもう片方に届くまでに遅れが出る。同じ Alpine の VM で bind mount と比べた中央値である（1 ファイルは Mac からが 25 回、コンテナからが 8 回、1,000 ファイルは 3 回、通知は 4 回）。

| 変更の向き                                          | bind mount           | Mutagen |
| --------------------------------------------------- | -------------------- | ------- |
| Mac → コンテナ、1 ファイル（ミリ秒）                | 4                    | 63      |
| Mac → コンテナ、1,000 ファイル（ミリ秒）            | 292                  | 584     |
| Mac → コンテナ、ファイル監視への通知（ミリ秒）      | 3 秒待っても届かない | 63      |
| コンテナ → Mac、1 ファイル（既定の設定、ミリ秒）    | 9                    | 9,641   |
| コンテナ → Mac、1 ファイル（監視間隔 1 秒、ミリ秒） | -                    | 644     |

- Lima の既定の bind mount では、Mac でファイルを保存しても、コンテナの中の `fs.watch` に通知が来なかった。通知に頼るホットリロードは動かないことになる。Lima には通知を送る実験的な設定（`mountInotify`）があるが、試していない。Mutagen は VM の中のファイルを実際に書き換えるので、通知が届く。
- コンテナから Mac への向きは、既定では約 10 秒遅れる。コンテナの中でコードを生成するなら、下の例のように監視の間隔を縮める。

### 設定例

Lima の設定ファイル（`docker-small.yaml`）は次のとおりである。

```yaml
base: template:_images/alpine-3.25
vmType: vz
cpus: 4
memory: 2GiB
disk: 15GiB
mounts: []
containerd:
  system: false
  user: false
provision:
  - mode: system
    script: |
      #!/bin/sh
      set -eu
      # 起動を速くする（次の起動から効く）
      sed -i 's/^timeout: .*/timeout: 1/' /boot/limine/limine.conf
      sed -i 's/^#*rc_parallel=.*/rc_parallel="YES"/' /etc/rc.conf
      if ! command -v dockerd >/dev/null; then
        apk update
        apk add docker
        rc-update add docker default
      fi
      rc-service docker status >/dev/null 2>&1 || rc-service docker start
      # Docker が応答するまで待つ（30 秒で打ち切る）
      timeout 30 sh -c 'until docker version >/dev/null 2>&1; do sleep 0.1; done'
      # Docker を操作できるのは自分だけにする
      chown "{{.User}}" /var/run/docker.sock
      # Mac と同じパスに同期先を作れるようにする
      mkdir -p "/Users/{{.User}}"
      chown "{{.User}}" "/Users/{{.User}}"
portForwards:
  - guestSocket: /var/run/docker.sock
    hostSocket: "{{.Dir}}/sock/docker.sock"
```

起動と同期は次のように行う。`docker` CLI と Mutagen は別に入れておく。
初回は VM の中に Docker を入れるので、回線によっては数分かかる（計測した環境では約 7 分半だった）。

```bash
# Mutagen は ssh で VM に入るので、~/.ssh/config の先頭に次の行を足しておく
#   Include ~/.lima/*/ssh.config
limactl start --name=docker-small ./docker-small.yaml
docker context create docker-small \
  --docker "host=unix://$HOME/.lima/docker-small/sock/docker.sock"
docker context use docker-small

# ~/src/myapp を、VM の中の同じパスに同期する
limactl shell --workdir / docker-small mkdir -p "$HOME/src"
mutagen sync create --name=myapp \
  --ignore-vcs --ignore=node_modules \
  --default-file-mode=0644 --default-directory-mode=0755 \
  --watch-polling-interval-beta=1 \
  "$HOME/src/myapp" "lima-docker-small:$HOME/src/myapp"
mutagen sync flush myapp # 最初の同期が終わるのを待つ

cd ~/src/myapp && docker compose up
```

`docker` CLI は、`compose.yaml` の `./src:/app` のような相対パスを Mac 側の絶対パスに直して VM に送る。
VM の中でも同じパスに同期しておけば、`compose.yaml` を書き換えずに済む。

### 使う前に知っておくこと

- **amd64 のイメージは動かない**。Rosetta を有効にしても、B と同じエラーで落ちた。amd64 が要るなら C か D を使う。Lima を使い続けるなら、`docker-rootful` テンプレートの OS を Ubuntu 24.04 に替えて Rosetta を有効にする（上の設定例は Alpine 専用なので、OS だけを差し替えても動かない）。
- VM の中の設定に失敗しても、`limactl start` は完了と表示することがある。`docker version` が通らないときは、VM の中の `/var/log/cloud-init-output.log` を見る。
- 同期していないフォルダを bind mount すると、エラーにならずに空のフォルダが見える。Mac のフォルダを VM に見せていないためである。
- root で動くコンテナが同期先にフォルダを作ると、その中を Mac から書き換えても反映されず、`mutagen sync list` に権限のエラーが出る。ファイルを書き出すコンテナは、`docker run -u "$(id -u)"` か `compose.yaml` の `user` で、自分の uid で動かす。
- 権限を指定しないと、同期先のファイルは自分しか読めない設定（0600）になり、別の uid で動くコンテナから読めない。上の例では 0644 と 0755 を指定している。
- 同じファイルを両側で書き換えると、Mutagen はどちらも上書きせず、衝突として止める。`mutagen sync list` で確かめて、自分で直す。
- `.git` は同期から外し、Git は Mac 側で使う。`node_modules` も、Mac と Linux で中身が変わることがあるので外す。
- `.env` などの秘密情報も VM の中にコピーされる。要らないものは `--ignore` で外す。
- VM を止めると同期も止まる。VM と Mutagen の二つの状態を見ておく手間が増える。

## 5. 選ぶ基準

まず、業務で使うかどうかで候補が絞られる。

### 業務で使う

- 有償の契約を結べない → **C（Colima）**。ライセンスの確認が要らず、`colima start` だけで使い始められる。bind mount の遅さは volume で補う。
- 有償でよく、bind mount を多用する → **D（OrbStack）**。Docker Desktop の既定と並ぶ速さで、amd64 は 2 倍ほど速い。
- Docker Desktop の無料の条件に当てはまる → **A（Docker Desktop）** も候補になる。amd64 をあまり動かさないなら、既定のままでファイル I/O が速い。
- SSO や利用者の一括管理が要る → **A（Docker Desktop）** の Custom 契約か、**D（OrbStack）** の Enterprise を見積もって比べる。どちらも小さな会社でも有償になる。

### 個人で使う

- macOS 15 以上なら **D（OrbStack）**。非商用なら無料で、起動、ファイル I/O、メモリのどれも上位に入る。
- 仕事のコードも同じ Mac で触るなら、個人利用の条件から外れるので **C（Colima）** にしておく。

### 用途から選ぶ

- amd64 のイメージを日常的に動かす → **C（Colima）** に `--vz-rosetta` を付ける。Docker Desktop を使うなら、VM の方式を AVF に切り替える。
- カーネルやディストリビューションを指定したい、コンテナ以外の Linux の VM も要る → **B（Lima）**。コンテナを動かすだけで、設定を自分で絞り込まないなら、少ない設定で使える C で足りる。
- Docker だけを arm64 で動かし、VM を立ち上げたままにする。設定を自分で保守できる → **B（Lima）** を「4. Lima を Docker 専用に絞る構成」の形で使う。起動直後のメモリが小さく、同期で bind mount の遅さを避けられ、ライセンスの費用もかからない。
- メモリの少ない Mac で使う → **D（OrbStack）** か **A（Docker Desktop）** の既定。使い終わったメモリが戻ってくる。

[^apple-container]: [apple/container](https://github.com/apple/container)

[^docker-vmm]: [Virtual Machine Manager for Docker Desktop](https://docs.docker.com/desktop/features/vmm/)。4.86 から Docker 独自の実装になった。MongoDB や Cassandra など一部の DB が virtiofs との組み合わせで失敗することがある、とも書かれている。

[^docker-license]: [Docker Desktop license agreement](https://docs.docker.com/subscription-billing/desktop-license/)

[^docker-install]: [Install Docker Desktop on Mac](https://docs.docker.com/desktop/setup/install/mac-install/)

[^docker-price]: [Docker Pricing](https://www.docker.com/pricing/)。「Plans start at $15 a month per user」とあり、2 ユーザーからである。年払いには割引があるが、割引後の額は確かめていない。

[^lima-cncf]: [Lima becomes a CNCF incubating project](https://www.cncf.io/blog/2025/11/11/lima-becomes-a-cncf-incubating-project/)

[^colima-lima]: [Colima FAQ: How does Colima compare to Lima?](https://github.com/abiosoft/colima/blob/main/docs/FAQ.md)

[^colima-readme]: [Colima README](https://github.com/abiosoft/colima/blob/main/README.md)

[^orb-arch]: [OrbStack Architecture](https://docs.orbstack.dev/architecture)

[^orb-license]: [OrbStack Licensing](https://docs.orbstack.dev/licensing)、[OrbStack Pricing](https://orbstack.dev/pricing)。団体に属さない個人でも、OrbStack を使う仕事で年 10,000 USD を超える収入があれば有償になる。

[^orb-release]: [OrbStack Release notes](https://docs.orbstack.dev/release-notes)

[^rosetta-kernel]: [Rosetta Linux fails with recent kernels >= 6.11](https://developer.apple.com/forums/thread/769162)

[^lima-balloon]: [vz: automatically return unused guest memory to the host (lima-vm/lima#6057)](https://github.com/lima-vm/lima/pull/6057)
