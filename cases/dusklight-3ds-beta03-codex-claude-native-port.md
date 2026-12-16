# DuskLight 3DS Beta03：Codex与Claude辅助把黄昏公主带到New 3DS

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-16
阶段：进行中

2026年12月16日10:21:02（北京时间），候选介绍EstebanPdN的DuskLight 3DS Public Beta03：把2006年GameCube《塞尔达传说：黄昏公主》原生移植到New Nintendo 3DS，基于Twilit Realm的Dusklight和zeldaret/tp既有反编译，而非从零自主恢复游戏。目标是适应掌机CPU/GPU和双屏操控。

补读Beta03发布说明，原发布于12月14日04:58:05北京时间、早于本窗口。开发者列同样80房间的Beta02/03对照：平均每房间25.3到28.0fps，中位25.8到28.8，达到30fps的房间13到31，低于20fps的房间11到1，GPU每画面27.5到21.8ms。它们是项目自测房间均值，仍会掉帧，不是全流程最低帧或本合集复测。改动包括按igawa6双屏布局重绘下屏、Link直接提交PICA200、排序索引、纹理进VRAM、提前剔除、远处NPC保留及物品轮冻结修复。

另读a6f8ab0940578e69bac19b8479fc1ac39db24c50的README与AI_DEVELOPMENT，提交12月4日14:23:39北京时间、窗口前。README仍介绍Beta02及其295房间平均25.4fps，不与Beta03的80房间子集混算；保留GX兼容渲染，整体原生渲染迁移未完。作者亲述Codex和Claude Code参与代码研究、硬件可行性判断、日志与内存转储分析、代码修改、测试和文档；路线、最终决定、人工改图与测试仍由作者负责。这是AI辅助已有逆向成果的移植，不证明Agent全自主完成。

发布说明承认大地图22—25fps、黄昏宫殿约18fps和图形问题；候选的60%完成度只是介绍者转述。支持New 3DS、New 3DS XL与New 2DS XL，不支持旧3DS；须自备美版或欧版revision 0 GameCube盘。CC0只覆盖相应项目贡献，依赖保留各自许可，不授权任天堂资产。只读公开文档与发布说明，未下载游戏或安装包、构建、测掌机或复跑80房间。

候选封存20赞、1146浏览、2转发、0回复；80房间对照为发布者自测，不是全游戏覆盖。

## 来源

- [Beta03与AI辅助介绍，2026-12-16 10:21:02北京时间](https://x.com/i/status/2133024571506806913)
- [补充Beta03发布说明，2026-12-14 04:58:05北京时间，窗口前](https://github.com/EstebanPdN/dusklight-3ds/releases/tag/beta-03)
- [补充固定README，2026-12-04 14:23:39北京时间提交，仍描述Beta02](https://github.com/EstebanPdN/dusklight-3ds/blob/a6f8ab0940578e69bac19b8479fc1ac39db24c50/README.md)
- [补充同固定版本的作者AI开发说明，窗口前](https://github.com/EstebanPdN/dusklight-3ds/blob/a6f8ab0940578e69bac19b8479fc1ac39db24c50/AI_DEVELOPMENT.md)

[English](en/dusklight-3ds-beta03-codex-claude-native-port.md) | [返回目录](../README.zh-CN.md)
