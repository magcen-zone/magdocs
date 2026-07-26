# code-style.md — magmid / magdev 共通コーディング規約

> 効力は iron-law.md に次ぐ。本書は鉄律の実装細則と定型パターン集である。
> ディレクトリ構造と依存一覧は magmid-tree-dependency.md / magdev-tree-dependency.md を参照。

---

## 1. 言語・モジュール・ファイル

- 全リポジトリ JS + JSDoc。TypeScript は使わない(tsc は型検査のみ)。jsconfig.json は workspace ごとに1枚。
- ESM 基準: 両リポジトリの全 package.json は `"type": "module"`。ツールチェーンと衝突する場合はファイル単位で `.cjs` へ降格 / `.mjs` へ昇格(逃し弁。設定ファイル限定)。
- ページ / コンポーネントは一律 `.jsx`、その他のソースは `.js`、設定ファイルは必要に応じて `.mjs` / `.cjs`。
- YAML 設定は `.yml` / `.yaml` 拡張子を保持し、中身は JSON 構文で書く。
- 文書・コンテンツのレンダリング: 純 Markdown + Mermaid(react-markdown)。MDX は使わない。

## 2. 命名とプレースホルダ

- プレースホルダは 0 始まり: fast-app0 / app0-business0 / main-business0 / capability0。序数は「異なる」ことの例示にすぎず、別サブツリーの同番号は同一インスタンスを意味しない。
- 階層語彙: business(業務)> capability(能力単位)。命名は二座標系(iron-law L9): **サーバ座標** = `<app>-<business>`(magmid の各層、magdev の gateway)/ **端末座標** = `<runtime>-<business>`(magdev の svc・ioc 業務。runtime = main / window0 / window1 / expo は固定)。
- サーバ business 名からの機械的導出(一意性は L9 が保証):
  - restful URL prefix = `/<business名>`(例 `/app0-business0`);
  - socket namespace = `/<business名>`(例 `/app0-business0`);
  - SSE 配信 route = `GET /<business名>/sse`(restful と同じ prefix + 固定パス sse。例 `GET /app0-business0/sse`);
  - PostgreSQL schema 名 = business 名の `-` → `_` 置換(例 `app0_business0`。SQL 識別子はハイフンを含められないため);
  - graphql 型名・ルートフィールドのプレフィックス = business 名の PascalCase / camelCase 化(例 `App0Business0…`);
  - MCP tool 名 = `<business名>-<能力名>`(例 `app0-business0-capability0`)。tool のファイルは 1 business = 1 束ファイルで、ファイル名 = `<business名>.js`(例 `app0-business0.js` — P4)。
- cradle キー = ファクトリ関数名(iron-law L1)であり、座標からの機械導出に従う(`_sender/` 等の装置ディレクトリは座標に含めない):
  - サーバ層キー = 層 + business 名 camelCase + 能力名(例 `svcApp0Business0Capability0`);
  - 端末層キー = 層 + 端末 business 名 camelCase + 能力名(例 `svcMainBusiness0Capability0`。store 件は `storeWindow0Business0` / `storeExpoBusiness0` — store 層は renderer / expo のみで、main の storage は業務細分を持たない deviceId 駐地);
  - SSE 件のキー(magmid)= サーバ座標 camelCase + 件名 — `app0Business0SsePeers`(購読保持件: `Map<clientId, { send, meta }>`。meta = §6 の申告メタ)/ `app0Business0SseEmit`(送出葉: 宛先 clientId または null = 全員配信。SSE は一方向で ack を持たない — 要求応答が要る対話は業務 socket の emitWithAck か MCP を使う)。socket 能動送信の葉は `app0Business0SocketEmit`(設置は能動送信 business のみ);
  - gateway business 件のキー(magdev)も同式(サーバ座標 + 件名 / 能力名)— `app0Business0Capability0`(restful / graphql 呼出能力)/ `app0Business0Connect`(接続確立能力: socket namespace + sse 購読 — svc.connect が消費)/ `app0Business0Conn`(conn 保持件 — P5)/ `app0Business0McpCall`(MCP tool 呼出能力 — 消費 business のみ設置)。端末→サーバの能動送信を包む sender 葉は `app0Business0Emit`。受信 handlers 表 `app0Business0Handlers` もサーバ座標キーだが、定義駐地は svc(合成時のみ ioc — P3)であり gateway / bridge は消費者。
- 本書のコード例は読みやすさのため簡略キー(`svcTaskApply`・`commandHandlers` 等)を使うことがある — 実開発のキーは上の導出式に従う。capability キーの解決値は呼出可能な関数である(能力束オブジェクトは登録しない)。
- 非ルートプレフィックス: `-` と `_` で始まるファイル / ディレクトリはルート走査機構に無視される(autoload `ignorePattern: /(^|[/\\])[-_]/`、TanStack `routeFileIgnorePrefix: '-'`、Expo Router は `_` が公式慣例)。
- types/ 配下のファイルは常に `.doc.js` 接尾辞(例: `cradle.doc.js`)。JSDoc 専用の型モジュールである標識であり、実行時コードを含まない。

## 3. 分層総綱(四端同構)と方向の正典

```text
fastify:        app(restful/graphql/socket/sse)・mcps → svc → redis / pgsql
elec main:      ipc                              → svc → storage / gateway
elec renderer:  app・bridge                      → svc → store / gateway
expo:           app                              → svc → store / gateway
```

- 入口層は複数可・相互に対等・thin・業務ゼロ。ダム層(dumb layer)は対等・互いを呼ばない・純に保つ。
- gateway の二役注記: 純伝送 + 表引き振り分け(P3)。業務ゼロで「ダム層」性質は不変。
- 層間の接続は一律コンテナ経由(iron-law L4)。上図の矢印は **G2(注入依存)の骨格** — 入口が svc を、svc がダム層を消費する方向 — であり、import 方向でも実行時の時系列でもない(import は ioc に収斂済み)。プッシュ・永続化は固定の注入葉の上を逆向きに走る。完全な表は §3.1–3.4。
- 呼称: 上図の4行を「四端」、§3.1 の R1–R6 を「六端(六ランタイム)」、fastify / electron / expo の三系を「三端」と呼ぶ。

### 3.1 方向の三グラフ(定義と不変則)

「矢印」は次の三グラフに分離して読む:

- **G1 静的 import グラフ**: 誰が誰を import してよいか。
- **G2 注入依存グラフ**: cradle 経由で誰が誰の能力を消費してよいか。
- **G3 実行時フロー**: 装配・要求・プッシュ・永続化・MCP 呼出・接続確立の実際の連鎖。

不変則3条:

1. G1 は ioc に収斂する。層→層、層→ioc の import は存在しない(iron-law L4)。
2. G2 の単向・無環の判定粒度は capability(resolver)であり、ディレクトリ(層)粒度ではない(iron-law L3)。層粒度で逆行に見える矢は公認の「注入葉の実行」。環は `AwilixResolutionError` として顕在化する(レッドライン)。
3. 冒頭の4行図は **G2 の骨格(消費方向)**である。G3 の実行時フローのうち要求系はこの向きに沿い、プッシュ系・永続化系は逆向きに走る(§3.4)。

ランタイム索引(iron-law L6 対応。以下 R1–R6 で参照):

| ID | ランタイム | コンテナ | 入口ファイル |
|---|---|---|---|
| R1 | fastify プロセス(fast-appN) | 1 fast-app に1 | server.js → register.js |
| R2 | elec main | main に1 | src/main/index.js |
| R3 | elec renderer(デスクトップ) | 窓ごとに1(デスクトップ構成 = main + window0 + window1 の計3) | renderer/windowN/index.jsx |
| R4 | elec web CSR | ブラウザタブごとに1 | 同上(bridge は .web バリアント) |
| R5 | expo native | アプリ全体で1(単一 Hermes ランタイム) | app/_layout.jsx(マウント前に ioc 装配) |
| R6 | expo web | タブごとに1 | 同上(bridge は .web バリアント) |

### 3.2 G1 静的 import グラフ

辺は3種: 実 import(→)/ 規約ロード(⇢ ローダが拾う。import 矢なし)/ JSDoc 型参照(⇒t types/ のみ。実行時に消える)。

```text
六ランタイム共通形:
  入口ファイル → ioc/index.js → ioc/<business>/index.js → 各層の具名ファクトリファイル
  全ファイル → 横断件(constants / helpers / error / types)+ 同層内部。logger は cradle 消費が原則(直構築はコンテナ外文脈のみ — iron-law L4)
  全ファクトリ ⇒t types/cradle.doc.js(契約参照。iron-law L7-D)
  接続 adapter ファクトリ(ioc/index.js 定義)→ 自分のドライバ(postgres.js / node-redis)。駐地件も自分のドライバを直 import する: storage/ → electron-store、store/ → zustand、gateway 件 → socket.io-client / eventsource-client / @modelcontextprotocol/sdk の client サブパス(§8)(adapter imports its driver — iron-law L4)
  純能力 shared パッケージ(func-*)← どの層からも直 import 可
  入口側素材(magmid: hooks/ = fastify フック関数、magdev renderer・expo: assets / components / hooks)← 入口層と plugins から直 import 可(横断件ではない)
  規約ロード(⇢): app ルート(autoload / TanStack / Expo Router)、mcps の tools(readdir)、preload、config 類

ランタイム固有辺:
  R1: server.js → register.js → { ioc, @fastify/cors, @fastify/sse, plugins/*, autoload(app), graphql 端点組立(plugins/graphql.js の具名 export), mcps/index }。mcps/index.js は fastify インスタンスから diContainer を受けるのみ(層 import ゼロ、iron-law L8)。graphql resolver は yoga context 経由で cradle を受ける(import なし)。scripts/seed.js → ioc の接続ファクトリ(コンテナを立てない直用の特認)
  R2: main/index.js → ioc。preload は electron(ipcRenderer)のみ import(層 import ゼロ)
  R3/R4: windowN/index.jsx → { ioc, app/-history.js, renderer/hooks/ のコンテナ Provider }。bridge/*.electron.js は `window.mainapi` に触る(import ではなく global。ESLint で bridge/*.electron.js と preload に限定)
  R5/R6: _layout.jsx → ioc/index.js(マウント前に装配関数を1回呼ぶ — L4 の入口直行)

禁止辺:
  層 → 層(ioc 以外の層間 import 全部)
  層 → ioc(Service Locator 化)
  shared パッケージ内のコンテナ構築・cradle 接触(iron-law L4)
  生産コードでのプラットフォームサフィックスの明示 import(F1。iron-law L7-L)
```

### 3.3 G2 注入依存グラフ

記法: 「A ⇒ B(駐地)」= A のファクトリ / 呼出文脈が B(登録能力)を cradle 経由で消費する。★ = 4行図と逆向き・横向きに見える公認の注入葉(resolver 粒度では DAG)。

```text
R1 fastify:
  app 各入口(restful ルート / graphql resolver / socket namespace / sse 購読受理)⇒ svc 能力(cradle 全体の保持可、L5)
  app/<business>/sse/index.js(購読受理)⇒ sse 購読保持件(app0Business0SsePeers。_sender 駐地・同 business)
  mcps tool handler(args, cradle) ⇒ svc 能力・(端末波及が要る場合)sse 送出葉★・(オンライン列挙)sse 購読保持件(L8)(P4。cradle 全体を受領)
  svc ⇒ redis 能力・pgsql 能力・logger・(能動送信を持つ business の)socket sender 葉★・sse 送出葉★
  redis 能力 ⇒ redis 接続 / pgsql 能力 ⇒ pgsql 接続(ioc 定義の adapter)
  sse 送出葉 ⇒ sse 購読保持件 / plugins/socket.js(装配時)⇒ corsConfig
  禁止: svc ⇒ app / redis ⇔ pgsql(ダム層は対等)/ 誰も ⇒ mcps 層(app の各入口は mcps 層を永遠に呼ばない、L8)/ app ⇒ redis・pgsql 直消費(必ず svc 経由)

R2 elec main:
  ipc(handle / on・menu)⇒ svc(cradle 全体の保持可)
  ipc 駐地の notifyRenderer・requestRenderer ⇒ windowManager(windows 駐地)
  svc ⇒ storage 能力・gateway 呼出能力(app0Business0Capability0)・app0Business0Connect(接続確立: socket + sse 購読 — gateway 駐地)・gateway sender 葉・(消費 business のみ)app0Business0McpCall・notifyRenderer / requestRenderer★(svc は ipc を識らない、P2)
  gateway business 件(サーバ接続の所有者: socket namespace・sse 購読・必要時 MCP セッション — P6)⇒ handlers 表★(app0Business0Handlers — P3)・conn 保持件(自件 app0Business0Conn)・clientIdentity(識別件 — §6)(P5)
  gateway sender 葉 ⇒ conn 保持件 / storage 能力 ⇒ electron-store / 入口 main/index.js ⇒ windowManager(装配後)
  禁止: storage ⇔ gateway(ダム層は対等)/ renderer コンテナとの相互認識(L6)

R3 elec renderer(窓)/ R4 elec web CSR(タブ):
  app(routes / components)⇒ svc。store へは読取専用の購読のみ(L3・L5 豁免③)
  bridge 受信部(on)⇒ handlers 表★(svc 駐地)(P2 入方向 / P3)
  svc ⇒ store 書込・toMain★(bridge 駐地)(P2 ミラー。R3 のサーバ通信は一律この経路 — P6)
  R4 のみ: svc ⇒ gateway 呼出能力(app0Business0Capability0)・app0Business0Connect(接続確立: socket + sse 購読)・gateway sender 葉・(消費 business のみ)app0Business0McpCall・persister★(svc.connect の deviceId 読取 — §6)
  store(persist)⇒ persister★(bridge 駐地)(§8 永続化)
  R4 のみ: gateway business 件(サーバ接続の所有者 — P6)⇒ handlers 表★(app0Business0Handlers)・conn 保持件(自件 app0Business0Conn)・clientIdentity(識別件 — §6)/ business 件・sender 葉 ⇒ conn 保持件
  バリアント差: .electron = mainapi 経由 / .web = Web Storage・HTTP / socket / sse の同シグネチャ実装(L7-L)
  禁止: components ⇒ store 書込 / app ⇒ gateway 直消費 / store ⇔ gateway(ダム層は対等)/ R3 での gateway 消費(サーバ通信は main 経由 — P6)

R5 expo native / R6 expo web:
  app ⇒ svc。store へは読取専用の購読のみ
  svc ⇒ store 書込・gateway 呼出能力(app0Business0Capability0)・app0Business0Connect(接続確立: socket + sse 購読 — gateway 駐地)・gateway sender 葉・(消費 business のみ)app0Business0McpCall・persister★(svc.connect の deviceId 読取 — §6)
  store ⇒ persister★(bridge 駐地。.native = AsyncStorage / .web = Web Storage)
  gateway business 件(サーバ接続の所有者 — P6)⇒ handlers 表★(app0Business0Handlers)・conn 保持件(自件 app0Business0Conn)・clientIdentity(識別件 — §6)/ business 件・sender 葉 ⇒ conn 保持件
  注: expo の bridge に入口役はない(受信は gateway。bridge は葉の定義処のみ)
  禁止: components ⇒ store 書込 / app ⇒ gateway 直消費 / store ⇔ gateway(R3/R4 と同じ)

無環の実例(P5): gateway.app0-business0(受信)⇒ handlers ⇒ svcTask ⇒ sender ⇒ conn — 層粒度では gateway ↔ svc の往復に見えるが、resolver 粒度では DAG。
```

### 3.4 G3 実行時の代表連鎖

```text
装配系(1回きり、iron-law L6 順序):
  R1: dotenv → ioc 全量登録 → cors → sse → plugins → autoload(app)→ graphql 端点組立 → mcps/index → listen()
  R2: app.whenReady → ioc → WindowManager(createWindowN、preload 指定)
  R3/R4: ioc → コンテナ Provider を最外殻に → render() / R5/R6: ioc → Router マウント(_layout.jsx がコンテナ Provider を張る)
  resolve は全て装配完了後(PROXY の遅延)

要求系(冒頭4行図の骨格):
  R1: Client → app(restful | graphql | socket)→ svc →(cache-aside — §7: redis.get → MISS → pgsql → redis 書き戻し)→ 応答
  R2: renderer 発 invoke → preload(mainapi)→ ipc.handle → svc → storage / gateway → 返信
  R3: UI → app → svc → store 書込 / toMain(サーバ通信は main 経由 — P6)/ R4〜R6: UI → app → svc → store 書込 / gateway 送信

プッシュ系(注入葉の上を逆向きに走る):
  main → renderer: svc(main)→ notifyRenderer(ipc)→ webContents.send → preload → bridge(on)→ handlers 表(svc)→ store / svc → UI 購読反映
  main → renderer 要求: svc(main)→ requestRenderer(ipc。reqId 表は ipc 内部)→ … → bridge(on)→ svc 処理 → bridge が mainapi.send('$reply')→ ipc が表引き resolve(P2)
  renderer → main: svc(renderer)→ toMain(bridge)→ mainapi.invoke → ipc → svc(main)
  server → client: svc / mcps tool(magmid)→ sse 送出葉(app/<business>/sse/_sender/ 駐地。clientId 宛先 or 全員配信)→ SSE → gateway の business 件(購読、magdev)→ handlers 表(svc)→ store / svc → UI 購読反映(sse は ack なし — §2)。デスクトップの受信者は main: handlers → svc(main)→ notifyRenderer → 上掲 main → renderer 連鎖に接続。能動送信 business の socket sender も同型(socket は ack エンベロープを返送できる)

永続化系(§8):
  store(zustand persist)→ persister(bridge 駐地・ioc 登録)
    [R3 .electron] → mainapi.invoke → main/ipc → svc(main)→ storage(electron-store)
    [R4/R6 .web] → Web Storage / [R5 .native] → AsyncStorage

MCP 系(単一端点 /mcp。業務イベントは載せない — iron-law L8):
  MCP クライアント(LLM ホスト、または端末アプリ — gateway business 件の app0Business0McpCall が保持する Client セッション、P5)
    --StreamableHTTP POST /mcp--> src/mcps(セッション受理: sessionId → transport レジストリ — §7)
    → tool handler(args, cradle)(tool は非登録の素モジュール、P4)→ cradle.svcApp0Business0Capability0 → MCP 応答
  端末への波及が要る tool → svc ⇒ sse 送出葉(上のプッシュ系に接続。宛先不在 → reject(new Error('peer offline: …'))、P1)
  MCP 固有の server → client(tools/list_changed・elicitation・進行通知)のみ /mcp の SSE ストリームに載る

接続確立系(§4.5):
  UI / main 入口 → svc.connect() → gateway business 件の Connect 能力(socket namespace 接続 + sse 購読確立。申告メタ clientId + deviceId + … — §6)→ magmid 側受理(socket: app/<business>/socket/index.js / sse: app/<business>/sse/index.js が hub 登録)
  `$connect` / `$disconnect` → handlers 表 → store.connState → UI(接続状態の UX 浮上 — P3)。sse の再接続は eventsource-client 内蔵(Last-Event-ID 継続)
```

### 3.5 誤読防止

- 「ioc ↔ 各層」という双方向表記は誤り。G1 は「入口 → ioc → 各層」の一方向であり、G2 に ioc は節点として現れない(コンテナは中介機構)。実装側・消費側が共に依存するのは types/cradle.doc.js の契約である(iron-law L7-D)。
- 「mcps → app」とは書かない(iron-law L8: app の各入口は mcps 層を永遠に呼ばず、mcps 層は層 import ゼロ — 双方向とも import 不在)。正しくは mcps tool ⇒ svc・sse 送出葉(葉の駐地が app/<business>/sse/_sender にあるだけで、層としての app への依存ではない)。
- bridge は二義を持つ: elec renderer では入口(main プッシュの受信 → handlers 表)+ 葉の定義処(toMain・persister)。expo では葉の定義処のみ(入口役なし。受信は gateway)。
- windows/ は入口でも svc でもダム層でもない基盤能力(WindowManager はコンテナ登録され、ipc 駐地の notifyRenderer / requestRenderer と入口 main/index.js が消費する)。preload は層ではなく配線(ipcRenderer の唯一の駐地・無コンテナの規約ロード物、L5 豁免①)。
- ダム層は対等・互いを呼ばない(redis ⇔ pgsql、storage ⇔ gateway、store ⇔ gateway)。入口層も対等・互いを呼ばない(§3 と §3.3 禁止行の再掲)。

## 4. IoC 実装細則

### 4.1 登録ヘルパ

```js
// 六端共用ヘルパ。各リポジトリの shared/func-* 配下で提供(実装は両リポジトリ同一の複製 — 同期は付録A①と同類)
import { asFunction, Lifetime } from 'awilix';

/**
 * オブジェクト shorthand 登録: プロパティキーがリテラル(圧縮安全)。dev でキー === fn.name を断言。
 * 既定 singleton。TRANSIENT / disposer が要る時は opts で上書き。
 * @param {import('awilix').AwilixContainer} c
 * @param {Record<string, Function>} entries  一律 { fnName } shorthand で渡す
 * @param {{ lifetime?: string, disposer?: (v: any) => unknown }} [opts]
 */
export function regStrict(c, entries, opts = {}) {
  const resolvers = {};
  for (const [key, fn] of Object.entries(entries)) {
    if (process.env.NODE_ENV !== 'production' && key !== fn.name) {
      throw new Error(`ioc key mismatch: ${key} !== ${fn.name}`);
    }
    let resolver = asFunction(fn, { lifetime: opts.lifetime ?? Lifetime.SINGLETON });
    if (opts.disposer) resolver = resolver.disposer(opts.disposer);
    resolvers[key] = resolver;
  }
  c.register(resolvers);
}
```

`resolver` は awilix の resolver オブジェクト(builder)であり、キーや `fn.name` とは別物。キー = fn.name の同一性は上の dev 断言が保証するのであって、変数名は無関係。

用例: `regStrict(c, { app0Business0SsePeers, app0Business0SseEmit })`、`regStrict(c, { pgsql }, { disposer: (sql) => sql.end() })`。

テストコードに限り、コンテナ登録の上書き(スタブ差し替え)は `asValue(stub)` を直用してよい(iron-law L1 のテスト豁免)。

### 4.2 Cradle 契約(依存倒置の実現)

- `types/cradle.doc.js` に全登録キーの typedef を集約する。実装側と消費側が同じ一枚を参照する(iron-law L7-D)。

```js
// types/cradle.doc.js(抜粋の例示)
/**
 * @typedef {object} Cradle
 * @property {import('./logger.doc.js').Logger} logger
 * @property {(clientId: string | null, ev: string, p?: unknown) => Promise<void>} app0Business0SseEmit
 * @property {Map<string, { send: (ev: string, p?: unknown) => void, meta: object }>} app0Business0SsePeers
 */
```

- ファクトリは `Pick` で最小依存面を明示する(iron-law L7-I):

```js
/** @param {Pick<import('../types/cradle.doc.js').Cradle, 'store' | 'svcTask'>} deps */
export function commandHandlers({ store, svcTask }) { /* … */ }
```

### 4.3 ioc/ ディレクトリ

- `ioc/index.js`: 装配と export の専任 — コンテナ構築(PROXY)、横断登録(logger / config(env 値を束ねる具名ファクトリ)/ corsConfig / 接続ファクトリ(サーバ)/ clientIdentity(client — §6)等)、各登録器の順次呼出。fastify 側は同時に `@fastify/awilix` を装配する(`disposeOnClose: true`)。
- `ioc/<business>/index.js`: 業務別登録器(ディレクトリ名 = business 名。magmid はサーバ座標、magdev は端末座標 — iron-law L9)。`regStrict` でその business の svc / redis / pgsql capability、handlers 表(svc の表 export、または部分表の合成 — P3)、消費する gateway 件などの具名ファクトリを列挙する。ディレクトリ + index.js 形にするのは、将来 `{<dir>, <file>}` を並置して拡張できるようにするため。
- 層間 import は ioc/ にのみ出現する(iron-law L4)。登録は明示であり自動スキャンしない(iron-law L7-O)。

### 4.4 React 接合

- React 樹の中へはコンテナを props で配らない。コンテナ Context Provider を1枚だけ置き、ioc で構築したコンテナを value として渡す。マウント点: elec = `renderer/windowN/index.jsx`(render 直前に樹の最外殻へ)/ expo = `app/_layout.jsx`(Expo Router がルートを握るため)。`__root.jsx` はルートレイアウトであり Provider の駐地ではない。
- Context・Provider・`useContainer()`(Context を読むだけの薄い hook)の定義駐地は elec = `renderer/hooks/`、expo = `src/hooks/`(React 樹側の共有素材)。コンポーネントは `useContainer()` で cradle を取る(入口特権、iron-law L5 豁免③)。ランタイム : コンテナ : Provider = 1 : 1 : 1(iron-law L6)。
- React Context と awilix は衝突しない: Context は「コンテナへの参照を樹に配布する手段」にすぎず、awilix は React を関知しない(役割が直交)。awilix の browser ビルドは renderer / web CSR / expo native / web で動作実証済み(magdev-tree §3)。
- コンポーネントは store に読取専用で購読する(zustand vanilla store + `useStore(store, selector)`)。一切の書込は svc 経由(iron-law L3・§8)。

### 4.5 装配順序

- 装配順序の正典は §3.4 装配系(iron-law L6)。resolve は全て装配完了後に発生し、PROXY の遅延により登録順序に免疫。
- 接続のハンドシェイクは装配後に起動する: クライアント UI → app → svc.connect() → gateway(UI を持たない elec main の契機は P6)。connect は接続を消費する各端末 business の svc capability(例 `svcMainBusiness0Connect`)であり、自業務が消費する gateway 件の Connect 能力のみを起動する(一括の束ね器は置かず、入口が各 svc の connect を順に呼ぶ)。

## 5. 通信の定型パターン(P1–P6)

### P1 sender 注入型(サーバが能動送信する)

- socket の物理 Server は plugins/socket.js が fast-app に1つだけ生成する(§7)。sse は業務別 route(`app/<business>/sse/index.js`)が購読を受理して hub へ登録する(§7)。
- `app/<business>/sse/_sender/index.js` に具名ファクトリ二点を内蔵: 購読保持件(`function app0Business0SsePeers() { return new Map(); }` — 値は `{ send, meta }`、§6)と送出葉 `app0Business0SseEmit`(宛先 clientId = unicast / null = 全員配信。fire-and-forget — SSE は ack を持たない。全員配信は peers が空でも no-op)。ioc が登録し、svc と mcps tool が cradle 経由で実行する。
- 能動送信が要る business の socket も同型: `app/<business>/socket/_sender/index.js` に sender ファクトリ(`app0Business0SocketEmit` — §2)を置き、消費者は svc(P2 の svc ⇒ notifyRenderer と同型。要求応答は `socket.timeout(ms).emitWithAck` が使える)。
- app の各入口 ↮ mcps 層は恒久 import ゼロ(iron-law L8)。コンテナ中介。
- sender のオフライン意味論: 宛先が peers に不在 → `reject(new Error('peer offline: …'))`。

### P2 notifyRenderer / requestRenderer 型(elec main ↔ renderer)

- 出方向単方向: ipc が `notifyRenderer` を定義(WindowManager で窓を特定する webContents.send のラッパ)、ioc が登録、svc が注入されて実行 — svc は ipc を識らない。
- 出方向要求(既裁: reqId 関連付け方式): `requestRenderer` は reqId で関連付け、既存の invoke / on / send 三プリミティブを再利用する。関連表は ipc / bridge の内部に封じ、業務コードから不可視(伝送層内部の関連付けは常態であり、iron-law L3 と衝突ゼロ):

```js
// main/ipc 内部の例示
const pending = new Map();
export function requestRenderer({ windowManager }) {
  return (win, ch, payload, ms = 10_000) =>
    new Promise((resolve, reject) => {
      const reqId = crypto.randomUUID();
      const t = setTimeout(() => { pending.delete(reqId); reject(new Error('renderer timeout')); }, ms);
      pending.set(reqId, { resolve, reject, t });
      windowManager.sendTo(win, ch, { reqId, payload });
    });
}
// bridge 側は { reqId, payload } を受領 → svc 処理 → mainapi.send('$reply', { reqId, ok, data|error })
// ipc 側の $reply 監視が表引きで resolve / reject し、タイマを解除する
```

- renderer 出方向のミラー: bridge が `toMain` を定義(electron バリアントは `window.mainapi` のラッパ。web バリアントは HTTP / socket で同シグネチャ実装)、ioc が登録、svc が注入されて実行。web バリアントの意味論: main が不在のため同意味論をサーバ(gateway 経由)/ Web Storage で代替実装し、代替不能な指令は明示エラーにする(暗黙の no-op 禁止 — iron-law L7-L)。

### P3 handlers 表型(クライアントが指令を受ける)

- svc がディスパッチ表ファクトリ(イベント名 → 業務関数)を定義する。gateway / bridge はこの表を注入され、イベント到達時に表引き実行し、返値を ack にする(sse 受信は ack なしの片道実行)。
- handlers 表は受信チャネル(消費するサーバ business)ごとに1枚(`app0Business0Handlers`): その business の socket イベントと sse イベントを同じ一枚で表引きする(イベント名は business 内一意)。単一の端末業務のみが消費する場合は svc の表 export をそのまま登録し、複数端末業務の部分表を束ねる場合のみ ioc 内で合成する(iron-law L4 の例外三類③)。合成時のキー重複は登録失敗として顕在化させる。
- 表は svc 層であり、store を注入できる — 接続状態のためにファクトリを分割する必要はない:

```js
/** @param {Pick<Cradle, 'store' | 'svcTaskApply'>} deps */
export function commandHandlers({ store, svcTaskApply }) {
  return {
    $connect:    () => store.getState().setConn(true),
    $disconnect: () => store.getState().setConn(false),
    'task-updated': (p) => svcTaskApply(p),
  };
}
```

- 接続状態は必ず UX に浮上させる(既裁): `$connect` / `$disconnect` → store.connState → UI。
- bridge 受信(R3)も同式の表を引く: main が中継したサーバ業務イベントは当該 `app0Business0Handlers`、main 固有イベントは端末座標の表(`window0Business0Handlers` 式)。

### P4 mcps tool 束ファイル

- tool は 1 business = 1 束ファイル(`mcps/tools/<business名>.js`)に、tool 定義 `{ name, schema, handler }` を具名 export で複数内蔵できる(capability = 具名 export 単位 — iron-law L7-S と同思想)。tool はコンテナに入れない(誰も tool を注入しない。iron-law L5 豁免①):

```js
// mcps/tools/app0-business0.js(束ファイル。tool 定義を複数 export 可)
export const capability0 = {
  name: 'app0-business0-capability0',
  schema: /* MCP の入力スキーマ(JSON Schema) */ {},
  /**
   * @param {object} args
   * @param {import('../../types/cradle.doc.js').Cradle} cradle
   */
  async handler(args, cradle) {
    return cradle.svcApp0Business0Capability0(args);
  },
};
```

- 束ファイルは tool 定義のみを export する(補助関数は非 export に留めるか helpers/ へ出す — スキャンは全具名 export を tool とみなす)。
- tool は business svc の能力を直接使う。端末への波及が要る tool は sse 送出葉(`app0Business0SseEmit`)を cradle 経由で実行する(mcps は純 cradle 消費者 — iron-law L8。連鎖の正典は §3.4 MCP 系)。
- mcps/index.js が装配時に tools/ の束ファイル群を readdir で走査し、各具名 export の tool を `(args) => handler(args, diContainer.cradle)` で束縛する(サーバ側は非バンドルの Node であり readdir が可能)。同ファイルが McpServer 生成 + StreamableHTTPServerTransport の POST/GET/DELETE `/mcp` route + sessionId → transport レジストリも自己完結で担う(§7)。
- shared/func-* が提供する tool 素モジュールは、fast-app 側 `mcps/tools/` に再 export の薄いファイルを置いて採用する(自動スキャンの対象は自 app の tools/ のみで、node_modules は走査しない)。

### P5 gateway フラットミラー(クライアント)

- gateway はサーバ座標系のフラットミラー: `gateway/<app>-<business>/index.js`(実際に消費するサーバ業務のみ設置 — スパース)。ディレクトリ名は両リポジトリで同名になり、対応が grep で追える(iron-law L9)。
- business 件は当該サーバ業務の restful / graphql 呼出能力、socket namespace(`/<business名>`)、sse 購読(`GET /<business名>/sse` — eventsource-client)、必要時の MCP tool 呼出(`app0Business0McpCall` — Client + StreamableHTTPClientTransport のセッションを件内で自前保持。設置は消費 business のみ)を担う。app プレフィックス → base URL の対応は constants の表で解決する。
- 端末業務との橋: svc(端末座標 `<runtime>-<business>`)は必要な gateway 件の能力キー(サーバ座標導出 — §2)を cradle で消費する。命名上の 1:1 は強制せず、消費関係はキーの明示で表す。
- 物理接続の 1:1: サーバ側「1 fast-app = 1 Server」に対し、client は socket.io-client の Manager 多重化(同 base URL の namespace 群は1物理接続を共有)で自然に 1:1 が成立する。
- クライアント側も sender 化する(既裁。環の根絶はトポロジで): conn 保持件ファクトリ(`app0Business0Conn` — `{ io: null, es: null }` 等の単純保持。business 件ごとの自件)に接続所有者が書込 ← sender ファクトリが読取。svc には gateway 全体ではなく必要な能力の葉を注入する(iron-law L7-I)。注入鎖 gateway → handlers → svc → sender → conn は無環。

### P6 サーバ接続の所有と分岐

- 状態を持つサーバ接続(socket 物理接続・sse 購読・MCP セッション)の所有者はランタイム形態で固定する: elec デスクトップ = main の gateway(renderer 窓は保持せず、受信は mainapi 経由で受ける)/ elec web CSR = タブの gateway / expo native・web = 単一コンテナの gateway。無状態呼出(restful / graphql)も同じ所有者の gateway 件で行い、デスクトップの R3 窓はサーバへ直接通信しない(一切 main 経由 — mainapi。CSP も web 構成のみ connect-src にサーバオリジンを開ける — §8)。
- 接続の個数則: socket は Manager 多重化で 1 fast-app = 1 物理接続(P5)、sse は消費 business ごとに1購読、MCP セッションは消費 business ごとに独立(サーバは多セッション前提)。複数 business を跨ぐ集約保持はしない。
- デスクトップ構成の分岐: renderer 窓の gateway 件は web CSR 構築でのみ登録する(件ごと全体を ioc 登録器が `__PLATFORM__` で分岐 — §8)。
- main は UI を持たないため、接続確立は入口 main/index.js が装配完了後に svc.connect() を呼ぶことで起動する(§3.4 接続確立系の「UI →」に対応する main 側の契機)。

## 6. チャネルプロトコル細則

- 意味論の三分: `invoke` = 要求応答、`send` = 単方向、`on` = プッシュ。
- preload: 汎用の invoke / on / send 三点 + channel ホワイトリスト検査。`contextBridge.exposeInMainWorld('mainapi', …)` — 全リポジトリ統一名 **mainapi**(駐地は iron-law L3 のとおり bridge/*.electron.js と preload のみ)。
- ack エンベロープの統一: `{ ok: true, data } | { ok: false, error }`。
- `$` プレフィックス = 予約イベント(`$connect` / `$disconnect` / `$reply` …)。業務イベントでの使用禁止。`$` 表エントリは fire-and-forget であり ack 意味論を持たない。eventsource-client の接続遷移(open / close)も gateway が `$connect` / `$disconnect` へ写像する。connState はチャネル別に保持し、表示の合成は業務裁量(P3)。
- socket.io の予約語(connect / disconnect 等は emit 禁止)は gateway が `$` 表エントリへ写像する。
- clientId(既裁):
  - ランタイム起動時に `crypto.randomUUID()` で生成し、ランタイム級の識別件 `clientIdentity`(ioc/index.js の横断登録・`{ clientId }` の単純保持 — iron-law L4 例外②)を正本とする(メモリのみ。ストレージに落とさない)。各 business の Connect 能力が cradle 経由で読む。サーバ接続を保持する形態(R2・R4・R5・R6 — デスクトップ窓 R3 は保持しない、P6)で統一、ブラウザはタブごとに1 ID。
  - 同 ID の再接続 → サーバは無条件に旧 sse 送出口を置換(数学的に自身のゾンビ接続でしかあり得ない。socket 業務が peers キーに clientId を採る場合も同じ置換則に従う)。
  - **管轄は sse 購読の識別に限定**(既裁): sse hub の peers キーが clientId である。一般 business socket の peers キーは各業務が独自に定義する(userId / セッション等)。再利用は強制しない。
- deviceId(既裁): 安定身元、ハンドシェイクメタデータ。elec デスクトップ = electron-store / native = AsyncStorage / ブラウザ = localStorage(タブ跨ぎ共有こそがその意味論)。
  - 接続時の申告メタ: `{ clientId, deviceId, app, window, platform }` — socket は handshake auth payload、sse は購読リクエストのヘッダで運ぶ(eventsource-client は全ランタイムでカスタムヘッダ可 — §7)。window は elec web CSR のみ窓名(デスクトップの接続は main 保持のため null、他形態も null)。sse hub は clientId をキーに `Map<clientId, { send, meta }>`(meta = 申告メタ)へ登録する。
  - gateway への deviceId の到達経路: svc.connect() が storage / persister から読み**引数渡し**する(gateway に storage 能力を注入しない — ダム層は対等の維持)。
  - LLM 側は「アクティブな接続 + meta」を列挙する。リフレッシュ / 再起動を跨ぐ永続的な指名は一律 deviceId から現在の clientId を逆引きし、タスク中に clientId を保存してはならない。

## 7. サーバ側固有細則(magmid)

- cache-aside: READ = redis → MISS → pgsql → 方針に従い redis へ書き戻し → 返却。WRITE = pgsql(真実源)→ redis を失効 / 更新。ヒット判定・書き戻し方針・ホットスポット基準などの決定は svc のみが行う。redis 層は get / set(TTL) / del のみ、pgsql 層は SQL のみ。
- DB 設計: PostgreSQL は業務ごとに schema を分割し、schema 名 = business 名の `-` → `_` 置換形(§2。L9 の一意性により全 fast-app が同居しても衝突しない)。DB は環境別の2本 — 同一の単一インスタンス内に置く `prev` / `prod` の2データベース(magmid-tree データ基盤登記): `prev` = 検証用(seed / fake データの投入先。テストも prev を使う)、`prod` = 正式環境(schema 構造は prev と同一)。seed.js が触ってよいのは prev のみ。
- app / svc / redis / pgsql の四層は business 単位で同構: `<層>/<business>/index.js`。capability(具名ファクトリ)粒度で 1:1 対応する。svc はプロトコル非依存 — どの入口(restful / graphql / socket / mcps)から呼ばれても同じ能力を提供し、端点の別を識らない。
- restful: autoload。`app/<business>/restful/index.js` がルート定義を持つ。URL prefix = `/<business名>` — autoload の `dirNameRoutePrefix` コールバックで protocol ディレクトリ名(restful / graphql / socket / sse)を prefix から除外する(register.js に一元の1関数)。
- graphql: 1 fast-app = 1 端点 `/graphql`。`app/<business>/graphql/index.js`(autoload 経由のプラグイン)が本 business の typeDefs + 薄い resolver を collector(plugins/graphql.js が decorate)へ登録する。統合と組立は plugins/graphql.js の具名 export が担い(`@graphql-tools/merge` で統合 → yoga を `/graphql` に設置)、register.js は autoload 完了後にそれを呼ぶだけ。型名・ルートフィールドは business 名プレフィックス(§2)で衝突を回避する(単一スキーマにフラット合流するため。重複は merge 時の起動失敗として顕在化)。cradle は yoga context で注入(組立側が `fastify.diContainer.cradle` を context に置き、resolver(入口)は context から取って svc を呼ぶだけ)。subscriptions は一律 socket.io へ切替え、graphql ネイティブの購読は使わない。
- socket: 1 fast-app = 1 Server(plugins/socket.js が生成)= 1 物理接続。1 business = 1 namespace(`/<business名>`。`app/<business>/socket/index.js` が autoload 経由で `fastify.io` に受理を登録)。room = namespace 内の実行時グルーピング。`_sender/` は非ルート接頭辞で autoload 対象外(ioc の登録器のみが import する)。
- sse: 業務別のサーバ→端末一方向配信(UI 制御 push・進行配信等)。`app/<business>/sse/index.js` が `GET /<business名>/sse` の購読受理と hub 登録を持ち(@fastify/sse。ルート単位オプトイン、heartbeat は既定 30s — ingress の idle 上限未満に設定、`reply.sse.replay` で Last-Event-ID 再送)、`_sender/` に hub 件と送出葉を置く(P1)。切断検知(close / heartbeat 失敗)で hub から削除する。client 側の購読は eventsource-client(fetch ベース・カスタムヘッダ・Last-Event-ID 自動再接続。expo native は expo/fetch 注入 — §8)。設置はサーバ→端末配信を持つ business のみ。チャネルの役割三分(既裁): socket = 双方向リアルタイム業務(要求応答は emitWithAck)/ sse = サーバ→端末の一方向配信(ack なし)/ MCP = tool 呼出と MCP 固有相互作用(業務イベント禁止 — iron-law L8)。
- MCP Server: 1 fast-app = 1 MCP Server = 単一端点 `/mcp`(公式 @modelcontextprotocol/sdk の直統合。fastify-mcp は廃止 — 付録A③)。`mcps/index.js` が McpServer 生成 + StreamableHTTPServerTransport の POST/GET/DELETE `/mcp` route + sessionId → transport レジストリ + `mcps/tools/` の自動スキャンを自己完結で担う(transport には raw の req / res と fastify がパース済みの body を渡す)。tool は business ごとの束ファイル `mcps/tools/<business名>.js`(P4)、tool 名は business 名プレフィックス(§2)で fast-app 内一意。ブラウザ系クライアントのため CORS で `Mcp-Session-Id` を expose する(CORS 項)。fastify の onClose で全 transport を閉じレジストリを破棄する(停止駐地も mcps/index — iron-law L2)。
- hooks/: fastify 共通フック関数の駐地(onRequest / preHandler 等の再利用フック — 認証検査・ログ等)。app のルート定義や plugins が装着する入口側素材であり、横断件ではない(§3.2 G1)。shared/func-*/src/hooks/ は同素材の環境非依存版。
- plugins/socket.js: 単一 Server の生成と装配のみ — Server を fastify.server に接続して `io` に decorate、corsConfig を既定注入(CORS の全体設計は本節 CORS 項)、preClose / onClose で停止。fastify-socket.io(コミュニティ製)と同型のパターンだが、依存としては不採用: 最新 5.1.0(2024-08 公開)の peerDependencies が fastify 4.x 系のまま更新停止しており、本リポジトリの fastify 5 系に適合しない(2026-07 に npm registry で再確認)。register.js への inline もしない — decorate と停止フックの駐地を plugins/ に置き、入口 thin(iron-law L8)を保つ。実質「fastify-socket.io の fastify 5 対応版を約15行で自書」したものである。
- plugins/graphql.js の存在理由: graphql-yoga に公式の fastify プラグインパッケージは存在せず、公式ドキュメント自体が手動の route 統合(`handleNodeRequestAndResponse`)を示す(2026-07 に公式 doc で確認)。この統合レシピ+schema collector+merge 組立の駐地が plugins/graphql.js である。
- plugins/redis.js / plugins/pgsql.js は置かない: ①接続は ioc の接続ファクトリ + disposer で完結し、fastify へ装着する物(decorator / フック)が無い ②公式 @fastify/redis(ioredis 束縛)・@fastify/postgres(pg 束縛)は当方のドライバ(node-redis / postgres.js)と不適合(既裁) ③接続先のマネージドサービスはいずれも単一インスタンス(非クラスタ — magmid-tree データ基盤登記)であり、クラスタ用アダプタも不要。
- CORS(既裁): 単一の `corsConfig` ファクトリ(env 駆動のホワイトリスト)を ioc に登録 → ① register.js が `@fastify/cors` をマウントし restful / graphql / sse / mcp の全 fastify ルートをカバー(`Access-Control-Expose-Headers` に `Mcp-Session-Id`、allow ヘッダに `mcp-session-id` / `mcp-protocol-version` / `last-event-id` を含める)、② plugins/socket.js が Server 生成時に corsConfig を既定として注入(上書き可)。理由: Socket.IO は http.Server に直結して fastify のフックを迂回するため、@fastify/cors ではカバーできない。
- register.js の装配順: ioc → @fastify/cors → @fastify/sse → plugins → autoload(app)→ graphql 端点組立 → mcps/index(正典は §3.4 装配系)。

## 8. クライアント側固有細則(magdev)

- プラットフォーム分岐: 大差異 → bridge ファイル対。import は一律拡張子なしで書き、バンドラのサフィックス解析が取捨を決める(electron: .electron/.web、expo: .native/.web、必要時のみ .ios/.android が .native に優先)。小差異 → コンパイル時定数 + デッドコード除去(electron: `__PLATFORM__`、expo: `Platform.OS`)。
- バリアントの契約・サフィックス import 禁止・テスト豁免(F1)の律は iron-law L7-L に一本化(本節では繰り返さない)。追加規則: route ファイルのプラットフォームサフィックスは禁止。alias をプラットフォーム分流に使わない。
- expo native のストリーミング前提: Expo SDK 54+(WinterCG streams・TextDecoderStream 内蔵)。eventsource-client と MCP SDK の transport には `expo/fetch` を `fetch` オプションで注入する(素の RN fetch はストリーミング応答非対応で、SSE 応答が黙って落ちる)。MCP SDK は `client/index.js` + `client/streamableHttp.js` のサブパスのみ import する(stdio 等の Node 専用モジュールを閉包に入れない — 全バンドラ共通)。
- zustand: 業務別の vanilla store ファクトリ群(`storeWindow0Business0` 等 — §2)を store/ 駐地で定義し ioc が登録(ファイル分割は任意)。コンポーネントは Context のコンテナから `useStore` で読取専用購読。書込は必ず svc 経由(iron-law L3 の帰結、既裁)。
- 状態永続化の駐地は store/。連鎖の正典は §3.4 永続化系 — bridge が persister を定義し ioc が登録する(分流先: electron = main 経由の electron-store / web = Web Storage / expo native = AsyncStorage)。
- windows/ は明示3ファイル構成: `WindowManager.js`(窓の生成・追跡・sendTo を担うファクトリ — コンテナ登録)、`createWindow0.js` / `createWindow1.js`(窓ごとの BrowserWindow 生成。preload 指定と安全硬化の釘付け)。集約 index.js は置かず、ioc が WindowManager.js を直 import する。件はコンテナ登録・注入で扱う。
- elec の src/ 直下は main/ / preload/ / renderer/ の3つのみ。横断件・素材は各プロセス配下に持つ: constants / helpers / error / types(横断件)と logger(登録能力 — iron-law L4)は main と renderer の双方、assets / components / hooks(入口側素材)は renderer のみ。main と renderer の双方で要る純能力は双方に置くか shared/func-* へ出す(プロセス跨ぎの共有ディレクトリは設けない)。types/ は main = main コンテナの契約、renderer = 窓コンテナの契約に分かれ、renderer/types/cradle.doc.js は窓ごとの typedef(CradleWindow0 / CradleWindow1)を1枚に併記する(共通部は共有 typedef へ括り出す)。
- 安全硬化: createWindowN は `contextIsolation: true`・`sandbox: true`・`nodeIntegration: false` を釘付け。index.html に CSP(web 構成は `connect-src` にサーバ側オリジンを列挙)。パッケージ期は @electron/fuses で runAsNode / NODE_OPTIONS 等を封鎖。
- デスクトップ構成は三コンテナ三ランタイム(main + window0 + window1)。サーバ接続は main のみが持つ(P6)。window0 / window1 は完全対称・相互 import なし。窓間の共有物は renderer/ 直下へ引き上げる(環境非依存必須)。

## 9. スタイル

- expo: NativeWind v4。electron: Tailwind v3 — 同一構文系であり、クラス名は両端で共通。
- tailwind config の content にはプラットフォームバリアント(.electron/.web、.native/.web 等)を含めること。
- theme(claude design tokens)= `magdev/shared/func-theme`(環境非依存の純能力パッケージ。横断件待遇で直 import 可)。両 app の tailwind config が同じ一枚を参照する。func-theme は magdev のみに存在する。

## 10. テスト

- 単体: Jest。elec = projects 構成(main: node 環境 / renderer: jsdom 環境)。expo = jest-expo。jest 本体のバージョンは jest-expo の対応版に両リポジトリで揃える(この意味で jest-expo が全リポジトリの Jest アンカー)。ファクトリはスタブ依存の直接呼出でテストする(DI の恩恵)。消費側の単体テストはスタブ件のパラメータ注入で行い、bridge バリアントを解決しない。
- 契約テスト(iron-law L7-L): 全プラットフォームバリアントにパラメータ化実行:

```js
import * as electron from '../bridge/bridge.electron.js'; // F1 テスト豁免
import * as web from '../bridge/bridge.web.js';
describe.each([['electron', electron], ['web', web]])('bridge 契約(%s)', (_n, impl) => {
  /* 同一の断言群を両実装に走らせる */
});
```

- 合成ルート統合テスト: elec renderer の Jest project は moduleNameMapper でバリアントを指定(jsdom 既定は .web へ写像)。expo 側は jest-expo のプラットフォーム preset がネイティブ処理。
- 端点テスト(fastify): `fastify.inject`(restful / graphql)+ socket.io client(socket / subscriptions)+ eventsource-client(sse — devDependencies)+ @modelcontextprotocol/sdk の Client(/mcp。dependencies 側と同一パッケージ)。seed は `scripts/seed.js` + `@faker-js/faker` で `prev` DB へ投入(business 別 schema。schema 名の導出は §2 — §7 DB 設計)。投入・更新・清掃を担う。
- E2E: Playwright(magmid = fast-app 端点横断の断線再接続系、elec = electron 系 + web CSR 系の2 projects。expo = web のみ)。Maestro = expo native の E2E。**断線再接続のユースケースは必ずカバー**(登記リスク⑤)。
- babel: 単一ファイル + `api.env('test')` 分岐(Jest は自動で BABEL_ENV=test を設定する公式分流機構。build / jest の二枚に分けない — 既裁)。

## 11. Lint / Format

- ESLint v9 flat config。リポジトリ根に1枚集約、両リポジトリ同構。
- 四点セット: eslint + @eslint/js(recommended)+ prettier + eslint-config-prettier(最後に置く)。eslint-plugin-prettier は使わず、フォーマット検査は独立の `prettier --check`。
- files 範囲での追加:
  - `apps/expo-app/**` → eslint-config-expo;
  - magmid の全 src/** と elec の `src/main/**` → eslint-plugin-security(既裁の拡大);
  - elec の `src/renderer/**` → eslint-plugin-react-hooks。
- 境界執行(no-restricted-imports / no-restricted-globals):
  - 層間 import は ioc/ のみ(iron-law L4);
  - プラットフォームサフィックスの明示 import 禁止 + テスト豁免(F1);
  - `window.mainapi` は bridge/*.electron.js と preload のみ。
- 荒廃(メンテ放棄)したパッケージは一律不採用(採用前に tarball 級の検証を要す。先例: fastify-socket.io 不採用、eslint-plugin-electron 不採用)。
- .prettierrc.json(JSON 構文)+ .prettierignore(生成物を除外)をリポジトリ根に置く。

## 12. 環境変数

- fastify / electron(main 実行時と webpack 構築期): dotenv(`import 'dotenv/config'`)。
- expo: react-native-dotenv(babel プラグイン。`import { X } from '@env'`)。

## 13. 依存の紀律

- サーバ側: 実行時依存 → dependencies(Docker `npm ci --omit=dev` の前提)、構築・テスト工具 → devDependencies。クライアント側: バンドル対象の実行時ライブラリ → dependencies、構築・テスト工具 → devDependencies(区分の正は各 tree の依存一覧)。
- アプリは peer 化しない(fast-app / elec-app / expo-app は配備単位)。shared パッケージは fastify 依存ゼロ(環境非依存鉄則からの帰結。型注釈は JSDoc の型参照で行い、workspace の巻き上げで解決)。
- overrides は最小限: 真のシングルトンのみ(react / react-native は Expo SDK のロック版を基準。fastify は分岐した日の合法候補)。使わずに済むなら使わない。
- Turborepo は不採用(TS を使わないため増分型ビルドの需要がない)。
- ログは三端統一で tslog v5(pino 不採用の既裁)。各端 src/logger/ がラッパを提供する。
- shared/func-*: ソース直配布(事前ビルドなし。Metro / webpack / Node が直接消費)。scope はリポジトリ別(`@magmid/func-app0`、`@magdev/func-app0`、`@magdev/func-theme`)。
- CI 断言: `npm ls fastify` の単一インスタンス(iron-law レッドライン信号)。

## 14. 文書規約

- 本リポジトリの md は常に日本語(新字体)で書く。
- md 本文は手動改行しない: 1論理行 = 1行(エディタは `editor.wordWrap: off` + 水平スクロール前提。.vscode/settings.json に設定済み)。
- 図は純 Markdown + Mermaid / ```text ブロック。MDX や HTML 埋め込みは使わない。
- tree 文書は1行1ノード(並列のディレクトリ / ファイルを1行に併記しない)。注釈コメントはノードと同じ行に全量を書き、折り返さない。

---

## 付録A. 登記リスク(全て顕名。各々に緩和策あり、未登記なし)

| # | リスク | 緩和 | 状態 |
|---|------|------|------|
| ① | socket / sse のイベント契約(イベント名・エンベロープ)が両リポジトリを跨ぎ、乖離の可能性 | 契約 typedef + 契約テスト。**リポジトリ間同期機構は未定**(契約パッケージ配布 vs 複製 + 検証スクリプト) | 長期課題、非ブロッカ |
| ② | clientId / deviceId ともクライアント自己申告であり、信頼アンカーではない | ルーティングハンドルとしてのみ扱う。auth token 設計は明示的に延期 | 延期実装 |
| ③ | fastify-mcp が fastify を dependencies に置く(パッケージング欠陥) | 公式 @modelcontextprotocol/sdk の直統合へ移行し依存自体を廃止(§7)。CI `npm ls fastify` 断言は継続 | 解消(第5ラウンド) |
| ④ | expo `"type": "module"` のツールチェーン残余リスク | `.cjs` / `.mjs` の逃し弁(§1) | 低リスク |
| ⑤ | Cloud Run / SAE が WS / SSE / MCP ストリームに時限を課し、接続が周期的に切られる | 設計層で免疫(同ランタイム再接続・メモリ上 clientId 不変・同 ID 置換・sse は Last-Event-ID 再開)。基盤側は Cloud Run `--timeout=3600` + min-instances ≥ 1、SAE は ALB の request / idle timeout 引き上げ。heartbeat は ingress の idle 上限未満。E2E は断線再接続を必ずカバー | 実装品質に依存 |
