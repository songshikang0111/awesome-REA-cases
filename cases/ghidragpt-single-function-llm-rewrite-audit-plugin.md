# GhidraGPT：单函数LLM解释、名字类型回写与有限审计

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-11-29
阶段：相关项目

2026年11月29日11:52:03（北京时间），日语介绍GhidraGPT扩展：研究者可在Ghidra反编译器或Listing视图右键调用LLM，不必另行复制函数文本。补读weirdmachine64/GhidraGPT固定364e3f51e97736bea752132a2db06f8c7a6a10e4 README，署名Mohamed Benchikh；提交2026年7月22日13:45:28 UTC，v1.4.0于13:46:38 UTC发布，均为窗口前背景，不当本日新版发布。

文档列Explain解释函数、Rewrite推断并回写函数名、变量名、参数类型、原型和注释，以及Audit提示可能安全问题，回复流入专用控制台。每次唯一上下文是当前一个函数的反编译C，没有跨函数数据流、调用图或全程序分析，Audit只是需验证的线索，不是可靠静态分析或漏洞证明。十类端点包括OpenAI、Anthropic、Gemini、Cohere、Mistral、DeepSeek、Grok、OpenRouter、本地Ollama与通用OpenAI兼容接口；不表示十种模型效果相同。

要求Ghidra 12.1.x、JDK 21以上与Maven，兼容性按构建所用Ghidra声明，未测试其他版本。README警告本地API密钥仅用轻量XOR混淆而非加密，应限制权限并使用可轮换密钥。v1.4.0发布记录列类型转换修复、JSON Lines编辑流与真实指令地址注释锚定；这证明有发布说明，不证明修复已由本合集验证。

作为辅助研究者读函数与标注数据库的相关项目收录，不是某个目标已成功逆向的案例。REA未提，本合集只读文档及发布元数据，未安装插件、读取密钥、调用模型、修改Ghidra数据库或复跑测试。

候选封存1赞、102浏览、0转发、0回复；没有任务耗时或准确率对照。
Audit输出和自动名字／类型回写均需人工复核；未把插件可回写视为语义正确性证明。

## 来源

- [日语GhidraGPT功能、单函数边界与密钥提醒，2026-11-29 11:52:03北京时间](https://x.com/i/status/2126886884819488870)
- [窗口前固定README，提交2026-07-22 13:45:28 UTC](https://github.com/weirdmachine64/GhidraGPT/blob/364e3f51e97736bea752132a2db06f8c7a6a10e4/README.md)
- [窗口前v1.4.0发布说明，2026-07-22 13:46:38 UTC](https://github.com/weirdmachine64/GhidraGPT/releases/tag/v1.4.0)

[English](en/ghidragpt-single-function-llm-rewrite-audit-plugin.md) | [返回目录](../README.zh-CN.md)
