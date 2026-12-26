# Ablation v3.3.0：多ISA静态分析与可选本地LLM，可重复输出不等于语义证明

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-21
阶段：相关项目

2026年10月25日03:53:05（北京时间）的既有来源介绍Ablation为AI-assisted reverse engineering框架。10月26日补查找到Ablation-Tool/ablation并阅读框架／LLM Analyst Loop README，不能把较晚文档全部能力倒填为25日已有。不与历史同名Pintool工具混淆。项目用二进制上下文与会话缓存保存函数、交叉引用和先前分析，有界LLM循环选择工具、命名函数、恢复结构及提漏洞假设；另列反汇编、IR／控制流／数据流、符号与污点分析、版本比较、报告导出及多架构模块，面向获授权目标。

10月27日19:55:59，Dan Kornas（@DanKornas）介绍自然语言函数搜索、带竞争解释和置信度的假设追踪、跨目标学习。此前阅读同日18:46:41提交e42766f96238ed037f138960814c87b95e7d8ad7的README，确认Semantic Code Search、Vulnerability Hypothesis Tracking、Evidence Scoring & Validation、Cross-Target Learning入口：向量检索排序函数、保存跨会话状态、按预期信息增益安排探针与获准适配器、复用有效发现／查询／厂商sink模式并丢弃无效模式。机制文档不是模块验收，也不证明新目标有同一漏洞。

11月2日01:54:48，Nicholas Michael Kloster（@showxlate）介绍GUIAI，让人保留决策、AI承担分析，用可视记忆保存目标、来源、未知与走过路径，减少会话切换和压缩后重追历史。11月3日23:27:41的来源进一步区分Ablation框架与GEM（Graphics Environment Manager）图形环境／共享Lab UI：AI概率性提案，Ablation加GEM确定性执行、记录、验证，人继续指导判断。称双室式协作是设计解释，不是确定性证明AI推断正确，亦不认定GEM与此前GUIAI完全同一组件或改名。

12月18日05:43:57，自称开发者的发帖者称Ablation可搭配任意AI Agent，列Kimi k3、Google Antigravity、Codex和Claude，并特别说Claude要用4.6；又称自带节省token的原生AI、免费且为残障用户优化，不需要MCP、Ghidra或IDA。模型名称和版本要求按帖子保留，不推定已验证全部Agent或Claude的限制原因。该帖未给兼容矩阵、无障碍规范、token对照、具体目标或分析结果，不能由‘任意’推导通用兼容或无障碍认证；免费也不证明外部模型调用无成本。封存作者字段为空，不自动认定与既有Nicholas署名相同。

12月21日19:14:46的v3.3.0介绍强调纯Python多ISA静态二进制分析、不执行目标，称可读40余CPU ISA：x86／x64、ARM／ARM64、PPC32／64／LE、SPARC／64、MIPS、IA-64、PA-RISC、DEC Alpha、s390x、VAX、m88k与x86-16。另列HP-UX SOM、AIX XCOFF／BFF／<bigaf>、Tru64 Alpha ECOFF、OS/2 LX、Win16 NE、OpenVMS BACKUP／PCSI、z/OS AMATERSE／GIMDTS／REXX、macOS Fat Mach-O和ELF ET_REL内核模块。机制主张包括1999 Nielson三队列SCC数据流、Edmonds-Karp CFG最小割切片，以及可选Qwen4＋Ollama本地LLM分诊与SHA-384 Merkle回执。列举不是逐架构验收；帖子所谓双轮字节一致证明（DIFF_RC=0、STDERR=0B）最多是输出可重复的主张，不足证明分析语义正确、所有格式安全或零成本。

此前两次Nicholas原帖补查只确认署名，未观看演示、检查GUI或测量token／耗时。12月21日更新仅据发布文字，未重核旧文档或短链。未安装、执行目标、验证模块或架构数量、基准、CVE、标准徽章、Cisco PSIRT采用或真实世界结果。保留related-project，不宣称通用反编译成功、安全认证、效率提升或REA集成。

既有来源来自10月25日00:00—04:00窗口；本轮只据新候选补证，不重审历史队列。
未运行工具或验证CVE、采用、标准符合性及支持数量；REA未明确。
10月27日候选快照0赞、374浏览、0转发；文档入口不等于独立验证的分析能力。
11月2日GUIAI候选快照5赞、147浏览、4转发；记忆与导航设计未作效率测试。
11月3日GEM候选快照0赞、1浏览、0转发；确定性执行不保证模型提案正确。
12月18日候选封存0赞、55浏览、0转发、0回复；兼容、节省token与无障碍均为发帖者主张，无对照测试。
12月21日v3.3.0候选封存0赞、57浏览、0转发、0回复；ISA／格式清单与双轮一致性为发布主张，未验收。

## 来源

- [既有来源：Ablation AIARE框架介绍，2026-10-25 03:53:05](https://x.com/i/status/2114082773392929214)
- [此前补充：Ablation-Tool/ablation公开README与模块链接](https://github.com/Ablation-Tool/ablation)
- [本轮：Dan Kornas介绍语义搜索、假设追踪及跨目标学习，2026-10-27](https://x.com/i/status/2115049870092354024)
- [补充固定README：2026-10-27 18:46北京时间文档提交](https://github.com/Ablation-Tool/ablation/blob/e42766f96238ed037f138960814c87b95e7d8ad7/README.md)
- [Nicholas介绍GUIAI可视调查记忆与导航，2026-11-02](https://x.com/i/status/2116952108314263921)
- [Nicholas解释Ablation／GEM与人机分工，2026-11-03 23:27:41北京时间](https://x.com/i/status/2117639859514785863)
- [作者自述多Agent、原生AI与无障碍优化，2026-12-18 05:43:57北京时间](https://x.com/i/status/2133679618578161791)
- [v3.3.0多ISA静态分析与本地LLM发布介绍，2026-12-21 19:14:46北京时间](https://x.com/i/status/2134970832363364473)

[English](en/ablation-tool-ai-reverse-engineering-framework.md) | [返回目录](../README.zh-CN.md)
