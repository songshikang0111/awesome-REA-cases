# Nitro-Native：九款DS宝可梦原生移植，Claude归因与社区反编译须分开

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-21
阶段：进行中

2026年12月21日00:12:31（北京时间），The Gaming Emporium（@TheEmporium83）介绍somefosterkid的Nitro-Native v0.2.8，将大量开发归因Claude Code。目标是把Game Freak的2006—2012年DS宝可梦游戏用C反编译与libntr接到现代主机，而非运行原DS模拟器。九款是钻石、珍珠、白金、心金、魂银、黑、白、黑2、白2；介绍称统一应用支持Windows、Linux、macOS、Android、iOS，提供120fps插帧、最高8倍分辨率、宽屏、独立战斗／移动／文本加速与存档导入导出。插帧不等于改变原游戏速度。

补读固定提交30522ac8的README（2026年12月22日10:47:32，窗口后的补充文档，不是新候选）。项目称黑的34300／35650函数约96%匹配，其余有尚未匹配的工作C；不是九款统一匹配率。文档报告脚本从新游戏到结局覆盖前七款，心金／魂银还走过关都八道馆到白银山Red；这是项目自测，未重跑。宽屏明确只检查过黑／白，不能泛化其余游戏。v0.2.8介绍还称钻石／珍珠尚未在移动真机测试，在线与DSi专属功能不支持，后续文档也不证明这些限制已消失。

社区贡献不能抹掉：黑2／白2使用经修改的pokebw2；白金来自pret的pokeplatinum；心金／魂银与钻石／珍珠建立在pret未完成的项目上，作者补其余C及64位适配。不能把Claude归因升级成模型从零独立恢复九款源码。项目要求自备合法美版卡带ROM，GPL-3.0仅覆盖其自身工作，上游许可另列。原帖补取确认署名；只读文档，未获取ROM、下载发行包、构建、运行或测试任何游戏。REA未提及，按进行中保留。

候选封存563赞、26911浏览、50转发、2回复；传播不证明移植正确性。
AI贡献来自介绍帖归因；96%仅指黑的函数匹配，脚本通关不等于全平台全路径验收。

## 来源

- [The Gaming Emporium转述Nitro-Native v0.2.8及Claude Code归因，2026-12-21 00:12:31北京时间](https://x.com/i/status/2134683373452861800)
- [窗口后补充：固定README、逐游戏来源及测试边界，2026-12-22 10:47:32北京时间](https://github.com/somefosterkid/Nitro-Native/blob/30522ac8b1dd285d1ffc48a4baf33db1f6685e15/README.md)

[English](en/nitro-native-pokemon-ds-claude-nine-ports.md) | [返回目录](../README.zh-CN.md)
