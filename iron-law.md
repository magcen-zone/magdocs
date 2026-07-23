# iron-law.md — magmid / magdev 共通铁律

> 适用范围:magmid(服务端 monorepo)与 magdev(客户端 monorepo)全体 workspace。
> 铁律为最高约束,任何代码、评审、生成物不得违反;例外仅限律文内明示的豁免。
> 细则与定型模式见 code-style.md;目录结构与依赖清单见 magmid-tree-dependency.md / magdev-tree-dependency.md。

---

## L1 函数式与注册律

- 全仓函数式风格。IoC 注册一律 `asFunction`;`asValue` / `asClass` 全面不用
  (常量、实例、第三方对象一律包成具名工厂)。
- 工厂必须是具名函数;resolver 名 = 工厂函数名。
- 注册必须使用对象字面量键(生产构建会 mangle 函数名,运行时 `fn.name` 不可依赖):

  ```js
  c.register({ d0B0Emit: asFunction(d0B0Emit).singleton() });
  ```

  dev 构建以 `regStrict` 包装断言「字面量键 === fn.name」(dev 无压缩,断言有效;
  prod 为空操作);minifier 的 `keep_fnames` 可作双保险,但不得作为正确性前提。
- 匿名函数、箭头函数不得注册(键即注入名,必须全仓 grep 可达)。

## L2 注入模式与生命周期律

- 注入模式全端固定 PROXY;CLASSIC 禁用
  (压缩即坏;Hermes 的 `Function.prototype.toString()` 返回 `[bytecode]`,均已实证)。
- awilix 默认 lifetime = TRANSIENT。有状态工厂(连接、peers、store、holder 等)
  必须显式 `.singleton()`。
- 有生命周期的资源(pgsql / redis / socket 等)注册时必须携 `.disposer()`;
  fastify 侧经 `@fastify/awilix` 的 `disposeOnClose: true` 自动释放。
  fastify onClose 为 LIFO:容器最后 dispose → socket 先断、连接后释,顺序天然正确。

## L3 驻地律(业务与通信)

- svc = 业务逻辑唯一驻地。
- main↔renderer 的 IPC 函数(`invoke` / `on` / `send` 等)唯二驻地:
  `main/ipc/` 与 `renderer/windowN/bridge/`。
  preload 是这套 API 的定义处(ipcRenderer 唯一栖身地),不是第三个使用处。
- 对服务器的通信驻地是 gateway;IPC 通道与服务器通道互不相干,不得混居。
- `window.elecapi` 只允许出现在 `bridge/*.electron.js` 与 preload(ESLint 强制)。
- store 写入必经 svc;React 组件对 store 仅只读订阅(hook 订阅 = 视图绑定,属 L5 豁免③)。
- 层间依赖永远单向;任何两层不得互相 import。
  逆向数据流一律 =「执行注入进来的函数」。

## L4 依赖方向与容器中介律

- 跨层引用一律经容器;直 import 仅剩横断件
  (constants / helpers / types / error / logger)与同层内部。
- ioc/ 是唯一允许跨层 import 的位置(组合根特权);
  ESLint `no-restricted-imports` 按 files 范围机械强制。
- 注册权唯 ioc:工厂定义于职责驻地
  (notifyRenderer 定义于 ipc、elecapi 包装与 persister 定义于 bridge、
  _sender 定义于 app/socket),由 ioc import 并注册;入口层不注册自身。
- 包世界收窄(npm 包不是层,不受本律辖;第三方与 shared/func-* 同待遇):
  - 纯能力包(纯函数、常量、design tokens):横断件待遇,任何层直 import;
  - 有状态 / 需注入 / 有生命周期的包能力:由 ioc 以具名工厂包装注册,
    消费方经 cradle 取(postgres.js、node-redis 即此类);
    包装工厂直 import 其驱动(adapter imports its driver)。
  - shared 包内部禁建容器、禁触 cradle;只导出纯函数与纯工厂,
    依赖一律消费侧注入(环境无关的前提)。

## L5 容器最大化与豁免律

- 尽量使用 awilix:凡可容器化处一律容器化,以统一风格、降低耦合。
- 豁免仅限三类(且不得违反依赖单向性):
  1. 文件约定加载物:autoload 路由、Expo Router / TanStack 页面、preload、
     各类 config、mcps tool 素模块;
  2. 无依赖纯函数 / 常量(helpers、constants、types、error 定义):
     包装零解耦收益、纯增噪音,继续直 import;
  3. React 组件树内部:组件经每领域一个 Context Provider 取容器;
     组件属入口层,cradle 消费合法。
- 守则(违反即反模式):
  - 工厂只准参数注入;
  - 整只 cradle 仅入口层(app / mcps / ipc / bridge)可持有,
    禁止渗入深层成全局 Service Locator。
- 容器只注册「会被他者经容器消费」之物。

## L6 领域律

- 每个 JS 领域一个容器,容器间互不相识:
  fastify 进程 / elec main / 每 window 的 renderer(桌面构成共三容器)/
  expo 全体 / 浏览器每个标签页。
- 装配时序:ioc 全量注册 → 协议与入口装配 → `listen()` / `render()` / Router 挂载。
  一切 resolve 发生在装配完成之后(PROXY 惰性保证)。

## L7 SOLID 融合律

- **S 单一职责**:哑层保持纯(redis 只 get/set/del;pgsql 只 SQL;
  gateway 纯传输 + 查表分发;ipc / bridge 只通信函数);
  capability 一文件一能力;一个模块只有一个变更理由。
- **O 开闭**:扩展 = 新文件 / 新表项(调度表、autoload、mcps 自动扫描),
  不改既有逻辑;组合根(ioc)是全仓唯一「为扩展而修改」的合法地点(配置非逻辑);
  mcps 的 servers / tools 走文件系统约定自动扫描、ioc 走显式注册,
  此不对称为既裁(注册需逐项裁量 lifetime / disposer,显式即文档)。
- **L 里氏替换**:平台变体(bridge.electron/.web、.native/.ios/.android/.web、
  persister、sender 双端)必须同名导出、同签名、同语义;
  契约由 types/ 共享 typedef 固定;
  同一套契约测试对全部变体参数化执行。
  生产代码禁止显式 import 带平台后缀的文件;
  `*.test.js` 与 end2end/ 豁免(契约测试的存在意义即并排验证变体)。
- **I 接口隔离**:注册粒度 = 能力级具名工厂,禁止上帝对象注册;
  工厂只解构所需键(JSDoc `Pick<Cradle,…>` 明示最小依赖面);
  svc 注入 sender 叶子而非 gateway 整体。
  入口层持整 cradle 为有界妥协,界 =「入口薄、零业务」。
- **D 依赖倒置**:高层与低层共同依赖抽象——注入键的契约由 types/ 的 typedef 固定,
  实现方与消费方同引一份;由 L4 全量落地。

## L8 入口特则律

- 入口层 thin、零业务,只做分发。
- mcps 特则:mcps 仅由 LLM 经 MCP 协议触发;零跨层 import
  (纯 cradle 消费者,连顺向 import svc 也禁);
  app/socket 永不调用 mcps;
  对本微服务的控制自治(绝不跨微服务)。
- 服务端放弃 MCP 主动通知:一切由 LLM 拉取,在线状态经 cradle 读 peers(既裁限制)。

## 红线信号

- `AwilixResolutionError`(构造期环)= 设计红线。解法阶梯,取最轻者:
  1. 可纯化的公共逻辑 → helpers/ 或 shared 包(纯函数天然出环);
  2. 职责混居致环 → 按 S 原则拆分(是职责修正,非新增抽象);
  3. 确属两厂共需的有状态能力 → 独立成 capability 工厂
     (此时它本来就该是一个 capability)。
- `FST_ERR_DEC_ALREADY_PRESENT` = socket registry 的 name / path 冲突,即改即修。
- fastify 双实例 = 红线;CI 以 `npm ls fastify` 断言单实例
  (fastify-mcp 打包缺陷的缓解;真分叉之日,fastify 具「真单例」资格,
  是根 overrides 白名单的合法候补)。
