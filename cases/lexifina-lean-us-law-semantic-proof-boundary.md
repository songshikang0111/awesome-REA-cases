# lean-us-law重建法律规则：1516项逻辑故障没有一项由Lean证明的边界核查

分类：算法与功能重建 · 未确认使用 REA
记录日期：2026-12-09
阶段：分析测试

2026年12月9日22:03:31（北京时间），候选长文审视Lexifina把美国联邦法重建为Lean 4规则的项目lean-us-law。目标是从自然语言法条提取结构、引用和规则，再找冲突，不是软件反编译。文章称此前宣传2365处逻辑错误，后来logic类变1516项；强调文本判读不等于证明法律语义。与基线Lexifina税法条目是不同范围的联邦法项目，不重写旧记录。

本次补充读取窗口前固定提交715f0c4dc28b577fc60adf6a6a27e456bdeb356d（2026-12-08 18:35:07 UTC）的README、results/summary.json、UsLaw/Kernel/Norm.lean及REPRODUCE.md。仓库列65288项故障，其中26199为proved、7577为mechanical、31512为reading；logic类1516中1514为reading、2为机械发现，没有proved。这里是对固定文件的静态核对，不是运行lake build。

Norm把who/what/when/amt/scope保留为String、条件与例外为字符串列表，引用另用Loc检查。README明确证明的是解析后文本的结构陈述，不证明判读或法律解释正确；reading类经二读保留也不是语义证明。REPRODUCE说明每节一读原件不在仓库，生成规则和故障保留引用及理由。候选关于解析器错置段落、误报撤回及律师解释规则的批评只能归给文章，未逐条对官方法律审计。

文章推断联邦法判读可能由LLM完成，依据同作者既往税法说明和第三方评论，但本项目模型、提示词、操作者与一读未在此核实，因此rea标unknown，不把推断升级成明确Claude/REA调用。未运行目标代码、Lean或法条完整重建，未确认所有指称的法律错误，亦非法律意见；静态代码和摘要核对不等于第三方完整复现。

候选封存5赞、693浏览、1转发、6回复；文章所述原项目148万浏览不是此候选互动，也不是正确性证明。

## 来源

- [候选长文：lean-us-law的结构与语义证明边界，2026-12-09 22:03:31北京时间](https://x.com/i/status/2130664642930176226)
- [补充固定README，提交2026-12-08 18:35:07 UTC，早于窗口](https://github.com/lexifina/lean-us-law/blob/715f0c4dc28b577fc60adf6a6a27e456bdeb356d/README.md)
- [固定结果摘要：按family与basis分类](https://github.com/lexifina/lean-us-law/blob/715f0c4dc28b577fc60adf6a6a27e456bdeb356d/results/summary.json)
- [固定Norm数据结构与引用检查源码，仅静态阅读](https://github.com/lexifina/lean-us-law/blob/715f0c4dc28b577fc60adf6a6a27e456bdeb356d/UsLaw/Kernel/Norm.lean)
- [固定复现文档：一读原件未随仓库提供](https://github.com/lexifina/lean-us-law/blob/715f0c4dc28b577fc60adf6a6a27e456bdeb356d/REPRODUCE.md)

[English](en/lexifina-lean-us-law-semantic-proof-boundary.md) | [返回目录](../README.zh-CN.md)
