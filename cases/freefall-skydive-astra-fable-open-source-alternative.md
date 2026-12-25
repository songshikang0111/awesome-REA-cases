# Freefall：Walid以Skydive研究自身，Astra与Fable做语音控屏替代版

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-20
阶段：进行中

2026年12月20日21:35:44（北京时间），Skyron（@Skyr0n15cn）回复读者，承认逆向涉及架构而非Skydive全部核心，称自己最新测评发现问题很多，价值在于可接Claude、DeepSeek等模型。补读作者串确认它承接其12月19日21:17:09曾称Freefall完整克隆的宣传；该前一日帖子仅用于归属与纠偏背景，不作本窗口新候选。纠偏来自同一介绍者，不是Walid承认或本合集性能结论。未观看测评、取得任务脚本、版本、模型参数或错误日志，不能把“漏洞很多”认定为已证安全漏洞。

2026年12月15日13:26:34的yishan（@tspy）与15:46:09的傅盛（@FuSheng_0306）转述Freefall。旧补取定位Walid（@WalidBou07）同日08:39:22原帖：用Skydive研究自身，30分钟后有替代版，归因Astra6.3与Fable5.2。原帖早于当时窗口，为定位补证；REA只见评论，作者调用未确认。

已读固定dc2e9f454c8125ddbcc7c9828c68d53159d7dcc0完整README，提交同日10:43:48北京时间、窗口前。项目为macOS14+ Swift菜单栏和Python brain，变化捕屏、语音部分转写、规划器分行命令、快速模型判断，各行经安全门，不是恢复私有模型。CLI默认dry-run，应用有Dry-run／Background／Drive；后台依赖Accessibility与应用支持。文档自报FixtureApp后台搜索、结果回读、前台不变测试，未在此复测。

Live约1fps仍预览，OpenAI Realtime未接真实API测试，Qwen实时实验且未测；任意模型不保证全部组合。五项判断736ms与Responses首字2619ms口径不同、只一次，不是通用性能结论。双Esc急停和发送／删除／购买确认为设计，不是安全认证。固定版无Windows／Linux，签名公证下载为路线图；独立Windows fork不代表主项目支持。30分钟不含后续版本、文档及全部测试。

同日21:00:03的评论称所选显示器全部窗口默认送模型、敏感动作确认可关闭，建议单应用隐私模式或本地模型；约1500星只是该帖快照。此二手解读不证明所有版本默认相同、遮罩无泄漏或本地模型绝不联网，开源不等于离线。

12月16日09:54:16的新评论进一步区分：普通模式仍采用ASR与视频抽帧，Live模式依赖Gemini、OpenAI、Qwen的实时端到端模型。它质疑把桌面控制工具重做称为完全逆向Skydive的叙述，并认为控制质量尚有差距。模式区分与先前固定文档的预览边界相符，但质量比较没有同场景计时或准确率，仍归评论者，不作为性能判决。重建交互壳不等于恢复私有模型或达到原厂延迟；没有用新评论刷新旧版本平台支持。

12月16日14:45:00候选另介绍印度开发者的Open-Skydive，称Astra逆向、免费无限用且本地不发数据。补读Anil-matcha/open-skydive的README与LICENSE，固定于e6b7af6dabd70ba81b14d096725f147a3d99dc8f，提交12月16日02:17:38北京时间、窗口前，用于身份与功能边界核对。许可证明确保留Freefall contributors原作版权，因此作为Freefall衍生入口追加，不把它算成第二次独立逆向。Astra参与是介绍者归因，文档未证明其自主恢复Skydive。

该衍生版README列macOS14+ Apple silicon安装，尚未公证；SwiftUI应用与Python brain使用变化门控截图、分行命令和安全门，支持Dry-run／Background／Drive／Guide及MCP。可接API、本地兼容服务器，或经Codex／Claude Code CLI用已有订阅；不需API key不等于没有额度或成本。README明确帧会发往用户选择的模型提供方，故本地不发数据宣传不成立。文档自称不发遥测、不读密码字段、敏感操作确认与双Esc急停，未实测安全。目录列Windows／Linux Rust客户端，不据此改变Freefall固定版平台支持，也不证明跨平台已可用。

12月16日18:19:00的新候选是另一位使用者的实际安装报告，短链接确认仍为walidboulanouar/freefall。该用户称接Gemini后模型会去X寻找对应AI，但操作不流畅、频繁中断，常未完成任务，结果也偏离原意。候选说有实测视频，本轮未观看；没有Freefall提交、Gemini具体型号、操作模式、任务脚本或同场景原版计时。这是有用的第三方负面使用自述，不是本合集复现、所有模型组合的性能结论或单一根因证明。

12月16日20:20:18候选介绍v0.2.0的Windows原生预览MSI与指南；21:34:04另帖称Windows／Linux预览。为区分主项目与独立Windows fork，补读主仓官方v0.2.0发布说明及资产列表：发布于12月16日06:21:41北京时间，早于本轮，仅补版本证据。确有Freefall-windows-x64.msi、Freefall-linux-x86_64.AppImage与macOS包，未下载或运行。官方称Windows未签名且为预览，两平台虽有CI构建测试仍需真实机器测试；屏幕绘画暂仅macOS。Mac未签名／公证，自动更新待发布签名Key才启用。

发布说明列Guide只指点不点击、Mac本地按键语音转写、单App隐私、敏感操作确认及双Esc停止，均为设计主张而非本合集安全测试。Live仍为预览、真实模型结果仍在测量。安装包存在不等于追平Skydive，旧固定README无Windows／Linux也不代表后续版本都不支持；旧Gemini报告没有提交，不能据新版推断问题已修复。只读公开帖子、README、许可证与发布说明，未测试新默认、构建、授权桌面或运行模型。

12月17日18:04:48的新候选转述一位V2EX使用者接DeepSeek4.1flash后连基本页面点击也未完成，用户猜测找不到点击位置。转述同时说明用户未体验原版Skydive，不能做直接对照；评论中的专用模型、全双工成本与服务端重要性均是推测。未取得V2EX原文、截图、日志、模型设置或Freefall版本，不确认根因，也不把这次失败外推所有模型和模式。保留它作为较弱的二手负面使用证据，与此前Gemini报告分开，不声称独立复现。

12月20日21:35候选封存0赞、24浏览、0转发、0回复；介绍者纠偏，不是开发者或本合集实测。
12月16日20:20候选1赞、481浏览、0转发、2回复；21:34候选9赞、399浏览、0转发、4回复；只读资产元数据，不以下载量验证功能。
两候选快照1赞／154浏览、4赞／677浏览；12月15日较晚补取原帖4718赞、491265浏览、387转发、301回复，不替换候选或证明功能。
12月16日14:45候选0赞、19浏览、0转发、0回复；Open-Skydive是许可证确认的Freefall衍生，不累计为新逆向案例。
12月16日18:19候选0赞、103浏览、0转发、1回复；安装试用为第三方自述，视频未观看。
12月17日18:04候选封存1赞、111浏览、0转发、1回复；DeepSeek4.1flash点击失败为二手转述，V2EX原文未取得。

## 来源

- [Skyron对Freefall完整克隆说法的纠偏，2026-12-20 21:35:44北京时间](https://x.com/i/status/2134643916930683206)
- [补充Skyron早前宣传，2026-12-19 21:17:09北京时间，窗口前，仅作作者串背景](https://x.com/i/status/2134276854798590448)
- [v0.2.0 Windows MSI与指南介绍，2026-12-16 20:20:18北京时间](https://x.com/i/status/2133175381415035223)
- [Windows／Linux预览转述，2026-12-16 21:34:04北京时间](https://x.com/i/status/2133193949246558405)
- [补充官方v0.2.0发布说明与资产，发布2026-12-16 06:21:41北京时间，窗口前](https://github.com/walidboulanouar/freefall/releases/tag/v0.2.0)
- [yishan转述，2026-12-15 13:26:34北京时间](https://x.com/i/status/2132708876751630537)
- [傅盛重复30分钟说法，2026-12-15 15:46:09北京时间](https://x.com/i/status/2132744002000838733)
- [补充Walid原帖，2026-12-15 08:39:22北京时间，窗口前](https://x.com/WalidBou07/status/2132636600739778992)
- [补充固定README，提交2026-12-15 10:43:48北京时间，窗口前](https://github.com/walidboulanouar/freefall/blob/dc2e9f454c8125ddbcc7c9828c68d53159d7dcc0/README.md)
- [全屏外发、隐私模式和确认设置的评论，2026-12-15 21:00:03北京时间](https://x.com/i/status/2132822998570914076)
- [普通ASR/抽帧与Live端到端模型的区别评论，2026-12-16 09:54:16北京时间](https://x.com/i/status/2133017838541791617)
- [Open-Skydive宣传与Astra归因，2026-12-16 14:45:00北京时间](https://x.com/i/status/2133091001652990421)
- [补充衍生版固定README，提交2026-12-16 02:17:38北京时间，窗口前](https://github.com/Anil-matcha/open-skydive/blob/e6b7af6dabd70ba81b14d096725f147a3d99dc8f/README.md)
- [补充同固定版LICENSE，确认Freefall原作版权，窗口前](https://github.com/Anil-matcha/open-skydive/blob/e6b7af6dabd70ba81b14d096725f147a3d99dc8f/LICENSE)
- [Gemini接入的安装试用负面自述，2026-12-16 18:19:00北京时间](https://x.com/i/status/2133144856092606490)
- [DeepSeek4.1flash基本点击失败的V2EX体验转述，2026-12-17 18:04:48北京时间](https://x.com/i/status/2133503670063120406)

[English](en/freefall-skydive-astra-fable-open-source-alternative.md) | [返回目录](../README.zh-CN.md)
