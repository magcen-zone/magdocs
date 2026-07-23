# magdev-tree-dependency.md — 客户端 monorepo 目录树与依赖

> 效力次于 iron-law.md;模式细则见 code-style.md。
> 树为通用模板:占位符 0/1 仅示意「不同」;同构子树以「同构」标注省略。

---

## 1. 目录树

```text
magdev/                                          # 客户端 monorepo(npm workspaces / ESM)
├── apps/
│   ├── elec-app/                                # Electron + React。桌面与 web CSR 双构建
│   │   ├── assets/                              # 应用图标等构建素材(Forge 使用;与 src/assets 无关)
│   │   ├── binary/                              # 独立二进制(Livekit / Xray-core 等)
│   │   ├── plugins/                             # native 包登记
│   │   ├── docs/ scripts/
│   │   ├── end2end/                             # Playwright:electron 系 + web CSR 系两 projects
│   │   │                                        #   (断线重连用例必含;可显式引平台变体,F1 豁免)
│   │   ├── src/
│   │   │   ├── assets/ components/ constants/   # src 直下 = 全窗共享物(main+renderer 双用者须环境无关)
│   │   │   ├── helpers/ hooks/ error/           #   横断件:全层可直 import(L5 豁免②)
│   │   │   ├── logger/                          #   tslog 封装工厂(各容器分别注册)
│   │   │   ├── types/                           #   JSDoc typedef;cradle.js(main/窗各自的键契约)
│   │   │   ├── main/                            # ══ 主进程(Node,webpack 打包)══
│   │   │   │   ├── ioc/                         #   组合根(L4/L6):
│   │   │   │   │   ├── index.js                 #     建容器(PROXY)+ 横断注册(logger 等)
│   │   │   │   │   │                            #     + notifyRenderer / requestRenderer 注册(P2)
│   │   │   │   │   └── domain0/business0.js     #     业务别注册器(gateway 件・handlers 表・svc 工厂)
│   │   │   │   ├── ipc/                         #   入口 + IPC 函数唯一驻地(L3):
│   │   │   │   │   │                            #     ipcMain.handle/on(入站经 cradle 调 svc)
│   │   │   │   │   │                            #     webContents.send 包装(经 WindowManager 定窗)
│   │   │   │   │   │                            #     requestRenderer 的 reqId 关联表封装于此(P2 乙)
│   │   │   │   │   └── menu/                    #     菜单 / tray / 右键(入口之一,只经 cradle 调 svc)
│   │   │   │   ├── gateway/                     #   哑层:对 fastify 通信(P5 稀疏镜像)
│   │   │   │   │   └── fast-app0/
│   │   │   │   │       ├── restful/…            #     仅镜像实际消费的端点,点缀名两仓同坐标
│   │   │   │   │       ├── graphql/…
│   │   │   │   │       └── socket/mcps/connector/  # 控制通道所有者(桌面构成唯 main 持有,P6):
│   │   │   │   │                                #     index.js = 连接所有者(conn 持有件写入)
│   │   │   │   │                                #     _sender.js = emit/request 工厂(svc 注入叶子,C3乙)
│   │   │   │   │                                #     入站查 handlers 表执行(P3;$connect 等入表)
│   │   │   │   ├── svc/                         #   业务层(OS 级业务;handlers 表工厂定义于此)
│   │   │   │   ├── storage/                     #   哑层:electron-store 纯读写(deviceId 驻地)
│   │   │   │   ├── windows/                     #   WindowManager(容器注册)+ createWindowN
│   │   │   │   │                                #     (钉死 contextIsolation/sandbox 开・nodeIntegration 关)
│   │   │   │   └── index.js                     #   入口:app.whenReady → ioc 装配 → WindowManager(L6 时序)
│   │   │   ├── preload/                         # contextBridge 薄桥,每窗一份:
│   │   │   │   ├── window0.preload.js           #   exposeInMainWorld('elecapi', { invoke/on/send })
│   │   │   │   └── window1.preload.js           #   + channel 白名单(ipcRenderer 唯一栖身地)
│   │   │   └── renderer/                        # ══ 渲染进程(React CSR)══
│   │   │       ├── window0/                     # 单窗即完整 React 应用(window1 同构,互不 import)
│   │   │       │   ├── app/                     #   入口:TanStack Router file-based
│   │   │       │   │   ├── -tanstack.js         #     route 树生成物(提交入库,禁手编)
│   │   │       │   │   ├── -history.js          #     router 本体(__PLATFORM__ 分流 Hash/Browser)
│   │   │       │   │   ├── __root.jsx           #     根布局(容器 Context Provider 挂载点)
│   │   │       │   │   └── index.jsx            #     / 页面
│   │   │       │   ├── bridge/                  #   IPC 函数驻地(随窗,包本窗 preload 的 elecapi):
│   │   │       │   │   ├── bridge.electron.js   #     入站推送 bridge→svc;toMain・persister 工厂定义处
│   │   │       │   │   └── bridge.web.js        #     web 孪生:同名同签名(L7-L),HTTP/WebStorage 实现
│   │   │       │   ├── ioc/                     #   每窗一容器(L6):index.js + domain0/business0.js
│   │   │       │   ├── gateway/                 #   哑层:P5 稀疏镜像(web CSR 构成时
│   │   │       │   │                            #     socket/mcps/connector 在此直连,每标签一领域一 ID)
│   │   │       │   ├── svc/                     #   业务层(handlers 表・persist 调用皆经此)
│   │   │       │   ├── store/                   #   哑层:zustand vanilla store 工厂(写经 svc,读组件订阅)
│   │   │       │   ├── components/              #   本窗专用组件
│   │   │       │   ├── index.css                #   Tailwind v3 指令
│   │   │       │   ├── index.html               #   双构建共用模板(CSP;web 构成 connect-src 列服务端源)
│   │   │       │   └── index.jsx                #   挂载:ioc 装配 → Provider → render(L6 时序)
│   │   │       └── window1/                     # 同构
│   │   ├── .env                                 # dotenv(main 运行时与 webpack 构建期)
│   │   ├── babel.config.cjs                     # webpack(babel-loader)与 Jest 共用;api.env('test') 分支
│   │   ├── forge.config.js                      # ESM 可(jiti 加载,实证);webpack 插件双 entry(window0/1)
│   │   │                                        #   + @electron/fuses 打包期封锁
│   │   ├── jest.config.js                       # projects: main(node)/ renderer(jsdom;
│   │   │                                        #   moduleNameMapper 默认映射 .web 变体)
│   │   ├── playwright.config.js
│   │   ├── jsconfig.json
│   │   ├── tailwind.config.js                   # v3;content 含 .electron/.web 变种
│   │   ├── webpack.electron.config.js           # export { mainConfig, rendererConfig };.electron 优先
│   │   ├── webpack.web.config.js                # web CSR(dist/web);.web 优先
│   │   ├── webpack.rules.js                     # 双构建共用 rules;__PLATFORM__ 注入
│   │   ├── package.json                         # name: @magdev/elec-app / type: module
│   │   ├── .gitignore / README.md
│   └── expo-app/                                # Expo + React Native。native 与 web SPA 双构建
│       ├── assets/ binary/ plugins/ docs/ scripts/
│       ├── end2end/                             # Playwright(仅 web;native E2E 归 Maestro)
│       ├── src/
│       │   ├── ioc/                             # 组合根(expo 全体 = 单 Hermes 领域 = 单容器,L6):
│       │   │   ├── index.js                     #   _layout.jsx 挂载前装配一次
│       │   │   └── domain0/business0.js         #   业务别注册器
│       │   ├── app/                             # 入口:Expo Router file-based
│       │   │   ├── _layout.jsx                  #   根布局(global.css import;容器 Provider)
│       │   │   └── index.jsx                    #   / 页面
│       │   ├── bridge/                          # 平台缝合层(原位;expo 无 window 概念):
│       │   │   ├── bridge.native.js             #   persister 等平台分歧工厂(L7-L 契约同型)
│       │   │   ├── bridge.web.js                #   (.ios/.android 仅在确有差异时增设)
│       │   ├── gateway/                         # 哑层:P5 稀疏镜像
│       │   │   └── fast-app0/…/socket/mcps/connector/  # 控制通道:native/web 均 socket.io-client
│       │   │                                    #   直连(P6);conn 持有件 + _sender(C3乙)
│       │   ├── svc/                             # 业务层(handlers 表工厂定义于此)
│       │   ├── store/                           # 哑层:zustand(persist 经 bridge 注入的 persister)
│       │   ├── assets/ components/ constants/ helpers/ hooks/ error/ logger/ types/
│       │   └── global.css                       # NativeWind v4 指令
│       ├── .env                                 # react-native-dotenv(babel 经由,'@env' import)
│       ├── app.json                             # web.output: "single"(纯 SPA,无 API Routes)
│       ├── babel.config.cjs                     # babel-preset-expo + react-native-dotenv;Jest 共用
│       ├── metro.config.cjs                     # 平台后缀解析内建,无需额配
│       ├── jest.config.js                       # preset: jest-expo(全仓 Jest 锚点;平台 preset 解析变体)
│       ├── playwright.config.js
│       ├── jsconfig.json
│       ├── tailwind.config.cjs                  # NativeWind v4(Tailwind v3 系;与 elec 端类名互通)
│       ├── package.json                         # name: @magdev/expo-app / type: module(逃生舱见 code-style §1)
│       ├── .gitignore / README.md
├── shared/                                      # 跨 app 能力包(workspace: shared/*)
│   ├── func-app0/                               # 一包一能力;环境无关;包内禁容器・禁 cradle(L4)
│   │   ├── src/                                 #   index.js(纯函数与纯工厂,依赖消费侧注入)
│   │   │                                        #   + svc.js / constants/ helpers/ hooks/ error/ logger/ types/
│   │   ├── package.json                         #   name: @magdev/func-app0(源码直发)
│   │   ├── jest.config.js / jsconfig.json / README.md
│   ├── func-app1/                               # 同构
│   └── func-theme/                              # claude design tokens(纯能力包,横断件待遇直 import);
│                                                #   两 app 的 tailwind config 同引一份
├── docs/ scripts/
├── eslint.config.js                             # flat config 一枚集约:四件套
│                                                #   + expo-app → eslint-config-expo
│                                                #   + main → eslint-plugin-security
│                                                #   + renderer → eslint-plugin-react-hooks
│                                                #   + 边界执法:跨层 import 唯 ioc(L4)/
│                                                #     平台后缀显式 import 禁令+测试豁免(F1)/
│                                                #     window.elecapi 仅 bridge/*.electron.js 与 preload
├── .gitignore / .prettierrc.json / .prettierignore
├── CLAUDE.md                                    # 指向 iron-law.md / code-style.md 的入口
├── LICENSE / README.md
├── package-lock.json
└── package.json                                 # workspaces: ["apps/*","shared/*"] / type: module /
                                                 #   private: true / devDependencies 集约 lint・format・tsc /
                                                 #   overrides 极简(react / react-native 以 Expo SDK 锁版)
```

## 2. 依赖清单

> 版本策略与 magmid 同:文书不钉版本,「实证」列为 2026-07 定稿时点核实值。

### elec-app

| 分类 | 包 | 用途 / 备注 |
|---|---|---|
| dependencies | react / react-dom | UI |
| | @tanstack/react-router | 窗内路由(file-based) |
| | zustand | vanilla store(工厂建,读订阅写经 svc) |
| | awilix | IoC(浏览器条件 → browser 构建;main 走 Node 构建。实证 13.0.5) |
| | socket.io-client | gateway 控制通道与业务 socket |
| | electron-store | main storage 哑层(deviceId 驻地) |
| | dotenv | main 运行时(构建期同引) |
| | tslog | 统一日志 |
| | @magdev/func-* | shared 能力包 |
| devDependencies | electron / @electron-forge/cli / @electron-forge/plugin-webpack | 桌面构建(forge.config ESM 经 jiti,实证) |
| | @electron/fuses | 打包期安全封锁 |
| | webpack / babel-loader / @babel/core / html-webpack-plugin | 双构建 |
| | @tanstack/router-plugin | route 树生成(-tanstack.js) |
| | tailwindcss@3 / postcss / postcss-loader / autoprefixer / css-loader | 样式链 |
| | jest / babel-jest / jest-environment-jsdom | 单元(main=node / renderer=jsdom) |
| | @playwright/test | E2E 双系 |

### expo-app

| 分类 | 包 | 用途 / 备注 |
|---|---|---|
| dependencies | expo / react / react-native / expo-router | 本体与路由(不用 EAS) |
| | nativewind | v4 样式(Tailwind v3 系) |
| | zustand | 同上 |
| | awilix | IoC(Metro `react-native` 条件 → browser 构建,实证) |
| | socket.io-client | gateway(native/web 通用) |
| | @react-native-async-storage/async-storage | persister native 侧(deviceId 驻地) |
| | tslog / @magdev/func-* | 同上 |
| devDependencies | babel-preset-expo / react-native-dotenv | 编译链与 '@env' |
| | tailwindcss@3 | NativeWind 依赖 |
| | jest / jest-expo | 单元(全仓 Jest 锚点) |
| | @playwright/test | web E2E(native 归 Maestro,外部工具非 npm 依赖) |

### 仓根(devDependencies,集约)

eslint / @eslint/js / prettier / eslint-config-prettier / eslint-config-expo /
eslint-plugin-security / eslint-plugin-react-hooks / typescript(tsc 仅类型检查)。

## 3. 构建・部署纪要

- elec 双构建:Forge(桌面,双 entry window0/1)+ webpack.web(CSR → dist/web)。
- expo 双构建:prebuild + run:ios / run:android(不用 EAS)+ export:web(single SPA)。
- 静态产物入像:expo web 与 elec web CSR 的构建产物以 colima docker(macOS)构建
  container image,与 fast-app 同流水线部署双云。
- 平台变体解析:webpack resolve 后缀优先级 / Metro 内建;Jest 侧见 code-style §10。
- awilix 六端解析已实证闭环:Node 构建(fastify・elec main)/ browser 构建
  (renderer・web CSR・expo native・expo web),PROXY 全端一致。
