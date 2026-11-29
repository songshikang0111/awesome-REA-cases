# android2linux：Agent汇集旧手机Linux适配方法，保留充电与相机限制

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-11-29
阶段：相关项目

2026年11月29日16:51:24（北京时间），Tom（@0x3tom）介绍android2linux，把散落在wiki、论坛、源码中的手机Linux安装与硬件适配经验整理给Agent及人阅读。它包括Claude Code skill、逐机型笔记、ROM检查、补丁、调制解调器诊断和界面适配脚本；目标是让闲置Android手机成为可控的Linux掌上电脑，不是从零逆向所有手机或通用解锁工具。

补读项目README，固定到cb444347511bb18fbd54b18347ad7ad859170a2b，提交于11月29日08:35:30北京时间，早于本轮。文档称Redmi Note 9 Pro Max（excalibur，Snapdragon720G）运行Ubuntu Touch24.04和postmarketOS v26.06，后者需变体修正；无充电驱动，但设备树修正后可从USB-C充电器充电，另有专用设备树仅使微距相机工作。候选称慢充与没有相机，不能据转述否定原始文档的微距例外，也不能将它升级成全部相机恢复。Poco X8 Pro Max（dash）尚无原生Linux移植，只能在Android内运行Linux。

Agent的已述角色是研究准确代号、现有移植、锁与反回滚状态、解释步骤并协助排错；没有证明它独立恢复专有调制解调器协议或新驱动。保留为相关硬件互通项目。必须已有合适移植；刷写可丢数据或变砖，修改系统后不应重锁引导器，银行与Google完整性检查应用不能据此保证运行。调制解调器固件仍闭源，运营商定位不会消失。

文档界面示意中的Metro风格仍是设计图，不是已运行截图；项目自报硬件成果未经本合集刷机复测。未下载镜像或执行脚本，未连接设备，REA未提。

候选封存0赞、81浏览、0转发、1回复；移植与硬件限制以项目文档归因，未独立复测。

## 来源

- [Tom介绍android2linux与Claude skill，2026-11-29 16:51:24北京时间](https://x.com/i/status/2126962217224704149)
- [补充固定README，提交2026-11-29 08:35:30北京时间，窗前文档；只读](https://github.com/android2linux/android2linux/blob/cb444347511bb18fbd54b18347ad7ad859170a2b/README.md)

[English](en/android2linux-agent-skill-phone-hardware-adaptation.md) | [返回目录](../README.zh-CN.md)
