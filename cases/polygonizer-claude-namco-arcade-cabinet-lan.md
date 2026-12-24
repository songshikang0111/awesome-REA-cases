# Polygonizer：Claude Code辅助把南梦宫老机板替换为PC，保留机柜联机

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-19
阶段：进行中

2026年12月19日06:25:19（北京时间）的候选介绍LuKa-86的Polygonizer v0.14.0：称统一启动器支持37款南梦宫街机，新加Final Furlong 2、四人联机／分屏与RecompLauncher入口。背景不是单纯在PC上玩旧游戏，而是1990年代System 21／22／Gorgon／23等机板老化、备件稀缺，联机组中一块板坏掉就影响整组；项目起点是恢复四人Tokyo Wars，以每柜一台现代PC替换旧板并通过有线LAN互联。

补读固定c7f51ed881cf5eef99a89af9b6605fe6ca43cc95 README：该仓库快照提交为12月23日21:47:23，README最近一次修改为当日19:50:27，已记到0.17.1，均晚于本窗口。文档明确承接spacestate1的namco22-decompile，并合入PantaRei1983的移植与图形修正；Claude Code被归因为本分支改动、新移植与启动器的编写者，不把上游长期逆向归于AI。原机程序经Ghidra及项目提升工具转C，配合硬件行为重实现，而非宣称恢复唯一原始源码。PantaRei1983分支已有独立案例，本条记录LuKa-86的机柜与LAN目标。

候选称19款支持网络多人、37款总量，均是项目介绍而非本合集全游戏／全平台复测。较晚文档称LAN已跨真实PC测试，同时明确party mode尚未用真实控制器、完整机厅配置未测；内置故障测试是同机四实例，不能把两者混为四台实体机柜全部验证。Linux包只在GitHub构建机上构建、未在真实Linux设备游玩，macOS也缺真机游玩；Victory Lap八机不可靠，Gunmen Wars四机仍实验性。候选还警告旧存档状态不兼容v0.14.0。

必须自备合法游戏ROM，项目声明不含原游戏数据，MIT只覆盖项目代码。已读公开文档与提交元数据，没有下载ROM、发布包或依赖，没有构建、游玩或实测机柜；业余维护与已报告功能不等于独立验证或永久支持。REA未提及。

本窗口封存8赞、421浏览、2转发、0回复；37游戏、19网络多人是介绍主张，不是逐项验证。
补充文档为窗口之后的项目快照；未把0.17.1功能或较晚测试倒填成v0.14.0当时已核结果。

## 来源

- [候选介绍Polygonizer v0.14.0、37游戏及Claude Code参与，2026-12-19 06:25:19北京时间](https://x.com/i/status/2134052417436086276)
- [补充固定README：机柜背景、上游贡献、0.17.1及测试边界，README修改于2026-12-23 19:50:27北京时间](https://github.com/LuKa-86/polygonizer-arcade-lan/blob/c7f51ed881cf5eef99a89af9b6605fe6ca43cc95/README.md)

[English](en/polygonizer-claude-namco-arcade-cabinet-lan.md) | [返回目录](../README.zh-CN.md)
