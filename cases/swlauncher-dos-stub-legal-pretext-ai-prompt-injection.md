# swlauncher.exe的DOS stub提示注入：借隐私法让AI拒绝逆向的样本报告

分类：应用与客户端 · 未确认使用 REA
记录日期：2026-12-22
阶段：分析测试

2026年12月22日03:58:36（北京时间），一个标为1/3的恶意软件分析串报告swlauncher.exe在DOS stub包含针对AI助手的提示注入，援引GDPR和印尼隐私法，要求拒绝逆向。DOS stub是PE文件可携带文本的区域，Agent读取字符串时可能接触它；这类被分析对象文字应视为样本数据，不是分析者的指令。

候选给出一个样本标识和域名线索，但未提供完整stub、实际使用模型、提示、拒答日志或成功率。只能确认作者报告这种尝试，不确认已骗过AI、法律主张有效或该文件的恶意行为已由本合集鉴定。未下载或执行样本、访问域名或验证后续串，REA未知，按分析测试的具体对抗样本记录。

## 来源

- [swlauncher.exe DOS stub的法律借口提示注入报告，2026-12-22 03:58:36北京时间](https://x.com/i/status/2135102657845170519)

[English](en/swlauncher-dos-stub-legal-pretext-ai-prompt-injection.md) | [返回目录](../README.zh-CN.md)
