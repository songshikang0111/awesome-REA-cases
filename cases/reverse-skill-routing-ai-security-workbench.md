# reverse-skill：给AI研究APK、二进制与固件选择方法的路由工作台

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-13
阶段：相关项目

2026年11月15日18:07:00（北京时间），一则中文帖子介绍把APK、IDA、前端JS和固件等安全研究方法封装成routing.md，让AI根据任务选择技能。短链确认zhaoxuya520/reverse-skill，不将它误认成REA本体。具体用途是减少Agent猜工具命令、重复犯错及跨环境找工具的负担，不是某个商业应用已被破解的报告。

补读固定b972ad0e90f26d8f044828f004da22a4a585da12 README，提交2026年11月14日13:59:54 UTC，早于窗口。文档为Claude Code、Codex、Cursor和OpenCode等客户端组织规则、主路由、case-init／scope授权与network_profile、场景技能、工具调用和Evidence→Finding→Path报告。明确列APK、二进制、.NET、HTTP捕获／重放和固件等方向，既有工具仍需单独可用，不是一个routing.md自动具备所有分析能力。

候选说二十来个技能，所读固定文档称44条路由规则（R0—R45）、45个跟踪模块、221个回归案例及Windows／Ubuntu CI；这是目录与路由测试口径，不是221个真实系统逆向成功、跨平台全兼容或安全性证明。没有核读每项测试或运行客户端，不提供攻击、绕过或利用细节。项目声称MIT；本合集只读公开文档，未安装、连接目标或执行脚本。按具体AI逆向方法工作台的相关项目收录，REA使用未确认。

2026年12月13日19:33:21（北京时间），塞斯库（@ResetTor）补充仓库阅读报告：skills/config/routing.json集中路由，默认只读与副作用批准、case-init范围记录、CI拒绝未锁安装；列JDK、Node.js22.12+、Python3及Kali路线。其称PowerShell43.8%、macOS/Linux仅核心热路径，商业工具仍需授权，主库MIT而CTF-Sandbox-Orchestrator子模块GPLv3。未重读当前源码/测试或裁定组合许可义务，11月固定文档不证明12月实现；8月v1.0.1与4.62万星仍为其转述。补取确认署名全文，未运行工具。

封存候选1赞、212浏览、0转发、1回复；未报告具体目标成功率或工时。
44规则、45模块和221回归案例按固定README记录；不从R0—R45标签自行重算或修正项目数字。
2026年12月13日19:33:21（北京时间），塞斯库（@ResetTor）称读过仓库，路由集中于skills/config/routing.json，默认只读、须用户批准副作用计划，case-init记录授权范围，CI拒绝未锁版本自动安装。其列JDK、Node.js22.12+、Python3及工具链扫描和Kali镜像路线，提醒商业IDA/Binary Ninja仍需授权；称PowerShell占43.8%，macOS/Linux只覆盖核心热路径，主库MIT而CTF-Sandbox-Orchestrator子模块GPLv3。均为新作者阅读报告，未重读当前仓库、逐项核测试或判断组合许可义务，不能用11月固定文档证明12月实现。其称8月v1.0.1、4.62万星未另核，不把路由规则数量当逆向成功率。封存1赞、56浏览、0转发、1回复；补取确认署名与全文。

## 来源

- [中文介绍reverse-skill方法路由，2026-11-15 18:07:00北京时间](https://x.com/i/status/2121907812741599676)
- [窗口前固定README：客户端、范围授权、路由和回归口径，提交2026-11-14 13:59:54 UTC](https://github.com/zhaoxuya520/reverse-skill/blob/b972ad0e90f26d8f044828f004da22a4a585da12/README.md)
- [塞斯库的路由、平台与许可边界阅读报告，2026-12-13 19:33:21北京时间](https://x.com/i/status/2132076402774356038)

[English](en/reverse-skill-routing-ai-security-workbench.md) | [返回目录](../README.zh-CN.md)
