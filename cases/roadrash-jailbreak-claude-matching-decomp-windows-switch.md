# Road Rash: Jailbreak重建：Claude辅助1717游戏函数匹配，Windows与Switch仍是Alpha

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-20
阶段：进行中

2026年12月20日06:59:44（北京时间），The Gaming Emporium介绍toxicUnicorn的Road Rash: Jailbreak反编译v0.5.2 Alpha。目标是将EA Redwood Shores在2000年推出的PlayStation摩托格斗竞速游戏恢复为C，再移植到Windows和可运行自制程序的Nintendo Switch。补取完整帖后，确认末尾明确将AI辅助开发归因Claude，而不再只看到被截短的功能列表。

补读04:23:28（北京时间）提交41cba9b0bbb797a99142217e170b1f2972d3e1ed的README，早于候选但在同一窗口内；它是补充源码文档，不是另一个候选。文档明确感谢Claude Opus5.5作为编码助手，报告EXE的673个游戏函数、F/G/I三个overlay的319、528、197函数，共1717／1717匹配，并称重编译生成原EXE与三个overlay的逐字节一致副本。统计排除crt0与PsyQ库，它们在匹配构建仍用原汇编，移植端另以替代层处理；100%不等于整套原始源码恢复，更不代表所有平台行为都已验证。

移植使用同一C代码及PsyCross、SDL2、OpenGL，Switch图形端用deko3d。项目报告赛车运行60fps、16:9、场景绘距最高4倍、阴影距离10倍、现代手柄和存档等；帖子称v0.5.2完成最后188函数并修复控制与若干崩溃，也承认Windows偶有掉帧与宽屏小问题。README明确尚未玩到结局，Linux／macOS是计划，不能把函数匹配当作通关证明。帖子只称Claude，具体Opus5.5来自项目文档；未说明AI独立完成、工时或人力节省。

需自备合法取得的北美SLUS-01053光盘镜像，其他地区未支持；MIT仅覆盖项目自身代码，不授权原游戏资源。本合集只读帖与固定README，未获取镜像、下载发布二进制、安装依赖、执行构建、匹配对照或游玩，全部结果仍为项目／转述报告。REA未提，按进行中收录。

候选封存16赞、1300浏览、2转发、0回复；1717函数、60fps、4倍和10倍均为项目／转述口径，未独立测试。

## 来源

- [The Gaming Emporium的v0.5.2 Alpha完整介绍，2026-12-20 06:59:44北京时间](https://x.com/i/status/2134423463842419059)
- [补充固定README：Claude Opus5.5、匹配统计与未通关限制，2026-12-20 04:23:28北京时间](https://github.com/toxicUnicorn/roadrash-jailbreak-decomp/blob/41cba9b0bbb797a99142217e170b1f2972d3e1ed/README.md)

[English](en/roadrash-jailbreak-claude-matching-decomp-windows-switch.md) | [返回目录](../README.zh-CN.md)
