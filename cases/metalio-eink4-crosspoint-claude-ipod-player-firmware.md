# Metalio E-Ink4 Plus改播放器：Claude辅助CrossPoint固件与真机限制自述

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-21
阶段：相关项目

2026年12月21日21:30:01（北京时间），作者称将Metalio E-Ink4 Plus电子阅读器的CrossPoint Reader固件改成兼具阅读与iPod式滚轮界面的播放器，代码由Claude辅助开发，所有测试与验证在实体设备完成。作为现有设备固件扩展的相关项目收录，不据此声称恢复了原厂闭源协议。

帖子列ESP32-S31、CrossFade、dr_flac、USB Audio驱动与Bluedroid，名称按原帖保留，未校正芯片型号。报告Bluetooth Classic连接AirPods Pro2、USB-C耳机/DAC及最高24-bit/96kHz FLAC；称解决USB卡顿、包大小、UAC2音量、电源和闪存约束。6.5MB应用分区只余13KB、该采样规格解码约占一个CPU核心80%，是作者自测，不外推其他格式/设备。

没有公开仓库、固件版本、测量日志、续航或音频一致性结果。未获取固件或音乐、运行设备、测试耳机或生成音频；功能与问题解决均归作者，REA未提及。

## 来源

- [Metalio阅读器播放器固件、Claude归因与真机资源自测，2026-12-21 21:30:01北京时间](https://x.com/i/status/2135004868981166481)

[English](en/metalio-eink4-crosspoint-claude-ipod-player-firmware.md) | [返回目录](../README.zh-CN.md)
