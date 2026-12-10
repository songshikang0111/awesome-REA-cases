# Zword让Agent追到原始字节：Rust逆向引擎、分页MCP与有边界的回放评测

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-11
阶段：分析测试

2026年12月8日03:01:21（北京时间）的节目摘要介绍Zword为Agent提供追到字节的逆向；03:03:38推广帖称它可研究EXE、DLL、APK、固件，检查函数、引用和版本差异；03:03:55回复补充MCP集成与安全研究用途。补查定位sai2fast/zword，读取13399e63690f8a15fdede1657a841b2aa420dcf6的README、ghidra-compare-3结果表与scorecard说明。该提交为12月7日22:08:51北京时间，早于当时的候选窗口；文档是补充背景，不是独立复现。

项目把逆向做成Rust CLI zword与zword-mcp，面向Claude Code等Agent返回函数、调用者、带类型C伪代码及证据。它区分文件直读和推断、complete和partial，用原始指令、名称来源和坐标保留归因，分页回复附next_call；文档还描述共享服务、构建差异以及容器内目标分析。列出ELF/PE/Mach-O、Android DEX与Apple/主机包等范围是支持声明，不证明任意样本成功，也不等于恢复唯一原始源码。

README称8个真实二进制导出总计61秒，相比Ghidra12.2约40分钟、Borer约5分钟。结果表注明Ryzen9 9950X3D、WSL2、同bubblewrap沙盒且各固定单核，Ghidra取若干配置中的最快一次，相关行每配置仅一次；各工具函数发现规则不同，Zword将partial计为已反编译，所以速度不是等质量源码恢复的39倍保证。独立五目标scorecard在32CPU主机并行，不能和单核比较拼成同一实验。

原生回放表按两种种子、8个二进制各抽100项，列606与597项通过，README合称1203/1600，对照Ghidra974、Borer918。通过指测试输入均相符，不是所有可能输入或整应用等价；两个种子的抽样也不证明1600个互异函数。scorecard所谓Agent-route proxy重放记录调用，不运行模型，不能当端到端Agent胜率；README的53胜33负18平可读性是105函数中104可评分项的词法指标，不是盲评准确率。另称311项回编执行通过，属于不同门禁范围，不混加。

12月8日11:37:21使用者称clone后编译4分半，剥符号Python3.13的12486函数六秒导出、零失败，但默认22工具描述先占75KB上下文。没有提交、机器、命令或语义对照，不能与旧README中Python3.12的12247函数／6.71秒合并；默认工具数量也可能来自不同配置。12月10日16:14:45，impulsive（@weezerOSINT）解释预编译CLI可独立运行，只有接Claude或Cursor才需配zword-mcp，并说0.2.1即将发布；并未确认发布或修复用户问题，其维护者身份未独立核实。

12月10日23:23:18，Brixton Pham（@brixtonpham）新帖称：8个沙箱内单核二进制，Zword首次回答90ms，而headless Ghidra12.2为6.3秒；每次门禁运行把300多个反编译函数重新编译并对原始函数执行对照。还称两款Rust独立二进制无需JVM或Python，分页单调用工具涵盖查找、反编译、调用者、字符串和差异，支持ELF、PE、Mach-O、dyld cache、APK与Wasm及六种架构。这些均为发帖者报告，不是本合集运行结果；未核看图表、提交与计时方法，不能把首次回答延迟当完整导出时间，或把300多个门禁函数与旧1600项抽样回放相加。未构建目标、安装依赖、运行二进制或重跑任何基准；保留项目自报分析测试。

12月11日02:45:59，impulsive（@weezerOSINT）宣布0.2.1已发布，称在DecBench三个集合中为不使用LLM的反编译器第一，包括未优化代码比IDA Pro高8.9个百分点；另称八个真实二进制逐函数对照Kuna，速度快6—21倍、内存少9.8倍，并多54%的函数能回编且行为与原函数一致。这是发帖者发布与基准报告，不是独立确认的排名或通用等价保证。未核看附图、最新提交、集合定义、分母、内存度量及测试输入，不能混为旧Ghidra／Borer回放或首次回答延迟实验；不据此确认安装问题已经修复。

2026-12-11新候选封存22赞、568浏览、2转发、2回复；DecBench与Kuna数字为发帖者报告，非独立排名。
2026-12-08三候选依次封存0赞/26浏览/0转发/1回复、0/19/0/1、0/25/0/0；未将推广当独立验证。
61秒、1203/1600和47个单调用问题均为项目指标；未重跑，Agent-route proxy无模型。
2026-12-08 11:37:21使用者称clone后编译4分半，剥符号python3.13全量12486函数6秒、0失败，默认22工具描述先占75KB上下文。未给提交、机器、命令、输出文件或语义对照；不可与固定README的Python3.12、12247函数、6.71秒混成一次实验。22工具默认行为也不同于旧固定README的compact core加按需发现，版本与配置未知，不据此覆盖项目文档。新帖封存1赞、111浏览、1转发、1回复；另一本窗推广帖封存472赞、22994浏览、59转发、17回复，只作传播背景，不是基准复现。
2026-12-10 16:14:45北京时间，impulsive（@weezerOSINT）回复安装困难：预编译包可直接运行zword decompile app.exe <function>，无需任何AI配置；只有连接Claude或Cursor才需配置zword-mcp。他说0.2.1即将发布、源码已经公开，但未确认此版发布或用户问题解决，并请对方提供OS、文件类型、错误与zword --version。此处只是回复者说明，未独立确认其维护者身份、命令执行或修复效果。该候选封存0赞、16浏览、0转发、0回复；不刷新旧基准与旧热度口径。

## 来源

- [节目摘要中的Zword字节证据逆向介绍，2026-12-08 03:01:21北京时间](https://x.com/i/status/2130014819856056622)
- [Zword格式、函数与差异分析推广，2026-12-08 03:03:38北京时间](https://x.com/i/status/2130015395566473400)
- [MCP集成与安全研究用途回复，2026-12-08 03:03:55北京时间](https://x.com/i/status/2130015464437026829)
- [补充固定README，提交2026-12-07 22:08:51北京时间，早于窗口](https://github.com/sai2fast/zword/blob/13399e63690f8a15fdede1657a841b2aa420dcf6/README.md)
- [同提交Ghidra/Borer对照结果：单核、采样与partial口径](https://github.com/sai2fast/zword/blob/13399e63690f8a15fdede1657a841b2aa420dcf6/benchmarks/results/ghidra-compare-3/summary.md)
- [同提交scorecard方法：词法指标、回放与无模型调用代理](https://github.com/sai2fast/zword/blob/13399e63690f8a15fdede1657a841b2aa420dcf6/benchmarks/scorecard/README.md)
- [使用者报告Python3.13导出与MCP上下文开销，2026-12-08 11:37:21北京时间](https://x.com/i/status/2130144675277251057)
- [impulsive解释独立CLI与MCP配置，0.2.1尚待发布，2026-12-10 16:14:45北京时间](https://x.com/i/status/2130939261172224102)
- [Brixton Pham报告首次回答延迟与300多个回编执行门禁，2026-12-10 23:23:18北京时间](https://x.com/i/status/2131047109755588663)
- [impulsive宣布0.2.1及DecBench／Kuna对照，2026-12-11 02:45:59北京时间；未核图表或重跑](https://x.com/i/status/2131098115877036216)

[English](en/zword-agent-binary-evidence-reverse-engineering-engine.md) | [返回目录](../README.zh-CN.md)
