# Go版mongosh替代：mlsx称Gemini辅助重建并加入SQL到MongoDB

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-13
阶段：待验证

2026年12月13日18:34:36（北京时间），mlsx（@01mlsx）称经AI修改后，自己的mongosh替代客户端成为17MB单二进制，毫秒启动，内置SQL引擎支持CTE、子查询、UNNEST、UPSERT，并上线浏览器实时SQL到MongoDB演练场。目标是重建MongoDB交互客户端的核心功能再扩展查询入口，不是声称恢复官方源码。

补读其窗口外12月12日18:35:18主帖：作者因Gemini额度充足用Go做mongosh，称先做到官方核心功能持平，再加SQL查询与增删改，在生产MongoDB验证，支持4.0–8.0。补充来源仅解释AI和语言归属及项目背景，不计新候选；生产验证来自作者，未给版本矩阵、测试、JavaScript shell兼容性或失败项。

补取确认署名，未展开项目或演练场短链、核源码、安装工具或连接数据库。17MB是作者的产物大小，毫秒启动没有计时配置，不能当完整mongosh等价、全版本保证或独立性能比较。REA未说明。

## 来源

- [mlsx的17MB客户端与演练场更新，2026-12-13 18:34:36北京时间](https://x.com/i/status/2132061618339279332)
- [窗口外背景：Go/Gemini与生产测试自述，2026-12-12 18:35:18北京时间](https://x.com/i/status/2131699406768599137)

[English](en/mlsx-ai-mongosh-replacement-sql-mongodb.md) | [返回目录](../README.zh-CN.md)
