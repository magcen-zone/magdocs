# magmid-tree-dependency.md — 服务端 monorepo 目录树与依赖

> 效力次于 iron-law.md;模式细则见 code-style.md。
> 树为通用模板:占位符 0/1 仅示意「不同」;同构子树以「同构」标注省略,不逐一展开。

---

## 1. 目录树

```text
magmid/                                          # 服务端 monorepo(npm workspaces / ESM)
├── apps/                                        # 微服务群(workspace: apps/*)
│   ├── fast-app0/
│   │   ├── src/
│   │   │   ├── ioc/                             # 组合根。跨层 import 唯一合法地(L4)
│   │   │   │   ├── index.js                     #   建容器(PROXY)+ @fastify/awilix(disposeOnClose)
│   │   │   │   │                                #   + 横断注册:logger / config / corsConfig /
│   │   │   │   │                                #     pgsql・redis 连接工厂(携 disposer)
│   │   │   │   │                                #   → 按序调用各业务注册器
│   │   │   │   ├── domain0/
│   │   │   │   │   ├── business0.js             #   业务别注册器:regStrict 罗列本 business 的
│   │   │   │   │   │                            #     svc / redis / pgsql capability・_sender 工厂群
│   │   │   │   │   └── business1.js             #   同构
│   │   │   │   └── domain1/                     #   同构
│   │   │   ├── app/                             # ══ 入口层(thin・零业务・只经 cradle 调 svc)══
│   │   │   │   ├── restful/                     #   autoload;路径即 URL,前缀 /restful
│   │   │   │   │   ├── domain0/
│   │   │   │   │   │   ├── business0/
│   │   │   │   │   │   │   ├── fast-app0.domain0.business0.capability0.js   # capability 文件自带路由定义
│   │   │   │   │   │   │   └── fast-app0.domain0.business0.capability1.js
│   │   │   │   │   │   └── business1/           #   同构
│   │   │   │   │   └── domain1/                 #   同构
│   │   │   │   ├── graphql/                     #   每 business 一端点
│   │   │   │   │   └── domain0/business0/
│   │   │   │   │       ├── index.js             #     yoga 组装 → /graphql/<d>/<b>;
│   │   │   │   │       │                        #     diContainer.cradle 注入 yoga context
│   │   │   │   │       └── _schema/             #     autoload 忽略。typeDefs+瘦 resolver 同文件,
│   │   │   │   │                                #     resolver 经 context 取 cradle 只调 svc。
│   │   │   │   │                                #     subscriptions 一律改走 socket.io
│   │   │   │   └── socket/                      #   每 business 一 Server(独立 path)= 一条物理连接
│   │   │   │       ├── mcps/
│   │   │   │       │   └── connector/           #   控制通道 = 普通 business(P6,无特殊化)
│   │   │   │       │       ├── index.js         #     fastify.io.create + 接续受理;
│   │   │   │       │       │                    #     peers 登记经 cradle;auth payload 收 deviceId+meta
│   │   │   │       │       ├── _sender.js       #     P1 sender 工厂群(peers / emit / request),
│   │   │   │       │       │                    #     仅被 ioc 的注册器 import
│   │   │   │       │       └── _namespace/      #     namespace 文件(逻辑标识,多路复用同一物理连接)
│   │   │   │       └── domain0/business0/       #   一般 business 同型(index.js + _namespace/);
│   │   │   │                                    #     需服务端主动下发时才设 _sender.js
│   │   │   ├── svc/                             # ══ 业务层。cache-aside 决策唯此层 ══
│   │   │   │   ├── restful/                     #   与 app 同构:端点 → domain → business → capability
│   │   │   │   │   └── domain0/business0/
│   │   │   │   │       ├── fast-app0.domain0.business0.capability0.js   # 具名工厂,注入同名 redis/pgsql 能力
│   │   │   │   │       └── fast-app0.domain0.business0.capability1.js
│   │   │   │   ├── graphql/                     #   同构(三端点承载不同能力,非重复实现)
│   │   │   │   └── socket/                      #   同构
│   │   │   ├── redis/                           # ══ 缓存哑层:只 get / set(TTL) / del ══
│   │   │   │                                    #   树形与 svc 同构,capability 1:1;工厂注入 redis 连接
│   │   │   ├── pgsql/                           # ══ 持久哑层(数据真相源):只 SQL ══
│   │   │   │                                    #   树形与 svc 同构,capability 1:1;工厂注入 pgsql 连接
│   │   │   ├── mcps/                            # ══ MCP 入口(旧 extension/)。仅由 LLM 经 MCP 协议触发 ══
│   │   │   │   │                                #   零跨层 import(纯 cradle 消费者,L8);
│   │   │   │   │                                #   自治:绝不跨微服务;app/socket 永不调用本目录
│   │   │   │   ├── index.js                     #   总装配:readdir 自动扫描 servers/*(L7-O)
│   │   │   │   │                                #   → fastify-mcp 搭载;tool 绑定
│   │   │   │   │                                #     (args) => handler(args, diContainer.cradle)
│   │   │   │   └── servers/
│   │   │   │       └── server0/                 #   一 MCP Server 一目录(可多个)
│   │   │   │           ├── index.js             #     本 Server 定义 + tools 自动扫描汇集
│   │   │   │           └── tools/               #     素模块 { name, schema, handler(args, cradle) }(P4)
│   │   │   ├── plugins/                         # 协议装配件(pgsql/redis 插件已废,连接定居 ioc)
│   │   │   │   ├── socket.js                    #   自研 Socket.IO registry(create-only;
│   │   │   │   │                                #     name/path 唯一性校验;preClose/onClose 一括停止;
│   │   │   │   │                                #     corsConfig 作各 Server 默认,业务可覆写)
│   │   │   │   └── graphql.js                   #   yoga 共通装配件
│   │   │   ├── constants/                       # 横断件(全层可直 import,L5 豁免②)
│   │   │   ├── helpers/                         # 横断件(纯函数)
│   │   │   ├── error/                           # 横断件(错误定义)
│   │   │   ├── logger/                          # tslog 封装工厂(ioc 注册;无容器语境直建本地实例)
│   │   │   ├── types/                           # JSDoc typedef;cradle.js = 注入键契约(L7-D)
│   │   │   ├── register.js                      # 装配顺序:ioc → @fastify/cors → plugins
│   │   │   │                                    #   → autoload(app)→ mcps/index(L6 时序)
│   │   │   └── server.js                        # 启动入口:dotenv → register → listen
│   │   ├── docs/                                # 本微服务设计文书
│   │   ├── scripts/                             #   seed.js:@faker-js/faker 向 seed schema 注入・更新・清扫
│   │   │                                        #   (schema namespace 以 fast-app 名命名;
│   │   │                                        #    直 import ioc 的连接工厂建连,不拉起 fastify)
│   │   ├── .env                                 # dotenv 读取
│   │   ├── .gitignore
│   │   ├── babel.config.cjs                     # 仅为 Jest 服务(无构建器);api.env('test') 分支
│   │   ├── jest.config.js                       # 单元 + 端点测试(inject + socket.io-client)
│   │   ├── playwright.config.js                 # E2E(含断线重连用例,登记风险⑤)
│   │   ├── jsconfig.json                        # JSDoc / path 设置
│   │   ├── package.json                         # name: @magmid/fast-app0 / type: module
│   │   └── README.md
│   └── fast-app1/                               # 同构
├── shared/                                      # 跨微服务能力包(workspace: shared/*)
│   ├── func-app0/                               # 一包一能力;环境无关;包内禁容器・禁 cradle(L4)
│   │   ├── src/
│   │   │   ├── index.js                         #   公开 API:纯函数与纯工厂,依赖消费侧注入
│   │   │   ├── svc.js                           #   能力逻辑(纯)
│   │   │   ├── redis.js                         #   缓存能力纯工厂(连接消费侧注入)
│   │   │   ├── pgsql.js                         #   数据能力纯工厂(连接消费侧注入)
│   │   │   ├── mcps/                            #   MCP tool 素模块(handler(args, cradle) 形,
│   │   │   │                                    #     由消费侧微服务的 mcps 装配采用)
│   │   │   └── constants/ helpers/ error/ logger/ types/
│   │   ├── package.json                         #   name: @magmid/func-app0(源码直发,不预构建)
│   │   ├── jest.config.js / jsconfig.json / README.md
│   └── func-app1/                               # 同构
├── docs/                                        # 全仓文书(iron-law / code-style / 本文书)
├── scripts/                                     # 全仓脚本(CI 断言 npm ls fastify 等)
├── compose.yaml                                 # 本地依赖(pg / redis)起动
├── eslint.config.js                             # flat config 一枚集约:四件套
│                                                #   + eslint-plugin-security(全 src)
│                                                #   + 边界执法(L4 跨层 import 唯 ioc)
├── .env / .gitignore / .prettierrc.json / .prettierignore
├── CLAUDE.md                                    # 指向 iron-law.md / code-style.md 的入口
├── LICENSE / README.md
├── package-lock.json
└── package.json                                 # workspaces: ["apps/*","shared/*"] /
                                                 #   type: module / private: true /
                                                 #   devDependencies 集约 lint・format・类型检查
```

## 2. 依赖清单

> 版本策略:文书不钉版本(以 package-lock.json 为准);
> 下表「实证」列为 2026-07 定稿时 tarball 级核实的时点版本,仅供追溯。

### fast-app*(dependencies,Docker `npm ci --omit=dev` 保留)

| 包 | 用途 | 实证 |
|---|---|---|
| fastify | 微服务本体 | 5.10.0 |
| @fastify/autoload | app/ 路由扫描(运行时目录扫描,镜像须保源码结构) | — |
| @fastify/cors | restful / graphql / mcp 全 fastify 路由 CORS(F3) | 11.3.0 |
| @fastify/awilix | diContainer 装配;disposeOnClose 自动释放 | 8.2.0 |
| awilix | IoC 容器(PROXY;loadModules / listModules 弃用) | 13.0.5 |
| fastify-plugin | 自研 plugins 封装 | — |
| fastify-mcp | MCP Server(基于官方 @modelcontextprotocol/sdk;打包缺陷见登记风险③) | 3.0.0 |
| graphql / graphql-yoga / @graphql-tools/merge | GraphQL 端点(domain-per-file 合并) | — |
| socket.io | 每 business 一 Server(plugins/socket.js registry 管辖) | — |
| postgres | postgres.js 驱动(非 pg;官方 @fastify/postgres 绑 pg 故不适用) | — |
| redis | node-redis 驱动(非 ioredis;官方 @fastify/redis 绑 ioredis 故不适用) | — |
| dotenv | 环境变量(既裁) | — |
| tslog | 三端统一日志 v5 | — |
| @magmid/func-app* | shared 能力包(workspace,源码直发) | — |

### fast-app*(devDependencies)

jest / babel-jest / @babel/core / @babel/preset-env(Jest 转换,单 babel 文件)、
@playwright/test、socket.io-client(端点测试驱动)、@faker-js/faker(seed)。

### 仓根(devDependencies,集约)

eslint / @eslint/js / prettier / eslint-config-prettier / eslint-plugin-security /
typescript(tsc 仅类型检查)。

## 3. 部署纪要

- GCP Cloud Run + Aliyun SAE 双云;Docker 多阶段构建 + `npm ci --omit=dev`
  (workspace 感知剪枝,shared 包一并入像)。
- 镜像保持源码目录结构,不做单文件 bundle(@fastify/autoload 与 mcps 自动扫描
  依赖运行时目录扫描)。
- WS 时限对策见 code-style 附录 A-⑤(同领域重连 + 同 ID 替换,设计层免疫)。
- CI:`npm ls fastify` 单实例断言(iron-law 红线信号)。
