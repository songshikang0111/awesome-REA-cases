# SC64 Link：Claude研究SummerCart64，把ESP32-S3变成N64联网桥

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-12
阶段：进行中

2026年12月12日23:30:03（北京时间），Hudson Brendon（@hudsonbrendon）展示ESP32-S3与Bambu A1打印外壳，明确称用Claude逆向SummerCart64固件，ESP固件则从零写。SummerCart64是Nintendo 64闪存卡项目；这里用ESP作卡带USB主机，不必让PC一直接在主机旁。补读同日23:30:02—06作者串，称SC64 Link给原机增加Wi-Fi、RetroAchievements电视叠层、Google Drive存档和手机管理，并报告与侄子的模拟器玩Mario Kart 64，主观没感觉延迟，但只试此游戏、仍实验中。其余串帖仅补证，不是额外候选。

公开仓库检索定位99retro/sc64-link及同作者的Home Assistant集成。读取固定提交8e0f00b1f7e9b58310d68b305c2658a76c186752的README；提交为12月5日07:53:12北京时间，早于本窗口，用作项目背景与验证边界。文档称真实主机上检查过Mario Kart存档与EEPROM相同、两个成就解锁及电视弹窗，另跟踪Vigilante 8但未解锁。网战未测两台真实主机；通过定制菜单注入的agent把内存复制给卡带，再由ESP上的rcheevos评成就，约每秒取55／60帧，可能漏判或错误奖励，只支持softcore，超过56MiB的ROM无agent。

文档记录Wi-Fi桥约250KiB/s、USB侧约1.1MiB/s；不是本合集测量。网络返回菜单曾黑屏，修订后两游戏八次通过，不能推广到全部游戏。网页和API默认无密码，启用后HTTP仍不加密，9064桥不受该密码保护；不应当公网安全服务。固件、菜单fork和外壳采用GPL-3.0，复用SummerCart64引导、N64FlashcartMenu与rcheevos，不把全部组件归于AI原创。已读文档而未看演示、刷板、连接服务、运行工具或独立复现；Claude具体版本与会话未给，REA未说明。

候选封存0赞、11浏览、0转发、1回复；低传播不影响具名设备与具体用途的收录。
作者串与固定文档是项目自报证据，不是本合集实机验证；未下载游戏、固件或访问账号。

## 来源

- [候选：Hudson Brendon的Claude固件研究与USB主机说明，2026-12-12 23:30:03北京时间](https://x.com/i/status/2131773583609520169)
- [补充作者串起点：N64联网、成就与存档，2026-12-12 23:30:02北京时间](https://x.com/i/status/2131773580363100280)
- [补充作者串：仅Mario Kart 64的实验网战，2026-12-12 23:30:04北京时间](https://x.com/i/status/2131773588277723457)
- [补充固定README：实机检查、成就采样、安全与许可；提交2026-12-05 07:53:12北京时间，早于窗口](https://github.com/99retro/sc64-link/blob/8e0f00b1f7e9b58310d68b305c2658a76c186752/README.md)

[English](en/sc64-link-summercart64-claude-esp32-usb-wifi.md) | [返回目录](../README.zh-CN.md)
