# magmid-tree-dependency.md — サーバ側 monorepo のディレクトリツリーと依存

> 効力は iron-law.md に次ぐ。パターン細則は code-style.md を参照。
> ツリーは汎用テンプレート: プレースホルダ 0/1 は「異なる」ことの例示にすぎない。business プレースホルダ(app0-business0 / app0-business1)は完全展開し、同構の app 級兄弟(fast-app1 / func-app1)は1行+コメントで示す(注釈は 0 番の初出に集約し、兄弟側では省く)。
> 書式は code-style §14 に従う: 1行1ノード(並列併記なし)、注釈はノードと同じ行に全量(折り返しなし)。
> 方向(import・注入・実行時)の正典は code-style §3.1–3.4。

---

## 1. ディレクトリツリー

```text
magmid/                                          # サーバ側 monorepo(npm workspaces / ESM)
├── apps/                                        # マイクロサービス群(workspace: apps/*)
│   ├── fast-app0/
│   │   ├── src/
│   │   │   ├── ioc/                             # 合成ルート。層間 import の唯一の合法地(L4)
│   │   │   │   ├── index.js                     # コンテナ構築(PROXY)+ @fastify/awilix(disposeOnClose)+ 横断登録: logger / config(env 値を束ねる具名ファクトリ)/ corsConfig / pgsql・redis 接続ファクトリ(disposer 携行)→ 各登録器を順次呼出
│   │   │   │   ├── app0-business0/
│   │   │   │   │   └── index.js                 # 業務別登録器: regStrict で本 business の svc / redis / pgsql capability・sse hub 件等を列挙(dir + index.js 形は将来 {<dir>,<file>} を並置する拡張用 — code-style §4.3)
│   │   │   │   └── app0-business1/
│   │   │   │       └── index.js
│   │   │   ├── app/                             # ══ 入口層(thin・業務ゼロ。cradle 経由で svc を呼ぶ — code-style §3.3)══
│   │   │   │   ├── app0-business0/
│   │   │   │   │   ├── restful/
│   │   │   │   │   │   └── index.js             # ルート定義(fastify プラグイン)。URL prefix = /app0-business0(dirNameRoutePrefix が protocol 名を除外 — code-style §7)
│   │   │   │   │   ├── graphql/
│   │   │   │   │   │   └── index.js             # 本 business の typeDefs + 薄い resolver を collector へ登録(code-style §7)。resolver は context の cradle で svc を呼ぶだけ
│   │   │   │   │   ├── socket/
│   │   │   │   │   │   ├── index.js             # namespace /app0-business0 の受理を fastify.io に登録(イベント → cradle 経由で svc)
│   │   │   │   │   │   └── _sender/
│   │   │   │   │   │       └── index.js         # サーバから能動送信が要る business のみ(消費者は svc — P2 の svc ⇒ notifyRenderer と同型)
│   │   │   │   │   └── sse/
│   │   │   │   │       ├── index.js             # SSE 配信 route: GET /app0-business0/sse の購読受理・hub 登録(切断検知で削除)・Last-Event-ID 再送(@fastify/sse — code-style §7。申告メタは購読ヘッダ — code-style §6)
│   │   │   │   │       └── _sender/
│   │   │   │   │           └── index.js         # P1 sse hub ファクトリ二点: app0Business0SsePeers / app0Business0SseEmit(clientId 宛先 or null = 全員配信。消費者は svc と mcps tool。非ルート接頭辞で autoload 対象外)
│   │   │   │   └── app0-business1/
│   │   │   │       ├── restful/
│   │   │   │       │   └── index.js
│   │   │   │       ├── graphql/
│   │   │   │       │   └── index.js
│   │   │   │       ├── socket/
│   │   │   │       │   ├── index.js
│   │   │   │       │   └── _sender/
│   │   │   │       │       └── index.js         # 設置は任意 — 能動送信を持つ business のみ
│   │   │   │       └── sse/                     # 設置は任意 — サーバ→端末配信を持つ business のみ(code-style §7)
│   │   │   │           ├── index.js
│   │   │   │           └── _sender/
│   │   │   │               └── index.js
│   │   │   ├── svc/                             # ══ 業務層(プロトコル非依存)。cache-aside の決定はこの層のみ ══
│   │   │   │   ├── app0-business0/
│   │   │   │   │   └── index.js                 # 本 business の capability 具名ファクトリ群(一能力一ファクトリ。肥大時は同 dir に能力ファイルを分割 — L7-S)
│   │   │   │   └── app0-business1/
│   │   │   │       └── index.js
│   │   │   ├── redis/                           # ══ キャッシュのダム層: get / set(TTL) / del のみ ══
│   │   │   │   ├── app0-business0/
│   │   │   │   │   └── index.js                 # svc と capability 1:1。ファクトリに redis 接続を注入
│   │   │   │   └── app0-business1/
│   │   │   │       └── index.js
│   │   │   ├── pgsql/                           # ══ 永続のダム層(データの真実源): SQL のみ ══
│   │   │   │   ├── app0-business0/
│   │   │   │   │   └── index.js                 # svc と capability 1:1。ファクトリに pgsql 接続を注入。schema = app0_business0(code-style §2 導出)
│   │   │   │   └── app0-business1/
│   │   │   │       └── index.js
│   │   │   ├── mcps/                            # ══ MCP 入口層。MCP クライアントが MCP プロトコル経由でのみ起動(層 import ゼロ・純 cradle 消費者、L8。自治: 他マイクロサービスへ跨がない)══
│   │   │   │   ├── index.js                     # 1 fast-app = 1 MCP Server = 単一端点 /mcp: McpServer 生成 + StreamableHTTPServerTransport の POST/GET/DELETE route + sessionId → transport レジストリ + tools/ の自動スキャン(L7-O)を自己完結(公式 SDK 直統合 — code-style §7)。tool を (args) => handler(args, diContainer.cradle) で束縛
│   │   │   │   └── tools/                       # tool 束ファイル: 1 business = 1 ファイル、tool 定義 { name, schema, handler } を具名 export で複数内蔵(P4)。tool 名は business 名プレフィックスで fast-app 内一意(code-style §2)
│   │   │   │       ├── app0-business0.js
│   │   │   │       └── app0-business1.js
│   │   │   ├── plugins/                         # プロトコル装配件(redis / pgsql の装配プラグインは不要 — データ基盤登記と code-style §7)
│   │   │   │   ├── socket.js                    # 単一 Socket.IO Server の生成: fastify.server に接続し io に decorate。corsConfig 既定注入(上書き可)・preClose / onClose で停止。fastify-socket.io 同型・依存不採用の経緯と inline 回避の理由は code-style §7
│   │   │   │   └── graphql.js                   # schema collector の decorate + /graphql 端点組立の具名 export(register.js が autoload 後に呼ぶ)。公式 fastify プラグイン不存在のため手動統合レシピの駐地 — code-style §7
│   │   │   ├── hooks/                           # fastify 共通フック関数の駐地(onRequest / preHandler 等の再利用フック。app のルート定義・plugins が装着する入口側素材 — code-style §7)
│   │   │   ├── constants/                       # 横断件(全層直 import 可、L5 豁免②)
│   │   │   ├── helpers/                         # 横断件(純関数)
│   │   │   ├── error/                           # 横断件(エラー定義)
│   │   │   ├── logger/                          # tslog ラッパファクトリ(ioc 登録。コンテナ文脈が無い場面はローカルインスタンスを直接構築)
│   │   │   ├── types/                           # JSDoc typedef(配下は常に .doc.js 接尾辞 — code-style §2)。cradle.doc.js = 注入キー契約(L7-D)
│   │   │   ├── register.js                      # 装配順: ioc → @fastify/cors → @fastify/sse → plugins → autoload(app。dirNameRoutePrefix で protocol 名除外)→ graphql 端点組立 → mcps/index(L6 順序)
│   │   │   └── server.js                        # 起動入口: dotenv → register → listen
│   │   ├── docs/                                # 本マイクロサービスの設計文書
│   │   ├── scripts/                             # seed.js: @faker-js/faker で prev DB へ投入・更新・清掃(business 別 schema — code-style §7 DB 設計。ioc の接続ファクトリを直 import して接続し、fastify は起動しない)
│   │   ├── .env                                 # dotenv が読む
│   │   ├── .gitignore
│   │   ├── babel.config.cjs                     # Jest 専用(バンドラなし)。api.env('test') 分岐
│   │   ├── jest.config.js                       # 単体 + 端点テスト(inject + socket.io-client + eventsource-client + MCP SDK Client — code-style §10)
│   │   ├── playwright.config.js                 # E2E(断線再接続ユースケース含む、登記リスク⑤)
│   │   ├── jsconfig.json                        # JSDoc / path 設定
│   │   ├── package.json                         # name: @magmid/fast-app0 / type: module
│   │   └── README.md
│   └── fast-app1/                               # fast-app0 と同構(app1-business* — プレフィックスのみ app1-、L9)
├── shared/                                      # マイクロサービス横断の能力パッケージ(workspace: shared/*)
│   ├── func-app0/                               # 1パッケージ1能力。環境非依存。パッケージ内はコンテナ禁止・cradle 禁止(L4)
│   │   ├── src/
│   │   │   ├── index.js                         # 公開 API: 純関数と純ファクトリ。依存は消費側注入
│   │   │   ├── svc.js                           # 能力ロジック(純)
│   │   │   ├── regStrict.js                     # 登録ヘルパ(code-style §4.1。両リポジトリ同一実装の複製。リポジトリ内で唯一この1枚 — L4 明示豁免)
│   │   │   ├── redis.js                         # キャッシュ能力の純ファクトリ(接続は消費側注入)
│   │   │   ├── pgsql.js                         # データ能力の純ファクトリ(接続は消費側注入)
│   │   │   ├── mcps/                            # MCP tool 素モジュール(handler(args, cradle) 形。消費側 fast-app が mcps/tools/ に再 export して採用 — P4)
│   │   │   ├── hooks/                           # fastify フック素材(環境非依存の入口側素材 — code-style §7)
│   │   │   ├── constants/
│   │   │   ├── helpers/
│   │   │   ├── error/
│   │   │   ├── logger/
│   │   │   └── types/
│   │   ├── package.json                         # name: @magmid/func-app0(ソース直配布。事前ビルドなし)
│   │   ├── jest.config.js
│   │   ├── jsconfig.json
│   │   └── README.md
│   └── func-app1/                               # func-app0 と同構
├── docs/                                        # リポジトリ全体の文書(正本は magdocs リポジトリ — iron-law / code-style / 本文書はそこから参照)
├── scripts/                                     # リポジトリ全体のスクリプト(CI 断言 npm ls fastify など)
├── compose.yaml                                 # ローカル依存(pg / redis)の起動
├── eslint.config.js                             # ESLint v9 flat config 1枚集約(規則全量は code-style §11: 四点セット + eslint-plugin-security + 境界執行)
├── .env
├── .gitignore
├── .prettierrc.json
├── .prettierignore
├── CLAUDE.md                                    # iron-law.md / code-style.md を指す入口
├── LICENSE
├── README.md
├── package-lock.json
└── package.json                                 # workspaces: ["apps/*","shared/*"] / type: module / private: true / devDependencies に lint・format・型検査を集約
```

> データ基盤(正規登記): PostgreSQL は GCP Cloud SQL for PostgreSQL / Aliyun RDS PostgreSQL、キャッシュは GCP Memorystore for Valkey / Aliyun Tair を使用する。いずれも単一インスタンス構成であり、クラスタは使わない。Valkey / Tair は Redis プロトコル互換のため node-redis(単一ノードモード)で、Cloud SQL / RDS は標準 PostgreSQL プロトコルのため postgres.js で、そのまま接続できる。接続は ioc の接続ファクトリ + disposer で完結するため、plugins/redis.js・plugins/pgsql.js は不要である(code-style §7)。DB は同一の単一インスタンス内に prev / prod の2データベースを置く(prev = 検証・seed の投入先 — code-style §7 DB 設計)。

## 2. 依存一覧

> バージョン方針: 文書はバージョンを固定しない(package-lock.json が正)。下表の「実証」列は 2026-07 確定時に tarball 級で確認した時点バージョンであり、追跡用にすぎない。

### fast-app*(dependencies。Docker `npm ci --omit=dev` で残る)

| パッケージ | 用途 | 実証 |
|---|---|---|
| fastify | マイクロサービス本体 | 5.10.0 |
| @fastify/autoload | app/ のルート走査(実行時のディレクトリ走査。dirNameRoutePrefix で protocol 名を prefix から除外 — code-style §7。イメージはソース構造を保つこと) | — |
| @fastify/cors | restful / graphql / sse / mcp の全 fastify ルートの CORS(Mcp-Session-Id の expose 含む — code-style §7 CORS 項) | 11.3.0 |
| @fastify/sse | 業務別 SSE 配信: GET /<business名>/sse の購読受理(heartbeat・Last-Event-ID replay — code-style §7 sse 項) | 0.5.0 |
| @fastify/awilix | diContainer 装配。disposeOnClose で自動解放 | 8.2.0 |
| awilix | IoC コンテナ(PROXY。loadModules / listModules は使わない) | 13.0.5 |
| fastify-plugin | 自製 plugins のラッパ | — |
| @modelcontextprotocol/sdk | MCP Server(公式 SDK 直統合: McpServer + StreamableHTTPServerTransport。1 fast-app = 1 MCP Server・単一端点 /mcp — code-style §7。fastify-mcp は廃止 — code-style 付録A③) | 1.29.0 |
| graphql / graphql-yoga / @graphql-tools/merge | GraphQL 端点(1 fast-app = 1 端点 /graphql。business の schema 片を merge — code-style §7) | — |
| socket.io | 1 fast-app = 1 Server(plugins/socket.js が生成し io に decorate — code-style §7) | — |
| postgres | postgres.js ドライバ(pg ではない。公式 @fastify/postgres は pg 束縛のため不適用) | — |
| redis | node-redis ドライバ(ioredis ではない。公式 @fastify/redis は ioredis 束縛のため不適用) | — |
| dotenv | 環境変数(既裁) | — |
| tslog | 三端統一ログ v5(pino 不採用の既裁) | — |
| @magmid/func-app* | shared 能力パッケージ(workspace。ソース直配布) | — |

### fast-app*(devDependencies)

| パッケージ | 用途 | 実証 |
|---|---|---|
| jest / babel-jest / @babel/core / @babel/preset-env | 単体テストと変換(babel は単一ファイル — code-style §10) | — |
| @playwright/test | E2E(断線再接続ユースケース含む) | — |
| socket.io-client | socket 端点テストのドライバ | — |
| eventsource-client | sse 端点テストのドライバ | — |
| @faker-js/faker | seed(prev DB への fake データ投入 — code-style §10) | — |

### リポジトリ根(devDependencies。集約)

| パッケージ | 用途 | 実証 |
|---|---|---|
| eslint / @eslint/js | Lint 本体(v9 flat config — code-style §11) | — |
| prettier / eslint-config-prettier | フォーマット(検査は独立の prettier --check) | — |
| eslint-plugin-security | 全 src への範囲適用(code-style §11) | — |
| typescript | tsc 型検査のみ(emit しない — code-style §1) | — |

## 3. 配備メモ

- 双クラウド構成: GCP(Cloud Run + Cloud SQL for PostgreSQL + Memorystore for Valkey)/ Aliyun(SAE + RDS PostgreSQL + Tair)。DB・キャッシュはいずれも単一インスタンス(非クラスタ — データ基盤登記)。Docker 多段構築 + `npm ci --omit=dev`(workspace 感知の剪定。shared パッケージも同梱)。
- イメージはソースのディレクトリ構造を保持し、単一ファイルへの bundle はしない(@fastify/autoload と mcps の自動スキャンが実行時のディレクトリ走査に依存)。
- WS / SSE / MCP ストリームの時限対策は code-style 付録A-⑤(同ランタイム再接続 + 同 ID 置換 + Last-Event-ID 再開。基盤側は Cloud Run `--timeout=3600` + min-instances ≥ 1、SAE は ALB の request / idle timeout 引き上げ。heartbeat は ingress の idle 上限未満)。
- CI: `npm ls fastify` の単一インスタンス断言(iron-law レッドライン信号)。
