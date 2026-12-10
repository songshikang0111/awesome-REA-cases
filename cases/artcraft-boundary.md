# ArtCraft：不要把从零开发写成逆向 Adobe

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-10
阶段：相关项目

ArtCraft官网描述用Rust从零编写创作软件，多款仍早期测试或开发，不能把传播帖当“已完整逆向Adobe”。WordCraft、GridCraft、DeckCraft分别重建Word式文字处理、Excel式表格和PowerPoint式幻灯片，提供相应Office格式与MCP，README仍标alpha。10月12日PhotoCraft材料称PSD基于Adobe公开规范，UI、CLI、JSON、MCP共用500多命令，309个psd-tools样本中307个打开再保存后渲染一致，不是所有文件字节相同；不构成专业日用Photoshop替代或Adobe反编译证明。

10月13日04:00–08:00窗口用户试用PhotoCraft，指出面板不能浮动、色彩管理不透明、保存缺少压缩等选项、PSD打开慢、图像焦点／蒙版读数及文字控制问题，认为不适合专业工作。这是单次体验，不是官方承认或本合集复现。10月14日第三方称PhotoCraft使用REA类流程，身份未确认，不算作者确认。10月15日转述又提公开格式规范、观察按钮、像素渲染比较及自制编解码器；20:48用户称Ubuntu上13个应用都能启动，并转述维护者在HN称团队不反编译、禁Ghidra、按公开信息与行为重建。启动不等于完整可用，HN原话、像素验证与编解码范围没有补查，不保证法律合规或全部套件兼容。

2026年11月3日23:44:34（北京时间）的候选称试用Filmcraft，感觉与Adobe Premiere相同，并把整个ArtCraft说成Claude逆向所有Office和Adobe产品的成果。只将Filmcraft体验作为既有套件的新使用反馈；帖子没有版本、工程、编解码、效果或导出比较，“identical”是用户印象，不是功能等价或全部产品已被反编译的证据。没有独立研究方法、源码或新测试，仍保留从零重建／early-alpha边界，不另造整套逆向成功项目。未安装软件、运行用户工程或验证所有操作系统。

11月18日08:27:33，候选转述Brandon Thomas在AI Engineer CODE Summit 2026的“Let's Open Source the World”演讲。其路线是给模型照片编辑器的基本形状，再用大提示分离界面与功能、要求MCP和命令行接口；称约24小时得到熟悉、像样的Photoshop近似，启动约快10倍，但立即承认尚无100%对等。这是讲者经转述的开发和性能说法，没有计时、版本、设备或功能验收，不是独立复现。

转述还列进行中的InDesign、Premiere、Office核心、Figma式协作与CAD方向，并称讲者认为PDFCraft已可用；这些不证明套件全面替代。作为同一套件生产流程的背景，帖子介绍内部Autocraft接issue、分类、Agent实现与决定反馈评估/训练；讲者说即将开源，转述者说今天可见仓库，两种时间状态不能混成峰会正式发布。人负责后端数据结构和接口、桌面应用更多交Agent，CI承压而自建也仅为演讲转述。本合集未观看演讲、读取所链Autocraft仓库或验证这些发布与能力。

12月10日23:19:30（北京时间），@Kuifjesdream称安装PhotoCraft和FilmCraft后免费可用、每周更新，并将它们归为AI逆向软件；这是用户体验而非开发者确认。补读PhotoCraft固定README（1e4efdde8cf13feac2ef81a7a303feaead228358，12月6日18:28:47北京时间）和FilmCraft固定README（22521ab4e01768cc5ccb681430754f53c904be3f，12月9日10:25:04北京时间），均早于本窗，只作背景补证。

PhotoCraft文档称纯Rust从公开规范和观察行为重建图层、遮罩、调整、文字、矢量和笔刷，UI／CLI／JSON／MCP共用引擎，仍early alpha。自报psd-tools语料307/309、混合语料169/170重新保存后保持渲染；应用会重写资源、图层和composite，并非文件字节一致。只有独立craft-psd库对可解析语料声称字节往返一致；116/116形状图层像素匹配也不证明任意PSD或全部Photoshop行为等价。

FilmCraft是纯Rust非线性剪辑、调色、音频、字幕和导出项目，也有共用UI／CLI／JSON／MCP引擎，仍alpha。文档标2026年10月10日重测的86%功能广度与56%实际工作成熟度是项目估计，不是本窗跑分或独立成功率。尚不能打开原生.prproj，须经FCP7 XML／AAF／OTIO；不支持VST3、Audio Units、OpenFX宿主，且列出大素材性能、部分CPU处理、硬件编码与相机素材测试不足，Windows／Linux测试少于macOS。

MIT／Apache-2.0不授权Adobe软件或资产，Agent可操作不证明AI独立开发。未安装、导入工程、重跑PSD／像素或编码测试；保留既有ArtCraft ID、related-project及早期边界，新用户好评不覆盖旧负面体验。

Office 补充发帖：2026-10-12T14:33:01+08:00（北京时间）
Office 补充帖热度快照（2026-10-12）：0 赞｜19 浏览｜0 转发
PhotoCraft 补充发帖：2026-10-12T16:08:50+08:00（北京时间）
PhotoCraft 补充帖热度快照（2026-10-12）：2 赞｜69 浏览｜0 转发
补充发帖：2026-10-13T05:58:20+08:00（北京时间）
补充证据：第三方具体使用反馈；未独立运行软件。
10月15日20:48新使用报告：发帖者称将官网13个应用装在Ubuntu，均可打开；这只是启动体验，不代表完整功能可用。他还转述维护者在Hacker News说不反编译二进制、团队禁止Ghidra，以公开信息和观察行为做clean-room重建。本合集未补查该HN原话，因此标明转述，不把启动、方法或法律边界升级为独立验收。
2026-10-14：第三方帖子称 PhotoCraft 使用 REA 类逆向工作流；发帖者身份未确认，非项目作者确认，未独立核验。
10月15日16:00–20:00窗口补充：新传播帖将公开PSD/Office规范、观察按钮行为、与Photoshop渲染逐像素比较列为重建路线，并声称自行实现视频编解码器。公开规范与从零实现不等于反编译Adobe；像素验证和编解码范围仍为该帖转述，不将其扩大为全部套件兼容、法律保证或本合集测试。其星数宣传不作为新热度快照。
11月3日Filmcraft候选快照0赞、16浏览、0转发；“像Premiere”仅为用户体验，没有功能对照。
11月18日演讲转述封存1赞、619浏览、1转发、12回复；24小时、约10倍和PDFCraft可用均为转述，未核原演讲或产物。
2026-12-10候选封存1赞、33浏览、0转发、0回复。307/309、169/170、116/116与86%／56%为不同项目自测或估计，不混加；未重跑。

## 来源

- [原始记录](https://x.com/iamdavidhill/status/2107248003543384170)
- [官网状态](https://getartcraft.com/apps)
- [本周期 WordCraft 介绍](https://x.com/realfxw/status/2109465865221550341)
- [WordCraft 项目与阶段说明](https://github.com/storytold/wordcraft)
- [本周期 Office 重建介绍](https://x.com/OLD9Gaming/status/2109532775170859138)
- [GridCraft 项目与阶段](https://github.com/storytold/gridcraft)
- [DeckCraft 项目与阶段](https://github.com/storytold/deckcraft)
- [本周期 PhotoCraft 文件互通与 Agent 控制介绍](https://x.com/i/status/2109556887645479114)
- [PhotoCraft 项目测试口径与 early alpha 边界](https://github.com/storytold/photocraft)
- [本窗口 PhotoCraft 第三方使用体验](https://x.com/i/status/2109765636750532915)
- [第三方帖子：称 PhotoCraft 使用 REA 工作流（发帖者身份未确认，非项目作者确认）](https://x.com/i/status/2110249246138245143)
- [10月15日本窗口的格式规范与验证流程转述](https://x.com/i/status/2110655957436965228)
- [10月15日20:48：Ubuntu安装体验与非反编译边界转述](https://x.com/i/status/2110714534591713611)
- [11月3日Filmcraft第三方体验与套件宣传，未验证等价](https://x.com/i/status/2117644109037085025)
- [ArtCraft峰会演讲转述：24小时近似、非完整替代与生产流程，2026-11-18 08:27:33北京时间](https://x.com/i/status/2122849152648528045)
- [Kuifjesdream的PhotoCraft与FilmCraft安装反馈，2026-12-10 23:19:30北京时间](https://x.com/i/status/2131046151906283672)
- [补充PhotoCraft固定README：PSD渲染与字节往返的区别，提交2026-12-06，早于窗口](https://github.com/storytold/photocraft/blob/1e4efdde8cf13feac2ef81a7a303feaead228358/README.md)
- [补充FilmCraft固定README：alpha、prproj及插件限制，提交2026-12-09，早于窗口](https://github.com/storytold/filmcraft/blob/22521ab4e01768cc5ccb681430754f53c904be3f/README.md)

[English](en/artcraft-boundary.md) | [返回目录](../README.zh-CN.md)
