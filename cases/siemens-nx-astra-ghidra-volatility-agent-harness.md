# Siemens NX变Agent工具：作者称Astra用Ghidra与Volatility研究接口，再交Codex求解

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-05
阶段：待验证

2026年12月5日18:25:19（北京时间），xxsaissa回复讨论时称已用AI完成Siemens NX中的繁琐物理求解、仿真与分析。NX是工程设计与仿真软件；作者称先让Astra使用Ghidra、Volatility及其他工具研究NX，构造更适合Agent调用的harness，再让Codex用这套工具配合帖中写作NVDA Warp的组件进行求解。NVDA Warp保留原帖写法，不补成已核验的特定版本或接口。

这里的逆向目标是既有NX应用及其可调用方式，解决Agent不易操作复杂工程软件的问题，不是从零重建NX。补取原帖确认署名、文字与视频附件存在；没有观看或验证视频内容。作者没有提供NX版本、样本模型、具体分析函数、内存记录、harness源码、求解输入输出、物理误差、耗时或对照基准。

报告提供了工具分工和应用场景，不能据此认定分析了整个NX、自动求解正确或实现通用接口。REA未提，状态unverified；本合集未运行NX、分析工具或目标代码，未安装依赖或独立复现。

2026-12-05候选封存0赞、107浏览、0转发、0回复；补取只核署名及文字，不刷新热度或充当仿真验证。

## 来源

- [xxsaissa的Siemens NX研究与Agent harness自述，2026-12-05 18:25:19北京时间](https://x.com/i/status/2129160181997285484)

[English](en/siemens-nx-astra-ghidra-volatility-agent-harness.md) | [返回目录](../README.zh-CN.md)
