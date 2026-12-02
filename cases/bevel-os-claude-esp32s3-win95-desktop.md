# Bevel OS：Claude为ESP32-S3重建90年代风格桌面，不是运行Win95

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-02
阶段：相关项目

2026年12月2日10:47:47（北京时间），一篇三项目合集介绍Bevel OS：ESP32-S3 N16R8配电阻输出640×480 VGA，Claude Fable 5.2在Claude Code里编写约1.1万行C，支持窗口、Alt+Tab、文本浏览器和Doom。帖称跑起Win95桌面；此处应理解为界面风格，不是Windows 95移植或二进制兼容。

补读andrisgauracs/bevel-os固定提交f620228140f1cb07a0647fbc23925ab8b220e09f的完整README（原日期2026-11-14T14:17:29Z，窗口前补充资料）。它明确称ESP-IDF 5.5.3／FreeRTOS提供启动、USB、FAT、网络及调度，可见界面从零写成，字体图标为原创90年代风格。Claude参与硬件bring-up和软件，人工除焊接、插线、打印外壳，还做了测量、批准改线、选择不用SD卡及输入密码等决定，不能缩成纯体力劳动。Agent通过串口注入输入并取帧缓冲查看屏幕。

文档自报N16R8、芯片v0.2上的0.7秒启动、E1M1约32fps、34/34键盘步骤与12/12写入中重置后卷完好；这些不是本合集实测，也不等于12次真实断电。限制包括两个独立USB设备未成功、浏览器无图片/JS/CSS/POST、Wi-Fi密码明文保存，错误指针进入OS调用仍可重启系统；Doom存档及与浏览器同时使用未测。

作为AI辅助嵌入式桌面重建相关项目保留，不称逆向Win95或完整PC。未构建、刷板、下载游戏资产或运行脚本，REA未提。

三项目整帖封存5赞、422浏览、0转发、0回复，不是单项热度或硬件复现。

## 来源

- [ESP32三项目合集中的Bevel OS转述，2026-12-02 10:47:47北京时间](https://x.com/i/status/2127957874844541009)
- [补充固定Bevel OS README，2026-11-14T14:17:29Z提交，窗口前](https://github.com/andrisgauracs/bevel-os/blob/f620228140f1cb07a0647fbc23925ab8b220e09f/README.md)

[English](en/bevel-os-claude-esp32s3-win95-desktop.md) | [返回目录](../README.zh-CN.md)
