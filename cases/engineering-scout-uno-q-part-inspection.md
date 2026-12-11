# Engineering Scout：从没有图纸的零件照片估尺寸，也保留阴影误判

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-11
阶段：进行中

2026年12月11日20:03:44（北京时间）的候选转载Arduino文章《Four makers, one board, and the real limits of edge AI》，介绍制造工程师Matthew Jared Garza的Engineering Scout。目标是只有实物、没有图纸的零件：在Arduino UNO Q触屏拍照，参照打印标尺估尺寸，将结果与原图一起保存，便于人检查推断依据。文章把它列入DigiKey的UNO Q Dream Lab边缘AI项目；具体模型与尺寸算法没有说明，不把其他获奖者使用Claude Code的经历移植到Garza身上。

文章报告一个失败：相机拍到螺丝、标尺与阴影，软件把部分阴影计入螺丝，尺寸估大并误识别¼-20紧固件。Garza的回应是展示判断依据，让读者看出什么还需核查，不是声称误差已全部消除。他希望增加近摄光学和稳定照明以辨识螺纹，并继续发展PlatypusOne手持工具；自动识别反光并要求用户转动零件只是未来设想，不写成现有功能。

已完整阅读候选所附文章文字；原文单独发表日期、源码、模型输出、测量误差表及实物测试记录未取得，未独立复现。只收录Engineering Scout及同一路线后续计划，不把同文睡眠灯、环境监测和摩尔斯宠物都当逆向项目。AI角色按文章边缘AI定位保守记录，REA未说明。

2026-12-11封存快照：0赞、124浏览、0转发、0回复；文章提到的约5000美元为获奖实验室设备包价值，不是项目成本或节省金额。

## 来源

- [候选转载Arduino文章：Garza的Engineering Scout与零件测量失败，2026-12-11 20:03:44北京时间](https://x.com/i/status/2131359275247186363)

[English](en/engineering-scout-uno-q-part-inspection.md) | [返回目录](../README.zh-CN.md)
