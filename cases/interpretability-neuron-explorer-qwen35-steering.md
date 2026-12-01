# neuron-explorer：逐个操纵Qwen3.5-4B神经元，并让Claude经MCP研究

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-01
阶段：相关项目

2026年12月1日19:57:37（北京时间），Gyomei导读列lyramakesmusic/neuron-explorer，目标是在Qwen3.5-4B逐个提高或降低MLP神经元，保存所有生成结果以研究行为变化。补读7ec363d2固定README（提交2026-11-01T00:46:54Z，窗前背景），项目按若干提示和剂量扫层，在3D视图、排序列表、steered chat及UMAP中查看输出；文档列MPS、CUDA或CPU本地模型路径。

README还提供Claude CLI聊天面板，以explorer作为MCP服务，读取神经元、cone和lens，并调用实时模型的steering、激活、next-token logprobs和消融。这明确支持AI辅助研究入口，但本合集未读实现、运行扫描或验证命名与因果结论。需要模型资源及已安装登录的CLI；本地模型不等于Claude调用不外传上下文。不是基线Neuron Scientist播客，亦不认定为Anthropic项目；REA未提。

共同候选封存0赞、61浏览、0转发、0回复；扫描覆盖、特征命名及模型行为未独立验证。

## 来源

- [Gyomei导读中的neuron-explorer，2026-12-01 19:57:37北京时间](https://x.com/i/status/2127733856765624781)
- [补充neuron-explorer固定README，提交2026-11-01T00:46:54Z，窗前文档](https://github.com/lyramakesmusic/neuron-explorer/blob/7ec363d2d9686802a1b4aa7c6d8a2627b1759159/README.md)

[English](en/interpretability-neuron-explorer-qwen35-steering.md) | [返回目录](../README.zh-CN.md)
