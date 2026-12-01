# circuit-tracer：用transcoder特征画归因图，再干预检查输出

分类：算法与功能重建 · 未确认使用 REA
记录日期：2026-12-01
阶段：相关项目

2026年12月1日19:57:37（北京时间），Gyomei把circuit-tracer列为从模型输出反查内部回路的独立项目，称与Anthropic Fellows及Ameisen／Lindsey研究有关，测至14B、Gemma-2 2B约需15GB显存。补读decoderesearch固定61bb62fe README（提交2026-11-25T16:29:20Z，窗前背景），确认它基于跨层MLP transcoder特征，计算活跃特征、误差节点、输入token及输出logit之间的直接影响，生成可视化归因图并允许特征干预。

文档另给Neuronpedia浏览入口，不能把图当成无误或完整的自然语言思维链。14B与15GB按导读保留，未核硬件条件或重跑；transcoder、误差项和图裁剪的实际影响未验证。本合集只读README，未下载模型、构图或做因果实验；AI助手角色和REA未知。

共同候选封存0赞、61浏览、0转发、0回复；模型规模与显存要求未复测，归因图不是完整推理认证。

## 来源

- [Gyomei导读中的circuit-tracer与规模说法，2026-12-01 19:57:37北京时间](https://x.com/i/status/2127733856765624781)
- [补充circuit-tracer固定README，提交2026-11-25T16:29:20Z，窗前文档](https://github.com/decoderesearch/circuit-tracer/blob/61bb62fea3e1af47cb1a723a12057199ab1e7063/README.md)

[English](en/interpretability-circuit-tracer-attribution-graphs.md) | [返回目录](../README.zh-CN.md)
