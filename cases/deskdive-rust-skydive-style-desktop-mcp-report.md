# DeskDive：Rust单文件重建Skydive式桌面操控的介绍

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-19
阶段：相关项目

2026年12月17日10:49:47（北京时间），CARV1N（@BonoDJblack）介绍DeskDive，定位为Rust实现的Skydive式开源桌面控制替代项目。它宣称不用Electron、单二进制16.3MB，可接DeepSeek、Gemini Live或本地Ollama，也能作为MCP供Claude Code／Codex观察真实浏览器和操作桌面。按重建既有桌面Agent体验的相关项目保留，不声称已经反编译Skydive或兼容其私有协议。

帖子称1080p截图小于6ms、点击10—15ms、一次完整操作49ms，支持macOS／Windows／Linux；Ollama配Whisper可全离线，危险点击会暂停让人确认。两天1264星、MIT／Apache-2.0双许可均为介绍者说法。补取原帖确认署名，但未解析项目短链接、审源码或取得测试方法，无法核实打包大小、端到端模型延迟、离线边界或安全确认覆盖面。没有作者开发时使用何种AI的证据；这里的AI参与是运行期模型与Agent入口。未安装、授予桌面权限或运行软件，REA未说明。

同日17:32:11候选补充v0.2.0转述：Windows未签名、macOS需要隔离处理与授权、Wayland仍依靠XWayland；称破坏性操作要本地Confirm，物理键鼠输入会暂停自动化。尤其DeepSeek模式每轮发截图，Gemini Live持续发麦克风音频与周期截图，因此本地执行不等于不外发；离线主张限定Ollama加本地Whisper配置。16306952字节、截图5.74ms、控制环49.32ms、急停确认10.74ms、1447星均为帖内未核数字，控制环计时没有模型规划范围说明，不当端到端延迟。帖中商业服务报价是设想，不是收入。未审源码、确认所有平台实现或运行这些检查，不把新转述当安全认证。

12月19日14:44:13的新介绍点名lymvista/DeskDive，称12月15日建仓、约3500星、v0.4.0、MIT/Apache-2.0双许可，Rust单二进制13.4—18.1MiB覆盖Linux X11/Wayland、macOS和Windows，无Electron或CUDA要求。它称可用本地Ollama+Whisper或Gemini Live、Qwen Omni、DeepSeek，并以deskdive connect给Claude Code、Codex、OpenCode、Cursor注册6个MCP工具。

介绍引述Linux X11 1080p截屏5.74ms、Apple M4物理接管释放中位数5.57—10.63ms，称真实键鼠会暂停自动化、悬浮层不进截图、高危操作必须本地Confirm，MCP不能代点。Windows仍未签名，文中建议核SHA256SUMS；macOS需处理隔离属性及录屏/辅助权限；若Wayland合成器不能确认物理输入，确认门禁返回Unavailable拒签。均为二手功能、计时和安全主张，不是本合集审计，不能从局部门禁推出防提示注入保证或端到端延迟。新文案不抹去旧云模式外发音频/截图限制；未下载、安装、授权桌面或运行工具。

12月17日封存快照：0赞、39浏览、0转发、0回复；1264仓库星为帖内快照，不是本合集补查。
17:32候选封存0赞、89浏览、0转发、4回复；1447星与精确毫秒数是转述，不覆盖早期快照或证明真实任务性能。
12月18日08:30转述v0.3.0：约17MB，Windows x64、macOS两种芯片、Linux x86_64/ARM64，Rust 1.89+；称1080p截图5.74ms、点击及急停10.74ms、控制环49ms，RTX4090上Dexter-1-0.8B指针模型每步不足25ms。宣称破坏性操作冻结在Reviewing、必须本地Confirm且MCP或合成输入不能绕过；双击Escape或HUD Stop释放按键，物理输入暂停。均未审源码或实测，不能视作防绕过证明或端到端延迟。该帖称本地Ollama加Whisper不外发、云模式发去悬浮层的截图及文字，但未解释与此前Gemini Live音频持续外发的模式区别，不将新文案当隐私边界已缩小。三天2168星为转述；候选0赞、40浏览、0转发、2回复。

## 来源

- [CARV1N介绍DeskDive Rust／MCP桌面替代项目，2026-12-17 10:49:47北京时间](https://x.com/i/status/2133394195314553249)
- [DeskDive v0.2.0平台、暂停与云数据边界转述，2026-12-17 17:32:11北京时间](https://x.com/i/status/2133495463156539403)
- [v0.3.0、确认闸门与Dexter指针模型转述，2026-12-18 08:30:00北京时间](https://x.com/i/status/2133721406382940224)
- [v0.4.0体积、物理交权与Wayland确认限制介绍，2026-12-19 14:44:13北京时间](https://x.com/i/status/2134177970277527731)

[English](en/deskdive-rust-skydive-style-desktop-mcp-report.md) | [返回目录](../README.zh-CN.md)
