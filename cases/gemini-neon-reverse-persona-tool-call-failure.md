# Persona不是harness：Buzz报告Gemini 4 Neon逆向角色在工具调用处失败

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-12
阶段：分析测试

2026年12月12日03:42:03（北京时间），Buzz（@Buzz441571）反对把GitHub角色提示当成完整harness，称自己用同一reverse-engineering persona实际试了Gemini 4 Neon，仍在工具调用环节失败，而不是语气有问题。这里的persona是角色文字，harness是负责把模型与工具、执行状态等接起来的运行编排；帖子研究的是逆向助手的提示与执行层边界，不是某一二进制已成功恢复。

具体报告只有工具调用失败，没有给提示仓库、提示原文、目标程序、工具名称、请求／响应、错误类型、重试次数或成功对照。无法判断是模型、适配器、权限还是服务错误，也不能推成Gemini普遍不能逆向，或证明另一个harness一定成功。与本窗口其他通用persona推广帖没有可确认同源关系，不擅自把它们串成受控实验。

补取原帖确认Buzz署名。作为AI辅助逆向工作流的一次具体失败记录收录，状态analysis-test不代表本合集跑过测试；未运行模型、调用逆向工具或取得可重复材料，REA未说明。

2026-12-12候选封存1赞、4浏览、0转发、0回复；单条个人报告，不是模型失败率。

## 来源

- [Buzz自述Gemini 4 Neon逆向persona试验失败于工具调用，2026-12-12 03:42:03北京时间](https://x.com/i/status/2131474614572536043)

[English](en/gemini-neon-reverse-persona-tool-call-failure.md) | [返回目录](../README.zh-CN.md)
