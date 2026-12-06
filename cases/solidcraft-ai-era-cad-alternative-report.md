# SolidCraft：公开文档式CAD重建与Claude帽架建模自述，非Fusion反编译证明

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-06
阶段：相关项目

2026年11月1日19:37:51（北京时间），@genZ_Tigers推荐SolidCraft，称它是真正的Fusion360与Solidworks替代品，并感叹AI时代软件可以逆向。候选附视频，但没有逆向过程、作者开发日志或模型会话。这里区分推荐者对AI的联想与项目自身的实现说明，不把它直接写成破解商业CAD的成功案例。

按项目名补查到tangency-labs/solidcraft，并阅读固定提交7b3d84fb33e81922211465bff20842eec051bcbe的README；提交时间11月1日19:42:33北京时间，晚于候选约五分钟、仍在同一窗口，是补充项目背景而非另一候选。文档称它是纯Rust开源参数化3D CAD，草图约束与特征时间线支持改尺寸后重建，同一命令用于桌面、浏览器、无界面CLI和MCP；Claude Code可通过MCP建模或驱动运行中的应用。

README将能力定位为早期、适合简单零件，报告76个公开参考件中75个的体积、面积、质心和包围盒匹配解析值或FreeCAD结果，另一个是跟踪中的bug。这是项目报告而非本合集复测，也不是与Fusion或SolidWorks全部功能等价。文档明确行为按公开文档、通用CAD惯例及用户反馈设计，遵循clean-room贡献规则，独立于商业CAD厂商；未证明提取了商业二进制或借AI恢复其实现。按AI可调用的相关替代项目保留，不猜开发模型、工时或REA使用，未构建或运行CAD。

2026年12月6日10:42:22北京时间，新候选称让Claude连接SolidCraft，为Skaddis洞洞板制作帽架并交给BambuStudio。这给相关项目补上一个具体Agent建模到切片软件的用途；原帖称optimal没有尺寸、承载、材料或优化目标证明，不能当最优设计结论，也未报告实体打印和适配测试。候选把SolidCraft叫作Fusion的clean-room重实现，但不能用用户标签替代此前文档的独立设计说明，或证明反编译了Fusion。未审所附媒体、取得模型文件、建模对话、切片设置或打印结果；Claude是此用例工具，不反推为SolidCraft全部开发代码的模型归因。未操作CAD、切片或打印，状态仍related-project。

11月1日候选快照3赞、35浏览、0转发；75／76为项目参考件报告，不是商业CAD功能覆盖率。
12月6日新候选封存0赞、8浏览、0转发、0回复；帽架模型、切片与实体适配未独立检查。

## 来源

- [genZ_Tigers推荐SolidCraft并联系AI逆向，2026-11-01](https://x.com/i/status/2116857244574990812)
- [补充：SolidCraft固定README，2026-11-01 19:42提交](https://github.com/tangency-labs/solidcraft/blob/7b3d84fb33e81922211465bff20842eec051bcbe/README.md)
- [Claude制作Skaddis帽架并交BambuStudio的用户自述，2026-12-06 10:42:22北京时间](https://x.com/i/status/2129406063242019136)

[English](en/solidcraft-ai-era-cad-alternative-report.md) | [返回目录](../README.zh-CN.md)
