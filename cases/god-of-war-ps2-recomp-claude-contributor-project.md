# PS2战神原生PC重编译：Claude署名提交与仍待全流程通关的项目

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-11-30
阶段：进行中

2026年11月30日16:30:09（北京时间），yibie（@yibie）在清单更新中列出God of War的PS2原生PC重编译项目，称最近30提交有34处trailer，README不提AI。补读其公开清单定位KIexster/god-of-war-recomp，再读README和最近30提交元数据，而非把检索到的其他项目加为候选。

项目把NTSC-U SCUS-97399的MIPS R5900代码经PS2Recomp转为C++，基于Waffle565原生运行时。文档报告6414函数、原生VU1和可选8个IRX模块、Windows启动菜单与船上战斗；Ryzen 7 5800XT／RX 5700 XT上重场景仍不到60fps，静止镜头中位约53至56次vid::Flip每秒，窗口线程偶发挂起，完整通关待做。不能把调用频率当普遍渲染帧率或Linux测试套件当Linux整游戏验证。

补读到的最新提交为2026年11月6日，889a082的超宽屏改动明确Co-Authored-By: Claude Opus 5.5，确认至少部分AI参与，不说明全部逆向由AI完成，也未独立重算帖子34处统计。文档与提交早于候选窗口，是补充项目证据。项目要求自有合法游戏盘，仓库不含游戏文件或生成的C++；本合集未提取、构建或运行，保留in-progress。

候选封存0赞、161浏览、0转发、0回复；240星与34处trailer是清单作者快照，未独立重算。

## 来源

- [yibie同时介绍God of War与Paper Mario，2026-11-30 16:30:09北京时间](https://x.com/i/status/2127319258216689886)
- [补充God of War README，固定2026-11-06提交：阶段、性能限制与自有盘要求](https://github.com/KIexster/god-of-war-recomp/blob/d1d11ec545c3baf2f3fc17e2df4247ac4b732d5c/README.md)
- [补充2026-11-06超宽屏提交：Claude Opus 5.5共同署名](https://github.com/KIexster/god-of-war-recomp/commit/889a08204943509e89ef80ad93307191a3ebf75b)

[English](en/god-of-war-ps2-recomp-claude-contributor-project.md) | [返回目录](../README.zh-CN.md)
