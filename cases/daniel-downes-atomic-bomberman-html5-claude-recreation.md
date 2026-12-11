# Atomic Bomberman进浏览器：Daniel Downes的反编译参考重建与Opus归因

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-12
阶段：待验证

2026年12月12日02:49:54（北京时间）的候选介绍Daniel Downes非官方重建Interplay／Hudson Soft于1997年推出的Atomic Bomberman。它不是oerg866的Mega Bomberman／Bomberman 94移植：本条目标是把Atomic Bomberman带到现代浏览器，以反编译原始可执行程序为逻辑参考写新代码，并保留原图像、音乐、声音与玩法。帖子称开发者确认使用Claude Opus 5.5重建和改进；找到的danieldownes/AtomicBomberman仓库简介也写recreated and tuned with Opus 5.5，但未提供对话、AI分工或逐项代码归因。

补读项目README，固定在375550b6342b3cdf1f656c84f93c7e8c24d344fe（2026年12月1日19:59:39北京时间提交，窗口前背景）。文档称这是重新实现与迭代而非模拟器，依据原CD的素材、关卡、参数表及反编译逻辑；目录说明列decompiled中的BM95.EXE伪C和素材转换工具，未逐文件审查。文档列浏览器大厅、WebRTC点对点最多五台电脑／十名玩家，原版隐藏单人战役、约1050段未用录音、分级语音预设、未用待机动画、8-bit Classic与Bedrock新竞技场、淘汰后投弹的Bad Bomber模式和更强电脑对手，以及原CD开场影片。

README称可本地打开web/index.html，无需本地服务器，初次约4MB下载、每局声音约4MB；联机需要相同提交版本，开发副本例外。无需本地服务器不等于所有网络条件都不需要中继，仓库另列可选Cloudflare relay。上述是文档功能与限制，不是本合集实际玩过、确认十人同步或逐帧玩法保持。

原CD镜像和提取文件据文档不随仓库提供，重建需自己的CD；原游戏内容权利仍属权利人。未下载资产、运行游戏、安装依赖或核查原作授权；只阅读候选与固定README。保留unverified状态，未取得游戏逻辑对照、回归测试或原始模型工作记录，不把项目存在等同于独立复现或字节一致。REA未说明。

2026-12-12候选封存1赞、198浏览、0转发、0回复；不是联机玩家数或独立测试量。

## 来源

- [候选转述：Daniel Downes的Atomic Bomberman HTML5版与Claude Opus 5.5归因，2026-12-12 02:49:54北京时间](https://x.com/i/status/2131461490058174505)
- [窗口前项目README：2026-12-01 19:59:39北京时间固定提交，功能、联机限制与素材权利](https://github.com/danieldownes/AtomicBomberman/blob/375550b6342b3cdf1f656c84f93c7e8c24d344fe/README.md)
- [公开仓库：简介称recreated and tuned with Opus 5.5；不作为运行验证](https://github.com/danieldownes/AtomicBomberman)

[English](en/daniel-downes-atomic-bomberman-html5-claude-recreation.md) | [返回目录](../README.zh-CN.md)
