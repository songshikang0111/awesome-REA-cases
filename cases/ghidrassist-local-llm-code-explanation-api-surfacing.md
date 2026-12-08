# GhidrAssist：在Ghidra里用LLM解释代码，聚焦网络、文件与密码API

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-08
阶段：相关项目

2026年12月8日22:35:02（北京时间），介绍帖称GhidrAssist把LLM代码解释接入Ghidra，支持本地模型，并为安全分析呈现网络、文件和密码API的使用。目标是让研究者在既有逆向环境里理解反编译代码、定位值得跟踪的行为，而不是替代反编译器或自动证明漏洞。

补查公开仓库symgraph/GhidrAssist及master的README相关段落，文档署Jason Tang，说明可解释汇编指令与反编译伪C，并支持OpenAI v1兼容接口，包括Ollama、LM-Studio、Open-WebUI本地模型和云provider。安全特征提取器被列为静态分析，网络、文件、密码API与字符串模式是其功能范围，不把它们都归为模型推理发现。文档另列基于LLM摘要的语义知识图及SQLite持久化；这不证明每个摘要正确。GhidrAssistMCP是独立配套项目，不在本条另加案例。

本条候选未指明版本、模型、样本二进制或API识别输出，不填准确率、检出率、速度或已找出漏洞。当前README是补充功能资料，没有核定原始功能日期，不冒充本窗口新增发布；候选称仓库在首回复，不视为已确认回复内容。本合集未安装扩展、调用模型、运行目标或分析样本。本地模型支持不保证所有配置不联网或没有隐私风险；保留相关项目状态，REA未提及。

2026-12-08候选快照0赞、19浏览、0转发、1回复；无具体样本或模型结果。

## 来源

- [GhidrAssist功能介绍，2026-12-08 22:35:02北京时间](https://x.com/i/status/2130310186133024950)
- [补读公开仓库README相关段落，非窗口内发布记录](https://github.com/symgraph/GhidrAssist)

[English](en/ghidrassist-local-llm-code-explanation-api-surfacing.md) | [返回目录](../README.zh-CN.md)
