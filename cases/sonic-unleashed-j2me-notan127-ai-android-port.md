# Sonic Unleashed Java版：NotAn127借Claude／ChatGPT重建Android与Windows移植

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-23
阶段：进行中

2026年12月22日07:03:24（北京时间），候选将Gameloft于2009年推出的Sonic Unleashed J2ME手机版移植归功NotAn127（AI-Decomps-or-Ports）、Claude与ChatGPT。v0.2.5从176×220英文v1.2.9的八个Java类重建，并重实现手机API，使旧2D游戏在Android 7.0及以上运行；帖中报告447／451方法指令匹配（99.11%）。这不是主机版Sonic Unleashed，也不与此前未明确源版本的PC预告合并。

候选列宽屏、60／120FPS插帧、可选240×320版素材、触控与手柄、双屏显示和实验性Advance物理；v0.2.5修宽屏Boss隐形边界。报告三星手机、Retroid Pocket Duo和vivo V25游玩，桌面端、编辑器与大屏版额外关卡当时仍为计划或未支持。

另补读固定于a5aa5089的公开README，其更新为12月23日08:34:40北京时间，晚于候选窗口，不能回填成v0.2.5功能。文档已列v0.3.5、从v0.3.0提供的Windows版、关卡编辑器，以及自备240×320 v1.2.5后可选的Mazuri 1和Chun-Nan 3；Mazuri 2夜关仍不添加。项目表中Windows ROG Xbox Ally X为作者测试，vivo为玩家报告，不是本合集复现，其他设备与组合未逐一检查。

AI披露将大部分API层、应用、输入、宽屏、物理和测试代码归功Claude，ChatGPT用于审查与部分文档。447／451来自底层反编译项目的方法检查，不是全部移植功能的正确率；四个不匹配方法需另看其说明，本合集未逐个核验。README列FreeJ2ME参考、固定输入回归及本地帧哈希；需要游戏的测试在缺JAR时会跳过。默认Classic也有一处桥下地形修正，Advance与插帧均不可当原版逐字节行为。须自备合法原游戏，项目自有移植代码MIT、文档CC BY 4.0，不涵盖游戏或全部第三方组件。本合集只读文档，未获取JAR、构建或游玩。

候选2026-12-22快照94赞、4031浏览、10转发、1回复；补充文档日期不推进连续证据截止。

## 来源

- [NotAn127的Sonic Unleashed Java／Android v0.2.5介绍，2026-12-22 07:03:24北京时间](https://x.com/i/status/2135149163939504395)
- [补充固定README：AI分工、设备表、Windows与测试边界，更新2026-12-23 08:34:40北京时间（窗口后）](https://github.com/AI-Decomps-or-Ports/Java-Unleashed-Port/blob/a5aa5089e5c106b36cc68c4dadc12319768ff641/README.md)

[English](en/sonic-unleashed-j2me-notan127-ai-android-port.md) | [返回目录](../README.zh-CN.md)
