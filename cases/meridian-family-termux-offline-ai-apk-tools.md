# Meridian Family：Android本地AI工作台补充APK研究、证据调试与回滚说明

分类：应用与客户端 · 未确认使用 REA
记录日期：2026-12-21
阶段：相关项目

2026年11月2日09:32:11（北京时间），Alen Požun（@termuxSolutions）介绍Meridian Family的Master版本，将五款应用合一。作者说Android后台与工具链限制促使其使用Termux Linux环境，并用ADB连接Android侧；可下载本地模型，按任务在大小模型间切换，构建并签名自己的应用及反编译APK，也能调用Termux其他能力。AI和APK研究工作台的结合是收录目标，未报告已逆向某个具名App。

旧帖称默认100%离线、无账号无云，仅自行开启在线模式并用自己的API key才向供应商发请求；还称全部功能工作、项目部分开源，以C++、Kotlin、Java、Python和HTML构建，视频只是预告且未展示Meridian Core与NullCloud。这是11月的作者口径，不以Termux开源推断整套系统安全无漏洞。

12月21日14:12:55，作者补充五应用可独立运行、Core连接资源与信任治理，称Android 11以上、无需root，核心本机流程无需PC，超出手机能力的任务可用GitHub KVM，并标GPL-3.0-or-later。Android Lab列AVF、Alpine Linux 3.25.0 aarch64虚机、固定哈希内核和initramfs、4000行控制台，以及HAL、驱动、内核、设备树、SELinux、init与16KB共享库对齐检查。

与逆向相关的Coder／Forge部分列APK、JAR、DEX检查、Java反编译、Write New与分阶段构建／实时执行图，要求写文件和shell明确或限定审批，可立即停止及单项／全量撤销。Fixer列12语言解析、故障定位、证据快照、模型无关诊断、ddmin最小化复现、Termux沙盒验证修补和自动回滚；这些是声称的证据流程，不是所有补丁已正确的证明。其他列项包括确定性媒体与源码图、Core资源和rootless调试权限治理、游戏遥测、NullCloud双来源研究、可选GGUF／llama.cpp或LiteRT-LM、克罗地亚语／英语离线翻译、约3500知识卡、LAN与语音路由；语音不自动执行的说法未审实现。

两次原帖均补取确认作者，但未展开仓库或XDA短链、审源码、流量、许可文件或演示，未安装应用、连接手机或访问API凭据。新帖的GPL与旧帖部分开源属于不同日期自述，不作许可覆盖结论。离线、安全、完整功能、回滚与所有格式兼容均未独立验证；REA及具体反编译引擎未说明，保留related-project。

11月2日候选快照2赞、131浏览、1转发；五合一、默认离线与全部功能可用均为作者报告。
12月21日候选快照3赞、437浏览、1转发、0回复；五应用、4000行控制台、12语言、约3500卡及安全／回滚功能均未实测。

## 来源

- [Alen Požun的Meridian Family Master版介绍，2026-11-02](https://x.com/i/status/2117067213660360840)
- [Alen Požun补充Android Lab、Fixer和APK研究工作台，2026-12-21](https://x.com/i/status/2134894865963986973)

[English](en/meridian-family-termux-offline-ai-apk-tools.md) | [返回目录](../README.zh-CN.md)
