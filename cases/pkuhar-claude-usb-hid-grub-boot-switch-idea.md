# 物理开关选启动系统：Peter Kuhar建议Claude写USB HID固件接GRUB

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-10
阶段：进行中

2026年12月10日01:34:58（北京时间），Peter Kuhar（@pkuhar）提出一个方案：接D0、D1、D2引脚，把接线告诉Claude，让它写呈现为USB HID设备的固件，再配置GRUB使用。补读早于窗口的Joshua Schachter 12月9日06:52:48北京时间根帖，确认原愿望是给PC加硬物理开关以选择Linux或Windows；Ben在22:43:11的回复另提触摸侧边选择与无输入时MacOS。这是讨论背景，不等于Peter承诺Mac三系统全部实现。

候选属于面向启动器的硬件协议互通idea，不是报告已经逆向了某个私有USB协议。没有控制板型号、接线图说明、固件、HID描述符、按键/开关映射、GRUB设置或启动测试；附图未观看，短链未解析。不能由Done一词断言已接线刷写或UEFI/固件阶段能识别。仅标计划阶段in-progress，未连接硬件、调用Claude或改启动配置，REA未说明。

候选封存0赞、24浏览、0转发、0回复；两张附件未看，未取得实现或启动记录。

## 来源

- [候选Peter Kuhar的D0/D1/D2、Claude、USB HID与GRUB方案，2026-12-10 01:34:58北京时间](https://x.com/i/status/2130717854635106466)
- [补充Joshua的物理Linux/Windows启动开关愿望，2026-12-09 06:52:48北京时间，早于窗口](https://x.com/i/status/2130435456051634668)
- [补充Ben的触摸侧边/默认MacOS构想，2026-12-09 22:43:11北京时间，早于窗口](https://x.com/i/status/2130674624803545316)

[English](en/pkuhar-claude-usb-hid-grub-boot-switch-idea.md) | [返回目录](../README.zh-CN.md)
