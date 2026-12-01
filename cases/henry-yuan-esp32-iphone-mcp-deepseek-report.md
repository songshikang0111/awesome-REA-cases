# ESP32 iPhone Agent：从Henry Yuan的MCP控制器到Manina AI架构转述

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-01
阶段：待验证

2026年11月7日04:45:04（北京时间），Vaibhav Sisinty（@VaibhavSisinty）介绍Henry Yuan的ESP32硬件Agent：插入iPhone、刷固件后，Claude Code经MCP读屏、点击、滑动与输入，称新固件接DeepSeek Harness且快。当天12:37:22介绍重复网页刷写及MCP／CLI；14:10:33社区回复称需原生USB和PSRAM的ESP32-S3、iPhone开启AssistiveTouch、电脑MCP／CLI固件至少v0.2.2，经蓝牙或Wi-Fi连接且该路径无需手机App。回复提醒云视觉费用与屏幕数据流向；这些旧来源未对照原文档。

2026年12月1日15:27:40的新中文转述将项目称ESP32 iPhone Agent／Manina AI，说明另一条无需电脑常开的手机App路径：板开Wi-Fi热点接AirPlay H.264镜像，不在板上解码，转发回手机App；BLE传命令和状态，USB HID模拟鼠标键盘，AssistiveTouch提供指针。手机App抓帧交OpenAI格式兼容的视觉模型，规划器和执行器操作屏幕；文章称音频也经AirPlay回传再由iPhone转文字。这为旧记录未解释的图像回传补充二手架构，不是已经核实的协议实现。

文章称通过归角与定位指针校准相对移动，每次动作等画面稳定，断连则暂停续跑，手机保存可回放轨迹；列Seeed XIAO ESP32S3普通版、8MB PSRAM、约7美元，排除Sense／Plus，网页刷写、TestFlight App及esp32agent CLI／MCP。多邻国整课和自主拨电话是项目演示转述，不代表所有App兼容或操作可靠；画面480×1040、最高5帧、每步数秒也是文章口径，不是本合集测量。旧无需手机App说法仅对应电脑控制路径，不能覆盖新增手机独立路径。

本轮未取得原项目、固定固件、MCP schema或运行记录，兼容设备、权限与实际延迟未独立核实。无需越狱、Mac、Xcode／开发者账号仍为作者／社区主张，不认定突破iOS权限或无账号风险。旧视频只确认有附件而未观看；仍需硬件与刷写，不能称全离线或DeepSeek在芯片上运行。没有运行固件、连接手机、上传屏幕或访问密钥；REA未说明。

旧封存6赞、1180浏览、1转发；fast无测量。
11月7日另两候选依次8赞／357浏览／0转发、0赞／19浏览／0转发；安装边界未对照原项目。
12月1日候选封存0赞、106浏览、0转发、1回复；约7美元、5帧与演示结果均为转述。

## 来源

- [Vaibhav转述Henry Yuan的ESP32手机控制与DeepSeek固件，2026-11-07 04:45:04北京时间](https://x.com/i/status/2118806898917188086)
- [旧窗口硬件控制器MCP／CLI介绍，2026-11-07 12:37:22北京时间](https://x.com/i/status/2118925756911018087)
- [社区补充硬件、AssistiveTouch与固件版本限制，2026-11-07 14:10:33北京时间](https://x.com/i/status/2118949204391567679)
- [本轮ESP32 iPhone Agent／Manina AI架构与手机App路径转述，2026-12-01 15:27:40北京时间](https://x.com/i/status/2127665920986239191)

[English](en/henry-yuan-esp32-iphone-mcp-deepseek-report.md) | [返回目录](../README.zh-CN.md)
