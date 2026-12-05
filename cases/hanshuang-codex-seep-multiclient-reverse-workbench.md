# hanshuang-codex：把Seep逆向工作台接入九种AI客户端的配置与部署层

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-05
阶段：相关项目

2026年12月5日18:42:04（北京时间），一则介绍指向aimeoa/hanshuang-codex，关注AI逆向工作流反复配置工具、技能和客户端的成本。它不是具名目标破解报告，而是将本地配置管理与Seep工具链组合的部署层；与既有Seep Reverse Lab上游条目不同，保留独立集成项目。

既有补充来源为固定2784c1f6c54f4da8d89b938ad480d20618ae70c8 README，提交2026年10月15日06:49:47 UTC，早于本轮窗口。文档描述Electron界面调用PowerShell，覆盖Codex、ZCode、Cursor、OpenCode、Claude、两个WorkBuddy渠道、DeepSeek Harness及豆包九种目标页，支持安装、卸载、备份还原与技能管理。该固定版本要求提示词正文由用户自备，空白时拒绝安装；这是旧版本的文档口径，不能自动推广到后续包。

README称随包Seep v1.6.0封装Radare2、JADX、Apktool、Frida并提供知识库、部署和自检；四项随包技能与另一节九项技能的范围没有核对，2887案例、约300MB与4600文件均是文档口径，未逐项清点或核验。固定文档声明MIT，公开API许可字段为空，未读LICENSE全文，不作许可审计结论。

12月5日21:23:20的新候选宣传寒霜破甲v2.0.2支持WorkBuddy国内版，将‘破甲记忆’注入助手记忆，随包Seep技能，并称可重复安装、卸载只清注入而保留原记忆配置。它提醒随包近八万字第三方提示词，主力环境慎用、先备份。这与固定旧README的自备提示词、已有两个WorkBuddy渠道的描述不完全相同；仅记录版本更新自述，未下载发布包或检查差异，不能据此断言旧版没有国内支持或新版完整保留配置。

只审读现有说明与候选文字，未安装、运行、自检、修改客户端配置或验证备份恢复；注入持久生效与卸载安全均未测试，不认证绕过模型护栏、授权限制或任何真实目标研究结果。REA未提，状态related-project。

2026-12-05较早候选封存3赞、293浏览、0转发、6回复；1222星为介绍帖快照，不是部署成功数。
21:23:20候选封存17赞、1335浏览、2转发、1回复；近八万字为帖子口径，未清点或测试。

## 来源

- [hanshuang-codex跨客户端与Seep集成介绍，2026-12-05 18:42:04北京时间](https://x.com/i/status/2129164396551385564)
- [窗口前固定README：部署、备份与Seep集成；提交2026-10-15 06:49:47 UTC](https://github.com/aimeoa/hanshuang-codex/blob/2784c1f6c54f4da8d89b938ad480d20618ae70c8/README.md)
- [寒霜破甲v2.0.2、国内WorkBuddy与随包提示词宣传，2026-12-05 21:23:20北京时间](https://x.com/i/status/2129204981282832448)

[English](en/hanshuang-codex-seep-multiclient-reverse-workbench.md) | [返回目录](../README.zh-CN.md)
