# UltimateVibeController：转述MiraBox原始HID逆向后，用LCD键管理六个Claude会话

分类：硬件与设备互通 · 未确认使用 REA
记录日期：2026-12-07
阶段：相关项目

2026年12月7日19:01（北京时间），候选介绍Kajamaz（DandanITman）的UltimateVibeController：因230美元Codex Micro的单用途定位，改买约40美元MiraBox／VSD N1宏键盘，USB ID为5548:1002，15个LCD键、两个按钮与旋钮。转述称作者不想运行专有驱动，反汇编传输库，用Node.js研究原始USB HID协议后公开实现。这里收录为服务AI会话的逆向互通相关项目；没有明确AI执行逆向的证据，也不能因Claude接口就标为REA。

帖子描述先CONNECT后MOD的握手顺序，反向时亮度仍能工作而按键和画面不响应；15键实际寻址18个LCD槽，后三个用于顶部状态条；旋钮帧第10字节总为0x00；还警告LOG操作码可能写启动ROM。这些是介绍者的协议转述，未取得帧捕获或源码核查，不用作刷写或接线指导。

据称claude-deck-hook.mjs把六个LCD键用于六路Claude Code会话，蓝色运行、黄色等工具批准，另有Approve、Reject、按住说话与推理强度旋钮。没有取得具体仓库URL、版本、演示附件或六会话日志，因此不确认状态同步、跨平台兼容或审批安全；40／230美元是帖子价格，不是市场报价。本合集未运行控制器、加载驱动或连接设备。

封存0赞、21浏览、0转发、2回复；作者身份按帖子归属保留，具体仓库未确认。

## 来源

- [UltimateVibeController与MiraBox HID的项目转述，2026-12-07 19:01北京时间](https://x.com/i/status/2129893936265400636)

[English](en/ultimate-vibe-controller-mirabox-claude-hid.md) | [返回目录](../README.zh-CN.md)
