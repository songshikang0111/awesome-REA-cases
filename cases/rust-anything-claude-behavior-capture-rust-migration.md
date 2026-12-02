# rust-anything：先记录旧程序答案，再让Claude Code逐块重建Rust热点

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-02
阶段：待验证

rust-anything由Erkam Yaman开源，用旧程序的行为约束开发者或AI编写的Rust迁移：分析与采样热点，生成桥接，执行原实现录制输入输出，再经真实包装层diff、检查与性能测试。它不是自动恢复闭源原始源码，也不自动写好Rust。Claude Code、Codex、Cursor、Gemini CLI与OpenCode等可接CLI／MCP／Skill；REA未确认。

历史证据（均为北京时间）：codila在2026年11月18日08:21:03介绍Claude Code迁移，08:31:36说当时支持文件写入而不支持网络/数据库。14:14:25转述Node搜索10ms到0.5ms、Python slugify17倍、Ruby shellescape11.8倍、浏览器WASM11.5倍与3万余匹配；17:57:32另报143ms到6.9ms、38251样本、TypeScript/Python/C/Go/Ruby/Java及API回退。它们不是一组基准；最高20倍、免费、无需写Rust和Discord测试仍属推广，17:57帖封存43赞、1220浏览、3转发、17回复。

11月20日10:42:45候选介绍v2.0.0/v2.1.0与Prettier17224次字节一致；先前补读a3f40af（11月20日07:08:15，早于当时08:00窗口）的README与real-world：Prettier3.6.2以oxc解析，重建打印器，未支持构造整文件回退。先报15837次全Rust、8.1%回退。11月22日15:42:40候选介绍v3.1.0，发行元数据为当日05:58:09；固定文档783390fdc841ef42e8f1a7a805c1da1c2b56734c提交于15:51:01，在候选之后，仅作补证。后者将17224次匹配中的纯Rust改为15861、回退7.9%，并另报355/355等价检查；HTML、配置、嵌入语言、解析边界与未知选项等仍回退。该阶段STATUS列TS/JS、Python、Go、Ruby、Java、C真实项目单元验证，Kotlin仅夹具，PHP/C#尚无单元桥接；Android11 TV的Kotlin夹具279/291匹配，12个差异未查。都是当时状态，不冒充v5.1.0现状。

早期项目基准在Apple M4十核、16GB、macOS27.3、Node24.15.0、Rust release上跑两次，计时前比输出。2360个JS/TS文件逐文件起CLI为128.6/143.4秒对6.9/7.2秒，约19倍；预热同集4.2倍，独立doc打印器跨桥反而慢。旧gate只查port.rs、依赖须人工审，app replay不带--build会跑原命令而不报回退；这些旧限制是否全部消除未证明。setup会备份已有配置到<file>.rust-anything.bak，可--no-backup跳过；未在此安装或改配置。

2026年12月2日15:32:37新候选详述v5.1.0与新纠偏。补读官方发行记录确认v5.1.0于11月30日09:57:09Z发布，早于本轮，仅作补证；发行说明列held-out新输入/扰动、spawns/runtime、篡改录制检查、selftest及参数修改/标准输出比较，并列只读仓库与禁网sandbox选项。这是功能说明，不是本合集运行结果。新帖称现为MIT或Apache-2.0、最低Rust1.97；本轮未重读完整v5.1文档，许可、版本与以下细节仍按转述区分。

x18n搜索负载为5万key：视频一帧TypeScript13.8ms、四核Rust0.70ms且同为5314匹配；29函数迁移9582例匹配，逐函数跨桥却只有原版0.2—0.4倍速度。把key留在Rust、整批评分排序、缓存候选并预处理后，文称napi四核0.45—0.56ms、18—22倍，单线程wasm约0.95ms；默认批索引四核约5.1ms。TypeScript也采用同样候选收窄后4.1—5.4ms，相对此基线报告Rust7—12倍。收益混合算法、并行、缓存与调用粒度，不是执行bridge自动得到，也不是整应用20倍。

候选说早期Java slugify加速已撤回：四核Rust对Java串行且计时不同，Unicode分类也错，a²b在Java为a-b而Rust保留a²b；五万条基准与录制均漏掉。后用JMH同输入同线程并计复制，在Windows/Core i5-12450H四线程为Java9.8ms、Rust24.7ms，Java更快。原有速度宣传不能继续作当前收益。样本通过仅限被测输入；TS/JS错误比较类型，消息默认不逐字比，必要时需另加契约测试。

候选还称json-server录制514个HTTP案例，逐步front-door接管、回退从读阶段22.6%到0，最终514/514且去掉旧程序；CLI仍有手工工作，JSON5、部分请求体限制和孤立代理项仍有差异或未覆盖。HTTP/SMTP替身与数据库重置导出只检查配置并录制的副作用，不覆盖所有消息队列或并发时序。v5.1.0 held-out在TS/JS napi路径执行，其他语言跳过；README的TS/JS、Python、C、Go、Ruby、Java、C#、PHP标Verified与Kotlin、PowerShell、Swift标Tested，是转述的真实项目/夹具阶段，不是所有语法与应用支持。

录制会真执行旧代码；此前app record每例两次，diff/gate/replay也会重跑，可能写文件、发请求、改数据库，须副本与隔离测试环境、无生产凭据。新sandbox选项不等于默认安全。检查意图是阻止硬编码答案、删测试、篡改录制或调用旧程序取答案，模式扫描不保证所有间接调用/FFI安全；gate行为与bench速度分开，变慢可扩大迁移单元或保留原实现。

本合集未安装、编译或重跑任何迁移/基准/回退/恢复。旧固定文档与新候选都只是项目或二手报告；7529星等旧数字未核。保留作者更正与版本差异，不将录制匹配升级为完整等价或独立复现。

11月18日首帖封存31赞、1651浏览、3转发、10回复；最高20倍未核验，答案匹配仅限采集样本。
11月18日14:14:25介绍封存46赞、3270浏览、9转发、8回复；所称Node.js搜索20倍、slugify17倍、shellescape11.8倍、WASM11.5倍为不同热点。slugify是字符串转URL标识，shellescape是shell参数转义；该帖还列PHP/C#预览、录制、diff、bench、gate与回滚。原始样本、各语言完整覆盖、回滚与副作用等价未实测，旧宣传不等于新版本验收。
11月20日候选封存0赞、18浏览、0转发、0回复；帖子星数未核，不用热度证明17224次匹配。
11月22日15:42候选封存1赞、24浏览、0转发、0回复；7529星是转述，未核为当前热度。
12月2日15:32候选封存0赞、91浏览、0转发、0回复；v5.1.0发行已查，详细性能、514例与语言状态仍是转述，未重跑。

## 来源

- [codila介绍rust-anything行为采集与Claude Code迁移，2026-11-18 08:21:03北京时间](https://x.com/i/status/2122847517725630555)
- [补充同作者回复：文件写入与网络/数据库边界，2026-11-18 08:31:36北京时间](https://x.com/i/status/2122850172455796799)
- [候选补证：语言支持、具名热点与性能数字的转述，2026-11-18 14:14:25北京时间](https://x.com/i/status/2122936447003136445)
- [新候选：143ms／6.9ms搜索演示、38251样本及API回退转述，2026-11-18 17:57:32北京时间](https://x.com/i/status/2122992595710472334)
- [Prettier迁移与17224次匹配转述，2026-11-20 10:42:45北京时间](https://x.com/i/status/2123607951864635839)
- [补充：固定11月20日07:08:15北京时间提交的README，早于候选窗口](https://github.com/erkamyaman/rust-anything/blob/a3f40af356abc13be3baf33bfe1ddf860440d1c1/README.md)
- [补充：同提交real-world文档，Prettier回退、基准与已知限制](https://github.com/erkamyaman/rust-anything/blob/a3f40af356abc13be3baf33bfe1ddf860440d1c1/docs/real-world.md)
- [v3.1.0、语言支持和录制风险转述，2026-11-22 15:42:40北京时间](https://x.com/i/status/2124408204746444826)
- [补充：v3.1.0发行，2026-11-22 05:58:09北京时间，早于窗口](https://github.com/erkamyaman/rust-anything/releases/tag/v3.1.0)
- [补充：固定11月22日15:51:01北京时间提交的README，晚于候选](https://github.com/erkamyaman/rust-anything/blob/783390fdc841ef42e8f1a7a805c1da1c2b56734c/README.md)
- [补充：同提交STATUS，真实项目与夹具、Android未匹配和副作用边界](https://github.com/erkamyaman/rust-anything/blob/783390fdc841ef42e8f1a7a805c1da1c2b56734c/docs/STATUS.md)
- [补充：同提交real-world，15861次纯Rust与7.9%回退及基准条件](https://github.com/erkamyaman/rust-anything/blob/783390fdc841ef42e8f1a7a805c1da1c2b56734c/docs/real-world.md)
- [v5.1.0、Java基准撤回与迁移边界长文转述，2026-12-02 15:32:37北京时间](https://x.com/i/status/2128029556972081622)
- [补充官方v5.1.0发行说明，2026-11-30T09:57:09Z发布，窗口前](https://github.com/erkamyaman/rust-anything/releases/tag/v5.1.0)

[English](en/rust-anything-claude-behavior-capture-rust-migration.md) | [返回目录](../README.zh-CN.md)
