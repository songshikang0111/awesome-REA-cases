# WHOOP v5兼容性疑问：Simon问Claude后提出自做逆向版本的idea

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-11
阶段：待验证

2026年12月11日17:11:29（北京时间），Simon Høiberg（@SimonHoiberg）在WHOOP手环与NOOP社区软件的讨论中，说Claude判断v5支持有限，自己想试着为v5做逆向版本，如果效果好就开源。补读串首16:51:09的levelsio前文：其报告用NOOP在笔记本同步原手环，再请Claude把数据自动POST到自己的VPS状态监控应用。该前文用于解释兼容性问题，不把levelsio的现成集成当成Simon已完成的成果。

Simon先说只支持v4，另有用户追问v5后，他给出上述Claude答复与计划。Claude在此可确认的是兼容性咨询，不是已执行协议分析；帖子没有承诺将来用哪款模型开发。后续17:39:44有用户称自己的5.0手环可用，18:17:14另一用户称约5.10.*后BLE数据开始大范围加密；这些都是未核实的用户回复，不足以确定固件矩阵、通用阻断或绕过方案。

这是独立作者面向WHOOP v5的拟议实现，不与基线Guru沿用NOOP制作Zhoop iPhone入口的项目合并，也不把社区协议研究归功Claude。未取得代码、设备固件、抓包、Claude对话或验证记录，没有控制手环、提取健康数据或重跑同步；保持idea及unverified。补充同串均为上下文，不作新候选，REA未说明。

## 来源

- [候选：Simon说明Claude的v5兼容性判断与逆向idea，2026-12-11 17:11:29北京时间](https://x.com/i/status/2131315926230241538)
- [补充串首：levelsio用NOOP同步并让Claude集成VPS，16:51:09](https://x.com/i/status/2131310811645977070)
- [补充用户相反报告：5.0手环可用，17:39:44](https://x.com/i/status/2131323036636959153)
- [补充用户报告：约5.10.*后BLE加密，18:17:14，未核验](https://x.com/i/status/2131332473430634924)

[English](en/simon-hoiberg-whoop-v5-claude-compatibility-rebuild-idea.md) | [返回目录](../README.zh-CN.md)
