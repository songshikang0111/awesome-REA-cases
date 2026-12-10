# Google WiFi紫灯循环：Claude判路不通后，人工找到写保护螺丝与缺失工具

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-10
阶段：待验证

2026年12月10日22:27:00（北京时间），Embedded Systems／Embedsys Weekly（@embedsys）转述一位作者想给六台停产Google WiFi AC-1304（Gale，Qualcomm IPQ4019）装OpenWrt。一台二十分钟成功，另外五台能启动、回应约七秒ping后回到紫灯循环；论坛建议购买CH341A并寻找旧coreboot。

报道中的作者用约7美元SuzyQ线读USB-C调试与完整vboot轨迹，检查USB SPI桥，发现软件禁用、状态0x0005；1024次厂商control transfer全为STALL，USB描述符也没有GSC console。最终人工看到H1芯片旁的写保护螺丝，经调试UART的chronos shell启用USB开发启动后，常规OpenWrt流程据称恢复。报道把根因归于自动更新固件没有flashrom，设置解锁标志的脚本静默失效。数字、根因和成功均来自转述，并非本合集读取原始USB轨迹或复刷。

帖子明确提Claude与论坛都说路线不通，人查看主板才改变判断，因此收录为AI辅助调查的受阻与人工纠正，不写成Claude自主解锁设备。23:09:35的另一候选只重复七次ping、紫灯与John Connolly姓名，没有新增验证，不另建案例。未展开作者文章、核对全部六台最终结果、下载固件或接触设备；REA未提及，保留unverified。

候选封存1赞、250浏览、0转发、0回复；二十分钟、7美元与1024次是转述中的数值。

## 来源

- [Embedsys转述Gale调试、写保护螺丝与Claude受阻，2026-12-10 22:27:00北京时间](https://x.com/i/status/2131032940486283309)

[English](en/google-wifi-gale-claude-write-protect-openwrt-report.md) | [返回目录](../README.zh-CN.md)
