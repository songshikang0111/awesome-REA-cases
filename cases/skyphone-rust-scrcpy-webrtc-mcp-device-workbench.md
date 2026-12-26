# skyphone：Rust封装scrcpy、WebRTC与MCP的手机Agent工作台介绍

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-21
阶段：相关项目

2026年12月21日21:39:57（北京时间），中文帖介绍skyphone，称12月20日建仓、21日发布v0.1.0，采用Rust单二进制CLI与桌面预览，MIT/Apache-2.0双许可、约170星。它将scrcpy-server v5.1的手机H.264硬件编码流零转码接入WebRTC，并为Codex、Claude Code、Cursor提供屏幕、点击、滑动和启动App的MCP入口。作为AI设备互通相关工作台收录，不声称它逆向了scrcpy或恢复Skydive私有模型。

帖子称自动取得的服务器有SHA-256校验，支持折叠屏、旋转和MuMu/LDPlayer模拟器，作者自测CPU约2%、17至24fps。缺设备、主机配置、延迟定义与测试日志，不能由帧率推导毫秒级端到端AI操作。Live Skydive语音模式据称需付费ChatGPT Plus/Pro/ProMax，直接MCP控制不需该订阅；免订阅不等于模型、设备或运行均无成本。

v0.1.0安装包未签名公证，介绍明确仅用于本人授权设备。未展开短链、核对仓库/许可/哈希、安装依赖或接手机，全部版本与性能仍为转述；REA未提及。

## 来源

- [skyphone v0.1.0、MCP与订阅/性能限制介绍，2026-12-21 21:39:57北京时间](https://x.com/i/status/2135007368677400597)

[English](en/skyphone-rust-scrcpy-webrtc-mcp-device-workbench.md) | [返回目录](../README.zh-CN.md)
