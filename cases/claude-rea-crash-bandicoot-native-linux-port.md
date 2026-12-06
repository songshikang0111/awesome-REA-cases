# 初代Crash Bandicoot到Linux：Michal称Claude／REA复用wurlyfox反编译，而非打包PS1模拟器

分类：游戏与游戏保存 · REA
记录日期：2026-12-06
阶段：待验证

2026年12月6日08:59:49（北京时间），Michal the Entropy Enjoyer（@EntropyEnjoy）在同帖列出初代Crash Bandicoot、原版Warcraft 3和Sid Meier's Alpha Centauri，称用Claude Code、REA及Ghidra在几小时内将它们移植到原生Linux。本条只记录初代PS1平台游戏Crash Bandicoot，其他独立目标另列；几小时是整帖概括，不能分摊为每款游戏的实测工时。

作者主动披露使用wurlyfox公开的Crash Bandicoot反编译成果，认为它尚不足以直接做出可玩游戏，Claude仍做了很多补充工作，并向wurlyfox致谢。他否认使用或打包PS1模拟器。可记录的是在已有社区反编译上继续补全Linux运行路径的作者自述，不是AI从零恢复整个游戏，也不是对底层完全无模拟的独立审计。

补取原帖核对署名和正文；帖子附两条视频链接与反编译链接，但本合集未观看视频、读取对应构建、检查依赖或运行游戏。未给提交、资产版本、画面／逻辑对照、通关或兼容性测试；原生与可玩性仍未独立核验。不下载游戏、执行目标或分发资产，保留unverified。

12月6日补按wurlyfox署名查到c1仓库，阅读其当时最新提交ba5d657e76f1ea410ba92a9633c08950a3978d3e的README；该提交原始时间为2026-11-20 02:32:21 UTC，早于本窗口，仅作上游背景。文档自身已称C语言反编译与原生PC移植、代码100%／功能95%、大多可玩，并有Linux构建说明，限32位x86布局、需自备游戏资产。这说明不能把社区原有PC／Linux工作归为本帖AI首次实现；百分比也是上游项目自报。尚未确认候选短链指向c1而非同作者其他项目，亦未知Michal使用版本，故不能据文档直接判他错误，只保留输入版本与贡献差异未核的限制。未构建上游项目。

12月6日候选封存0赞、52浏览、0转发、0回复；两条视频链接不是本合集复现；总耗时不按游戏分配。

## 来源

- [Michal的三游戏移植自述与Crash社区反编译署名，2026-12-06 08:59:49北京时间](https://x.com/i/status/2129380255894847896)
- [补充上游背景：wurlyfox/c1固定README，提交于2026-11-20 02:32:21 UTC，不确认是候选实际输入](https://github.com/wurlyfox/c1/blob/ba5d657e76f1ea410ba92a9633c08950a3978d3e/README.md)

[English](en/claude-rea-crash-bandicoot-native-linux-port.md) | [返回目录](../README.zh-CN.md)
