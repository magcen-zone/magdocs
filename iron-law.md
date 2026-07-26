# iron-law.md — magmid / magdev 共通鉄律

> 適用範囲: magmid(サーバ側 monorepo)と magdev(クライアント側 monorepo)の全 workspace。
> 鉄律は最高位の制約であり、いかなるコード・レビュー・生成物もこれに違反してはならない。例外は律文内に明示された豁免に限る。
> 細則と定型パターンは code-style.md、ディレクトリ構造と依存一覧は magmid-tree-dependency.md / magdev-tree-dependency.md を参照。
> 総則: 全コード(実業務・テスト・スクリプト)は常に人間の読みやすさと簡潔さを確保する。可読性は律と同格の必須品質であり、凝った定型より読める素直さを優先する。

---

## L1 関数式と登録の律

- 全リポジトリ関数式スタイル。クラスを使わない帰結として、IoC 登録の `asClass` は全面禁止。
- 生産コードの IoC 登録は `asFunction` 一本。定数・インスタンス・サードパーティオブジェクトも具名ファクトリに包んで登録する。
  - 根拠①: awilix の `asValue` は lifetime / disposer 非対応の素通し resolver であり、disposer が要る資源(接続等)は元々 `asFunction` でしか登録できない。
  - 根拠②: `asValue` で書ける登録は全て「値を返す具名ファクトリ + singleton 既定(regStrict)」で等価に表現できる(既製関数を注入したい場合もファクトリがその関数を返せばよい)。
  - 根拠③: regStrict の「リテラルキー = fn.name」断言は値には適用できず、`asValue` を許すと命名律(キーの全リポジトリ grep 可達)の網から漏れる。
- 豁免(テスト限定): テストコードにおけるコンテナ登録の上書き(スタブ差し替え)に限り `asValue` を許可する(F1 と同系のテスト豁免。合成ルート統合テストでの利用を想定)。
- ファクトリは具名関数でなければならない。resolver 名 = ファクトリ関数名。
- 登録はオブジェクトリテラルのキーで行う(生産ビルドは関数名を mangle するため、実行時の `fn.name` に依存してはならない):

  ```js
  c.register({ app0Business0SseEmit: asFunction(app0Business0SseEmit).singleton() });
  ```

  dev ビルドでは `regStrict` で「リテラルキー === fn.name」を断言する(dev は無圧縮なので断言が有効。prod では空操作)。minifier の `keep_fnames` は二重保険にしてよいが、正しさの前提にしてはならない。生産コードの登録は一律 regStrict 経由(code-style §4.1)であり、上のコード例は regStrict が内部で生成する素の形の原理説明である。
- 匿名関数・アロー関数の登録は禁止(キーが注入名であり、全リポジトリ grep 可達でなければならない)。

## L2 注入モードとライフサイクルの律

- 注入モードは全端 PROXY に固定。CLASSIC は禁止(圧縮で即壊れる。Hermes の `Function.prototype.toString()` は `[bytecode]` を返す — いずれも実証済み)。
- awilix の既定 lifetime は TRANSIENT だが、regStrict は singleton を既定にする(code-style §4.1)。状態を持つファクトリ(接続・peers・store・holder 等)は singleton を保証する — regStrict 既定に依ってよく、TRANSIENT が要る時のみ明示する(生産登録は一律 regStrict 経由 — L1)。
- ライフサイクルを持つ登録資源(pgsql / redis 接続等)は登録時に必ず `.disposer()` を携行する。socket.io Server はコンテナ外の装配件であり、plugins/socket.js の preClose / onClose が停止を担う(code-style §7)。fastify 側は `@fastify/awilix` の `disposeOnClose: true` で自動解放。fastify の onClose は LIFO であり、コンテナが最後に dispose → socket が先に切れ接続が後に解放される — 順序は自ずと正しい。mcps の sessionId → transport レジストリも同様にコンテナ外の装配件であり、mcps/index の onClose 登録が全 transport の停止とレジストリ破棄を担う(code-style §7)。

## L3 駐地律(業務と通信)

- svc = 業務ロジックの唯一の駐地。
- main↔renderer の IPC 関数(`invoke` / `on` / `send` 等)の駐地は次の2箇所のみ: `main/ipc/` と `renderer/windowN/bridge/`。preload はこの API 群の定義処(ipcRenderer の唯一の駐地)であり、第三の使用処ではない。
- サーバへの通信の駐地は gateway。IPC チャネルとサーバチャネルは無関係であり、混在禁止。
- `window.mainapi` の出現は `bridge/*.electron.js` と preload にのみ許す(ESLint 強制)。
- store への書込は必ず svc を経由する。React コンポーネントは store に対して読取専用の購読のみ(hook 購読 = ビュー束縛であり、L5 豁免③に属す)。
- 状態永続化の処理駐地: renderer・expo 系は `store/`(zustand persist + 注入された persister)、elec main は `storage/`(electron-store)。
- 層間依存は永遠に単方向。いかなる二層も相互 import してはならない。逆向きのデータフローは一律「注入された関数の実行」で表現する。
- 単向性・無環性の判定粒度は capability(resolver)である。層粒度で逆行・横行に見える矢(svc→notifyRenderer / requestRenderer / toMain、store・svc→persister、svc→socket sender 葉、svc・mcps→sse 送出葉、gateway / bridge→handlers 表)は全て「注入された葉の実行」であり、層依存ではない。環は `AwilixResolutionError` として顕在化する(レッドライン信号参照)。

## L4 依存方向とコンテナ中介の律

- 層をまたぐ参照は一律コンテナ経由。直 import が残るのは横断件(constants / helpers / types / error)と同層内部のみ。logger は横断件ではなく登録能力であり、原則 cradle.logger で消費する(コンテナ文脈が無い場面 — config・scripts 等 — に限り直構築を許す)。
- ioc/ は層間 import が許される唯一の場所(合成ルート特権)。ESLint `no-restricted-imports` の files 範囲指定で機械的に強制する。
- import の向きは常に一方向: 入口ファイル(server.js / register.js・main/index.js・renderer/windowN/index.jsx・expo app/_layout.jsx)→ ioc/ → 各層。各層から ioc/ への import は禁止(Service Locator 化)。ioc/ を import してよいのは入口ファイルと scripts/(コンテナを立てないファクトリ直用の特認)のみ。
- 登録権は ioc に唯一。ファクトリは職責の駐地で定義し(notifyRenderer は ipc、mainapi ラッパと persister は bridge、_sender は能動送信を持つ business の `app/<business>/socket/`・`app/<business>/sse/` 直下)、ioc が import して登録する。入口層は自身を登録しない。
- パッケージ世界の切り分け(npm パッケージは層ではなく本律の管轄外。サードパーティと shared/func-* は同待遇):
  - 純能力パッケージ(純関数・定数・design tokens): 横断件待遇。どの層からも直 import 可。
  - 状態を持つ / 注入が要る / ライフサイクルを持つパッケージ能力: ioc が具名ファクトリに包んで登録し、消費側は cradle から取る(postgres.js、node-redis がこの類)。ラッパファクトリは自分のドライバを直 import する(adapter imports its driver)。「職責の駐地で定義」の例外は三類のみ — いずれも固有の職責駐地を持たない設定的ファクトリであり、ioc 内での定義を許す: ①接続 adapter ②config / corsConfig / clientIdentity(env 値・起動時識別を束ねる設定的ファクトリ — code-style §6)③handlers 部分表の合成ファクトリ(受信チャネルごとの純粋な表結合で業務ロジックゼロ、code-style P3)。
  - shared パッケージ内部ではコンテナ構築・cradle 接触を禁止。純関数と純ファクトリのみを export し、依存は一律消費側で注入する(環境非依存の前提)。登録ヘルパ regStrict(code-style §4.1)は受領したコンテナへの登録操作であり、この禁止に当たらない(明示豁免)。

## L5 コンテナ最大化と豁免の律

- awilix を最大限使う: コンテナ化できる箇所は一律コンテナ化し、スタイル統一と疎結合化を図る。
- 豁免は三類のみ(かつ依存単向性に違反しないこと):
  1. ファイル規約・装配規約でロードされる物: autoload ルート、Expo Router / TanStack のページ、preload、各種 config、plugins/ のプロトコル装配件(register.js が装配時に直用)、mcps tools/ の tool 束ファイル;
  2. 無依存の純関数 / 定数(helpers、constants、types、error 定義): ラップは疎結合化の利得ゼロでノイズが増えるだけであり、直 import を継続;
  3. React コンポーネントツリー内部: コンポーネントはランタイムごとに1つの Context Provider からコンテナを取る。コンポーネントは入口層に属し、cradle 消費は合法。
- 遵守事項(違反はアンチパターン):
  - ファクトリは引数注入のみ;
  - cradle 全体を持てるのは入口層(app / mcps / ipc / bridge)のみ。深層へ浸透させてグローバル Service Locator 化することを禁ずる。
- コンテナには「他者にコンテナ経由で消費される物」だけを登録する。

## L6 ランタイム律

- コンテナは JS ランタイム(プロセス / realm)ごとに1個であり、コンテナ同士は互いを認識しない。app 級の個数は次に固定する:
  - fastify: 1 fast-app(= 1 マイクロサービスプロセス)に1個。@fastify/awilix のリクエストスコープ子スコープは使わない(singleton 既定の帰結);
  - expo: 1 app に1個(単一 Hermes ランタイム)。ブラウザ(web 構成)はタブごとに1個;
  - elec: main に1個 + 窓ごとに1個(デスクトップ構成は main + window0 + window1 の計3個。web CSR 構成はブラウザタブごとに1個 — code-style §3.1 R4)。Electron は main と各窓が別プロセス・別 realm であり、コンテナ(オブジェクト)をプロセス跨ぎで共有できない — この個数が「1 app 1個」に最も近い物理下限である。
- 装配順序: ioc 全量登録 → プロトコルと入口の装配 → `listen()` / `render()` / Router マウント。一切の resolve は装配完了後に発生する(PROXY の遅延が保証)。

## L7 SOLID 融合律

> 本律は SOLID の関数式読み替えであり、クラス OOP の教義ではない(SOLID を極限まで適用すると FP に到達する — Seemann「SOLID: the next step is Functional」2014, https://blog.ploeh.dk/2014/03/10/solid-the-next-step-is-functional/)。各原則の FP 対応: S = 純関数と単一責務ファイル、O = 合成と表駆動の拡張、L = バリアントの契約同一、I = 最小依存面の分割代入、D = typedef 契約への共依存。

- **S 単一責務**: ダム層(dumb layer)は純に保つ(redis は get / set / del のみ、pgsql は SQL のみ、gateway は純伝送 + 表引き振り分け、ipc / bridge は通信関数のみ)。capability = 一能力一具名ファクトリ。小さい business は `<business>/index.js` に複数 capability を同居させてよく、肥大時は同ディレクトリ内で能力ファイルに分割する(ioc の import 先を変えるだけ)。一つのモジュールの変更理由は一つ。真実源の単一化(SSOT): 各状態の正本は一箇所のみ — 永続データ = pgsql、UI 状態 = store、接続状態 = conn 保持件、clientId = clientIdentity 件(code-style §6)、deviceId = storage / persister。
- **O 開閉**: 拡張 = 新ファイル / 新表エントリ(ディスパッチ表、autoload、mcps 自動スキャン)であり、既存ロジックは改変しない。合成ルート(ioc)は「拡張のために修正する」ことが許される全リポジトリ唯一の場所(設定であってロジックではない)。mcps の tools はファイルシステム規約の自動スキャン、ioc は明示登録 — この非対称は既裁(登録は lifetime / disposer を個別に裁量する必要があり、明示がそのまま文書になる)。
- **L 里氏替換(バリアント契約律)**: プラットフォームバリアント(bridge.electron/.web、.native/.ios/.android/.web、persister)は同名 export・同シグネチャ・同意味論でなければならない。契約は types/ の共有 typedef で固定し、同一の契約テストを全バリアントにパラメータ化実行して並列検証する(契約テストの存在意義がこの並列検証である)。プロトコルイベントの契約(イベント名・エンベロープ)は両リポジトリで同名・同意味論に保つ(同期リスクは code-style 付録A①)。生産コードでのプラットフォームサフィックスファイルの明示 import は禁止。`*.test.js` と end2end/ は豁免する(この豁免を F1 と呼ぶ)。この形は RN の platform-specific extensions / webpack resolve が前提とする標準形であり、独自発明ではない。
- **I 接口分離**: 登録粒度 = 能力級の具名ファクトリ。神オブジェクト登録を禁ずる。ファクトリは必要なキーだけを分割代入で受け取る(JSDoc `Pick<Cradle,…>` で最小依存面を明示)。svc には gateway 全体ではなく必要な能力の葉を注入する。入口層が cradle 全体を持つのは有界の妥協であり、界 = 「入口は薄く、業務ゼロ」。
- **D 依存倒置**: 高層と低層は共に抽象へ依存する — 注入キーの契約は types/ の typedef で固定し、実装側と消費側が同じ一枚を参照する。L4 により全量実現。

## L8 入口特則律

- 入口層は thin・業務ゼロ・振り分けのみ。
- mcps 特則: mcps 層(src/mcps/)は MCP クライアント(LLM ホスト・端末アプリ)が MCP プロトコル経由でのみ起動する。層 import ゼロ(純 cradle 消費者であり、順方向の svc import すら禁止)。app の各入口(socket / sse 含む)は mcps 層を永遠に呼ばない。MCP(/mcp と tool)は自 fast-app の能力のみに触れる(絶対に他マイクロサービスへ跨がない)。
- 業務イベントを MCP ストリームに載せることを禁ずる: サーバ→端末の push は業務別 sse(`app/<business>/sse`)が担い、`/mcp` は MCP 固有相互作用のみに保つ(code-style §7)。オンライン状態の列挙は cradle 経由で sse hub の peers を読む。

## L9 命名律(app・business・二座標系)

- app 名の形は `<kind>-<name>`。kind ∈ { fast, func, elec, expo } は不変であり、変名は常に name 部のみを変える(プレースホルダ fast-app0 / func-app0 / elec-app / expo-app では「app0」「app」が name 部)。
- **サーバ座標系(magmid)**: business 名は常に `<app>-<business>` 格式(`<app>` = 所属 fast-app の name 部と恒久一致。プレースホルダ: app0-business0 / app0-business1)。MCP 入口層 `src/mcps/` は層名であり本格式の対象外。
- **端末座標系(magdev)**: svc と ioc の業務ディレクトリは `<runtime>-<business>` 格式(runtime ∈ { main, window0, window1, expo })。runtime は固定プレフィックスであり変名対象外 — 変わるのは business ポストフィックスのみ。
- **gateway はサーバ座標系を用いる**: gateway 配下のディレクトリ名は消費先の `<app>-<business>` と同名(両リポジトリで名が一致し、対応が grep で追える)。端末業務(svc)とサーバ伝送件(gateway)の橋は cradle キーの明示消費であり、命名で 1:1 を強制しない。
- fast-app の name 部は fast-app 間で一意であり、端末座標の runtime 語(main / windowN / expo)を name 部に使ってはならない(予約)。帰結として business 名は全リポジトリ横断で一意であり、URL・socket namespace・PostgreSQL schema・graphql 型名・MCP tool 名・cradle キーの衝突は構造的に起きない(導出規則は code-style §2)。
- fast-app を変名する時は、その business 名のプレフィックスと全導出形(schema / namespace / URL / tool 名 / キー / magdev 側 gateway の対応ディレクトリ)が機械的に連動する。
- 本律に違反する命名を開発中に発見した場合、自動修正してはならない — ユーザに警告し、訂正の裁定を仰ぐこと。

## レッドライン信号

- `AwilixResolutionError`(構築期の環)= 設計レッドライン。解法の階梯(最も軽いものを取る):
  1. 純化できる共通ロジック → helpers/ または shared パッケージ(純関数は自ずと環を出る);
  2. 職責混在による環 → S 原則で分割(職責の修正であり、新抽象の追加ではない);
  3. 真に両ファクトリが共に必要とする状態能力 → 独立の capability ファクトリ化(その時点でそれは本来一つの capability である)。
- fastify の二重インスタンス = レッドライン。CI で `npm ls fastify` により単一インスタンスを断言(依存が fastify を巻き込んで二重化していないことの構造断言。真に分岐した日には fastify は「真のシングルトン」資格を持ち、ルート overrides ホワイトリストの合法候補となる)。
