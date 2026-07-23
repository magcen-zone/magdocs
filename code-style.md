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

- プレースホルダは 0 始まり: fast-app0 / domain0 / business0 / capability0。序数は「異なる」ことの例示にすぎず、別サブツリーの同番号は同一インスタンスを意味しない。
- 階層語彙: domain(域)> business(業務)> capability(能力単位)。
- ドット連結の全限定名(`fast-app0.domain0.business0.capability0.js`)は tree 文書内の説明表記である(異なる capability を区別するため)。実開発のファイル名は capability 名のみでよい(座標はパスが既に表現している)。gateway スパースミラー(P5)の「両リポジトリ同座標」はパス一致の意。
- 非ルートプレフィックス: `-` と `_` で始まるファイル / ディレクトリはルート走査機構に無視される(autoload `ignorePattern: /(^|[/\\])[-_]/`、TanStack `routeFileIgnorePrefix: '-'`、Expo Router は `_` が公式慣例)。
- cradle キー = ファクトリ関数名(iron-law L1)。駐地座標からの機械的導出を推奨(導出 = domain 座標(+business)+ 能力名。`_sender/` 等の装置ディレクトリは座標に含めない)。例: `app/socket/mcps/_sender/index.js` 内の `mcpsPeers` / `mcpsEmit` / `mcpsRequest`。
- types/ 配下のファイルは常に `.doc.js` 接尾辞(例: `cradle.doc.js`)。JSDoc 専用の型モジュールである標識であり、実行時コードを含まない。

## 3. 分層総綱(四端同構)と方向の正典

```text
fastify:        app(restful/graphql/socket)・mcps → svc → redis / pgsql
elec main:      ipc                              → svc → storage / gateway
elec renderer:  app・bridge                      → svc → store / gateway
expo:           app                              → svc → store / gateway
```

- 入口層は複数可・相互に対等・thin・業務ゼロ。ダム層(dumb layer)は対等・互いを呼ばない・純に保つ。
- gateway の二役注記: 純伝送 + 表引き振り分け(P3)。業務ゼロで「ダム層」性質は不変。
- 層間の接続は一律コンテナ経由(iron-law L4)。上図の矢印は**要求系の消費方向(G2 の骨格)**であり、import 方向ではない(import は ioc に収斂済み)。プッシュ・永続化は固定の注入葉の上を逆向きに走る。完全な表は §3.1–3.4。

### 3.1 方向の三グラフ(定義と不変則)

「矢印」は次の三グラフに分離して読む:

- **G1 静的 import グラフ**: 誰が誰を import してよいか。
- **G2 注入依存グラフ**: cradle 経由で誰が誰の能力を消費してよいか。
- **G3 実行時フロー**: 装配・要求・プッシュ・永続化・MCP 指令・接続確立の実際の連鎖。

不変則3条:

1. G1 は ioc に収斂する。層→層、層→ioc の import は存在しない(iron-law L4)。
2. G2 の単向・無環の判定粒度は capability(resolver)であり、ディレクトリ(層)粒度ではない(iron-law L3)。層粒度で逆行に見える矢は公認の「注入葉の実行」。環は `AwilixResolutionError` として顕在化する(レッドライン)。
3. 冒頭の4行図は G3 のうち**要求系のみ**を表す。プッシュ系・永続化系は逆向きに走る(§3.4)。

ランタイム索引(iron-law L6 対応。以下 R1–R6 で参照):

| ID | ランタイム | コンテナ | 入口ファイル |
|---|---|---|---|
| R1 | fastify プロセス(fast-appN) | プロセスに1 | server.js → register.js |
| R2 | elec main | main に1 | src/main/index.js |
| R3 | elec renderer(デスクトップ) | 窓ごとに1(デスクトップ構成 = main + window0 + window1 の計3) | renderer/windowN/index.jsx |
| R4 | elec web CSR | ブラウザタブごとに1 | 同上(bridge は .web バリアント) |
| R5 | expo native | アプリ全体で1(単一 Hermes ランタイム) | app/_layout.jsx(マウント前に ioc 装配) |
| R6 | expo web | タブごとに1 | 同上(bridge は .web バリアント) |

### 3.2 G1 静的 import グラフ

辺は3種: 実 import(→)/ 規約ロード(⇢ ローダが拾う。import 矢なし)/ JSDoc 型参照(⇒t types/ のみ。実行時に消える)。

```text
六ランタイム共通形:
  入口ファイル → ioc/index.js → ioc/<domain>/<business>/index.js → 各層の具名ファクトリファイル
  全ファイル → 横断件(constants / helpers / error / types / logger)+ 同層内部
  全ファクトリ ⇒t types/cradle.doc.js(契約参照。iron-law L7-D)
  adapter ファクトリ(ioc 定義)→ 自分のドライバ(postgres.js / node-redis / electron-store / socket.io-client / zustand)
  純能力 shared パッケージ(func-*)← どの層からも直 import 可
  規約ロード(⇢): app ルート(autoload / TanStack / Expo Router)、mcps の servers・tools(readdir)、preload、config 類

ランタイム固有辺:
  R1: server.js → register.js → { ioc, @fastify/cors, plugins/*, autoload(app), mcps/index }。mcps/index.js は fastify インスタンスから diContainer を受けるのみ(層 import ゼロ、iron-law L8)。graphql resolver は yoga context 経由で cradle を受ける(import なし)。scripts/seed.js → ioc の接続ファクトリ(コンテナを立てない直用の特認)
  R2: main/index.js → ioc。preload は electron(ipcRenderer)のみ import(層 import ゼロ)
  R3/R4: windowN/index.jsx → { ioc, app/-history.js, Provider }。bridge/*.electron.js は `window.nodeapi` に触る(import ではなく global。ESLint で bridge/*.electron.js と preload に限定)
  R5/R6: _layout.jsx →(装配モジュール経由で)ioc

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
  app 各入口(restful ルート / graphql resolver / socket _namespace)⇒ svc 能力(cradle 全体の保持可、L5)
  app/socket の domain index(コネクタ)⇒ peers 保持件(_sender 駐地・同 domain)
  mcps tool handler(args, cradle) ⇒ svc 能力・sender 葉★(駐地 app/socket/mcps/_sender/)(P4。cradle 全体を受領)
  svc ⇒ redis 能力・pgsql 能力・logger・(能動送信を持つ domain の)sender 葉★
  redis 能力 ⇒ redis 接続 / pgsql 能力 ⇒ pgsql 接続(ioc 定義の adapter)
  sender 葉 ⇒ peers 保持件 / plugins/socket.js(装配時)⇒ corsConfig
  禁止: svc ⇒ app / redis ⇔ pgsql(ダム層は対等)/ 誰も ⇒ mcps(app/socket は mcps を永遠に呼ばない、L8)/ app ⇒ redis・pgsql 直消費(必ず svc 経由)

R2 elec main:
  ipc(handle / on・menu)⇒ svc(cradle 全体の保持可)
  ipc 駐地の notifyRenderer・requestRenderer ⇒ windowManager(windows 駐地)
  svc ⇒ storage 能力・gateway sender 葉・notifyRenderer / requestRenderer★(svc は ipc を識らない、P2)
  gateway mcps index(接続所有者)⇒ handlers 表★(svc 駐地)・conn 保持件(自層)(P3 / P5)
  gateway sender 葉 ⇒ conn 保持件 / storage 能力 ⇒ electron-store / 入口 main/index.js ⇒ windowManager(装配後)
  禁止: storage ⇔ gateway(ダム層は対等)/ renderer コンテナとの相互認識(L6)

R3 elec renderer(窓)/ R4 elec web CSR(タブ):
  app(routes / components)⇒ svc。store へは読取専用の購読のみ(L3・L5 豁免③)
  bridge 受信部(on)⇒ handlers 表★(svc 駐地)(P2 入方向 / P3)
  svc ⇒ store 書込・gateway sender 葉・toMain★(bridge 駐地)(P2 ミラー)
  store(persist)⇒ persister★(bridge 駐地)(§8 永続化)
  gateway の socket domain index(接続所有者)⇒ handlers 表★・conn(R4 は制御チャネルも自前保持、P6)/ sender 葉 ⇒ conn
  バリアント差: .electron = nodeapi 経由 / .web = Web Storage・HTTP / socket の同シグネチャ実装(L7-L)
  禁止: components ⇒ store 書込 / app ⇒ gateway 直消費 / store ⇔ gateway(ダム層は対等)

R5 expo native / R6 expo web:
  app ⇒ svc。store へは読取専用の購読のみ
  svc ⇒ store 書込・gateway sender 葉
  store ⇒ persister★(bridge 駐地。.native = AsyncStorage / .web = Web Storage)
  gateway の socket domain index(接続所有者)⇒ handlers 表★(svc 駐地)・conn / sender 葉 ⇒ conn
  注: expo の bridge に入口役はない(受信は gateway。bridge は葉の定義処のみ)

無環の実例(P5): gateway.index ⇒ handlers ⇒ svcTask ⇒ sender ⇒ conn — 層粒度では gateway ↔ svc の往復に見えるが、resolver 粒度では DAG。
```

### 3.4 G3 実行時の代表連鎖

```text
装配系(1回きり、iron-law L6 順序):
  R1: dotenv → ioc 全量登録 → cors → plugins → autoload(app)→ mcps/index → listen()
  R2: app.whenReady → ioc → WindowManager(createWindowN、preload 指定)
  R3/R4: ioc → Provider → render() / R5/R6: ioc → Provider → Router マウント
  resolve は全て装配完了後(PROXY の遅延)

要求系(冒頭4行図の骨格):
  R1: Client → app(restful | graphql | socket)→ svc →(cache-aside: redis.get → MISS → pgsql → redis 書き戻し)→ 応答
  R2: renderer 発 invoke → preload(nodeapi)→ ipc.handle → svc → storage / gateway → 返信
  R3〜R6: UI → app → svc → store 書込 / gateway 送信

プッシュ系(注入葉の上を逆向きに走る):
  main → renderer: svc(main)→ notifyRenderer(ipc)→ webContents.send → preload → bridge(on)→ handlers 表(svc)→ store / svc → UI 購読反映
  main → renderer 要求: svc(main)→ requestRenderer(ipc。reqId 表は ipc 内部)→ … → bridge → svc → nodeapi.send('$reply')→ ipc が表引き resolve(P2 乙)
  renderer → main: svc(renderer)→ toMain(bridge)→ nodeapi.invoke → ipc → svc(main)
  server → client: svc / mcps(magmid)→ sender(app/socket の domain 直下 _sender/ 駐地)→ socket.io → gateway mcps index(magdev)→ handlers 表(svc)→ 業務 → ack エンベロープ返送

永続化系(§8):
  store(zustand persist)→ persister(bridge 駐地・ioc 登録)
    [R3 .electron] → nodeapi.invoke → main/ipc → svc(main)→ storage(electron-store)
    [R4/R6 .web] → Web Storage / [R5 .native] → AsyncStorage

MCP 指令系(全経路。②は①の後の順序実行):
  Agent(MCP クライアント = LLM ホスト)
    --MCP--> magmid mcps tool handler(args, cradle)(tool は非登録の素モジュール、P4)
      ① cradle.svc….prepare(args)(svc、magmid)
      ② cradle.mcpsRequest(clientId, 'cmd:xxx', pre)(sender 葉。駐地 = app/socket/mcps/_sender/index.js、コンテナ中介)
    --socket.io emitWithAck--> magdev 側 gateway mcps index(R2 デスクトップ = main 単点保持 / R4 タブごと / R5・R6 gateway 直結、P6)
    → handlers 表(svc 駐地)の表引き実行 → svc → store / storage / …
    → ack エンベロープの返送 → request() の Promise 解決 → MCP 応答 → Agent
  オフライン時: peers に不在 → reject(new Error('peer offline: …'))(P1)

接続確立系(§4.5):
  UI → app → svc.connect() → gateway conn 所有者(conn 書込)→ ハンドシェイク(auth に deviceId + meta)→ magmid app/socket/mcps/index.js(接続受理・peers 登録)
  `$connect` / `$disconnect` → handlers 表 → store.connState → UI(接続状態の UX 浮上は既裁)
```

### 3.5 誤読防止

- 「ioc ↔ 各層」という双方向表記は誤り。G1 は「入口 → ioc → 各層」の一方向であり、G2 に ioc は節点として現れない(コンテナは中介機構)。実装側・消費側が共に依存するのは types/cradle.doc.js の契約である(iron-law L7-D)。
- 「mcps → app」とは書かない(iron-law L8「app/socket ↮ mcps は恒久 import ゼロ」)。正しくは mcps tool ⇒ svc・sender 葉(sender の駐地が app/socket にあるだけで、層としての app への依存ではない)。
- bridge は二義を持つ: elec renderer では入口(main プッシュの受信 → handlers 表)+ 葉の定義処(toMain・persister)。expo では葉の定義処のみ(入口役なし。受信は gateway)。
- windows/ は入口でも svc でもダム層でもない基盤能力(WindowManager はコンテナ登録され、ipc 駐地の notifyRenderer / requestRenderer と入口 main/index.js が消費する)。preload は層ではなく配線(ipcRenderer の唯一の駐地・無コンテナの規約ロード物、L5 豁免①)。
- ダム層は対等・互いを呼ばない(redis ⇔ pgsql、storage ⇔ gateway、store ⇔ gateway)。入口層も対等・互いを呼ばない。

## 4. IoC 実装細則

### 4.1 登録ヘルパ

```js
// shared パッケージが提供、六端共用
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

用例: `regStrict(c, { mcpsPeers, mcpsEmit, mcpsRequest })`、`regStrict(c, { pgsql }, { disposer: (sql) => sql.end() })`。

テストコードに限り、コンテナ登録の上書き(スタブ差し替え)は `asValue(stub)` を直用してよい(iron-law L1 のテスト豁免)。

### 4.2 Cradle 契約(依存倒置の実現)

- `types/cradle.doc.js` に全登録キーの typedef を集約する。実装側と消費側が同じ一枚を参照する(iron-law L7-D)。

```js
// types/cradle.doc.js(抜粋の例示)
/**
 * @typedef {object} Cradle
 * @property {import('./logger.doc.js').Logger} logger
 * @property {(id: string, ev: string, p?: unknown) => void} mcpsEmit
 * @property {(id: string, ev: string, p?: unknown, ms?: number) => Promise<unknown>} mcpsRequest
 */
```

- ファクトリは `Pick` で最小依存面を明示する(iron-law L7-I):

```js
/** @param {Pick<import('../types/cradle.doc.js').Cradle, 'store' | 'svcTask'>} deps */
export function commandHandlers({ store, svcTask }) { /* … */ }
```

### 4.3 ioc/ ディレクトリ

- `ioc/index.js`: 装配と export の専任 — コンテナ構築(PROXY)、横断登録(logger / config / corsConfig 等)、各登録器の順次呼出。fastify 側は同時に `@fastify/awilix` を装配する(`disposeOnClose: true`)。
- `ioc/<domain>/<business>/index.js`: 業務別登録器。`regStrict` でその business の svc / redis / pgsql capability、handlers 表、gateway 件などの具名ファクトリを列挙する。ディレクトリ + index.js 形にするのは、将来 `{<dir>, <file>}` を並置して拡張できるようにするため。
- 制御 domain の登録器は `ioc/mcps/index.js`(business 細分なし): mcpsPeers / mcpsEmit / mcpsRequest と svc/socket/mcps の capability を登録する。
- 層間 import は ioc/ にのみ出現する(iron-law L4)。登録は明示であり自動スキャンしない(iron-law L7-O)。

### 4.4 React 接合

- React 樹の中へはコンテナを props で配らない。ルート(elec: `__root.jsx` / expo: `_layout.jsx`)に Context Provider を1枚置き、ioc で構築したコンテナを value として渡す。
- コンポーネントは `useContainer()`(Context を読むだけの薄い hook)で cradle を取る(入口特権、iron-law L5 豁免③)。ランタイム : コンテナ : Provider = 1 : 1 : 1(iron-law L6)。
- React Context と awilix は衝突しない: Context は「コンテナへの参照を樹に配布する手段」にすぎず、awilix は React を関知しない(役割が直交)。awilix の browser ビルドは renderer / web CSR / expo native / web で動作実証済み(magdev-tree §3)。
- コンポーネントは store に読取専用で購読する(zustand vanilla store + `useStore(store, selector)`)。一切の書込は svc 経由。

### 4.5 装配順序

- ioc 全量登録 → プロトコル / 入口の装配 → `listen()` / `render()` / Router マウント(iron-law L6)。
- 接続のハンドシェイクは UI が起動する: app → svc.connect() → gateway。resolve は全て装配完了後に発生する(PROXY の遅延により登録順序に免疫)。

## 5. 通信の定型パターン(P1–P6)

### P1 sender 注入型(サーバが指令を発する)

- app/socket の domain index が Server(物理コネクタ)と接続受理を持つ。`_sender/index.js` に具名ファクトリ三点を内蔵: peers 保持件(`function mcpsPeers() { return new Map(); }`)、`mcpsEmit`(fire-and-forget)、`mcpsRequest`(`socket.timeout(ms).emitWithAck`、返値がそのまま Promise)。ioc が登録し、mcps tool が cradle 経由で実行する。
- app/socket ↮ mcps は恒久 import ゼロ。コンテナ中介。
- sender のオフライン意味論: 対象が peers に不在 → `reject(new Error('peer offline: …'))`。

### P2 notifyRenderer / requestRenderer 型(elec main ↔ renderer)

- 出方向単方向: ipc が `notifyRenderer` を定義(WindowManager で窓を特定する webContents.send のラッパ)、ioc が登録、svc が注入されて実行 — svc は ipc を識らない。
- 出方向要求(既裁の乙案): `requestRenderer` は reqId で関連付け、既存の invoke / on / send 三プリミティブを再利用する。関連表は ipc / bridge の内部に封じ、業務コードから不可視(伝送層内部の関連付けは常態であり、iron-law L3 と衝突ゼロ):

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
// bridge 側は { reqId, payload } を受領 → svc 処理 → nodeapi.send('$reply', { reqId, ok, data|error })
// ipc 側の $reply 監視が表引きで resolve / reject し、タイマを解除する
```

- renderer 出方向のミラー: bridge が `toMain` を定義(electron バリアントは `window.nodeapi` のラッパ。web バリアントは HTTP / socket で同シグネチャ実装)、ioc が登録、svc が注入されて実行。

### P3 handlers 表型(クライアントが指令を受ける)

- svc がディスパッチ表ファクトリ(イベント名 → 業務関数)を定義する。gateway / bridge はこの表を注入され、イベント到達時に表引き実行し、返値を ack にする。
- 表は svc 層であり、store を注入できる — 接続状態のためにファクトリを分割する必要はない:

```js
/** @param {Pick<Cradle, 'store' | 'svcTask'>} deps */
export function commandHandlers({ store, svcTask }) {
  return {
    $connect:    () => store.getState().setConn(true),
    $disconnect: () => store.getState().setConn(false),
    'cmd:xxx':   (p) => svcTask.doXxx(p),
  };
}
```

- 接続状態は必ず UX に浮上させる(既裁): `$connect` / `$disconnect` → store.connState → UI。

### P4 mcps tool 素モジュール

- tool はコンテナに入れない(誰も tool を注入しない。iron-law L5 豁免①):

```js
export const name = 'do-something';
export const schema = /* fastify-mcp が要求する入力スキーマ */;
/** @param {object} args @param {import('../types/cradle.doc.js').Cradle} cradle */
export async function handler(args, cradle) {
  const pre = await cradle.svcSocketMcpsCap0.prepare(args);
  return cradle.mcpsRequest(args.clientId, 'cmd:xxx', pre);
}
```

- mcps/index.js が装配時に `(args) => handler(args, diContainer.cradle)` を束縛する。servers / tools はファイルシステム規約で自動スキャン(サーバ側は非バンドルの Node であり readdir が可能)。

### P5 gateway スパースミラー(クライアント)

- gateway は fast-app の app/ と同構の組織を採り、最上位に fast-app 層を前置する(マイクロサービス跨ぎ + base URL の落着点)。実際に消費する端点だけをミラーし、ファイル名は両リポジトリ同座標(= パス一致)。
- socket の domain 級 index.js = 接続所有者。サーバ側の「1 domain = 1 Server = 1 物理接続」と厳密に 1:1。
- クライアント側も sender 化する(既裁 C3 乙。環の根絶はトポロジで): conn 保持件ファクトリ(`{ io: null }`、接続所有者が書込)← sender ファクトリが読取。svc には gateway 全体ではなく sender の葉を注入する。注入鎖 gateway → handlers → svc → sender → conn は無環。

### P6 制御チャネルの非特殊化

- 制御チャネルは `app/socket/mcps` という普通の domain にすぎない(業務 domain と同じ構造規則に従う。business 細分を持たない点のみ特例 — §7)。
- 全形態が MCP 制御に参加する: elec デスクトップ(main の gateway が単点保持)、elec web CSR(窓・タブごとに自前保持)、expo native / web(gateway 直結)。

## 6. チャネルプロトコル細則

- 意味論の三分: `invoke` = 要求応答、`send` = 単方向、`on` = プッシュ。
- preload: 汎用の invoke / on / send 三点 + channel ホワイトリスト検査。`contextBridge.exposeInMainWorld('nodeapi', …)` — 全リポジトリ統一名 **nodeapi**(`window.nodeapi` に触れるのは bridge/*.electron.js と preload のみ。ESLint 強制)。
- ack エンベロープの統一: `{ ok: true, data } | { ok: false, error }`。
- `$` プレフィックス = 予約イベント(`$connect` / `$disconnect` / `$reply` …)。業務イベントでの使用禁止。`$` 表エントリは fire-and-forget であり ack 意味論を持たない。
- socket.io の予約語(connect / disconnect 等は emit 禁止)は gateway が `$` 表エントリへ写像する。
- clientId(既裁 R2′):
  - ランタイム起動時に `crypto.randomUUID()` で生成し、conn 保持件(メモリ)に置く。ストレージに落とさない。六形態統一、ブラウザはタブごとに1 ID。
  - 同 ID の再接続 → サーバは無条件に旧 socket を置換(数学的に自身のゾンビ接続でしかあり得ない)。
  - **管轄は制御チャネルプロトコルに限定**(既裁 B): 一般 business socket の peers キーは各業務が独自に定義する(userId / セッション等)。再利用は強制しない。
- deviceId(既裁 R2′): 安定身元、ハンドシェイクメタデータ。elec デスクトップ = electron-store / native = AsyncStorage / ブラウザ = localStorage(タブ跨ぎ共有こそがその意味論)。
  - ハンドシェイク auth payload: `{ deviceId, app, window, platform }`。サーバ側 `peers: Map<clientId, { socket, meta }>`。
  - gateway への deviceId の到達経路: svc.connect() が storage / persister から読み**引数渡し**する(gateway に storage 能力を注入しない — ダム層は対等の維持)。
  - LLM 側は「アクティブな接続 + meta」を列挙する。リフレッシュ / 再起動を跨ぐ永続的な指名は一律 deviceId から現在の clientId を逆引きし、タスク中に clientId を保存してはならない。

## 7. サーバ側固有細則(magmid)

- cache-aside: READ = redis → MISS → pgsql → 方針に従い redis へ書き戻し → 返却。WRITE = pgsql(真実源)→ redis を失効 / 更新。ヒット判定・書き戻し方針・ホットスポット基準などの決定は svc のみが行う。redis 層は get / set(TTL) / del のみ、pgsql 層は SQL のみ。
- DB 設計: PostgreSQL は業務ごとに schema を分割し、schema 名 = business 名。DB は環境別の2本 — `prev` = 検証用(seed / fake データの投入先。テストも prev を使う)、`prod` = 正式環境(schema 構造は prev と同一)。seed.js が触ってよいのは prev のみ。
- app / svc / redis / pgsql の四層は同構: プロトコル(restful / graphql / socket)→ domain → business → capability(ファイル)。capability 粒度で 1:1 対応。三種の端点は異なる業務能力を担う(svc が端点別にファイルを分けるのは能力の差異であり、重複実装ではない)。
- restful: autoload。パスがそのまま URL、プレフィックス /restful。capability ファイルが自身のルート定義を持つ。
- graphql: domain ごとに1端点(domain の index.js が yoga を組み立て → /graphql/<domain>)。`_schema/<business>/index.js` に typeDefs + 薄い resolver を同居させ、domain index が `@graphql-tools/merge` で統合する。cradle は yoga context で注入(index.js が `fastify.diContainer.cradle` を context に置き、resolver(入口)は context から取って svc を呼ぶだけ)。subscriptions は一律 socket.io へ切替え、graphql ネイティブの購読は使わない。
- socket: domain ごとに1 Server(独立 path)= 1 物理接続 — 接続の単位は business ではなく domain。`_namespace/<business>/index.js` = 1 business = 1 namespace(論理識別子。domain の物理接続を多重化)。room = namespace 内の実行時グルーピング。autoload が拾うのは domain の index.js のみ(_namespace/ と _sender/ は非ルート接頭辞で除外され、domain index が組み立てる)。
- mcps 特例: 制御 domain(app/socket/mcps)は business 細分を持たず、受理は index.js、sender は `_sender/index.js`。svc 側は svc/socket/mcps 直下に capability を置く(ドット名は business スロット無しの `fast-app0.mcps.capability0.js`)。
- plugins/socket.js: 自製 registry(create-only・name/path 一意性検査・corsConfig 既定注入・preClose/onClose 一括停止)。fastify-socket.io(コミュニティ製)は不採用: ①メンテ停止で対応が fastify 4.x 系まで(本リポジトリは fastify 5 系)②decorator 名が `io` に固定され、domain ごとの複数 Server を登録できない — いずれも tarball 検証で確認済み。
- CORS(既裁 F3): 単一の `corsConfig` ファクトリ(env 駆動のホワイトリスト)を ioc に登録 → ① register.js が `@fastify/cors` をマウントし restful / graphql / mcp の全 fastify ルートをカバー、② plugins/socket.js が `create()` 時に corsConfig を各 Server の既定として注入(上書き可)。理由: Socket.IO は http.Server に直結して fastify のフックを迂回するため、@fastify/cors ではカバーできない。
- register.js の装配順: ioc → plugins → autoload(app)→ mcps/index。

## 8. クライアント側固有細則(magdev)

- プラットフォーム分岐: 大差異 → bridge ファイル対。import は一律拡張子なしで書き、バンドラのサフィックス解析が取捨を決める(electron: .electron/.web、expo: .native/.web、必要時のみ .ios/.android が .native に優先)。小差異 → コンパイル時定数 + デッドコード除去(electron: `__PLATFORM__`、expo: `Platform.OS`)。
- バリアントの契約・サフィックス import 禁止・テスト豁免(F1)の律は iron-law L7-L に一本化(本節では繰り返さない)。追加規則: route ファイルのプラットフォームサフィックスは禁止。alias をプラットフォーム分流に使わない。
- zustand: vanilla `createStore` を ioc ファクトリが構築。コンポーネントは Context のコンテナから `useStore` で読取専用購読。書込は必ず svc 経由(既裁 Q4)。
- 状態永続化の駐地は store/(§3.4 永続化系): store → 注入された persister(bridge 定義・ioc 登録)→ [electron] `window.nodeapi.invoke` → main/ipc → svc → storage(electron-store)/ [web] Web Storage / [expo] bridge が AsyncStorage / Web Storage に分流。
- WindowManager など windows/ の件もコンテナ登録・注入で扱う。
- 安全硬化: createWindowN は `contextIsolation: true`・`sandbox: true`・`nodeIntegration: false` を釘付け。index.html に CSP(web 構成は `connect-src` にサーバ側オリジンを列挙)。パッケージ期は @electron/fuses で runAsNode / NODE_OPTIONS 等を封鎖。
- デスクトップ構成は三コンテナ三ランタイム(main + window0 + window1)。制御接続は main のみが持つ。window0 / window1 は完全対称・相互 import なし。共有物は src/ 直下へ引き上げ(環境非依存必須)。

## 9. スタイル

- expo: NativeWind v4。electron: Tailwind v3 — 同一構文系であり、クラス名は両端で共通。
- tailwind config の content にはプラットフォームバリアント(.electron/.web、.native/.web 等)を含めること。
- theme(claude design tokens)= `magdev/shared/func-theme`(環境非依存の純能力パッケージ。横断件待遇で直 import 可)。両 app の tailwind config が同じ一枚を参照する。

## 10. テスト

- 単体: Jest。elec = projects 構成(main: node 環境 / renderer: jsdom 環境)。expo = jest-expo(全リポジトリの Jest アンカー)。ファクトリはスタブ依存の直接呼出でテストする(DI の恩恵)。消費側の単体テストはスタブ件のパラメータ注入で行い、bridge バリアントを解決しない。
- 契約テスト(iron-law L7-L): 全プラットフォームバリアントにパラメータ化実行:

```js
import * as electron from '../bridge/bridge.electron.js'; // F1 テスト豁免
import * as web from '../bridge/bridge.web.js';
describe.each([['electron', electron], ['web', web]])('bridge 契約(%s)', (_n, impl) => {
  /* 同一の断言群を両実装に走らせる */
});
```

- 合成ルート統合テスト: elec renderer の Jest project は moduleNameMapper でバリアントを指定(jsdom 既定は .web へ写像)。expo 側は jest-expo のプラットフォーム preset がネイティブ処理。
- 端点テスト(fastify): `fastify.inject`(restful / graphql)+ socket.io client(socket / subscriptions)。seed は `scripts/seed.js` + `@faker-js/faker` で `prev` DB へ投入(business 別 schema、schema 名 = business 名 — §7 DB 設計)。投入・更新・清掃を担う。
- E2E: Playwright(elec = electron 系 + web CSR 系の2 projects。expo = web のみ)。Maestro = expo native の E2E。**断線再接続のユースケースは必ずカバー**(登記リスク⑤)。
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
  - `window.nodeapi` は bridge/*.electron.js と preload のみ。
- 荒廃(メンテ放棄)したパッケージは一律不採用(採用前に tarball 級の検証を要す。先例: fastify-socket.io 不採用、eslint-plugin-electron 不採用)。
- .prettierrc.json(JSON 構文)+ .prettierignore(生成物を除外)をリポジトリ根に置く。

## 12. 環境変数

- fastify / electron(main 実行時と webpack 構築期): dotenv(`import 'dotenv/config'`)。
- expo: react-native-dotenv(babel プラグイン。`import { X } from '@env'`)。

## 13. 依存の紀律

- サーバ側の実行時依存 → dependencies(Docker `npm ci --omit=dev` の前提)。構築期 / デスクトップ側依存 → devDependencies。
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
- tree 文書内のドット全限定名は説明表記であり、実ファイル名の規約ではない(§2)。

---

## 付録A. 登記リスク(全て顕名。各々に緩和策あり、未登記なし)

| # | リスク | 緩和 | 状態 |
|---|------|------|------|
| ① | gateway ↔ mcps のイベントプロトコルが両リポジトリを跨ぎ、乖離の可能性 | 契約 typedef + 契約テスト。**リポジトリ間同期機構は未定**(契約パッケージ配布 vs 複製 + 検証スクリプト) | 長期課題、非ブロッカ |
| ② | clientId / deviceId ともクライアント自己申告であり、信頼アンカーではない | ルーティングハンドルとしてのみ扱う。auth token 設計は明示的に延期 | 延期実装 |
| ③ | fastify-mcp が fastify を dependencies に置く(パッケージング欠陥) | CI `npm ls fastify` で単一インスタンスを断言。分岐時は overrides 候補 | 緩和済み・未根絶 |
| ④ | expo `"type": "module"` のツールチェーン残余リスク | `.cjs` / `.mjs` の逃し弁(§1) | 低リスク |
| ⑤ | Cloud Run / SAE が WS に時限を課し、接続が周期的に切られる | 設計層で免疫(同ランタイム再接続・メモリ上 clientId 不変・同 ID 置換)。E2E は断線再接続を必ずカバー | 実装品質に依存 |
