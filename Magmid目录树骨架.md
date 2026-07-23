
Magmid目录树骨架

magmid/                                                # monorepo ルート（npm workspaces）
├── apps/                                              # マイクロサービス群（workspace: apps/*）
│   ├── fast-app0/
│   │   ├── src/
│   │   │   ├── app/                                   # ── ルーティング層（入口）── svc のみ呼ぶ。redis/pgsql に直接触れない
│   │   │   │   ├── restful/                           #   REST: autoload → /restful/*。index.js 不要（各 capability が自分のルートを定義）
│   │   │   │   │   ├── domain0/
│   │   │   │   │   │   ├── business0/
│   │   │   │   │   │   │   ├── fast-app0.domain0.business0.capability0.js   # /restful/domain0/business0/capability0 → svc/restful/…/capability0
│   │   │   │   │   │   │   └── fast-app0.domain0.business0.capability1.js   # /restful/domain0/business0/capability1 → svc/restful/…/capability1
│   │   │   │   │   │   └── business1/                 #   同構造（business0 と同じ。capability ファイルを持つ）
│   │   │   │   │   └── domain1/                       #   同構造（domain0 と同じ）
│   │   │   │   ├── graphql/                           #   domain/business ごとに 1 エンドポイント。index.js 必要（yoga 組み立て）
│   │   │   │   │   ├── domain0/
│   │   │   │   │   │   ├── business0/
│   │   │   │   │   │   │   ├── index.js               #     yoga 組み立て → /graphql/domain0/business0
│   │   │   │   │   │   │   └── _schema/               #     autoload 対象外。resolver は薄く svc を呼ぶだけ
│   │   │   │   │   │   │       ├── fast-app0.domain0.business0.capability0.js   # typeDefs + resolver → svc/graphql/…/capability0
│   │   │   │   │   │   │       └── fast-app0.domain0.business0.capability1.js
│   │   │   │   │   │   └── business1/                 #   business0と同構造
│   │   │   │   │   └── domain1/                       #   domain0と同構造
│   │   │   │   └── socket/                            #   business ごとに Socket.IO Server 1 つ = 物理コネクション 1 本。index.js 必要
│   │   │   │       ├── domain0/
│   │   │   │       │   ├── business0/
│   │   │   │       │   │   ├── index.js               #     Server 生成（専用 path）
│   │   │   │       │   │   └── _namespace/            #     autoload 対象外（socket は fastify-socket.io 装填）
│   │   │   │       │   │       ├── fast-app0.domain0.business0.capability0.js   # io.of('/capability0') → svc/socket/…/capability0
│   │   │   │       │   │       └── fast-app0.domain0.business0.capability1.js
│   │   │   │       │   └── business1/                 #   business0と同構造
│   │   │   │       └── domain1/                       #   domain0と同構造
│   │   │   ├── svc/                                   # ── サービス層 ── redis + pgsql を呼ぶ唯一の層。app と同一構造（restful/socket/graphql から始まる）
│   │   │   │   │                                      #   ※restful/graphql/socket は担う業務能力が異なるため、capability も端点ごとに別ファイル（重複ではない）
│   │   │   │   │                                      #   READ : まず redis → MISS したら pgsql → ホットデータをポリシーに従い redis へ書き戻す → 返却
│   │   │   │   │                                      #   WRITE: pgsql（信頼できる情報源）へ書き込み → redis を無効化 / 更新
│   │   │   │   │                                      #   共通能力は shared/* を import（自前で再実装しない）
│   │   │   │   ├── restful/
│   │   │   │   │   ├── domain0/
│   │   │   │   │   │   ├── business0/
│   │   │   │   │   │   │   ├── fast-app0.domain0.business0.capability0.js   # REST 固有の業務能力。redis→pgsql の cache-aside で実装
│   │   │   │   │   │   │   └── fast-app0.domain0.business0.capability1.js
│   │   │   │   │   │   └── business1/                 #   business0と同構造
│   │   │   │   │   └── domain1/                       #   domain0と同構造
│   │   │   │   ├── graphql/                           #   restfulと同構造（GraphQL 固有の業務能力。restful とは別能力）
│   │   │   │   └── socket/                            #   restfulと同構造（WebSocket 固有の業務能力。restful/graphql とは別能力）
│   │   │   ├── redis/                                 # ── キャッシュ層 ── svc からのみ呼ばれる。pgsql は呼ばない。ツリーは svc と 1:1
│   │   │   │   │                                      #   純粋なキャッシュ操作のみ: get / set（TTL 付き）/ del。ビジネスロジック・DB アクセスを持たない
│   │   │   │   ├── restful/
│   │   │   │   │   ├── domain0/
│   │   │   │   │   │   ├── business0/
│   │   │   │   │   │   │   ├── fast-app0.domain0.business0.capability0.js   # svc/restful/…/capability0 と 1:1
│   │   │   │   │   │   │   └── fast-app0.domain0.business0.capability1.js
│   │   │   │   │   │   └── business1/                 #   business0と同構造
│   │   │   │   │   └── domain1/                       #   domain0と同構造
│   │   │   │   ├── graphql/                           #   restfulと同構造
│   │   │   │   └── socket/                            #   restfulと同構造
│   │   │   ├── pgsql/                                 # ── 永続化層（信頼できる情報源）── svc からのみ呼ばれる。redis は呼ばない。ツリーは svc と 1:1
│   │   │   │   │                                      #   純粋なデータアクセスのみ: SQL クエリのみ。ビジネスロジック・キャッシュアクセスを持たない
│   │   │   │   ├── restful/
│   │   │   │   │   ├── domain0/
│   │   │   │   │   │   ├── business0/
│   │   │   │   │   │   │   ├── fast-app0.domain0.business0.capability0.js   # svc/restful/…/capability0 と 1:1
│   │   │   │   │   │   │   └── fast-app0.domain0.business0.capability1.js
│   │   │   │   │   │   └── business1/                 #   business0と同構造
│   │   │   │   │   └── domain1/                       #   domain0と同構造
│   │   │   │   ├── graphql/                           #   restfulと同構造
│   │   │   │   └── socket/                            #   restfulと同構造
│   │   │   ├── plugins/
│   │   │   │   ├── pgsql.js                           #   postgres plugin 定義
│   │   │   │   ├── redis.js                           #   node-redis plugin 定義
│   │   │   │   └── graphql.js                         #   GraphQL Yoga plugin 定義
│   │   │   ├── extension/                             #   MCP Server Tools 置き場（複数MCP Server定義、Tool添加）、magdev/{elec-app, expo-app}/**/connector/に指令を送る
│   │   │   ├── constants/                             #   マイクロサービス全体の定数
│   │   │   ├── error/                                 #   エラー定義・ハンドラ
│   │   │   ├── helpers/                               #   汎用ヘルパ
│   │   │   ├── logger/                                #   ロガー（TSlog 等）の生成・設定
│   │   │   ├── types/                                 #   JSDoc typedef
│   │   │   ├── register.js                            #   fastify.register + autoload（restful + graphql）+ fastify-socket.io(コミュニティplugin) + fastifyMcp
│   │   │   └── server.js                              #   起動入口（plugins/register を呼び listen）
│   │   ├── docs/                                      # マイクロサービス個別設計ドックス
│   │   ├── scripts/                                   # マイクロサービス個別スクリプト
│   │   ├── .env                                       # このマイクロサービスの環境変数
│   │   ├── .gitignore
│   │   ├── README.md
│   │   ├── jest.config.js                             # 単体テスト（マイクロサービスごと）
│   │   ├── jsconfig.json                              # JSDoc / path 設定（TS ではなく JS+JSDoc）
│   │   ├── package.json                               # name: @magmid/fast-app0
│   │   └── playwright.config.js                       # END2END テスト（マイクロサービスごと）
│   └── fast-app1/                                     # 同構造（src/ 以下・各 config 全て fast-app0 と同じ）
│       └── …
├── shared/                                            # 抽出した汎用能力（workspace: shared/*）。capability 粒度でパッケージ
│   ├── func-app0/                                   # 複数マイクロサービス横断で再利用するcapability
│   │   ├── src/
│   │   │   ├── index.js                               #   公開 API（svc 関数をエクスポート）、消費側はこれだけを import
│   │   │   ├── svc.js                                 #   svc非依存の能力ロジック
│   │   │   ├── redis.js                               #   キャッシュ操作。接続は消費側が注入
│   │   │   ├── pgsql.js                               #   データアクセス。接続は消費側が注入
│   │   │   ├── extension/                             #   MCP Server Tools
│   │   │   ├── constants/                             #   共通定数
│   │   │   ├── error/                                 #   共通エラー定義
│   │   │   ├── helpers/                               #   共通ヘルパ
│   │   │   ├── logger/                                #   共通TSlog
│   │   │   └── types/                                 #   JSDoc typedef
│   │   ├── package.json                               #   name: @shared/func-app0
│   │   ├── jsconfig.json                              #   JSDoc / path 設定
│   │   ├── jest.config.js                             #   単体テスト
│   │   └── README.md
│   └── func-app1/                                   # 同構造
├── docs/                                              # CLAUDE.mdの補充ドックス
├── scripts/                                           # monorepo 全体スクリプト
├── .env
├── .gitignore
├── .prettierignore
├── .prettierrc.json
├── CLAUDE.md
├── LICENSE
├── README.md
├── compose.yaml                                       # ローカル依存（pg / redis 等）の起動
├── eslint.config.js                                   # lint はルートに集約（全 workspace 共通）
├── package-lock.json
└── package.json                                       # workspaces: ["apps/*", "shared/*"]


---
elec-app目录树骨架

elec-app/
├── assets/                              # ビルド素材（アプリアイコン等）。Forge/maker が使用。src/assets（UI 素材）とは別物
├── docs/
├── end2end/                             # PlaywrightでEND2ENDテスト。projects で「Electron 起動」「web CSR」の 2 系統を駆動
├── scripts/
├── src/
│   ├── assets/                          # UI 素材（webpack がバンドル）
│   ├── components/                      # ウィンドウ横断の共通コンポーネント（React。main からの import 禁止）
│   ├── constants/                       # 共通定数。main と renderer の両方から import されるものは環境非依存（Node API / DOM 禁止）に保つ
│   ├── helpers/                         # 共通ヘルパ（同上: 双方から使うものは環境非依存に保つ）
│   ├── hooks/                           # React カスタムフック（renderer 専用。main からの import 禁止）
│   ├── error/                           # エラー定義・ハンドラ
│   ├── logger/                          # TSlog ラッパ（expo / electron / fastify 三端で TSlog に統一）
│   ├── types/                           # JSDoc typedef
│   ├── main/                            # ── メインプロセス（Node 環境）── Electron ビルドのみが対象
│   │   │                                #   呼び出し方向: ipc（入口層）→ svc → storage / gateway（並列・相互呼び出し禁止）
│   │   ├── ipc/                         #   ルーティング層 = 唯一の入口層: IPC ハンドラ。svc のみ呼ぶ
│   │   │   └── menu/                    #   ネイティブメニュー / tray / コンテキストメニュー。ハンドラは svc のみ呼ぶ（第二の入口として同居）
│   │   ├── svc/                         #   サービス層: OS レベル業務。storage と gateway を協調する唯一の層
│   │   ├── storage/                     #   状態永続化層: electron-store。renderer 管理の状態（ユーザー偏好等）を
│   │   │                                #   ipc 経由で受け取り永続化。svc からのみ。純粋な read/write のみ
│   │   ├── gateway/                     #   網關層: バックエンド（fastify）への http/socket 通信。svc からのみ。純粋な通信のみ
│   │   ├── connector/                   #   socket.io-clientを使ってクライアントとしてmagmid上のMCP Server(fast-app/src/extension/)と通信、fast-appはsocket serverとして、まずconnectorからfast-app/**/socket/まで握手
│   │   ├── windows/
│   │   │   ├── WindowManager.js         #     全ウィンドウのライフサイクル統括
│   │   │   ├── createWindow0.js         #     window0 生成（window0 エントリ + window0.preload を load）
│   │   │   └── createWindow1.js         #     window1 生成
│   │   └── index.js                     #   メインプロセス エントリ（app.whenReady → WindowManager）
│   ├── preload/                         # contextBridge。ウィンドウごとに 1 ファイル（sandbox 前提の薄い橋）
│   │   ├── window0.preload.js
│   │   └── window1.preload.js
│   └── renderer/                        # ── レンダラー = React CSR ──（共有物は src/ 直下へ統合済み。ここは bridge + 各ウィンドウのみ）
│       ├── bridge/                      #   ★プラットフォーム分岐（大差異）の唯一の場所。gateway からのみ拡張子なしで import
│       │   ├── bridge.electron.js       #     Electron 実装: preload が公開した window API（IPC）を包む
│       │   └── bridge.web.js            #     web 実装: HTTP / Web API で等価機能を提供
│       ├── window0/                     # ── ウィンドウ #0 = 独立した React CSR アプリ ──
│       │   │                            #   呼び出し方向: app（ルート層）→ svc → store / gateway（並列・相互呼び出し禁止）
│       │   │                            #   永続化フロー: store（zustand）→ svc → gateway → bridge
│       │   │                            #     → [electron] IPC → main/ipc → main/svc → main/storage（electron-store）
│       │   │                            #     → [web] HTTP → fastify 側 / もしくは Web Storage
│       │   ├── app/                     #   ルーティング層: TanStack Router file-based routes
│       │   │   │                        #     ※route ファイルにプラットフォーム接尾辞は禁止（router-plugin は webpack 解決を通らない）
│       │   │   ├── -tanstack.js         #     router-plugin 生成物（generatedRouteTree で此処を指定。手編集禁止。
│       │   │   │                        #       `-` 接頭辞 = routeFileIgnorePrefix（デフォルト '-'）により route 走査対象外）
│       │   │   ├── -history.js          #     単一 router: __PLATFORM__ 定数で HashHistory / BrowserHistory を分岐（死枝はビルドで除去）
│       │   │   ├── __root.jsx           #     ルートレイアウト
│       │   │   └── index.jsx            #     / 画面（画面 = route ファイル）
│       │   ├── svc/                     #   サービス層: UI 業務。store と gateway を協調する唯一の層
│       │   ├── store/                   #   状態管理層: zustand。svc からのみ。純粋な状態操作のみ
│       │   ├── gateway/                 #   網關層: 通信。svc からのみ。プラットフォーム差は bridge 経由で吸収
│       │   ├── components/              #   このウィンドウ専用コンポーネント
│       │   ├── index.css                #   Tailwind ディレクティブ
│       │   ├── index.html               #   両ビルド共用テンプレート
│       │   └── index.jsx                #   マウント エントリ。'./app/-history' を import
│       └── window1/                     # ── ウィンドウ #1 ── 同構造（window0 と同じ。相互 import 禁止、共有物は src/ 直下へ）
├── README.md
├── babel.config.cjs                     # babel-loader と jest（babel-jest）が共用 — 変換設定の単一情報源
├── forge.config.js                      # webpack.electron.config.js から { mainConfig, rendererConfig } を import。
│                                        #   renderer.entryPoints = window0 / window1 の 2 件（各 preload を紐付け）
├── .gitignore                           # .webpack/ out/ dist/ 等（-tanstack.js はコミット推奨: ビルド不要で参照可能に）
├── jest.config.js                       # projects: main 系 = node 環境 / renderer 系 = jsdom 環境。globals に __PLATFORM__ を定義
├── jsconfig.json                        # JSDoc / path 設定（TS ではなく JS+JSDoc）
├── package.json                         # scripts: start/make（Forge）と build:web（webpack.web.config.js）を分離
│                                        #   依存分類の規律: ビルド期/デスクトップ系は devDependencies、サーバ実行時系は dependencies
├── playwright.config.js                 # projects: electron 実行系 + web CSR 実行系
├── tailwind.config.js                   # content: src 配下の .js/.jsx + .electron/.web 変種
├── webpack.electron.config.js           # { mainConfig, rendererConfig } を export。resolve.extensions で .electron.* 優先
│                                        #   ＋ DefinePlugin: __PLATFORM__='electron' ＋ router-plugin（window0/window1 各 1 設定）
├── webpack.web.config.js                # web CSR ビルド（window0 / window1 の 2 エントリ → dist/web/*）。resolve.extensions で .web.* 優先
│                                        #   ＋ DefinePlugin: __PLATFORM__='web' ＋ router-plugin（同上）
└── webpack.rules.js                     # 両ビルド共通の loader ルール


---
expo-app目录树骨架

expo-app/                                # apps/expo-app（npm workspaces: magdev 配下）
├── assets/                              # ビルド素材（アイコン / スプラッシュ）。app.json が参照
├── docs/
├── end2end/                             # Playwright E2E（web ビルドのみ対象）
├── scripts/
├── src/                                 # ★呼び出し方向: app / connector（入口層）→ svc → store / gateway。逆方向・飛び越し禁止
│   ├── app/                             # 入口層 #1: Expo Router file-based routes。svc のみ呼ぶ
│   │   ├── _layout.jsx                  #   ルートレイアウト（global.css を import）
│   │   └── index.jsx                    #   / 画面
│   ├── connector/                       # 入口層 #2: Socket.IO クライアント。fastify の server としての socket route へ握手し、接続後はmagmid/**/extension/にあるMCP serverの指令を分発。connectorはproject内にsvcのみ呼ぶ
│   ├── bridge/                          # プラットフォーム分岐の唯一の場所。拡張子なしで import
│   │   ├── bridge.native.js             #   iOS/Android 共通実装
│   │   ├── bridge.ios.js                #   iOS 固有（.native より優先。差がある場合のみ）
│   │   ├── bridge.android.js            #   Android 固有（同上）
│   │   └── bridge.web.js                #   web 実装
│   ├── assets/                          # UI 素材（Metro がバンドル）
│   ├── components/                      # 共通コンポーネント
│   ├── constants/                       # 共通定数
│   ├── gateway/                         # 網關層: fastify への HTTP/WS 通信。svc からのみ呼ばれる。平台差は bridge で吸収
│   ├── helpers/                         # 共通ヘルパ
│   ├── hooks/                           # React カスタムフック
│   ├── error/                           # エラー定義・ハンドラ
│   ├── logger/                          # TSlog ラッパ（三端共通で TSlog）
│   ├── store/                           # 状態管理層: zustand。svc からのみ呼ばれる。
│   │                                    #   永続化: store → bridge（native: AsyncStorage / web: localStorage）
│   ├── svc/                             # サービス層: app / connector 両入口から呼ばれ、store と gateway を協調する唯一の層
│   ├── types/                           # JSDoc typedef
│   └── global.css                       # Tailwind ディレクティブ（NativeWind v4）
├── README.md
├── app.json                             # web.output: "single"（SPA。サーバコードなし）
├── babel.config.cjs                     # babel-preset-expo（Platform.OS を編譯期インライン化）。jest と共用
├── .gitignore
├── jest.config.js                       # preset: jest-expo
├── jsconfig.json                        # JSDoc / path 設定
├── metro.config.cjs                     # 接尾辞解決は内蔵（web: .web 優先 / native: .ios → .android → .native）
├── package.json                         # name: @magdev/expo-app。scripts: start / export:web
├── playwright.config.js                 # E2E（web ビルドを駆動）
└── tailwind.config.cjs                  # NativeWind v4（Tailwind v3 系。Electron 側も v3 で統一）







--------------------------------
magdev目录树骨架

magdev/                                          # npm workspaces ルート（クライアント側 monorepo。サーバ側 magmid と対）
├── apps/                                        # クライアントアプリ群（workspace: apps/*）
│   ├── elec-app/                                # Electron + React。デスクトップアプリと web CSR の 2 系統をビルド
│   │   ├── assets/                              # アプリアイコン等のビルド素材（Forge が使用。src/assets とは別物）
│   │   ├── docs/
│   │   ├── end2end/                             # Playwright E2E（Electron 起動系と web CSR 系の 2 projects）
│   │   ├── scripts/
│   │   ├── binary/                              # Livekit、Xray-core など独立的な binary
│   │   ├── plugins/                             # register native packages
│   │   ├── src/
│   │   │   ├── assets/                          # UI 素材（webpack がバンドル）
│   │   │   ├── components/                      # 全ウィンドウ共通の React コンポーネント（main から import 不可）
│   │   │   ├── constants/                       # 共通定数（main と renderer 両方が使うものは Node API / DOM に依存させない）
│   │   │   ├── helpers/                         # 共通ヘルパ（同上）
│   │   │   ├── hooks/                           # React カスタムフック
│   │   │   ├── error/                           # エラー定義・ハンドラ
│   │   │   ├── logger/                          # TSlog ラッパ（expo / electron / fastify の三端で TSlog に統一）
│   │   │   ├── types/                           # JSDoc typedef
│   │   │   ├── main/                            # ══ メインプロセス（Node 環境）══
│   │   │   │   │                                #    流れ: ipc・connector（入口）→ svc → storage・gateway。逆方向と層飛ばしは禁止
│   │   │   │   ├── ipc/                         #    入口 #1: renderer からの IPC を受け、svc を呼ぶだけ
│   │   │   │   │   └── menu/                    #      メニュー / tray / 右クリック。これも入口の一種で、svc を呼ぶだけ
│   │   │   │   ├── connector/                   #    入口 #2: socket.io-client。magmid 側 MCP Server（fast-app/src/extension/）へ
│   │   │   │   │                                #      こちらから握手 → 以後は MCP Server が送ってくる指令を受けて svc を呼ぶ
│   │   │   │   ├── svc/                         #    サービス層: OS まわりの業務ロジック。storage と gateway を使える唯一の層
│   │   │   │   ├── storage/                     #    永続化層: electron-store の read/write だけ。svc からのみ呼ばれる
│   │   │   │   ├── gateway/                     #    通信層: fastify への http/socket 通信だけ。svc からのみ呼ばれる
│   │   │   │   ├── windows/
│   │   │   │   │   ├── WindowManager.js         #      全ウィンドウの生成・破棄を統括
│   │   │   │   │   ├── createWindow0.js         #      window0 生成。contextIsolation / sandbox 有効・nodeIntegration 無効を固定
│   │   │   │   │   └── createWindow1.js         #      window1 生成（同じ安全既定）
│   │   │   │   └── index.js                     #    エントリ: app.whenReady → WindowManager
│   │   │   ├── preload/                         # contextBridge の薄い橋。ウィンドウごとに 1 ファイル
│   │   │   │   ├── window0.preload.js
│   │   │   │   └── window1.preload.js
│   │   │   └── renderer/                        # ══ レンダラー（React CSR）══
│   │   │       ├── bridge/                      #    Electron 版と web 版で実装を切り替える唯一の場所。
│   │   │       │   │                            #      import は拡張子なし。どちらを使うかはビルド設定が決める
│   │   │       │   ├── bridge.electron.js       #      Electron 実装（preload が公開した window API を包む。electronAPI はここと preload のみ）
│   │   │       │   └── bridge.web.js            #      web 実装（同じ機能を HTTP / Web API で提供）
│   │   │       ├── window0/                     # ── ウィンドウ #0。単体で完結した React アプリ ──
│   │   │       │   │                            #    流れ: app（入口）→ svc → store・gateway。逆方向と層飛ばしは禁止
│   │   │       │   │                            #    設定の保存: store → svc → gateway → bridge →
│   │   │       │   │                            #      Electron 時: IPC で main へ渡り electron-store に保存 / web 時: HTTP か Web Storage
│   │   │       │   ├── app/                     #    入口: TanStack Router のファイルベースルート（route に平台接尾辞は使わない）
│   │   │       │   │   ├── -tanstack.js         #      route ツリー生成物（`-` 始まりは route と見なされない。手編集禁止）
│   │   │       │   │   ├── -history.js          #      router 本体。__PLATFORM__ 定数で Hash / Browser History を選択
│   │   │       │   │   ├── __root.jsx           #      ルートレイアウト
│   │   │       │   │   └── index.jsx            #      / 画面
│   │   │       │   ├── svc/                     #    サービス層: UI 業務。store と gateway を使える唯一の層
│   │   │       │   ├── store/                   #    状態管理: zustand。svc からのみ呼ばれる
│   │   │       │   ├── gateway/                 #    通信層: svc からのみ。Electron / web の差は bridge が吸収
│   │   │       │   ├── components/              #    このウィンドウ専用コンポーネント
│   │   │       │   ├── index.css                #    Tailwind ディレクティブ（v3）
│   │   │       │   ├── index.html               #    両ビルド共用テンプレート（CSP メタを含む）
│   │   │       │   └── index.jsx                #    マウント（'./app/-history' を import）
│   │   │       └── window1/                     # ── ウィンドウ #1。window0 と同構造（相互 import 禁止。共有物は src/ 直下へ）──
│   │   ├── README.md
│   │   ├── .env                                 # 接続先など。Node ネイティブで読む（--env-file / process.loadEnvFile）。dotenv 不使用
│   │   ├── .gitignore                           # .webpack/ out/ dist/ など（-tanstack.js はコミットする）
│   │   ├── babel.config.cjs                     # webpack（babel-loader）と Jest（babel-jest）が同じ設定を共用
│   │   ├── forge.config.js                      # Forge 設定。webpack.electron.config.js を取り込み、entryPoints = window0/1。
│   │   │                                        #   @electron/fuses で runAsNode 等を打包時に無効化
│   │   ├── jest.config.js                       # projects: main = node 環境 / renderer = jsdom 環境。__PLATFORM__ を globals で定義
│   │   ├── jsconfig.json                        # JSDoc / path 設定（TS は使わない）
│   │   ├── package.json                         # name: @magdev/elec-app
│   │   │                                        #   dependencies: react / react-dom / @tanstack/react-router / zustand /
│   │   │                                        #                 socket.io-client / electron-store / tslog
│   │   │                                        #   devDependencies: electron / @electron-forge/cli / @electron-forge/plugin-webpack /
│   │   │                                        #                 @electron/fuses / webpack / babel-loader / @babel/core /
│   │   │                                        #                 @tanstack/router-plugin / html-webpack-plugin / css-loader /
│   │   │                                        #                 postcss / postcss-loader / autoprefixer / tailwindcss@3 /
│   │   │                                        #                 jest / babel-jest / jest-environment-jsdom / @playwright/test
│   │   │                                        #   scripts: start / make（Forge）・build:web・lint・format:check
│   │   ├── playwright.config.js                 # projects: electron 実行系 + web CSR 実行系
│   │   ├── tailwind.config.js                   # Tailwind v3（NativeWind v4 と同系）。content は src 配下＋ .electron/.web 変種
│   │   ├── webpack.electron.config.js           # Electron ビルド。{ mainConfig, rendererConfig } を export。
│   │   │                                        #   .electron.* を優先解決 / __PLATFORM__='electron' / router-plugin /
│   │   │                                        #   process.loadEnvFile で .env を読み内蔵 EnvironmentPlugin で注入
│   │   ├── webpack.web.config.js                # web CSR ビルド（window0/1 → dist/web/*）。.web.* 優先 / __PLATFORM__='web' / 同上
│   │   └── webpack.rules.js                     # 両ビルド共通の loader ルール
│   └── expo-app/                                # Expo + React Native。native アプリと web SPA（single）をビルド
│       ├── assets/                              # アイコン / スプラッシュ（app.json が参照）
│       ├── docs/
│       ├── end2end/                             # Playwright E2E（web ビルドのみ対象）
│       ├── binary/                              # Livekit、Xray-core など独立的な binary
│       ├── plugins/                             # register native packages
│       ├── scripts/
│       ├── src/                                 # ★流れ: app・connector（入口）→ svc → store・gateway。逆方向と層飛ばしは禁止
│       │   ├── app/                             # 入口 #1: Expo Router のファイルベースルート。svc を呼ぶだけ
│       │   │   ├── _layout.jsx                  #    ルートレイアウト（global.css を import）
│       │   │   └── index.jsx                    #    / 画面
│       │   ├── connector/                       # 入口 #2: Socket.IO クライアント。fastify の socket ルートへこちらから握手 →
│       │   │                                    #    以後は magmid/**/extension/ の MCP Server の指令を受けて svc を呼ぶ
│       │   ├── bridge/                          # native / web で実装を切り替える唯一の場所。import は拡張子なし
│       │   │   ├── bridge.native.js             #    iOS/Android 共通実装
│       │   │   ├── bridge.ios.js                #    iOS だけ挙動が違う場合のみ置く（.native より優先）
│       │   │   ├── bridge.android.js            #    Android 固有（同上）
│       │   │   └── bridge.web.js                #    web 実装
│       │   ├── assets/                          # UI 素材（Metro がバンドル）
│       │   ├── components/                      # 共通コンポーネント
│       │   ├── constants/                       # 共通定数
│       │   ├── gateway/                         # 通信層: fastify への HTTP/WS。svc からのみ。平台差は bridge が吸収
│       │   ├── helpers/                         # 共通ヘルパ
│       │   ├── hooks/                           # expo カスタムフック
│       │   ├── error/                           # エラー定義・ハンドラ
│       │   ├── logger/                          # TSlog ラッパ（三端共通）
│       │   ├── store/                           # 状態管理: zustand。svc からのみ。保存先は bridge 経由（AsyncStorage / localStorage）
│       │   ├── svc/                             # サービス層: app と connector の両方から呼ばれ、store と gateway を使える唯一の層
│       │   ├── types/                           # JSDoc typedef
│       │   └── global.css                       # Tailwind ディレクティブ（NativeWind v4）
│       ├── README.md
│       ├── .env                                 # react-native-dotenv が babel 経由で読む（'@env' から import）
│       ├── .gitignore                           # .expo/ dist/ ios/ android/ など
│       ├── app.json                             # web.output: "single"（SPA。API Routes もサーバコードもなし）
│       ├── babel.config.cjs                     # babel-preset-expo（Platform.OS を編譯時に定数化）＋ react-native-dotenv。Jest と共用
│       ├── jest.config.js                       # preset: jest-expo（全リポジトリの Jest の錨点）
│       ├── jsconfig.json                        # JSDoc / path 設定（TS は使わない）
│       ├── metro.config.cjs                     # 接尾辞の解決は Metro 内蔵（web: .web 優先 / native: .ios → .android → .native）
│       ├── package.json                         # name: @magdev/expo-app
│       │                                        #   dependencies: expo / react / react-native / expo-router / nativewind /
│       │                                        #                 zustand / socket.io-client /
│       │                                        #                 @react-native-async-storage/async-storage / tslog
│       │                                        #   devDependencies: babel-preset-expo / react-native-dotenv / tailwindcss@3 /
│       │                                        #                 jest / jest-expo / @playwright/test
│       │                                        #   scripts: start・export:web・prebuild + run:ios / run:android・lint・format:check
│       │                                        #   ※EAS 不使用（デプロイ先は GCP Cloud Run / Aliyun SAE）
│       ├── playwright.config.js                 # E2E（web ビルドを駆動）
│       └── tailwind.config.cjs                  # NativeWind v4（Tailwind v3 系。Electron 側と統一）
├── shared/                                      # 両アプリ共用パッケージ（workspace: shared/*）
│   ├── func-app0/                                   # 共用機能、複数ある
│   │   ├── src/
│   │   │   ├── index.js                               #   公開 API。Node / DOM / native モジュールに依存させない
│   │   │   ├── svc.js                                 #   svc非依存の能力ロジック
│   │   │   ├── constants/                             #   共通定数
│   │   │   ├── hooks/                                 #   共通カスタムフック
│   │   │   ├── error/                                 #   共通エラー定義
│   │   │   ├── plugins/                               #   共通plugin
│   │   │   ├── helpers/                               #   共通ヘルパ
│   │   │   ├── logger/                                #   共通TSlog
│   │   │   └── types/                                 #   JSDoc typedef
│   │   ├── package.json                               #   name: @shared/func-app0
│   │   ├── jsconfig.json                              #   JSDoc / path 設定
│   │   ├── jest.config.js                             #   単体テスト
│   │   └── README.md
│   └── func-app1/                                  　# 同構造
├── docs/                                        # monorepo 全体ドキュメント
├── scripts/                                     # monorepo 全体スクリプト
├── .gitignore
├── .prettierignore                              # 生成物（-tanstack.js / dist / .webpack / .expo など）を整形対象から除外
├── .prettierrc.json                             # 全 workspace 共通の Prettier 設定（JSON 構文）
├── CLAUDE.md
├── LICENSE                                      # MIT
├── README.md
├── eslint.config.js                             # ルート 1 枚に集約した flat config（magmid 側も同じ四点セットで同構）:
│                                                #   全体      : @eslint/js の recommended ＋ 最後に eslint-config-prettier
│                                                #   expo-app  : eslint-config-expo を追加適用
│                                                #   elec main : eslint-plugin-security を適用（Node コードの危険パターン検出）
│                                                #   elec renderer: eslint-plugin-react-hooks ＋ 内蔵 no-restricted-imports /
│                                                #     no-restricted-globals で「renderer から 'electron' を import 禁止・
│                                                #     electronAPI は bridge / preload のみ」を強制
│                                                #   ※eslint-plugin-prettier は使わない（整形チェックは prettier --check で別実行）
├── package-lock.json
└── package.json                                 # name: magdev / private: true / workspaces: ["apps/*", "shared/*"]
                                                 #   devDependencies（lint/format はルートに集約）:
                                                 #     eslint / @eslint/js / prettier / eslint-config-prettier /
                                                 #     eslint-config-expo / eslint-plugin-security / eslint-plugin-react-hooks
                                                 #   overrides: react / react-native など真のシングルトンのみ（Expo SDK の版を基準に固定）
                                                 #   scripts: lint・format:check（-ws で全 workspace を一括実行）












================================================================================
magmid / magdev 项目约定
magmid = 服务端 monorepo（fastify 微服务群）
magdev = 客户端 monorepo（elec-app + expo-app）
================================================================================

──────────────────────────────────────────────
一、共通约定（三端：fastify / electron / expo）
──────────────────────────────────────────────

【语言与类型】
- 全仓 JS + JSDoc，不使用 TypeScript（tsc 仅作类型检查）。
- jsconfig.json 每个 workspace 一份，管理 JSDoc / path 设置。
- YAML 配置文件保留 .yml/.yaml 扩展名，内容用 JSON 语法书写。

【测试】
- 单元测试统一 Jest；
- ENDPOINT(fastifyのみ) 统一テスト inject+socket.io(graphql subscriptsはsocket.ioに切り替え)(fast-app/scripts/seed.jsとFake.jsライブラリでpgsqlのseed schema(fast-app名によりseed schema下のnamespaceを命名)にfakeデータを導入・更新・清掃) ・ END2END 统一テスト Playwright（UI付け、人間みたい）。
- babel 配置には构建器と Jest をファイルを分けて書きましょ（babel.build.config.cjs+babel.jest.config.cjs？、検討して）

【日志】
- 三端统一 TSlog v5（不是 pino）。各端 src/logger/ 提供封装。

【Lint / Format】
- ESLint v9 flat config，根目录一枚 eslint.config.js 集约，magmid 与 magdev 同构。
- 四件套：eslint + @eslint/js（recommended）+ prettier + eslint-config-prettier（置于最后）。
- 不使用 eslint-plugin-prettier；格式检查独立跑 prettier --check。
- 追加（按 files 范围）：
  · apps/expo-app/**            → eslint-config-expo
  · elec-app src/main/**        → eslint-plugin-security
  · elec-app src/renderer/**    → eslint-plugin-react-hooks
    ＋ 内置 no-restricted-imports / no-restricted-globals 做边界执法
- 不引入年久失修的包（例：eslint-plugin-electron等、生态荒废包一律不采用）。
- .prettierrc.json（JSON 语法）+ .prettierignore（排除生成物）置于仓库根。

【命名与占位符】
- 占位符从 0 起计数：fast-app0 / domain0 / business0 / capability0，树中出现 0、1 即可。
- 序号仅示意"不同"，不同子树中同号不代表同一实体。
- fastify 侧文件全限定名用 . 连接：fast-app0.domain0.business0.capability0.js。
- 层级语义：domain（域）高于 business（業務）高于 capability（能力单元）。
  多个 business 属于一个 domain；路由层的 business 目录下按 capability 拆文件。

【非路由前缀】
- 以 - 或 _ 开头的文件/目录 = 非路由模板，被路由扫描机制忽略：
  · fastify autoload：ignorePattern: /(^|[/\\])[-_]/
  · TanStack Router：routeFileIgnorePrefix 默认 '-'（-tanstack.js / -history.js）
  · Expo Router：_ 前缀（_layout.jsx 等官方惯例）

【分层总纲（三端同构）】
- 形状统一为：入口层（可多个，互相平级）→ svc（服务层）→ 两个哑层（平级）。
- 单向调用：禁止反向、禁止跳层、两个哑层互不调用。
- svc 是唯一同时持有两个哑层的层；入口层只准调 svc。
- 哑层保持"纯"：只做本职操作，不含业务逻辑，可独立替换。
  · fastify:   app（api/graphql/ws）→ svc → redis / pgsql
  · electron主: ipc・connector      → svc → storage / gateway
  · electron渲: app                 → svc → store / gateway
  · expo:      app・connector       → svc → store / gateway

pages componentsは常にjsxに書いて、それ以外はjsファイルに書いて、特の配置ファイルはmjsやcjsに書いて(package.jsonのtypeに衝突場合のみ)。
magdev,magmidともESMを基準として使用し、package.jsonのtypeにmoduleを特定。

【monorepo 与依赖】
- npm workspaces，root package.json：workspaces: ["apps/*", "shared/*"]，private: true。
- 不使用 Turborepo（不用 TS 故无增量类型构建需求）。
- overrides 只用于真单例（react / react-native 等），以 Expo SDK 锁定版本为基准。なるべくoverrides不使用。
- 依赖分类纪律：服务端运行时依赖 → dependencies；构建期/桌面端依赖 → devDependencies。
- shared/func-app：跨 app 共用能力包（magmid、magdev 两仓同名约定），两仓ともshared/func-app0, shared/func-app1分けて、funcは昨日の意味で、機能により複数func-appある可能。
  源码直发（不预构建，Metro / webpack 均可直接消费），保持环境无关
  （不依赖 Node API / DOM / native 模块），name: @magmid/func-app、@magdev/func-app。

【环境变量】
- fastify / electron：dotenvを導入しましょう、変更して。
- expo：react-native-dotenv（babel 插件，import { X } from '@env'）。

【MCP 控制流（跨仓）】
- magmid 每个微服务在 src/extension/ 持有 MCP Server（fastify-mcpライブラリ）。
- 流程：客户端 connector/（Socket.IO client，入口层）主动向该微服务的 socket 路由握手
  → 连接建立后方向反转：extension/ 的 MCP Server 经 socket 向已连接的
  Electron / Expo 客户端下发指令 → connector 按事件名分发、只调客户端 svc。
- MCP Server 同时直接调用本微服务自己的 svc —— 一个 MCP Server 控制
  「自身微服务（自治，绝不跨微服务）+ 多个客户端 app」。
- connector 与 bridge 是两个无关目录（前者=socket 入口层，后者=平台适配层）。
- 注意：connector ↔ extension 的事件协议横跨两仓，需防协议漂移（长期课题）。

【部署】
- 服务端：GCP Cloud Run + Aliyun SAE（双云）。
- 不使用 Expo EAS；native 走 prebuild + 本地构建。
- Docker：多阶段构建 + npm ci --omit=dev（workspace 感知剪枝），fast-app毎に、expo web single exported static files, electron react web built static files,をcolima docker(macOS必要)でcontainer imageに構築。
  保持源码目录结构进镜像（不做单文件 bundle —— @fastify/autoload 依赖运行时目录扫描）。

──────────────────────────────────────────────
二、fastify 部分（magmid）
──────────────────────────────────────────────

【仓库结构】
- magmid/apps/<fast-app>/（各微服务）+ magmid/shared/func-app/ + 根级 docs・scripts。
- 每个微服务：src/ + docs/ + scripts/ + .env + jest.config.js + jsconfig.json
  + playwright.config.js + package.json（@magmid/<fast-app>）。
- src/ 直下：app/ svc/ redis/ pgsql/ plugins/ extension/ constants/ error/
  helpers/ logger/ types/ server.js register.jsを含まれ

【分层与调用方向】
- app（路由层）→ svc（服务层）→ redis（缓存层）/ pgsql（持久层）。
- app 绝不直连 redis/pgsql；redis 与 pgsql 平级、互不调用。
- READ ：先 redis → MISS 再 pgsql → 按策略（热点判定/TTL）把结果回写 redis → 返回。
- WRITE：写 pgsql（数据真相源）→ 失效或刷新 redis。
- redis 层只做 get / set(TTL) / del；pgsql 层只做 SQL；均无业务逻辑。
- 命中判定、回写策略、热点标准等决策只发生在 svc。

【目录层级】
- app / svc / redis / pgsql 四层完全同构，层级顺序：
  协议（restful/graphql/socket）→ domain → business → capability（文件）。
- restful / graphql / socket 三种端点承载不同的业务能力，svc 里也按端点分属不同文件
  （这是能力差异，不是重复实现）。
- svc ↔ redis ↔ pgsql 在 capability 粒度一一对应。

【app/restful（REST）】
- autoload 装载，路径即 URL，前缀 /restful。
- 不需要 index.js：每个 capability 文件自带路由定义。
  /restful/<domain>/<business>/<capability>。

【app/graphql（graphql-yoga）】
- 每个 business 一个端点：<domain>/<business>/index.js 组装 yoga → /graphql/<domain>/<business>。
- _schema/（autoload 忽略）内 domain-per-file：typeDefs + 瘦 resolver 同文件，resolver 只调 svc，不含业务逻辑。

【app/socket（Socket.IO）】
- 每个 business 一个 Socket.IO Server（独立 path）= 一条物理连接。
  <domain>/<business>/index.js 建 Server。
- _namespace/ 内每文件 = 一个 namespace（io.of('/<name>')），
  多 namespace 复用该 Server 的同一条物理连接（多路复用）。
- namespace 名是逻辑标识符（协议帧传递），不是真实 URL；真实 URL 只有 Server 的 path。
- room = namespace 内部的运行时分组（socket.join / to().emit），Socket.IO 原生支持。
- socket 不走 autoload：fastify-socket.ioライブラリ挂载 socket.io 并装填 app/socket。

【extension / 入口】
- src/register.js：集约注册
- extension/：MCP Server（fastify-mcp）。调用本微服务 svc（自治）
  + 经 socket 控制已连接的客户端。
- server.js：启动入口（调 register → listen）。

──────────────────────────────────────────────
三、expo + electron 部分（magdev）
──────────────────────────────────────────────

【仓库结构】
- magdev/apps/elec-app + magdev/apps/expo-app + magdev/shared/func-app。(func-app0, func-app1並列して)
- package name：@magdev/elec-app、@magdev/expo-app、@shared/func-app。
- 根级：eslint.config.js / .prettierrc.json / .prettierignore / docs / scripts。

【平台分歧策略（两 app 通用）】
- 大差异（整份实现不同）→ bridge/ 文件对，import 一律不带扩展名，
  由构建器的后缀优先级决定取哪份：
  · electron: bridge.electron.js / bridge.web.js（webpack resolve.extensions）
  · expo:     bridge.native.js / bridge.web.js（Metro 内建），
              iOS/Android 有差异时再加 bridge.ios.js / bridge.android.js
              （解析序 native 侧：.ios/.android → .native → 素）
- 小差异（一行分支）→ 编译期常量 + 死代码消除：
  · electron: __PLATFORM__（DefinePlugin 注入；Jest globals 提供测试值）
  · expo:     Platform.OS（babel-preset-expo 编译期内联）
- bridge/ 是平台分歧的唯一场所；route 文件禁止平台后缀
  （TanStack router-plugin 不走 webpack 解析；Expo Router 虽支持但按全仓约定不用）。
- 显式写 ./xxx.electron.js 绕过机制 = 违规；
  window.electronAPI 只允许出现在 bridge/*.electron.js 与 preload（ESLint 强制）。
- alias 保留给路径缩写与将来的整目录替换，不用于平台分流。

【connector（两 app 通用）】
- Socket.IO 客户端入口层，与 app/（及 electron 的 ipc/）平级。
- 主动向 fastify 的 socket 路由握手 → 接受 extension/ MCP Server 指令
  → 按事件名分发 → 只调 svc（禁直调 store / gateway）。
- Electron 侧 connector 位于主进程（main/connector）；renderer 不持有 connector。
- 入口层保持平台无关；指令执行的平台差异下沉到 svc 以下经 bridge 吸收。

【elec-app】
- 双构建：Electron 桌面（Forge + webpack 插件）+ web CSR（dist/web，双 entry）。
- 主进程分层：ipc（含 menu/ 子目录：菜单/tray/右键，同为入口）・connector
  → svc（OS 级业务）→ storage（electron-store 纯读写）/ gateway（对 fastify 通信）。
- 渲染进程：window0 / window1 两个完全对称、互不 import 的 React CSR 应用；
  共享物一律上提 src/ 直下（assets/components/constants/helpers/hooks/logger/types；
  被 main+renderer 双方使用者须环境无关）。
- 每窗口：app（TanStack Router file-based）→ svc → store（zustand）/ gateway。
  app/ 内：-tanstack.js（生成物，提交入库）、-history.js（单一 router，
  __PLATFORM__ 分流 Hash/Browser History）、__root.jsx、route 文件。
- state持久化流：
  → [electron] IPC → main/ipc → main/svc → main/storage
  → [web] Web Storage。
- webpack 三文件：webpack.electron.config.js（export { mainConfig, rendererConfig }，
  forge.config.js 直接 import）/ webpack.web.config.js / webpack.rules.js（共用 rules）。
- 安全硬化：createWindowN.js 钉死 contextIsolation:true・sandbox:true・
  nodeIntegration:false；index.html 含 CSP；打包期 @electron/fuses 封锁
  runAsNode / NODE_OPTIONS 等。
- Jest Unit test：main 系 = node 环境 / renderer 系 = jsdom 环境。
- Playwright END2END test： Electron 系 + web CSR 系。

【expo-app】
- 双构建：native（prebuild + run:ios / run:android，不用 EAS）
  + web SPA（app.json web.output: "single"，无 API Routes、无服务端代码）。
- src/ 分层：app（Expo Router，src/app 官方支持）・connector
  → svc → store（zustand）/ gateway。
- state持久化流：store（zustand persist）→ bridge（native: AsyncStorage / web: Web Storage）。
- Jest：preset jest-expo。Playwright：仅 web end2end test（无法驱动 native）。Maetro: native app end2end test
- metro.config.cjs：平台后缀解析内建，无需额外配置。

【样式】
- expo: NativeWind v4（Tailwind v3 语法系）；electron: Tailwind v3 —— 两端类名互通。
- tailwind config 的 content 须包含平台变种（.electron/.web、.native/.web 等）。
- theme（claude design）抽根级共享文件(shared/func-app/?)，两配置 import 同一份。
