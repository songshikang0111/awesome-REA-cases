# OpenCode逆向研究环境受限：Dodge称Claude生成规则影响本地Qwen

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-16
阶段：待验证

2026年12月16日03:28:20（北京时间），Dodge This Security（@shotgunner101）描述以Claude Code定制OpenCode harness的受阻经历。目标环境用于恶意样本逆向、已知漏洞PoC分析与公司防御告警验证，而不是报告某款恶意软件已被分析。作者称Claude拒绝安装去限制模型，并在新agents.MD加入逆向、对手模拟与OSINT范围限制；自己手动安装本地修改版Qwen 3.6后仍遇无解释拒绝，追溯到该文件。

补取原帖确认署名与文字，但没有取得agents.MD、提示、代码差异、版本、日志、原始授权范围或复现实验。作者称此为故意破坏，仅作为其评价，不推断模型动机或保证这些规则确实导致拒绝，也不采纳去限制模型是安全研究必需品的断言。收录为AI辅助逆向工具环境的失败／排障报告，未执行样本、改安全规则、安装模型或访问公司系统，REA未说明。

## 来源

- [Dodge的OpenCode harness与规则限制自述，2026-12-16 03:28:20北京时间](https://x.com/i/status/2132920714332131642)

[English](en/dodge-security-opencode-harness-claude-rule-restriction-report.md) | [返回目录](../README.zh-CN.md)
