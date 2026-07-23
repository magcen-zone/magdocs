
iron-law.md:
全仓函数式风格。IoC 注册一律 `asFunction`;`asValue` / `asClass` 全面不用って
asValueも使う必要あるでしょ？検証して

`window.elecapi` 只允许出现在 `bridge/*.electron.js` って
window.nodeapiに変名してください。

层间依赖永远单向;任何两层不得互相 import。って
純import可能な方向を明らかして、
magmid(fastify): app -> svc -> redis/pgsql
magdev(expo): app -> svc -> store/gateway
magdev(elec/renderer): app -> svc -> store/gateway
magdev(elec/main): ipc -> svc -> storage/gateway
MCP Serverリクエストの方向を明らかして、
Agent(magdev client) -> mcps(magmid) -> app(magmid) -> gateway(magdev)/svc(magmid)
awilix ioc dir import可能な方向も補充して
ioc(madmid/magdev) <-> app/ipc/svc/redis/pgsql/store/storage/gateway、これ正確性を検討して

expo/expo web/electron webのstate永続化するに処理する場所はstore dirですが、electronはstorageです。これも理解して明記して。

每个 JS 领域一个容器,容器间互不相识って
fastify domainの意味ですか？一つfastify micro serviceは一つcontainerのべきです、明らかして。

React 组件树内部:组件经每领域一个 Context Provider 取容器;って
 Context Providerとawilixは衝突するか？expo web/electron rendererはawilixの仕様が進めますか？検討して


**S 单一职责**:って
truth sourceの単一化も付けてください。


**L 里氏替换**:平台变体(bridge.electron/.web、.native/.ios/.android/.web、
  persister、sender 双端)必须同名导出、同签名、同语义;
  契约由 types/ 共享 typedef 固定;
  同一套契约测试对全部变体参数化执行。
  生产代码禁止显式 import 带平台后缀的文件;
って
必要あるのか？実際に開発やテストするにはアンチパターンですか？複雑化にするか？検討して
契约测试的存在意义即并排验证变体って統一した方がいいです、メンタルモデルの軽減するから。

SOLIDはOOPに対して設計しそうなんですが、node.js function styleに適化のバージョンないですか？調査して。

全repo全コード(実業務コードやテストコード)を常に人間読みやすさ、利落性を確保してください。


---
code-style.md:
fastify 侧文件全限定名以 `.` 连接:`fast-app0.domain0.business0.capability0.js`。って
magdev/magmid treeのみではこのように使って、違うcapabilityを区分するから、実開発はcapability名だけ書いてはいい。

上图箭头表达的是**运行时调用方向**,不是 import 方向(import 已坍缩到 ioc)って
両方とも書いた方がいいです。

`types/cradle.js`って
JSDocファイルは(types/下には全部JSDoc)常にdoc.js postfixです。

`ioc/<domain>/<business>.js`って
`ioc/<domain>/<business>/index.js`にして、dir treeに反映、別に類似のところもこのように修正。
`ioc/<domain>/<business>/{<dir>,<file>}`が付けれるので、未来に拡張しやすいです。

ioc案内のコードはちょっと複雑すぎ、人間読みやすさは全然ないです。
let r = asFunction(fn, ってrは常にfnのfnNameと同名ですが、ここは反映してるのか？

每领域一个 Context Provider 持容器って意味がボヤけてるので、全然わからないです。

plugins/socket.js:自研 registry(create-only;fastify-socket.io 弃用,实证:decorator 硬编码 `io`、fastify 4.x 钉死って
何意味ですか？意味をよりはっきり記述していいですか？現在fastify 5.x使ってるでしょ？

平台分歧:大差异 → bridge 文件对,import 一律不带扩展名,构建器后缀解析定取舍
  (electron: .electron/.web;expo: .native/.web,必要时 .ios/.android 优先于 .native)って
必要性あるのですか？もっと複雑性を致しますか？これはSOLIDのLですか？nodejsは適用ですか？検討して

生产代码禁止显式 import 平台后缀文件;`*.test.js` 与 end2end/ 豁免って
これも同じ、生产代码もimport平台后缀したら、悪いですか？これはSOLIDのLの制約ですか？

---
magdev-tree-dependency.md:
domain1,business1、fast-app1,func-app1など同構造なのに、プレースホルダをdir treeに省略しないでください

---
magmid-tree-dependency.md:
domain1,business1、fast-app1,func-app1など同構造なのに、プレースホルダをdir treeに省略しないでください
app/socket/mcps/connector/_sender.jsって
senderなのに、どうしてconnector businessに置いてるか？その同一物理的なコネクタはbusinessにより決定ではなく、domainの冪ですので、例えばmcps/の下には一つコネクタです。
だから、_sender.jsを別のdirに移動して、app/socket/mcps/{index.js(物理的なコネクタを作る), sender/index.js}
graphqlも同じ、domainにより異なるgraphql instanceを作るのです。

---
mdファイル内容は常にword wrapしないで、左右ロールできるから、調整して。
mdファイル内容は常に日本語の簡体型で書いてください。


Magmid目录树骨架.mdの
magmid / magdev 项目约定
magmid = 服务端 monorepo（fastify 微服务群）
magdev = 客户端 monorepo（elec-app + expo-app）
って
iron-law, code-styleの中に未言及の内容あるか？調査して、価値のある内容をiron-law, code-styleに移して、衝突する場合は、iron-law, code-styleの方が基準です。


