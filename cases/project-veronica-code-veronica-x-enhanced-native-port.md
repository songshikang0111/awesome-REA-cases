# Project Veronica增强PS2原生PC移植：保留社区反编译，加入画面、控制与成就选项

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-07
阶段：进行中

2026年12月7日15:22:17（北京时间）的介绍帖报告Project Veronica为Resident Evil Code: Veronica X提供Windows／Linux原生PC增强版，归属camybiohazard，沿用aikatore增强移植与AshfordFamily的PS2反编译，并明确底层项目使用AI辅助。未说明模型、REA、AI参与比例或哪些反编译由AI完成，不能将既有社区成果全部归给AI。

展开链接指向camybiohazard/Project-Veronica，而非同作者另一个Xbox 360 Project-VeronicaX。补读README固定1cb902e42a1fb2b8bb9b88623059ab13c1d3f436，提交2026-12-06T23:10:17Z，早于本窗口。文档描述游戏与PS2平台代码编译为PC，GS、VU、DMA、声音、光盘、记忆卡与手柄在边界仿真，昂贵路径换原生实现；原生移植不等于完全无仿真。

帖子及文档列逐像素光照、四种照明、可充电手电与屏幕空间阴影、环境遮蔽、Bloom、色彩调整、HDR、FSR 1、SMAA、最高8倍内部分辨率与PCSX2贴图包。游戏逻辑仍原始30FPS，更高显示帧率来自插值，不写成逻辑提速。可选越肩视角、自由瞄准、固定镜头相对移动、重映射、模型与敌人修改；原始固定镜头仍可用。帖子称RetroAchievements仅casual、Normal难度且限制影响玩法的作弊；固定最新提交也以Normal同步为主题，不代表本合集测试成就有效。

需要合法自备PS2美版SLUS-20184镜像，不附游戏数据。文档要求Linux 32位i686和multilib依赖、Windows 10以上及OpenGL 3.3。本合集未下载构建、运行游戏、验证画面／成就或全流程通关；底层AI归属仍是介绍者转述，README的功能是项目声明，不以截图或Star代替验证。

候选封存24赞、559浏览、4转发、0回复；AI参与未分解，功能、兼容与成就未在本合集实测。

## 来源

- [Project Veronica增强版介绍与底层AI声明，2026-12-07 15:22:17北京时间](https://x.com/i/status/2129838892819866088)
- [补充固定README：PS2边界仿真、需求与功能，提交2026-12-06T23:10:17Z，窗口前](https://github.com/camybiohazard/Project-Veronica/blob/1cb902e42a1fb2b8bb9b88623059ab13c1d3f436/README.md)

[English](en/project-veronica-code-veronica-x-enhanced-native-port.md) | [返回目录](../README.zh-CN.md)
