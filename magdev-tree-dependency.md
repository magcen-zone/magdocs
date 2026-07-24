# magdev-tree-dependency.md — クライアント側 monorepo のディレクトリツリーと依存

> 効力は iron-law.md に次ぐ。パターン細則は code-style.md を参照。
> ツリーは汎用テンプレート: プレースホルダ 0/1 は「異なる」ことの例示にすぎない。命名は二座標系(iron-law L9): gateway はサーバ座標(app0-* / app1-*)、svc・ioc の業務は端末座標(main-* / window0-* / expo-*)。business プレースホルダは完全展開し、同構の兄弟(window1 / func-app1)は1行+コメントで示す(注釈は 0 番の初出に集約し、兄弟側では省く)。
> 書式は code-style §14 に従う: 1行1ノード(並列併記なし)、注釈はノードと同じ行に全量(折り返しなし)。
> 方向(import・注入・実行時)の正典は code-style §3.1–3.4。

---

## 1. ディレクトリツリー

```text
magdev/                                          # クライアント側 monorepo(npm workspaces / ESM)
├── apps/
│   ├── elec-app/                                # Electron + React。デスクトップと web CSR の双構築
│   │   ├── assets/                              # アプリアイコン等の構築素材(Forge が使用。src/renderer/assets とは無関係)
│   │   ├── binary/                              # 独立バイナリ(Livekit / Xray-core 等)
│   │   ├── plugins/                             # native パッケージの登録
│   │   ├── docs/
│   │   ├── scripts/
│   │   ├── end2end/                             # Playwright: electron 系 + web CSR 系の2 projects(断線再接続ユースケース必須 — 登記リスク⑤。プラットフォームバリアントの明示 import 可、F1 豁免)
│   │   ├── src/                                 # src 直下 = main / preload / renderer のみ(code-style §8。プロセス跨ぎの共有ディレクトリは持たない)
│   │   │   ├── main/                            # ══ メインプロセス(Node、webpack バンドル)══
│   │   │   │   ├── ioc/                         # 合成ルート(L4 / L6)
│   │   │   │   │   ├── index.js                 # コンテナ構築(PROXY)+ 横断登録(logger 等)+ notifyRenderer / requestRenderer の登録(P2)→ 各登録器を順次呼出
│   │   │   │   │   ├── app0-mcps/
│   │   │   │   │   │   └── index.js             # 制御スロット登録器(fast-app0 向け): app0McpsConn・app0McpsEmit / app0McpsRequest・app0McpsHandlers(svc 部分表の合成 — P3・code-style §2)
│   │   │   │   │   ├── app1-mcps/
│   │   │   │   │   │   └── index.js
│   │   │   │   │   ├── main-business0/
│   │   │   │   │   │   └── index.js             # 業務別登録器(端末座標 main-*。dir + index.js 形は拡張用 — code-style §4.3)
│   │   │   │   │   └── main-business1/
│   │   │   │   │       └── index.js
│   │   │   │   ├── ipc/                         # 入口 + main 側の IPC 駐地(L3 の2箇所の一): ipcMain.handle / on(入方向は cradle 経由で svc を呼ぶ)・webContents.send のラッパ(WindowManager で窓を特定)・requestRenderer の reqId 関連表はここに封じる(P2)
│   │   │   │   │   └── menu/                    # メニュー / tray / 右クリック(入口の一つ。cradle 経由で svc を呼ぶのみ)
│   │   │   │   ├── gateway/                     # ダム層: fastify への通信(P5 サーバ座標のフラットミラー)。制御チャネルの所有者(デスクトップ構成では main のみ、P6)
│   │   │   │   │   ├── app0-mcps/
│   │   │   │   │   │   └── index.js             # fast-app0 への制御チャネル件: conn 保持(app0McpsConn)・受理は handlers 表引き(P3)・emit / request 葉(svc には葉を注入 — P5)
│   │   │   │   │   ├── app0-business0/
│   │   │   │   │   │   └── index.js             # 実際に消費するサーバ業務のみ設置(スパース)。restful / graphql 呼出能力 + socket namespace /app0-business0(base URL は constants の対応表 — P5)
│   │   │   │   │   ├── app0-business1/
│   │   │   │   │   │   └── index.js
│   │   │   │   │   ├── app1-mcps/
│   │   │   │   │   │   └── index.js
│   │   │   │   │   ├── app1-business0/
│   │   │   │   │   │   └── index.js
│   │   │   │   │   └── app1-business1/
│   │   │   │   │       └── index.js
│   │   │   │   ├── svc/                         # 業務層(OS 級業務・端末座標 main-*)。cmd 部分表の定義処(P3)
│   │   │   │   │   ├── main-business0/
│   │   │   │   │   │   └── index.js             # 端末業務の capability 具名ファクトリ群 + cmd 部分表の export(P3。肥大時は同 dir に能力ファイル分割 — L7-S)
│   │   │   │   │   └── main-business1/
│   │   │   │   │       └── index.js
│   │   │   │   ├── storage/                     # ダム層: electron-store の純読み書き(deviceId の駐地)
│   │   │   │   ├── windows/                     # WindowManager と窓生成の駐地(code-style §8)
│   │   │   │   │   ├── WindowManager.js         # 窓の生成・追跡・sendTo を担うファクトリ(コンテナ登録。ファクトリ関数名 = キー windowManager。ipc の notifyRenderer / requestRenderer と入口 main/index.js が消費)
│   │   │   │   │   ├── createWindow0.js         # window0 の BrowserWindow 生成: preload 指定 + 安全硬化の釘付け(contextIsolation / sandbox 有効・nodeIntegration 無効 — code-style §8)
│   │   │   │   │   ├── createWindow1.js         # window1 の同上
│   │   │   │   │   └── index.js                 # 具名 export の集約(ioc の import 口)
│   │   │   │   ├── constants/                   # 横断件(main 側): 直 import 可は constants / helpers / error / types — L4。base URL 対応表(P5)もここ
│   │   │   │   ├── helpers/
│   │   │   │   ├── error/
│   │   │   │   ├── logger/                      # tslog ラッパファクトリ(main コンテナで登録。直構築はコンテナ外文脈のみ — L4)
│   │   │   │   ├── types/                       # JSDoc typedef(配下は常に .doc.js — code-style §2)。cradle.doc.js = main コンテナの注入キー契約(L7-D)
│   │   │   │   └── index.js                     # 入口: app.whenReady → ioc 装配 → WindowManager → svc.connect()(制御接続の契機 — P6。L6 順序)
│   │   │   ├── preload/                         # contextBridge の薄い橋。窓ごとに1枚
│   │   │   │   ├── window0.preload.js           # exposeInMainWorld('mainapi', { invoke/on/send })+ channel ホワイトリスト(ipcRenderer の唯一駐地)
│   │   │   │   └── window1.preload.js
│   │   │   └── renderer/                        # ══ レンダラプロセス(React CSR)。renderer/ 直下 = 窓間共有物(環境非依存必須 — code-style §8)══
│   │   │       ├── constants/                   # 横断件(renderer 側・窓間共有)
│   │   │       ├── helpers/
│   │   │       ├── error/
│   │   │       ├── assets/                      # React 樹側の共有素材(窓間共有。入口側 — 横断件ではない)
│   │   │       ├── components/                  # 窓間共有コンポーネント
│   │   │       ├── hooks/                       # 共有 hooks + useContainer・コンテナ Context / Provider の定義駐地(code-style §4.4)
│   │   │       ├── logger/                      # tslog ラッパファクトリ(窓コンテナごとに登録)
│   │   │       ├── types/                       # JSDoc typedef(.doc.js — code-style §2)。cradle.doc.js = 窓コンテナの注入キー契約(L7-D)
│   │   │       ├── window0/                     # 1窓 = 完全な React アプリ(window0 / window1 は完全対称、相互 import なし)
│   │   │       │   ├── app/                     # 入口: TanStack Router file-based
│   │   │       │   │   ├── -tanstack.js         # route ツリー生成物(コミット対象。手編集禁止)
│   │   │       │   │   ├── -history.js          # router 本体(__PLATFORM__ で Hash / Browser を分流)
│   │   │       │   │   ├── __root.jsx           # ルートレイアウト(TanStack ルート route。コンテナ Provider の駐地ではない — code-style §4.4)
│   │   │       │   │   └── index.jsx            # / ページ
│   │   │       │   ├── bridge/                  # IPC 関数の駐地(窓に随伴。本窓 preload の mainapi を包む)
│   │   │       │   │   ├── bridge.electron.js   # 入方向プッシュ bridge→svc。toMain・persister ファクトリの定義処
│   │   │       │   │   └── bridge.web.js        # web の双子: 同名・同シグネチャ(L7-L)。HTTP / WebStorage 実装
│   │   │       │   ├── ioc/                     # 窓ごとに1コンテナ(L6)
│   │   │       │   │   ├── index.js             # コンテナ構築(PROXY)+ 横断登録 → 各登録器を順次呼出
│   │   │       │   │   ├── app0-mcps/
│   │   │       │   │   │   └── index.js         # 制御スロット登録器(fast-app0 向け): app0McpsConn・app0McpsEmit / app0McpsRequest・app0McpsHandlers(svc 部分表の合成 — P3・code-style §2)
│   │   │       │   │   ├── app1-mcps/
│   │   │       │   │   │   └── index.js
│   │   │       │   │   ├── window0-business0/
│   │   │       │   │   │   └── index.js         # 業務別登録器(端末座標 window0-* — code-style §4.3)
│   │   │       │   │   └── window0-business1/
│   │   │       │   │       └── index.js
│   │   │       │   ├── gateway/                 # ダム層: P5 サーバ座標のフラットミラー(web CSR 構成では制御チャネルもここが直結。タブごと1ランタイム1 ID)
│   │   │       │   │   ├── app0-mcps/
│   │   │       │   │   │   └── index.js         # web CSR 構築でのみ登録(__PLATFORM__ 分岐 — P6)。制御接続の保持(app0McpsConn)・handlers 表引き・emit / request 葉
│   │   │       │   │   ├── app0-business0/
│   │   │       │   │   │   └── index.js         # 実際に消費するサーバ業務のみ設置(スパース)
│   │   │       │   │   ├── app0-business1/
│   │   │       │   │   │   └── index.js
│   │   │       │   │   ├── app1-mcps/
│   │   │       │   │   │   └── index.js
│   │   │       │   │   ├── app1-business0/
│   │   │       │   │   │   └── index.js
│   │   │       │   │   └── app1-business1/
│   │   │       │   │       └── index.js
│   │   │       │   ├── svc/                     # 業務層(端末座標 window0-*)。handlers 部分表・persist 呼出は皆この層経由
│   │   │       │   │   ├── window0-business0/
│   │   │       │   │   │   └── index.js
│   │   │       │   │   └── window0-business1/
│   │   │       │   │       └── index.js
│   │   │       │   ├── store/                   # ダム層: 業務別 zustand vanilla store ファクトリ群(storeWindow0Business0 等 — code-style §2。書込は svc 経由、読取は購読)
│   │   │       │   ├── components/              # 本窓専用コンポーネント
│   │   │       │   ├── index.css                # Tailwind v3 ディレクティブ
│   │   │       │   ├── index.html               # 双構築共用テンプレート(CSP — code-style §8。web 構成は connect-src にサーバ側オリジン)
│   │   │       │   └── index.jsx                # マウント: ioc 装配 → コンテナ Provider を最外殻に → render(L6 順序 — code-style §4.4)
│   │   │       └── window1/                     # window0 と同構(window1-business* / 完全対称・相互 import なし)
│   │   ├── .env                                 # dotenv(main 実行時と webpack 構築期)
│   │   ├── babel.config.cjs                     # webpack(babel-loader)と Jest の共用。api.env('test') 分岐
│   │   ├── forge.config.js                      # ESM 可(jiti 読込、実証)。webpack プラグイン双 entry(window0/1)+ @electron/fuses のパッケージ期封鎖
│   │   ├── jest.config.js                       # projects: main(node)/ renderer(jsdom。moduleNameMapper の既定は .web バリアントへ写像)
│   │   ├── playwright.config.js
│   │   ├── jsconfig.json
│   │   ├── tailwind.config.js                   # v3。content に .electron/.web バリアントを含む
│   │   ├── webpack.electron.config.js           # export { mainConfig, rendererConfig }。.electron 優先
│   │   ├── webpack.web.config.js                # web CSR(dist/web。forge と同じく window0/1 の双 entry)。.web 優先
│   │   ├── webpack.rules.js                     # 双構築共用 rules。__PLATFORM__ 注入
│   │   ├── package.json                         # name: @magdev/elec-app / type: module
│   │   ├── .gitignore
│   │   └── README.md
│   └── expo-app/                                # Expo + React Native。native と web SPA の双構築
│       ├── assets/                              # アプリアイコン等の構築素材(app.json が参照。src/assets とは無関係)
│       ├── binary/                              # 独立バイナリ(Livekit / Xray-core 等)
│       ├── plugins/                             # Expo config plugins(prebuild 期のネイティブ設定)
│       ├── docs/
│       ├── scripts/
│       ├── end2end/                             # Playwright(web のみ。native E2E は Maestro の担当)
│       ├── src/
│       │   ├── ioc/                             # 合成ルート(expo 全体 = 単一 Hermes ランタイム = 単一コンテナ、L6)
│       │   │   ├── index.js                     # _layout.jsx マウント前に1回だけ装配 → 各登録器を順次呼出
│       │   │   ├── app0-mcps/
│       │   │   │   └── index.js                 # 制御スロット登録器(fast-app0 向け): app0McpsConn・app0McpsEmit / app0McpsRequest・app0McpsHandlers(svc 部分表の合成 — P3・code-style §2)
│       │   │   ├── app1-mcps/
│       │   │   │   └── index.js
│       │   │   ├── expo-business0/
│       │   │   │   └── index.js                 # 業務別登録器(端末座標 expo-* — code-style §4.3)
│       │   │   └── expo-business1/
│       │   │       └── index.js
│       │   ├── app/                             # 入口: Expo Router file-based
│       │   │   ├── _layout.jsx                  # ルートレイアウト(global.css import。コンテナ Provider を張る — code-style §4.4)
│       │   │   └── index.jsx                    # / ページ
│       │   ├── bridge/                          # プラットフォーム縫合層(src 直下に単一。expo に window 概念はない。葉の定義処のみで入口役なし — 受信は gateway。code-style §3.5)
│       │   │   ├── bridge.native.js             # persister 等のプラットフォーム分岐ファクトリ(L7-L 契約同型)
│       │   │   └── bridge.web.js                # .ios/.android は真に差異がある時のみ増設
│       │   ├── gateway/                         # ダム層: P5 サーバ座標のフラットミラー(native / web とも socket.io-client 直結、P6)
│       │   │   ├── app0-mcps/
│       │   │   │   └── index.js                 # fast-app0 への制御チャネル件: conn 保持(app0McpsConn)・handlers 表引き・emit / request 葉
│       │   │   ├── app0-business0/
│       │   │   │   └── index.js                 # 実際に消費するサーバ業務のみ設置(スパース)
│       │   │   ├── app0-business1/
│       │   │   │   └── index.js
│       │   │   ├── app1-mcps/
│       │   │   │   └── index.js
│       │   │   ├── app1-business0/
│       │   │   │   └── index.js
│       │   │   └── app1-business1/
│       │   │       └── index.js
│       │   ├── svc/                             # 業務層(端末座標 expo-*)。cmd 部分表の定義処(P3)
│       │   │   ├── expo-business0/
│       │   │   │   └── index.js
│       │   │   └── expo-business1/
│       │   │       └── index.js
│       │   ├── store/                           # ダム層: 業務別 zustand store ファクトリ群(storeExpoBusiness0 等 — code-style §2。persist は bridge 注入の persister 経由)
│       │   ├── assets/                          # React 樹側の共有素材(入口側。横断件ではない)
│       │   ├── components/                      # 共有コンポーネント
│       │   ├── constants/
│       │   ├── helpers/
│       │   ├── hooks/                           # useContainer・コンテナ Context / Provider の定義駐地(code-style §4.4)+ 共有 hooks
│       │   ├── error/
│       │   ├── logger/
│       │   ├── types/                           # 配下は常に .doc.js 接尾辞(code-style §2)。cradle.doc.js = 注入キー契約(L7-D)
│       │   └── global.css                       # NativeWind v4 ディレクティブ
│       ├── .env                                 # react-native-dotenv(babel 経由、'@env' import)
│       ├── app.json                             # web.output: "single"(純 SPA。API Routes なし)
│       ├── babel.config.cjs                     # babel-preset-expo + react-native-dotenv。Jest 共用
│       ├── metro.config.cjs                     # プラットフォームサフィックスの解析は内蔵(この点は追加設定不要)。NativeWind の withNativeWind 装配はここ
│       ├── jest.config.js                       # preset: jest-expo(全リポジトリの Jest アンカー。プラットフォーム preset がバリアントを解決)
│       ├── playwright.config.js
│       ├── jsconfig.json
│       ├── tailwind.config.cjs                  # NativeWind v4(Tailwind v3 系。elec 側とクラス名共通。.cjs は code-style §1 の逃し弁)
│       ├── package.json                         # name: @magdev/expo-app / type: module(逃し弁は code-style §1)
│       ├── .gitignore
│       └── README.md
├── shared/                                      # アプリ横断の能力パッケージ(workspace: shared/*)
│   ├── func-app0/                               # 1パッケージ1能力。環境非依存。パッケージ内はコンテナ禁止・cradle 禁止(L4)
│   │   ├── src/
│   │   │   ├── index.js                         # 公開 API: 純関数と純ファクトリ。依存は消費側注入
│   │   │   ├── svc.js                           # 能力ロジック(純)
│   │   │   ├── mcps/                            # 制御指令の処理素材: cmd 処理の純関数・契約 typedef(消費側 app の handlers 部分表(svc)が採用 — P3。magmid 側 func-app の mcps/(tool 素モジュール)と対)
│   │   │   ├── constants/
│   │   │   ├── helpers/
│   │   │   ├── hooks/                           # React hooks 素材(環境非依存の純 hooks)
│   │   │   ├── error/
│   │   │   ├── logger/
│   │   │   └── types/
│   │   ├── package.json                         # name: @magdev/func-app0(ソース直配布)
│   │   ├── jest.config.js
│   │   ├── jsconfig.json
│   │   └── README.md
│   ├── func-app1/                               # func-app0 と同構
│   └── func-theme/                              # claude design tokens(純能力パッケージ。横断件待遇で直 import 可)。両 app の tailwind config が同じ一枚を参照。magdev のみに存在し magmid 側にはない(code-style §9)
├── docs/                                        # リポジトリ全体の文書(正本は magdocs リポジトリ — iron-law / code-style / 本文書はそこから参照)
├── scripts/
├── eslint.config.js                             # ESLint v9 flat config 1枚集約(規則全量は code-style §11: 四点セット + 範囲別追加(expo / main / renderer)+ 境界執行3種)
├── .gitignore
├── .prettierrc.json
├── .prettierignore
├── CLAUDE.md                                    # iron-law.md / code-style.md を指す入口
├── LICENSE
├── README.md
├── package-lock.json
└── package.json                                 # workspaces: ["apps/*","shared/*"] / type: module / private: true / devDependencies に lint・format・tsc を集約 / overrides は最小限(react / react-native は Expo SDK ロック版)
```

## 2. 依存一覧

> バージョン方針は magmid と同じ: 文書はバージョンを釘付けせず、「実証」列は 2026-07 確定時点の確認値。

### elec-app

| 分類 | パッケージ | 用途 / 備考 |
|---|---|---|
| dependencies | react / react-dom | UI |
| | @tanstack/react-router | 窓内ルーティング(file-based) |
| | zustand | vanilla store(ファクトリ構築。読取は購読、書込は svc 経由) |
| | awilix | IoC(ブラウザ条件 → browser ビルド。main は Node ビルド。実証 13.0.5) |
| | socket.io-client | gateway の制御チャネルと業務 socket |
| | electron-store | main storage ダム層(deviceId の駐地) |
| | dotenv | main 実行時(構築期にも同じ .env を読む) |
| | tslog | 統一ログ(pino 不採用の既裁) |
| | @magdev/func-* | shared 能力パッケージ |
| devDependencies | electron / @electron-forge/cli / @electron-forge/plugin-webpack | デスクトップ構築(forge.config は ESM 可、jiti 経由の実証) |
| | @electron/fuses | パッケージ期の安全封鎖 |
| | webpack / babel-loader / @babel/core / html-webpack-plugin | 双構築 |
| | @tanstack/router-plugin | route ツリー生成(-tanstack.js) |
| | tailwindcss@3 / postcss / postcss-loader / autoprefixer / css-loader / style-loader | スタイルチェーン(style-loader が CSS を注入) |
| | jest / babel-jest / jest-environment-jsdom | 単体(main = node / renderer = jsdom) |
| | @playwright/test | E2E 双系 |

### expo-app

| 分類 | パッケージ | 用途 / 備考 |
|---|---|---|
| dependencies | expo / react / react-native / expo-router | 本体とルーティング(EAS は使わない) |
| | nativewind | v4 スタイル(Tailwind v3 系) |
| | zustand | 同上 |
| | awilix | IoC(Metro の `react-native` 条件 → browser ビルド、実証) |
| | socket.io-client | gateway(native / web 共通) |
| | @react-native-async-storage/async-storage | persister の native 側(deviceId の駐地) |
| | tslog / @magdev/func-* | 同上 |
| devDependencies | babel-preset-expo / react-native-dotenv | コンパイルチェーンと '@env' |
| | tailwindcss@3 | NativeWind の依存 |
| | jest / jest-expo | 単体(jest 本体の版は jest-expo の対応版に両リポジトリで揃える — code-style §10) |
| | @playwright/test | web E2E(native は Maestro。外部ツールであり npm 依存ではない) |

### リポジトリ根(devDependencies。集約)

| パッケージ | 用途 |
|---|---|
| eslint / @eslint/js | Lint 本体(v9 flat config — code-style §11) |
| prettier / eslint-config-prettier | フォーマット(検査は独立の prettier --check) |
| eslint-config-expo | apps/expo-app/** への範囲適用(code-style §11) |
| eslint-plugin-security | elec main への範囲適用(code-style §11) |
| eslint-plugin-react-hooks | elec renderer への範囲適用(code-style §11) |
| typescript | tsc 型検査のみ(emit しない — code-style §1) |

## 3. 構築・配備メモ

- elec の双構築: Forge(デスクトップ。window0/1 の双 entry)+ webpack.web(CSR → dist/web)。
- expo の双構築: prebuild + run:ios / run:android(EAS は使わない)+ export:web(single SPA)。
- 静的成果物のイメージ化: expo web と elec web CSR の構築成果物は colima docker(macOS)で container image に構築し、fast-app と同一パイプラインで双クラウドへ配備。
- プラットフォームバリアントの解析: webpack は resolve サフィックスの優先順 / Metro は内蔵。Jest 側は code-style §10 を参照。
- awilix の六端解析は実証済みの閉環: Node ビルド(fastify・elec main)/ browser ビルド(renderer・web CSR・expo native・expo web)。PROXY は全端一致。
