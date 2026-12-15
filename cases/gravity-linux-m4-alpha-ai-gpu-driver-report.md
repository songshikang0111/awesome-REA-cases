# Gravity Linux M4 Alpha：LLM辅助GPU逆向与驱动重写的报告

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-15
阶段：进行中

2026年12月14日11:00与11:19（北京时间），两帖将Gravity Linux描述为Asahi Linux分支，称利用LLM辅助GPU profiling、逆向和内核驱动重写。第二帖明确引用Cody的12月13日文章《Support for M4 Class Macs with Vulkan 1.4; Significant M5 Progress; Release/Progress Update》。文章日期是转述给出的窗口前背景，本合集未直接读到原文，不将引用标题当独立核验。

两帖报告面向M4系列Mac和MacBook Neo的Alpha、Vulkan 1.4及KDE/GNOME/Sway，称基础M4 Mac mini以1080p约40—45fps运行Elden Ring、驱动比旧版快两倍多。这些是介绍者转述，不是本合集跑分，缺少固定构建、对照配置与完整性能数据；不能把AI作为速度提升的唯一因果。

M5逆向已全部完成、raytracing和mesh shading就绪是宣称，M5 Pro/Max缺实机、全系列几周可支持是条件预测，不写成已经验证发布。较早背景帖称指纹仍坏、Neo的6GHz Wi-Fi有问题、未测机器须开发模式，并以约42fps截图描述同一M4演示；这些限制来自另一转述，未读取截图。尚未合入上游；Asahi拒用LLM的概括也未核其完整贡献政策。

同日17:00:01的新候选补充音频子系统重构、GUI安装器，以及USB兼容问题、HDR不可靠和功耗高于macOS；仍报告Touch ID不可用、Neo的6GHz Wi-Fi不稳。它称M4全系可用、M5 Pro/Max仅缺真机、未来M6支持也快，均为转述与路线预测，不能替代逐型号测试。Michael Larabel将用M4 Mac mini跑分是计划，不是已发布性能对照。

收录为进行中硬件互通研究，不是安装建议。未运行curl安装命令、下载系统、读源码或测Mac；模型、提示和AI实际改动范围仍未知，REA未提及。

12月15日07:54:09的新转述列核心团队测试16英寸M4 Max Pro、13英寸M4 Air、M4 mini与Neo；社区测15英寸M4 Air、M4 Pro mini，其余iMac、14英寸Pro等未测。开放全系Alpha不等于逐型号实测。
该帖称beatdropd用户态音频、内核与引导修改来自macOS音频栈黑盒研究，含主板及单机校准、DSP与fail-closed；音频研究的AI参与未说明，不能从GPU归因外推。另报Swift GUI/TUI安装器。
M5 Air镜像在macOS 27.3 beta通过集成测试、待正式版发Alpha为转述的条件；缺M5 Pro/Max真机，约1万美元购机后1至2周适配，以及未来M6约1周逆向再1至2周集成均为预测，未读测试日志。
12月15日候选快照1赞、312浏览、1转发、0回复；完整读到末尾，未运行安装命令或读取短链目标。

## 来源

- [LLM辅助GPU研究与M4 Alpha转述，2026-12-14 11:00北京时间](https://x.com/i/status/2132309602477994203)
- [补充Cody文章标题、12月13日日期与硬件限制，2026-12-14 11:19北京时间](https://x.com/i/status/2132314384223653946)
- [同窗口背景：Alpha、指纹及Wi-Fi限制，2026-12-14 10:06北京时间](https://x.com/i/status/2132296033761968274)
- [新转述：音频、GUI安装器及USB／HDR／功耗限制，2026-12-14 17:00:01北京时间](https://x.com/i/status/2132400203462304047)
- [逐型号测试、黑盒音频与M5发布条件的转述，2026-12-15 07:54:09北京时间](https://x.com/i/status/2132625221941067799)

[English](en/gravity-linux-m4-alpha-ai-gpu-driver-report.md) | [返回目录](../README.zh-CN.md)
