# magmid-tree-dependency.md — サーバ側 monorepo のディレクトリツリーと依存

> 効力は iron-law.md に次ぐ。パターン細則は code-style.md を参照。
> ツリーは汎用テンプレート: プレースホルダ 0/1 は「異なる」ことの例示にすぎず、同構のサブツリーは「同構」と標注して省略し、逐一展開しない。
> 方向(import・注入・実行時)の正典は code-style §3.1–3.4。
> ツリー内のドット全限定名(`fast-app0.domain0.business0.capability0.js`)は capability を区別するための説明表記であり、実開発のファイル名は capability 名のみでよい(code-style §2)。

---

## 1. ディレクトリツリー

```text
magmid/                                          # サーバ側 monorepo(npm workspaces / ESM)
├── apps/                                        # マイクロサービス群(workspace: apps/*)
│   ├── fast-app0/
│   │   ├── src/
│   │   │   ├── ioc/                             # 合成ルート。層間 import の唯一の合法地(L4)
│   │   │   │   ├── index.js                     #   コンテナ構築(PROXY)+ @fastify/awilix(disposeOnClose)
│   │   │   │   │                                #   + 横断登録: logger / config / corsConfig /
│   │   │   │   │                                #     pgsql・redis 接続ファクトリ(disposer 携行)
│   │   │   │   │                                #   → 各業務登録器を順次呼出
│   │   │   │   ├── domain0/
│   │   │   │   │   ├── business0.js             #   業務別登録器: regStrict で本 business の
│   │   │   │   │   │                            #     svc / redis / pgsql capability・_sender ファクトリ群を列挙
│   │   │   │   │   └── business1.js             #   同構
│   │   │   │   └── domain1/                     #   同構
│   │   │   ├── app/                             # ══ 入口層(thin・業務ゼロ・cradle 経由で svc を呼ぶのみ)══
│   │   │   │   ├── restful/                     #   autoload。パスがそのまま URL、プレフィックス /restful
│   │   │   │   │   ├── domain0/
│   │   │   │   │   │   ├── business0/
│   │   │   │   │   │   │   ├── fast-app0.domain0.business0.capability0.js   # capability ファイルが自身のルート定義を持つ
│   │   │   │   │   │   │   └── fast-app0.domain0.business0.capability1.js
│   │   │   │   │   │   └── business1/           #   同構
│   │   │   │   │   └── domain1/                 #   同構
│   │   │   │   ├── graphql/                     #   business ごとに1端点
│   │   │   │   │   └── domain0/business0/
│   │   │   │   │       ├── index.js             #     yoga 組立 → /graphql/<d>/<b>。
│   │   │   │   │       │                        #     diContainer.cradle を yoga context に注入
│   │   │   │   │       └── _schema/             #     autoload 無視。typeDefs + 薄い resolver の同居ファイル、
│   │   │   │   │                                #     resolver は context から cradle を取り svc を呼ぶだけ。
│   │   │   │   │                                #     subscriptions は一律 socket.io へ切替
│   │   │   │   └── socket/                      #   business ごとに1 Server(独立 path)= 1 物理接続
│   │   │   │       ├── mcps/
│   │   │   │       │   └── connector/           #   制御チャネル = 普通の business(P6、非特殊化)
│   │   │   │       │       ├── index.js         #     fastify.io.create + 接続受理。
│   │   │   │       │       │                    #     peers 登録は cradle 経由。auth payload に deviceId + meta
│   │   │   │       │       ├── _sender.js       #     P1 sender ファクトリ群(peers / emit / request)。
│   │   │   │       │       │                    #     ioc の登録器のみが import する
│   │   │   │       │       └── _namespace/      #     namespace ファイル(論理識別子。同一物理接続の多重化)
│   │   │   │       └── domain0/business0/       #   一般 business も同型(index.js + _namespace/)。
│   │   │   │                                    #     サーバから能動送信が要る時のみ _sender.js を設ける
│   │   │   │                                    #     (その消費者は svc — P2 の svc ⇒ notifyRenderer と同型)
│   │   │   ├── svc/                             # ══ 業務層。cache-aside の決定はこの層のみ ══
│   │   │   │   ├── restful/                     #   app と同構: 端点 → domain → business → capability
│   │   │   │   │   └── domain0/business0/
│   │   │   │   │       ├── fast-app0.domain0.business0.capability0.js   # 具名ファクトリ。同名の redis / pgsql 能力を注入
│   │   │   │   │       └── fast-app0.domain0.business0.capability1.js
│   │   │   │   ├── graphql/                     #   同構(三端点は異なる能力を担う。重複実装ではない)
│   │   │   │   └── socket/                      #   同構
│   │   │   ├── redis/                           # ══ キャッシュのダム層: get / set(TTL) / del のみ ══
│   │   │   │                                    #   ツリー形状は svc と同構、capability 1:1。ファクトリに redis 接続を注入
│   │   │   ├── pgsql/                           # ══ 永続のダム層(データの真実源): SQL のみ ══
│   │   │   │                                    #   ツリー形状は svc と同構、capability 1:1。ファクトリに pgsql 接続を注入
│   │   │   ├── mcps/                            # ══ MCP 入口(旧 extension/)。LLM が MCP プロトコル経由でのみ起動 ══
│   │   │   │   │                                #   層 import ゼロ(純 cradle 消費者、L8)。
│   │   │   │   │                                #   自治: 絶対に他マイクロサービスへ跨がない。app/socket は本ディレクトリを永遠に呼ばない
│   │   │   │   ├── index.js                     #   総装配: readdir で servers/* を自動スキャン(L7-O)
│   │   │   │   │                                #   → fastify-mcp を搭載。tool を
│   │   │   │   │                                #     (args) => handler(args, diContainer.cradle) で束縛
│   │   │   │   └── servers/
│   │   │   │       └── server0/                 #   1 MCP Server 1 ディレクトリ(複数可)
│   │   │   │           ├── index.js             #     本 Server の定義 + tools の自動スキャン集約
│   │   │   │           └── tools/               #     素モジュール { name, schema, handler(args, cradle) }(P4)
│   │   │   ├── plugins/                         # プロトコル装配件(pgsql / redis プラグインは廃止済み。接続は ioc に定住)
│   │   │   │   ├── socket.js                    #   自製 Socket.IO registry(create-only。
│   │   │   │   │                                #     name / path の一意性検査。preClose / onClose で一括停止。
│   │   │   │   │                                #     corsConfig を各 Server の既定に注入、業務で上書き可)
│   │   │   │   └── graphql.js                   #   yoga 共通装配件
│   │   │   ├── constants/                       # 横断件(全層直 import 可、L5 豁免②)
│   │   │   ├── helpers/                         # 横断件(純関数)
│   │   │   ├── error/                           # 横断件(エラー定義)
│   │   │   ├── logger/                          # tslog ラッパファクトリ(ioc 登録。コンテナ文脈が無い場面はローカルインスタンスを直接構築)
│   │   │   ├── types/                           # JSDoc typedef。cradle.js = 注入キー契約(L7-D)
│   │   │   ├── register.js                      # 装配順: ioc → @fastify/cors → plugins
│   │   │   │                                    #   → autoload(app)→ mcps/index(L6 順序)
│   │   │   └── server.js                        # 起動入口: dotenv → register → listen
│   │   ├── docs/                                # 本マイクロサービスの設計文書
│   │   ├── scripts/                             #   seed.js: @faker-js/faker で seed schema へ投入・更新・清掃
│   │   │                                        #   (schema の namespace は fast-app 名で命名。
│   │   │                                        #    ioc の接続ファクトリを直 import して接続し、fastify は起動しない)
│   │   ├── .env                                 # dotenv が読む
│   │   ├── .gitignore
│   │   ├── babel.config.cjs                     # Jest 専用(バンドラなし)。api.env('test') 分岐
│   │   ├── jest.config.js                       # 単体 + 端点テスト(inject + socket.io-client)
│   │   ├── playwright.config.js                 # E2E(断線再接続ユースケース含む、登記リスク⑤)
│   │   ├── jsconfig.json                        # JSDoc / path 設定
│   │   ├── package.json                         # name: @magmid/fast-app0 / type: module
│   │   └── README.md
│   └── fast-app1/                               # 同構
├── shared/                                      # マイクロサービス横断の能力パッケージ(workspace: shared/*)
│   ├── func-app0/                               # 1パッケージ1能力。環境非依存。パッケージ内はコンテナ禁止・cradle 禁止(L4)
│   │   ├── src/
│   │   │   ├── index.js                         #   公開 API: 純関数と純ファクトリ。依存は消費側注入
│   │   │   ├── svc.js                           #   能力ロジック(純)
│   │   │   ├── redis.js                         #   キャッシュ能力の純ファクトリ(接続は消費側注入)
│   │   │   ├── pgsql.js                         #   データ能力の純ファクトリ(接続は消費側注入)
│   │   │   ├── mcps/                            #   MCP tool 素モジュール(handler(args, cradle) 形。
│   │   │   │                                    #     消費側マイクロサービスの mcps 装配が採用する)
│   │   │   └── constants/ helpers/ error/ logger/ types/
│   │   ├── package.json                         #   name: @magmid/func-app0(ソース直配布。事前ビルドなし)
│   │   ├── jest.config.js / jsconfig.json / README.md
│   └── func-app1/                               # 同構
├── docs/                                        # リポジトリ全体の文書(iron-law / code-style / 本文書)
├── scripts/                                     # リポジトリ全体のスクリプト(CI 断言 npm ls fastify など)
├── compose.yaml                                 # ローカル依存(pg / redis)の起動
├── eslint.config.js                             # flat config 1枚集約: 四点セット
│                                                #   + eslint-plugin-security(全 src)
│                                                #   + 境界執行(L4 層間 import は ioc のみ)
├── .env / .gitignore / .prettierrc.json / .prettierignore
├── CLAUDE.md                                    # iron-law.md / code-style.md を指す入口
├── LICENSE / README.md
├── package-lock.json
└── package.json                                 # workspaces: ["apps/*","shared/*"] /
                                                 #   type: module / private: true /
                                                 #   devDependencies に lint・format・型検査を集約
```

## 2. 依存一覧

> バージョン方針: 文書はバージョンを固定しない(package-lock.json が正)。下表の「実証」列は 2026-07 確定時に tarball 級で確認した時点バージョンであり、追跡用にすぎない。

### fast-app*(dependencies。Docker `npm ci --omit=dev` で残る)

| パッケージ | 用途 | 実証 |
|---|---|---|
| fastify | マイクロサービス本体 | 5.10.0 |
| @fastify/autoload | app/ のルート走査(実行時のディレクトリ走査。イメージはソース構造を保つこと) | — |
| @fastify/cors | restful / graphql / mcp の全 fastify ルートの CORS(F3) | 11.3.0 |
| @fastify/awilix | diContainer 装配。disposeOnClose で自動解放 | 8.2.0 |
| awilix | IoC コンテナ(PROXY。loadModules / listModules は使わない) | 13.0.5 |
| fastify-plugin | 自製 plugins のラッパ | — |
| fastify-mcp | MCP Server(公式 @modelcontextprotocol/sdk ベース。パッケージング欠陥は登記リスク③) | 3.0.0 |
| graphql / graphql-yoga / @graphql-tools/merge | GraphQL 端点(domain-per-file の統合) | — |
| socket.io | business ごとに1 Server(plugins/socket.js registry の管轄) | — |
| postgres | postgres.js ドライバ(pg ではない。公式 @fastify/postgres は pg 束縛のため不適用) | — |
| redis | node-redis ドライバ(ioredis ではない。公式 @fastify/redis は ioredis 束縛のため不適用) | — |
| dotenv | 環境変数(既裁) | — |
| tslog | 三端統一ログ v5(pino 不採用の既裁) | — |
| @magmid/func-app* | shared 能力パッケージ(workspace。ソース直配布) | — |

### fast-app*(devDependencies)

jest / babel-jest / @babel/core / @babel/preset-env(Jest 変換。babel は単一ファイル)、@playwright/test、socket.io-client(端点テストのドライバ)、@faker-js/faker(seed)。

### リポジトリ根(devDependencies。集約)

eslint / @eslint/js / prettier / eslint-config-prettier / eslint-plugin-security / typescript(tsc は型検査のみ)。

## 3. 配備メモ

- GCP Cloud Run + Aliyun SAE の双クラウド。Docker 多段構築 + `npm ci --omit=dev`(workspace 感知の剪定。shared パッケージも同梱)。
- イメージはソースのディレクトリ構造を保持し、単一ファイルへの bundle はしない(@fastify/autoload と mcps の自動スキャンが実行時のディレクトリ走査に依存)。
- WS 時限対策は code-style 付録A-⑤(同ランタイム再接続 + 同 ID 置換。設計層で免疫)。
- CI: `npm ls fastify` の単一インスタンス断言(iron-law レッドライン信号)。
