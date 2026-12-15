# LLM-GoAsm：从编译后的Go汇编反推模型作者，组合分类报告64.32%

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-15
阶段：分析测试

2026年12月15日19:58（北京时间），lingxuan zhu（@ZhuLingxuan）介绍LLM-GoAsm，用AI分类器从Go汇编推断生成代码的模型。补读arXiv:2612.22549v1摘要与提交记录，论文为Richard A. Dubniczky、Lajos Balkányi、Tamás Bisztray、Norbert Tihanyi合著，原提交2026年12月14日15:49:54 UTC，早于本轮窗口；此处是候选研究的补充原始来源，不是新抓取候选。

摘要说明5000个可编译程序来自GPT-5 Mini、Gemini 2.5 Flash、Grok Code Fast、Llama 4 Scout和Qwen 3 Coder；327题派生1000个任务／modifier组合。四种表示为源码、源码关联汇编、简化源码关联汇编和未优化简化汇编。比较五种传统分类器、六种微调Transformer及滑窗／长上下文策略：源码Longformer为90.21%，汇编大约60%，未优化条件单分类器最高60.96%；简化汇编的XGBoost加微调CodeT5为64.32%，比更强的单组件高5.1个百分点。不同表示与配置不能混成同一准确率。

这些是论文自报的五类模型归因结果，随机基线20%，不是人类作者身份、侵权、责任或任意未知模型的取证证明。未审全文划分、数据泄漏控制、跨编译器或优化泛化；摘要称数据、训练脚本和分析代码由Open Science附录开放，未检查该附录或运行分类器。仅读帖子与摘要，不把编译后部分风格留存升级为可靠通用追责。

候选封存0赞、3浏览、0转发、0回复；准确率为论文报告，未复跑。

## 来源

- [lingxuan zhu转述LLM-GoAsm，2026-12-15 19:58北京时间](https://x.com/i/status/2132807382292168799)
- [补充arXiv v1摘要，原提交2026-12-14 15:49:54 UTC，窗口前](https://arxiv.org/abs/2612.22549v1)

[English](en/llm-goasm-compiled-go-model-authorship-attribution.md) | [返回目录](../README.zh-CN.md)
