# zee-rp：让 AI 直接读写 Axure 原型文件

分类：应用与客户端 · REA
记录日期：2026-12-20
阶段：待验证

2026年12月20日21:55:17（北京时间），LilZee（@LilZeeinthex）报告三个月研究Axure的.rp格式，让AI直接写可编辑原型，称zee-rp改用MIT-NC，对普通用户仍免费、对Anthropic不再相同。补读同日21:44:36提交a45021afd530c7192dd9ec3c8bd8da8317079f03的LICENSE，明确名称是MIT + NO CLAUDE（MITNC-1.0），不是通常所指的非商用许可。文本排除Anthropic及其关联方、代表其行事者和为其利益运行的系统，并明确独立第三方为自身非Anthropic目的使用自选工具不受该条限制。不能简化成所有Claude用户都被禁止，也不保证法律可执行性。该提交说明称截至v0.4.9的发布仍为MIT；这不是把旧版本追溯改许可的证明。来源按提交固定，没有重测引擎或将许可变更当新增功能。

Axure RP 是交互原型工具。LilZee 的 computer use 临摹尝试失败后，研究 .rp 二进制格式，实现 LZ4 清单、.NET 类型化数据图与 GUID 引用处理，提供纯 JavaScript 引擎和 42 个 MCP 工具，让 Claude、Cursor、Codex 直接改文案、交互和中继器数据。作者在本周期回复中明确称使用 REA 辅助。公开 README 报告 225 个回归检查和原生应用保存重开样本，截图重建示例为 121 个可编辑元件；仅验证 macOS/Axure RP 11，Windows 未测试。结构、加载、预览行为与原生编辑验证分开声明，不能推成全格式支持；本合集未运行。与此前另一作者的 Axure 重建 idea 不是同一项目。

12月20日候选封存0赞、36浏览、0转发、1回复；三个月是作者报告的研究历时，不是核验工时。
发帖：2026-10-12T22:59:25+08:00（北京时间）
热度快照（2026-10-13）：1 赞｜123 浏览｜0 转发

## 来源

- [本周期作者报告](https://x.com/i/status/2109660213850800621)
- [本周期作者报告](https://x.com/i/status/2109668579402829889)
- [本周期作者报告](https://x.com/i/status/2109668786668535874)
- [本周期作者报告](https://x.com/i/status/2109670067286007970)
- [本周期作者报告](https://x.com/i/status/2109671179015631307)
- [本周期作者报告](https://x.com/i/status/2109674402933821654)
- [公开引擎与验证边界](https://github.com/LilZeeCN/zee-rp)
- [LilZee的许可变更报告，2026-12-20 21:55:17北京时间](https://x.com/i/status/2134648835947594024)
- [补充固定LICENSE，2026-12-20 21:44:36北京时间提交，仅核许可边界](https://github.com/LilZeeCN/zee-rp/blob/a45021afd530c7192dd9ec3c8bd8da8317079f03/LICENSE)
- [同提交说明：截至v0.4.9发布仍MIT，2026-12-20 21:44:36北京时间](https://github.com/LilZeeCN/zee-rp/commit/a45021afd530c7192dd9ec3c8bd8da8317079f03)

[English](en/zee-rp-axure-format.md) | [返回目录](../README.zh-CN.md)
