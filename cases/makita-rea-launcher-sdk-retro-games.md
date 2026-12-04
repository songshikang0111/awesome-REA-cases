# REA Launcher SDK：旧赛车经验到Agent框架，新增约30作品启动器的二手报告

分类：游戏与游戏保存 · REA
记录日期：2026-12-04
阶段：进行中

2026年11月3日09:30（北京时间），Fabio Makita（@AkitaOnRails）发布REA Launcher SDK，称在为Colin McRae系列、OutRun、Sega Rally、Screamer等做启动器后，把共同部分提炼出来，供编程harness创建新游戏启动器。他说应能完成约90%的工作，是作者预期，不是游戏覆盖率或统一验收成绩。

此前补读akitaonrails/rea-launcher-sdk提交050d3b3ad4b4840efab744fd65b15d17e60787f3的README，提交为11月3日09:54北京时间，晚于原发布但在当时窗口，作为历史补充材料。文档明确由Claude Code、Codex、opencode、Cursor等Agent研究、逆向和写代码，人提供游戏与决策；先研究社区修复，再在研究发现、选项和实机验证处让人审阅。共享部分包括Rust核心、Windows辅助与UI、Linux/Wine脚本、AppImage打包及复用CI。

目标是让玩家自己的旧PC游戏在现代Windows/Linux运行并可配置，不是重建完整游戏或分发资产。项目规则称原游戏目录只读，变化落在私有运行副本，组件固定URL并校验SHA256；行为改变必须逐游戏验证后才能默认启用。README列有headless、Wine和Rust检查命令，不等于本合集已执行；未安装依赖、构建启动器或运行游戏。MIT或Apache-2.0双许可为文档声明，不能外推到游戏与第三方组件。

2026年12月4日22:50:19，日语候选转述开发者报告约30作品的启动器开发实绩。新帖没有逐项清单、测试矩阵、版本与源文章正文，不能当30部游戏统一验收、完整移植或本轮新完成30项。它补充传播中的规模自报，不覆盖旧90%预期与逐游戏检查要求；本合集未复测。

旧候选25赞、1558浏览、2转发；90%是作者估计，未运行测试。
新候选0赞、7浏览、0转发、0回复；约30作品为二手自报，无逐游戏验收。

## 来源

- [Fabio Makita的REA Launcher SDK发布，2026-11-03](https://x.com/i/status/2117429251741741227)
- [补充SDK固定README，提交2026-11-03 09:54北京时间](https://github.com/akitaonrails/rea-launcher-sdk/blob/050d3b3ad4b4840efab744fd65b15d17e60787f3/README.md)
- [约30作品启动器开发实绩的日语转述，2026-12-04 22:50:19北京时间](https://x.com/i/status/2128864481866666043)

[English](en/makita-rea-launcher-sdk-retro-games.md) | [返回目录](../README.zh-CN.md)
