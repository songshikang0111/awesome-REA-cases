# Xenogears PC：匹配反编译之上的原生移植与Claude署名维护

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-07
阶段：进行中

2026年11月20日22:03:33（北京时间），whyamas（@whyamas）介绍@ether_aura在匹配反编译基础上做Xenogears原生Linux和Windows版，称最近70提交中68次由Claude Opus 5.5共同署名，仓库不含游戏数据。补查EtherAura/xenogears-pc的b7b74fbba565af44446b96a57653c4c00eab9a28，提交为同日12:35:33北京时间，早于该候选；当时抽读五提交均有Claude署名，涉及发布工作流、按键默认映射测试与打包审核，未重新统计68/70，不能据此认定游戏全由AI移植。

2026年12月7日09:30:56的新候选介绍同一Project Exodus下EtherAura的1998年PlayStation游戏Xenogears原生版，声称美日两版25个代码模块100%字节匹配、双碟完整可玩，并列60FPS、宽屏、最高12倍内部分辨率、光影、自由/第一人称相机、难度和速度选项、Boss连战/重试、图鉴、New Game+、10存档槽、30秒回退、备份、双人本地/联网竞技、地图模型查看、画廊和音乐等；8倍美术包仍在开发。这些为介绍帖主张，不是本合集测试或逐项确认。

补读固定f49efae0fda42a29999dd58c7d2e40755d96fd2d的README，提交原日期2026-12-07T03:50:23Z，即11:50:23北京时间，晚于候选，作为补充资料。文档明确Claude协助依据硬件行为文档与自身测量编写原生代码，称模拟器只作事实参照，未纳入其代码、表或常量；clean-room与原创性是项目自述，不是法律审计。它报告双碟从New Game到字幕可玩，需自备美/日或补丁光盘镜像，不含游戏数据、不绕光盘复制保护。增强均可选，默认保留PlayStation呈现。

固定文档列Android 13+ arm64/x86-64，在Pixel 10 Pro XL和Android 17 x86-64模拟器测试；FreeBSD 15 amd64原生包，曾在15.1 amd64虚拟机配软件Vulkan完成安装/启动；Linux x86-64和Windows x64有下载。平台安装/启动不能代替双碟实机通关。公开CI仍只覆盖无需游戏数据的检查，完整构建和零售检查在本地；本次未读取25模块匹配账本，也不将匹配基础当原生增强版所有路径等价。本合集未观看演示、取得游戏数据、编译或运行，REA未提，状态保留进行中。

11月20日候选封存0赞、5浏览、0转发、0回复；68/70为转述，仅抽读五提交。
12月7日候选封存143赞、3753浏览、19转发、3回复；25模块/100%与双碟可玩未由本合集复核。

## 来源

- [whyamas的Xenogears原生移植转述，2026-11-20 22:03:33北京时间](https://x.com/i/status/2123779280949887216)
- [候选前固定README，2026-11-20 12:35:33北京时间](https://github.com/EtherAura/xenogears-pc/blob/b7b74fbba565af44446b96a57653c4c00eab9a28/README.md)
- [Claude署名发布工作流提交，同一固定版本](https://github.com/EtherAura/xenogears-pc/commit/b7b74fbba565af44446b96a57653c4c00eab9a28)
- [双碟、匹配与多平台新介绍，2026-12-07 09:30:56北京时间](https://x.com/i/status/2129750475721351348)
- [补充固定README：Claude分工、双碟自报与平台测试；提交2026-12-07 11:50:23北京时间，晚于候选](https://github.com/EtherAura/xenogears-pc/blob/f49efae0fda42a29999dd58c7d2e40755d96fd2d/README.md)

[English](en/xenogears-claude-native-port-report.md) | [返回目录](../README.zh-CN.md)
