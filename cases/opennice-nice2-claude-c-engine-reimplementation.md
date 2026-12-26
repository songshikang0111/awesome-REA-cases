# OpenNICE重建N.I.C.E.2：Claude Code归因、物理回放对照与未测赛季

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-21
阶段：进行中

2026年12月21日00:43:02（北京时间），The Gaming Emporium介绍gitlgn的OpenNICE v1.0.1：逆向Synetic于1998年发行的Windows竞速游戏N.I.C.E.2（英文名BreakNeck），用C重建引擎、Direct3D11渲染，并明确归因大量Claude Code辅助及人工游戏对照。介绍称支持现代Windows、超宽屏、光照、可选本地HD纹理、八人LAN，以及自备N.I.C.E.1的额外25赛道与3辆车；首发日期为12月19日。

窗口后补读固定提交c7de04cb的README、development和status（提交2026年12月23日23:42:48北京时间），该版本已称1.0.2，不拿它冒充窗口内1.0.1状态。文档把物理／对手／规则C与新画面层分开，描述原exe的hook、记录和仿真器对照：1500步记录位一致、四车2999／2999帧一致，另有21082步四车完整回放。这些是项目报告，不是本合集复验，也不是所有输入的等价证明。

status记录12月19日在两台真实电脑比赛，但无线、部分武器及N.I.C.E.1赛道联机仍待试；完整赛季一次跑完未试，一些比赛模式只有电脑驾驶测试。文档还承认部分生涯数字用自己的规则，刻意省去日历、运输费用，方向盘力反馈未做，不能称完整恢复所有原作行为。需自备合法德／英版1.0.4或KingSize1.0.4a数据；介绍称自身代码GPL-3.0，原作资产不因此获许可。只读原帖与文档，未获取游戏、执行hook、安装依赖、构建或游玩。REA未说明。

候选封存15赞、1118浏览、5转发、0回复；文档对照均为项目自报，未在本合集重跑。

## 来源

- [The Gaming Emporium介绍OpenNICE v1.0.1与Claude Code归因，2026-12-21 00:43:02北京时间](https://x.com/i/status/2134691051612860701)
- [窗口后固定README：OpenNICE1.0.2与自备游戏要求，2026-12-23 23:42:48北京时间提交](https://github.com/gitlgn/opennice/blob/c7de04cbe635eb33e95e87425bda9b5057f6fd7b/README.md)
- [同一固定提交的开发文档：记录、hook与位一致对照](https://github.com/gitlgn/opennice/blob/c7de04cbe635eb33e95e87425bda9b5057f6fd7b/docs/development.md)
- [同一固定提交的状态文档：真实双机测试及尚未人工验证范围](https://github.com/gitlgn/opennice/blob/c7de04cbe635eb33e95e87425bda9b5057f6fd7b/docs/status.md)

[English](en/opennice-nice2-claude-c-engine-reimplementation.md) | [返回目录](../README.zh-CN.md)
