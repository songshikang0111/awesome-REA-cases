# Ubuntu接通Codex、REA与JADX：工具注册通过，不等于APK端到端逆向

分类：应用与客户端 · REA
记录日期：2026-12-21
阶段：分析测试

2026年12月21日18:51:31（北京时间），老炮大喇叭（@xuanmenxiedi952）记录在Dell Latitude 5430、Ubuntu 26.04 x86_64上部署Codex与REA，让Agent通过MCP获取本地逆向工具证据。作者列Node.js 24.23.0、Codex CLI 0.178.0、REA 7.2.0、OpenJDK 25、Ghidra 12.2、JADX 1.5.3及jadx-headless-mcp 0.8.0；版本来自其环境报告，不是本合集认证的最新版本。

作者称REA Doctor的Java、Ghidra headless和反编译组件通过检查，JADX命令行返回1.5.3，桥接启动并向Codex注册Android工具。一个具体排障点是binary_session只列Ghidra／Hopper，没有JADX Provider，但Codex实际已有包、类、方法检查、类搜索、引用追踪、资源解码、JNI绑定及APK签名检查入口。因此只看一种Provider清单不能判定Android能力未接通；反过来，注册入口也不证明每个调用可用。

完整候选末段明确说没有打开或执行任何APK，尚未完成真实APK端到端反编译，不能称整条链路全部实测通过。Manifest、权限、组件、ELF／PE分析只是后续获授权样本的用途，不是已报告的样本结果。作者提醒检查安装计划及Hopper等额外工具，并要求人工核对AI结论。

补取确认署名，公开记录仅保留环境、检查与边界，不刊作者本地路径。本合集未安装依赖、运行目标、访问设备或复核日志；按部署分析测试收录，而非具体恶意软件或APK破解成功。

12月21日候选封存184赞、9255浏览、25转发、10回复；Doctor及注册结果均为作者报告，无真实APK端到端验收。

## 来源

- [老炮大喇叭的Ubuntu／Codex／REA／Ghidra／JADX部署及未完成测试说明，2026-12-21 18:51:31北京时间](https://x.com/i/status/2134964977740243226)

[English](en/xuanmen-ubuntu-codex-rea-ghidra-jadx-lab.md) | [返回目录](../README.zh-CN.md)
