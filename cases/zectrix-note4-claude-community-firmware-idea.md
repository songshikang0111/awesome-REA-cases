# Zectrix Note4：从社区固件询问到Claude辅助ESPHome深睡看板自述

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-08
阶段：待验证

2026年10月19日04:29（北京时间），向@SergioGMN求助的购买者说受其帖子影响买了Zectrix Note4，收到后发现完全中文，使用困难。Claude建议装社区固件再开始；作者以TRMNL?保留疑问。当时这是语言与可用性改造idea，没有硬件修订、固件版本、源码、刷写或分析记录，不能写成已兼容TRMNL或Claude破解固件。

12月8日23:36:16的新候选提供同设备社区固件方向的具体实现自述，不证明是10月同一购买者。用户用荷兰语称五分钟搭好、实际是Claude完成，并附一段标为Claude的英文说明：先通过USB用esptool备份原厂固件，再写精简ESPHome，仅复用MichalZaniewicz/esphome-zectrix-note4-va的显示驱动zectrix_epd。设备据称每15分钟唤醒，从Home Assistant取数据、刷新一次再睡眠；价格、最低价时间段和降雨计算放HA模板传感器，设备只负责绘制。

这里是复用社区驱动的AI固件适配，不把既有显示驱动逆向功劳转给Claude，也不把ESPHome结果写成旧TRMNL设想已证实。用户建议Agent备份flash、构建深睡固件并检查截图端口后才称完成，但候选没有实际备份、截图、源码、功耗或运行时长记录。五分钟不是经核工时，15分钟刷新不是电池续航证明。本合集未检查该社区仓库、连接设备、刷写或访问HA；保留单个用户的实现自述与未独立验证，REA未确认。

2026-12-08新候选快照0赞、56浏览、0转发、0回复；五分钟与15分钟周期为用户自述，没有电池测量。

## 来源

- [Zectrix Note4买家的Claude固件建议求助](https://x.com/i/status/2111917702885359951)
- [新用户报告Claude辅助ESPHome看板与社区驱动复用，2026-12-08 23:36:16北京时间](https://x.com/i/status/2130325596089503787)

[English](en/zectrix-note4-claude-community-firmware-idea.md) | [返回目录](../README.zh-CN.md)
