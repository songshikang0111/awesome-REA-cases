# 拆解Pleiades发现候选生物标记：Goodfire从模型特征回到小队列验证

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-17
阶段：分析测试

2026年12月17日14:03:02（北京时间），Pukerainbow（@pukerrainbrow）回顾称Goodfire通过逆向Prima Mente的表观遗传模型发现阿尔茨海默病候选标记。补读Goodfire于2026年1月28日发布的Using Interpretability to Identify a Novel Class of Alzheimer's Biomarkers，确认目标是7B参数Pleiades及其血液游离DNA（cfDNA）疾病分类器，不是未来Qwen计划。原文是窗口前补充研究来源，不当成当日新增实验。

研究方用监督探针检查表示中有哪些生物信息，再用BatchTopK稀疏自编码器（SAE）和梯度归因追查真正驱动分类的特征。项目称约9个主要SAE特征集中编码片段长度，与原先预期的甲基化主导不同，因而优先把片段组学作为可检验假说。把长度特征蒸馏为简单逻辑回归，属于从AI内部机理生成假说再测，而不是恢复软件源码。

原文报告训练队列81人，独立OPTIMA测试队列25人。只用片段长度特征的代理模型AUROC为0.78（95% CI 0.56—0.95），加甲基化和细胞类型反卷积特征为0.84（0.66—0.97）；独用后两类分别约0.55、0.54。特征选择从2478候选中保留在至少90%重采样中出现的11项。这里的独立队列是研究方的留出验证，不是本合集独立复现；AUROC不是临床诊断准确率。

作者强调样本小、地域与人口多样性有限、区间宽；预测信号可能来自病理，也可能来自采样混杂，因果机制需要额外实验。未据此认定诊断有效、可用于个人检查或获监管认可。已读研究网页的方法、结果与限制，未读底层数据、核临床试验、取得生物样本或运行模型。融资、Qwen预算和OpenAI合作不作为该实验验证；REA未提及。

同一候选封存18赞、938浏览、1转发、4回复；传播指标属于整帖，不是该生物研究独立热度。

## 来源

- [Pukerainbow回顾Goodfire／Prima Mente表观遗传模型研究，2026-12-17 14:03:02北京时间](https://x.com/i/status/2133442828772770015)
- [补读Goodfire原研究网页，2026-01-28：Pleiades、队列与限制，早于窗口](https://www.goodfire.com/research/interpretability-for-alzheimers-detection)

[English](en/goodfire-prima-mente-epigenetic-model-biomarker-report.md) | [返回目录](../README.zh-CN.md)
