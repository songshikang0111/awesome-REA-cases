# Star Fox Assault v0.2.0：GameCube静态重编译到Windows，120fps与自由瞄准

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-15
阶段：进行中

2026年12月15日22:19:27（北京时间），The Gaming Emporium（@TheEmporium83）介绍bossman-CT的Star Fox Assault v0.2.0。目标是把Namco于2005年为GameCube制作的游戏静态重编译到Windows，以Ethan Nicholas的gcn-recomp把PowerPC代码转成C。介绍者称开发者确认大量AI辅助用于建立项目基础，但没有给模型、提示或工作分配；这不是全部开发由AI自主完成的证明，也不同于已有SNES Star Fox移植。

补读公开v0.2.0发布记录和固定e39f2249b0ec6f50bcff1f7612d2fe389a2340df的README。发布于12月13日21:48:27 UTC，即12月14日05:48:27北京时间，早于候选窗口，是项目补证而非新候选。发布说明列自由镜头与自由瞄准、现代按键与控制器分配、FSR1、默认开启的自适应视距和Katina的120fps改善；README称60／120fps每帧更新游戏逻辑，不是插帧。所有原游戏模块可构建、全战役通关均为项目报告，没有在此重跑。

实验对战机器人可加1至3名步战对手，默认关闭，不会用载具或道具且经常卡墙；它们是游戏功能，不是开发AI归因。在线联机未实现，自由镜头可穿墙，仅玩家1能用鼠标；发布时Windows可用，Linux与Steam Deck进行中，macOS仍计划。要求自有美版GF7E01 revision 0镜像；仓库不含游戏代码或资产，MIT只授权项目自有代码。固定README的状态段仍写无打包发布及旧宽屏问题，与同版发布说明不完全同步，以日期明确的发布说明限定新功能。只读文档与发布记录，未下载游戏、启动器或构建工具，未测试帧率、兼容性或安全。

120fps与全战役通关为项目报告；本合集只读文档，未运行游戏。

## 来源

- [The Gaming Emporium的v0.2.0介绍，2026-12-15 22:19:27北京时间](https://x.com/i/status/2132842979874263270)
- [补充项目v0.2.0发布说明，2026-12-14 05:48:27北京时间，窗口前](https://github.com/bossman-CT/sfassault-recomp/releases/tag/v0.2.0)
- [补充固定v0.2.0 README，含旧状态段与版本限制](https://github.com/bossman-CT/sfassault-recomp/blob/e39f2249b0ec6f50bcff1f7612d2fe389a2340df/README.md)

[English](en/star-fox-assault-gcn-recomp-v020.md) | [返回目录](../README.zh-CN.md)
