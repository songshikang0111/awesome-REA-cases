# iDroid原生运行iOS：兼容层有文档，AI数周完成仍是转述者推测

分类：应用与客户端 · 未确认使用 REA
记录日期：2026-12-10
阶段：待验证

2026年12月10日20:36:45（北京时间），中文候选介绍iDroid在Android普通App内原生运行iOS27，并推测这类过去需多年团队工作的逆向工程，大概率靠AI辅助数周完成。收录具体兼容项目及其AI归因争议，不把这句话升级为tiann或项目作者承认AI完成，也不把原生运行既有iOS说成AI复刻了整个闭源系统。

补读tiann/iDroid的README固定提交9460bbffd16e3bb4590cbd13909673abb925a033，提交为12月10日19:02:43北京时间，早于本候选窗口。项目说明arm64指令直接执行，由ikernel通过seccomp接管BSD、Mach IPC、IOKit等XNU系统调用，每个iOS进程仍是Android沙箱中的Linux进程；支持GPU上以reims-vgpu／metal2vulkan转Vulkan，不支持时回退CPU。文档称后续启动一分钟内到主屏、支持触控声音及未加密IPA；App Store加密应用不能运行。

要求包括带LSE的arm64、Linux5.13以上（部分设备5.10）、8GB内存、50GB空余空间，安装阶段从Apple下载约11GB的iPhone14 iOS27.2.1固件。项目标work in progress，最高120FPS取决于支持GPU与屏幕，不是所有手机或应用实测。项目声称不分发Apple固件或私有代码，并承认采用开源XNU表中名称与其他有各自许可的工作；GPLv3或以后版本不替用户授予Apple固件权利。

README支持架构与功能声明，未给本候选所说AI参与、模型或数周工时的证据。本合集未读全库溯源、看演示或运行APK／固件，未验证性能或兼容性；REA标unknown，AI归因仍为转述者推测。

候选封存0赞、25浏览、0转发、0回复。120FPS为项目条件性上限；AI、数周与体验完全复刻未证实。

## 来源

- [中文候选把iDroid与AI数周工作相联系，2026-12-10 20:36:45北京时间](https://x.com/i/status/2131005194888691715)
- [补充固定README，提交2026-12-10 19:02:43北京时间，早于窗口；用于架构与限制，不证明AI归因](https://github.com/tiann/iDroid/blob/9460bbffd16e3bb4590cbd13909673abb925a033/README.md)

[English](en/idroid-ios-android-ai-attribution-speculation.md) | [返回目录](../README.zh-CN.md)
