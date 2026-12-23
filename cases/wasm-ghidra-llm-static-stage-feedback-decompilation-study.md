# Wasm反编译对照：先让Claude改工具，再给模型测试反馈

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-17
阶段：分析测试

2026年12月17日13:56:01（北京时间），Tanat Tonguthaisri（@gastronomy）分享Building Better WebAssembly Decompilers with Large Language Models摘要。补读Emmanuele Massidda、Davide Balzarotti与Giorgio Giacinto在12月16日发布的arXiv v1，确认目标是改善WebAssembly模块的C反编译，帮助分析者理解行为，而不是恢复唯一原始源码。论文早于候选窗口，是补充方法与评测来源，不算新候选。

作者在人类监督下用Claude Code及Sonnet 5、Fable 5、Opus 4.8、Opus 5逐步扩展Ghidra的Wasm插件，并开发规则式静态cleaner。它们在运行时不调用模型；后处理另用gpt-oss-120b，比较一次润色、编译错误反馈循环和测试失败反馈循环。Gemma 4 31B另作语义与可读性裁判，裁判判断不与真实测试通过混同。

研究方以Emscripten 5.0.7和Ghidra 12.0，对HumanEval／MBPP衍生的1131个C函数分别按-O0至-O3编译，得到4524个样本，报告原插件13.8%、扩展插件41.7%、静态阶段88.1%测试通过；单轮模型84.7%、编译反馈88.8%、测试反馈97.1%。这些是函数测试通过比例，不是字节匹配、全输入等价或整款应用成功率。清理器最终调试接触过其中63个函数，排除后静态通过率为87.7%；基准可能进入模型训练集，函数小、逐模块编译且保留函数名，不能直接推广到大型或混淆模块。

论文指出真实逆向往往没有原测试；用差分模糊测试代替只是未来方向，未评测。单轮润色可改坏原本正确的逻辑，能编译也不保证行为正确。已读论文相关方法、设置、结果和限制，未运行数据集、模型或第三方模块；REA未提及。

候选封存0赞、11浏览、0转发、0回复；后续补取只确认署名，不替换传播快照。
4524是1131函数的四种优化构建，不是4524个独立软件；97.1%依赖测试反馈，未在本合集复现。

## 来源

- [Tanat分享Wasm反编译研究摘要，2026-12-17 13:56:01北京时间](https://x.com/i/status/2133441064811864300)
- [补充原论文arXiv v1，2026-12-16；方法、评测与限制，早于窗口](https://arxiv.org/html/2612.26703v1)

[English](en/wasm-ghidra-llm-static-stage-feedback-decompilation-study.md) | [返回目录](../README.zh-CN.md)
