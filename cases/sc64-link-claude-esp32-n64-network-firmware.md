# SC64 Link让N64卡带接Wi-Fi：Claude辅助ESP32固件，成就与联机有不同验证边界

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-07
阶段：进行中

2026年12月7日23:53:37（北京时间），葡语作者说正用Claude把1996年的Nintendo 64接入互联网：在卡带USB-C外接20雷亚尔ESP32，从零写固件，已具ROM／存档Web管理和电视上的RetroAchievements成就，想玩Mario Kart联机。短链实查指99retro/sc64-link；补读固定8e0f00b1f7e9b58310d68b305c2658a76c186752的README，提交为12月4日23:53:12 UTC，早于候选。它明确为SummerCart64卡带与ESP32-S3 USB主机桥接Wi-Fi，不是重写N64主板固件或证明AI恢复了Nintendo源码。

文档列浏览器管理、存档本地副本及可选Google Drive、MQTT和电视界面。项目自报真机核对Mario Kart 64存档与EEPROM一致、电视显示两次成就，Vigilante 8只载入成就集而未解锁；这是项目报告，非本合集连接设备的结果。其菜单fork中的小agent每帧将所需RAM区镜像到卡带，ESP端rcheevos评估，再将成就框交回电视；约每秒看到60帧中的55帧，可能漏判单帧条件或误判禁止条件，限softcore。超过56MiB的ROM没有空间放镜像、不装agent，不是所有游戏兼容。

候选把联机当目标，窗口前固定文档已列实验性mupen64plus／RMG兼容联机，仅试Mario Kart 64，且未在两台真主机之间试过；两份来源叙述粒度不同，不能据此声称已普遍实现双真机联机。文档测约250KiB/s Wi-Fi桥、1.8MiB上传10秒，也都是项目测量，未复跑。

README标GPL-3.0并归功SummerCart64、N64FlashcartMenu与rcheevos等先行实现；Claude归因只来自候选，不把全部社区成果归给AI。文档提示默认无密码、HTTP未加密、9064桥无认证；未安装、刷写、获取ROM、登录成就或云盘，不认证安全或全游戏表现。设备20雷亚尔为帖子购买口径，不是报价。

候选封存0赞、35浏览、0转发、0回复；20雷亚尔与Claude归因据作者，2次成就、55／60帧、56MiB及传输量据固定文档，未独立复现。

## 来源

- [作者称Claude辅助N64卡带ESP32固件与联机目标，2026-12-07 23:53:37北京时间](https://x.com/i/status/2129967575941431568)
- [补充固定SC64 Link README：架构、项目真机检查、联机与安全限制，2026-12-04 23:53:12 UTC提交](https://github.com/99retro/sc64-link/blob/8e0f00b1f7e9b58310d68b305c2658a76c186752/README.md)

[English](en/sc64-link-claude-esp32-n64-network-firmware.md) | [返回目录](../README.zh-CN.md)
