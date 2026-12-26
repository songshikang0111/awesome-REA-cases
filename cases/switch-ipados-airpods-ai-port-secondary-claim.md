# Switch运行iPadOS：从AirPods弹窗到bruno的OLED原生移植转述，仍未核验

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-22
阶段：待验证

2026年11月14日20:55:46（北京时间），宥文_Yukwun（@Yukwun_Lam）称国内一位开发者通过AI逆向把iPad OS装到Switch并出现AirPods弹窗。补读旧帖时工具记录一段视频和一张图片，但未解读附件，回复仅有惊讶和赞语。该帖没有开发者姓名、项目名、Switch世代、AI型号、启动链或源码；弹窗不能证明原生系统、完成耳机连接或音频传输，也不能排除远程显示、模拟器、网页与剪辑。

2026年12月22日04:10:02的新候选为同一设备／系统目标补充具名转述：bruno st john据称把iPadOS原生移植到Switch OLED，评论确认裸机而非QEMU；其本来懂裸机开发，重度使用未具名AI编码工具，约两个月达到目前阶段。帖称大部分界面60fps，存储卡读取或重计算仍卡顿，正在稳定性收尾、尚待发布开源。旧匿名开发者与bruno的身份关系未建立，不把此帖冒充旧项目的直接作者更新，也不归并到UniXNU、安卓平板或OPPO Pad mini。

新帖列ARMv8.3到v8.0指令适配、GM20B上的Metal驱动和DAG规划模拟部分TBDR行为、苹果ML框架GPU加速，以及FullMAC上的WPA3、AirDrop与休眠唤醒。又称Joy-Con输入、陀螺仪、扬声器／耳麦、环境光、深睡眠／调频、底座显示与USB可用；卡槽、内置eMMC与红外不支持，系统从microSD运行，独立音频DSP仍有限制。以上为转述的功能清单，没有驱动代码、性能采样或外设测试日志，不作已实现事实。

其还转述iCloud、App Store与受保护流媒体服务可用、部分服务需一次性Apple Silicon Mac配置；开发者曾有账号被封，明确不建议主账号，iMessage／FaceTime未实测。候选给OLED改机硬件、高速卡与48GiB空间需求，较旧iPadOS17称32GB，未来拟AI重构以适配V1／V2，Lite暂不考虑。这些是作者口径的条件与计划，不是安装指导、兼容性保证或完整成本。未取得原作者串、仓库、启动证据或测试，不认证服务访问、原生移植或约两个月工期。REA未知，other-ai只沿用AI辅助归因；本合集未下载系统、运行目标或验证设备，保持unverified。

旧候选快照2赞、172浏览、0转发、3回复；新候选3赞、1744浏览、0转发、3回复。附件与详细功能转述均不等于独立启动测试。

## 来源

- [Yukwun_Lam的Switch／iPadOS／AirPods二手报告，2026-11-14 20:55:46北京时间](https://x.com/i/status/2121587897925300422)
- [bruno st john的Switch OLED／iPadOS与AI辅助开发转述，2026-12-22 04:10:02北京时间](https://x.com/i/status/2135105536307900585)

[English](en/switch-ipados-airpods-ai-port-secondary-claim.md) | [返回目录](../README.zh-CN.md)
