# code-style.md — magmid / magdev 共通编码规约

> 效力次于 iron-law.md;本文书是铁律的实装细则与定型模式集。
> 目录结构与依赖清单见 magmid-tree-dependency.md / magdev-tree-dependency.md。

---

## 1. 语言・模块・文件

- 全仓 JS + JSDoc,不使用 TypeScript(tsc 仅作类型检查)。jsconfig.json 每 workspace 一份。
- ESM 基准:两仓所有 package.json 均 `"type": "module"`。
  与工具链冲突时按文件降级 `.cjs` / 升格 `.mjs`(逃生舱,仅限配置文件)。
- 页面 / 组件一律 `.jsx`;其余源码 `.js`;配置文件按需 `.mjs` / `.cjs`。
- YAML 配置保留 `.yml` / `.yaml` 扩展名,内容用 JSON 语法书写。
- 文档与内容渲染:纯 Markdown + Mermaid(react-markdown),不用 MDX。

## 2. 命名与占位

- 占位符从 0 起计:fast-app0 / domain0 / business0 / capability0;
  序号仅示意「不同」,不同子树同号不代表同一实体。
- 层级语义:domain(域)> business(业务)> capability(能力单元)。
- fastify 侧文件全限定名以 `.` 连接:`fast-app0.domain0.business0.capability0.js`。
- 非路由前缀:`-` 与 `_` 开头的文件 / 目录被路由扫描机制忽略
  (autoload `ignorePattern: /(^|[/\\])[-_]/`;TanStack `routeFileIgnorePrefix: '-'`;
  Expo Router `_` 官方惯例)。
- cradle 键 = 工厂函数名(iron-law L1);推荐由驻地坐标机械导出,
  例:`app/socket/mcps/connector/_sender.js` 内
  `mcpsConnectorPeers` / `mcpsConnectorEmit` / `mcpsConnectorRequest`。

## 3. 分层总纲(四端同构)

```text
fastify:        app(restful/graphql/socket)・mcps → svc → redis / pgsql
elec main:      ipc                              → svc → storage / gateway
elec renderer:  app・bridge                      → svc → store / gateway
expo:           app                              → svc → store / gateway
```

- 入口层可多个、互相平级、thin、零业务;哑层平级、互不调用、保持纯。
- gateway 双角色注记:纯传输 + 查表分发(P3),零业务,「哑层」性质不变。
- 跨层衔接一律经容器(iron-law L4);上图箭头表达的是**运行时调用方向**,
  不是 import 方向(import 已坍缩到 ioc)。

## 4. IoC 实装细则

### 4.1 注册助手

```js
// shared 包提供,六端共用
import { asFunction, Lifetime } from 'awilix';

/**
 * 对象 shorthand 注册:属性键即字面量(压缩安全),dev 断言键 === fn.name。
 * 默认 singleton;需 TRANSIENT / disposer 时经 opts 覆写。
 * @param {import('awilix').AwilixContainer} c
 * @param {Record<string, Function>} entries  一律以 { fnName } shorthand 传入
 * @param {{ lifetime?: string, disposer?: (v: any) => unknown }} [opts]
 */
export function regStrict(c, entries, opts = {}) {
  const resolvers = {};
  for (const [key, fn] of Object.entries(entries)) {
    if (process.env.NODE_ENV !== 'production' && key !== fn.name) {
      throw new Error(`ioc key mismatch: ${key} !== ${fn.name}`);
    }
    let r = asFunction(fn, { lifetime: opts.lifetime ?? Lifetime.SINGLETON });
    if (opts.disposer) r = r.disposer(opts.disposer);
    resolvers[key] = r;
  }
  c.register(resolvers);
}
```

用例:`regStrict(c, { mcpsConnectorPeers, mcpsConnectorEmit, mcpsConnectorRequest })`;
`regStrict(c, { pgsql }, { disposer: (sql) => sql.end() })`。

### 4.2 Cradle 契约(依赖倒置的落地)

- `types/cradle.js` 聚合全部注册键的 typedef;实现方与消费方同引一份(iron-law L7-D)。

```js
// types/cradle.js(节选示意)
/**
 * @typedef {object} Cradle
 * @property {import('./logger.js').Logger} logger
 * @property {(id: string, ev: string, p?: unknown) => void} mcpsConnectorEmit
 * @property {(id: string, ev: string, p?: unknown, ms?: number) => Promise<unknown>} mcpsConnectorRequest
 */
```

- 工厂以 `Pick` 明示最小依赖面(iron-law L7-I):

```js
/** @param {Pick<import('../types/cradle.js').Cradle, 'store' | 'svcTask'>} deps */
export function commandHandlers({ store, svcTask }) { /* … */ }
```

### 4.3 ioc/ 目录

- `ioc/index.js`:装配与导出专任 —— 建容器(PROXY)、横断注册(logger / config /
  corsConfig 等)、按序调用各注册器。fastify 侧同时装配 `@fastify/awilix`
  (`disposeOnClose: true`)。
- `ioc/<domain>/<business>.js`:业务别注册器,`regStrict` 罗列该 business 的
  svc / redis / pgsql capability、_sender、handlers 表、gateway 件等具名工厂。
- 跨层 import 仅出现在 ioc/(iron-law L4);注册显式、不自动扫描(iron-law L7-O)。

### 4.4 React 接合

- 每领域一个 Context Provider 持容器;组件经 `useContainer()` 取 cradle
  (入口特权,iron-law L5 豁免③)。
- 组件对 store 只读订阅(zustand vanilla store + `useStore(store, selector)`);
  一切写入经 svc。

### 4.5 装配时序

- ioc 全量注册 → 协议 / 入口装配 → `listen()` / `render()` / Router 挂载(iron-law L6)。
- 连接握手由 UI 触发:app → svc.connect() → gateway;
  resolve 全部发生在装配完成后(PROXY 惰性保证,注册顺序免疫)。

## 5. 通信定型模式(P1–P6)

### P1 sender 注入型(服务端发指令)

- app/socket 的 business 持 Server 与接续受理;`_sender.js` 内置具名工厂三件:
  peers 持有件(`function mcpsConnectorPeers() { return new Map(); }`)、
  `emit`(fire-and-forget)、`request`(`socket.timeout(ms).emitWithAck`,
  返回值即 Promise)。ioc 注册,mcps tool 经 cradle 执行。
- app/socket ↮ mcps 恒零 import,容器中介。
- sender 离线语义:目标不在 peers → `reject(new Error('peer offline: …'))`。

### P2 notifyRenderer / requestRenderer 型(elec main ↔ renderer)

- 出站单向:ipc 定义 `notifyRenderer`(经 WindowManager 定窗的 webContents.send
  包装),ioc 注册,svc 注入执行 —— svc 不识 ipc。
- 出站请求(既裁方案乙):`requestRenderer` 以 reqId 关联,复用既有
  invoke / on / send 三原语;关联表封装于 ipc / bridge 内部,业务代码不可见
  (传输层内部关联是常态,与 iron-law L3 零冲突):

```js
// main/ipc 内部示意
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
// bridge 侧收到 { reqId, payload } → svc 处理 → elecapi.send('$reply', { reqId, ok, data|error })
// ipc 侧 $reply 监听查表 resolve / reject 并清定时器
```

- renderer 出站镜像:bridge 定义 `toMain`(electron 变体包装 `window.elecapi`;
  web 变体以 HTTP / socket 提供同签名实现),ioc 注册,svc 注入执行。

### P3 handlers 表型(客户端收指令)

- svc 定义调度表工厂(事件名 → 业务函数);gateway / bridge 注入该表,
  事件到达查表执行,返回值作 ack。
- 表即 svc 层,可注入 store —— 连接状态无需拆厂:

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

- 连接状态必须浮出 UX(既裁):`$connect` / `$disconnect` → store.connState → UI。

### P4 mcps tool 素模块

- tool 不入容器(无人注入它;iron-law L5 豁免①):

```js
export const name = 'do-something';
export const schema = /* fastify-mcp 所需的入参 schema */;
/** @param {object} args @param {import('../types/cradle.js').Cradle} cradle */
export async function handler(args, cradle) {
  const pre = await cradle.svcSocketMcpsConnectorCap0.prepare(args);
  return cradle.mcpsConnectorRequest(args.clientId, 'cmd:xxx', pre);
}
```

- mcps/index.js 装配时绑定 `(args) => handler(args, diContainer.cradle)`;
  servers / tools 经文件系统约定自动扫描(服务端非打包 Node,readdir 可行)。

### P5 gateway 稀疏镜像(客户端)

- gateway 采 fast-app 的 app/ 同构组织,顶层前置 fast-app 层
  (跨微服务 + base URL 落位),只镜像实际消费的端点;点缀文件名两仓同坐标。
- socket 的 business 级 index.js = 连接所有者,与服务端
  「1 business = 1 Server = 1 物理连接」严格 1:1。
- 客户端同样 sender 化(既裁 C3 乙,环根除拓扑):
  conn 持有件工厂(`{ io: null }`,连接所有者写入)← sender 工厂读取;
  svc 注入 sender 叶子而非 gateway 实体。
  注入链 gateway → handlers → svc → sender → conn,无环。

### P6 控制通道无特殊化

- 控制通道即 `app/socket/mcps/connector` 这一普通 business。
- 全形态参与 MCP 控制:elec 桌面(main/gateway 单点持有)、
  elec web CSR(每窗每标签自持)、expo native / web(gateway 直连)。

## 6. 通道协议细则

- 语义三分:`invoke` = 请求响应;`send` = 单向;`on` = 推送。
- preload:通用 invoke / on / send 三件 + channel 白名单校验;
  `contextBridge.exposeInMainWorld('elecapi', …)` —— 全仓统一名 **elecapi**
  (`window.elecapi` 仅 bridge/*.electron.js 与 preload 可触,ESLint 强制)。
- ack 信封统一:`{ ok: true, data } | { ok: false, error }`。
- `$` 前缀 = 保留事件(`$connect` / `$disconnect` / `$reply` …),业务事件禁用;
  `$` 表项 fire-and-forget、无 ack 语义。
- socket.io 保留字(connect / disconnect 等禁 emit)由 gateway 映射到 `$` 表项。
- clientId(既裁 R2′):
  - 领域启动时 `crypto.randomUUID()`,存于 conn 持有件(内存),不落存储;
    六形态统一,浏览器每标签一 ID。
  - 同 ID 重连 → 服务端无条件替换旧 socket(数学上只能是自身僵尸连接)。
  - **辖域限定为控制通道协议**(既裁 B):一般 business socket 的 peers 键
    由各业务自定义(userId / 会话等),不强制复用。
- deviceId(既裁 R2′):稳定身份,握手元数据;
  elec 桌面 = electron-store / native = AsyncStorage / 浏览器 = localStorage
  (跨标签共享恰为其语义)。
  握手 auth payload:`{ deviceId, app, window, platform }`;
  服务端 `peers: Map<clientId, { socket, meta }>`。
  LLM 侧列举「活体连接 + meta」;跨刷新 / 跨重启的持久指认一律经
  deviceId 反查当前 clientId,任务中不得存 clientId。

## 7. 服务端固有细则(magmid)

- cache-aside:READ = redis → MISS → pgsql → 按策略回写 redis → 返回;
  WRITE = pgsql(真相源)→ 失效 / 刷新 redis。
  命中判定、回写策略、热点标准等决策只在 svc;
  redis 层只 get / set(TTL) / del,pgsql 层只 SQL。
- app / svc / redis / pgsql 四层同构:协议(restful/graphql/socket)→ domain
  → business → capability(文件),capability 粒度 1:1 对应;
  三种端点承载不同业务能力(svc 按端点分文件是能力差异,不是重复实现)。
- restful:autoload,路径即 URL,前缀 /restful,capability 文件自带路由。
- graphql:每 business 一端点(index.js 组装 yoga → /graphql/<d>/<b>);
  `_schema/` 内 typeDefs + 瘦 resolver 同文件;
  cradle 经 yoga context 注入(index.js 将 `fastify.diContainer.cradle` 放入
  context),resolver(入口)经 context 取用后只调 svc。
  subscriptions 一律改走 socket.io,不用 graphql 原生订阅。
- socket:每 business 一 Server(独立 path)= 一条物理连接;
  `_namespace/` 每文件一 namespace(逻辑标识,多路复用同一物理连接);
  room = namespace 内运行时分组。socket business 的 index.js 经 autoload 装载。
- plugins/socket.js:自研 registry(create-only;fastify-socket.io 弃用,
  实证:decorator 硬编码 `io`、fastify 4.x 钉死)。
- CORS(既裁 F3):单一 `corsConfig` 工厂(env 驱动白名单)注册于 ioc →
  ① register.js 挂 `@fastify/cors` 覆盖 restful / graphql / mcp 全 fastify 路由;
  ② plugins/socket.js 在 `create()` 时注入 corsConfig 为各 Server 默认(可覆写)。
  理由:Socket.IO 直挂 http.Server,绕过 fastify 钩子,@fastify/cors 罩不到。
- register.js 装配顺序:ioc → plugins → autoload(app)→ mcps/index。

## 8. 客户端固有细则(magdev)

- 平台分歧:大差异 → bridge 文件对,import 一律不带扩展名,构建器后缀解析定取舍
  (electron: .electron/.web;expo: .native/.web,必要时 .ios/.android 优先于 .native);
  小差异 → 编译期常量 + 死代码消除(electron: `__PLATFORM__`;expo: `Platform.OS`)。
- 生产代码禁止显式 import 平台后缀文件;`*.test.js` 与 end2end/ 豁免
  (既裁 F1;契约测试的存在意义即并排验证变体)。
  route 文件禁止平台后缀;alias 不用于平台分流。
- zustand:vanilla `createStore` 由 ioc 工厂建;组件经 Context 容器 `useStore`
  只读订阅;写入必经 svc(既裁 Q4)。
- 状态持久化:store → 注入的 persister(bridge 定义、ioc 注册)
  → [electron] `window.elecapi.invoke` → main/ipc → svc → storage(electron-store)
  → [web] Web Storage;[expo] bridge 分流 AsyncStorage / Web Storage。
- WindowManager 等 windows/ 件亦经容器注册与注入。
- 安全硬化:createWindowN 钉死 `contextIsolation: true`・`sandbox: true`・
  `nodeIntegration: false`;index.html 含 CSP(web 构建 `connect-src` 列入服务端源);
  打包期 @electron/fuses 封锁 runAsNode / NODE_OPTIONS 等。
- 桌面构成三容器三领域(main + window0 + window1),控制连接唯 main 持有;
  window0 / window1 完全对称、互不 import,共享物上提 src/ 直下(须环境无关)。

## 9. 样式

- expo: NativeWind v4;electron: Tailwind v3 —— 同语法系,类名互通。
- tailwind config 的 content 须包含平台变种(.electron/.web、.native/.web 等)。
- theme(claude design tokens)= `magdev/shared/func-theme`(环境无关纯能力包,
  横断件待遇直 import),两端 tailwind config 同引一份。

## 10. 测试

- 单元:Jest。elec = projects(main: node 环境 / renderer: jsdom 环境);
  expo = jest-expo(全仓 Jest 锚点)。
  工厂以桩依赖直调测试(DI 红利);消费方单测经参数注入桩件,不解析 bridge 变体。
- 契约测试(iron-law L7-L):对全部平台变体参数化执行:

```js
import * as electron from '../bridge/bridge.electron.js'; // F1 测试豁免
import * as web from '../bridge/bridge.web.js';
describe.each([['electron', electron], ['web', web]])('bridge 契约(%s)', (_n, impl) => {
  /* 同一套断言跑两份实现 */
});
```

- 组合根集成测试:elec renderer 的 Jest project 以 moduleNameMapper 指定变体
  (jsdom 默认映射 .web);expo 侧 jest-expo 平台 preset 原生处理。
- 端点测试(fastify):`fastify.inject`(restful / graphql)+ socket.io client
  (socket / subscriptions);seed 经 `scripts/seed.js` + `@faker-js/faker`
  注入 seed schema(namespace 以 fast-app 名命名),负责导入・更新・清扫。
- E2E:Playwright(elec = electron 系 + web CSR 系两 projects;expo = 仅 web);
  Maestro = expo native E2E。**断线重连用例必须覆盖**(登记风险⑤)。
- babel:单文件 + `api.env('test')` 分支(Jest 自动置 BABEL_ENV=test,
  官方分流机制;不拆 build/jest 双文件,既裁)。

## 11. Lint / Format

- ESLint v9 flat config,每仓根一枚集约,两仓同构。
- 四件套:eslint + @eslint/js(recommended)+ prettier + eslint-config-prettier(置最后);
  不用 eslint-plugin-prettier,格式检查独立 `prettier --check`。
- 按 files 范围追加:
  - `apps/expo-app/**` → eslint-config-expo;
  - magmid 全部 src/** 与 elec `src/main/**` → eslint-plugin-security(既裁扩展);
  - elec `src/renderer/**` → eslint-plugin-react-hooks。
- 边界执法(no-restricted-imports / no-restricted-globals):
  - 跨层 import 仅 ioc/(iron-law L4);
  - 平台后缀显式 import 禁令 + 测试豁免(F1);
  - `window.elecapi` 仅 bridge/*.electron.js 与 preload。
- 生态荒废包一律不采用(采用前须 tarball 级核实,先例:fastify-socket.io 弃用)。
- .prettierrc.json(JSON 语法)+ .prettierignore(排除生成物)置仓根。

## 12. 环境变量

- fastify / electron(main 与 webpack 构建期):dotenv(`import 'dotenv/config'`)。
- expo:react-native-dotenv(babel 插件,`import { X } from '@env'`)。

## 13. 依赖纪律

- 服务端运行时依赖 → dependencies(Docker `npm ci --omit=dev` 前提);
  构建期 / 桌面端依赖 → devDependencies。
- 应用不 peer 化(fast-app / elec-app / expo-app 是部署单元);
  shared 包零 fastify 依赖(环境无关铁则的自答;类型标注走 JSDoc 类型引用,
  由 workspace 提升解析)。
- overrides 极简:仅真单例(react / react-native 以 Expo SDK 锁版为基准;
  fastify 为分叉之日的合法候补),能不用则不用。
- shared/func-*:源码直发(不预构建,Metro / webpack / Node 直接消费),
  scope 按仓(`@magmid/func-app0`、`@magdev/func-app0`、`@magdev/func-theme`)。
- CI 断言:`npm ls fastify` 单实例(iron-law 红线信号)。

---

## 附录 A. 登记风险(全部显名,各有缓解,无一未登记)

| # | 风险 | 缓解 | 状态 |
|---|------|------|------|
| ① | gateway ↔ mcps 事件协议横跨两仓,存在漂移可能 | 契约 typedef + 契约测试;**跨仓同步机制未定**(契约包发布 vs 复制 + 校验脚本) | 长期课题,不阻塞 |
| ② | clientId / deviceId 均客户端自报,非信任锚 | 仅作路由句柄;auth token 设计显式延后 | 延后实装 |
| ③ | fastify-mcp 把 fastify 放 dependencies(打包缺陷) | CI `npm ls fastify` 断言单实例;分叉时 overrides 候补 | 已缓解未根除 |
| ④ | expo `"type": "module"` 工具链残余风险 | `.cjs` / `.mjs` 逃生舱(§1) | 低风险 |
| ⑤ | Cloud Run / SAE 对 WS 有时限,连接被周期性掐断 | 设计层免疫(同领域重连、内存 clientId 不变、同 ID 替换);E2E 必须覆盖断线重连 | 依赖实现质量 |
