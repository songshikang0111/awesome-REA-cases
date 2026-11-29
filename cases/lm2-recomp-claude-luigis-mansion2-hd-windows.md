# LM2 Recomp：Claude Code辅助把路易吉洋馆2 HD静态重编译到Windows

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-11-29
阶段：进行中

2026年11月29日16:25:09（北京时间），The Gaming Emporium（@TheEmporium83）介绍williamlavant7-dev的LM2 Recomp Beta 1.2。目标是Nintendo Switch的2024年《路易吉洋馆2 HD》，利用LAS Recomp经DKCR Recomp传下的重编译器、Switch宿主与图形层，在玩家自己的电脑上从自有ExeFS／RomFS构建Windows原生程序，图形后端为Vulkan。不是恢复原始源码的字节匹配项目，也不是本合集验证的无仿真结论。

补读固定f83a6f791227a0db431603f1654d06174b518408的README，提交于11月29日03:33:07北京时间，早于本轮窗口，作为项目原始归因与功能边界来源。作者明确称几乎全部代码、逆向和文档由Anthropic Claude经Claude Code编写，自己负责指导、测试及审阅。文档报告剧情、单人ScareScraper、存档、HUD和菜单可用，SDL3支持手柄与键盘，有F8录像；帧率菜单为30／60／120／144／240／360fps，分辨率720p到8K。这些是配置选项，不证明任意硬件达到360fps或8K下仍流畅。

候选称Beta 1.2已发布、Beta 1.3引入RomFS Mod；固定文档已列从Beta 1.3开始的Mod路径，不据此认证某一发布包版本。项目仍为Windows beta，在线及本地多人不可用，初次着色器准备可能短暂出现物体弹出；继承的macOS、Linux、Android、iOS代码未测。文档列Windows10／11、AVX2 CPU、Vulkan1.3 GPU、约8GB空间与首次本地构建20至60分钟，时间为项目估计。

本合集只读原帖与README，未下载发布包、游戏文件或依赖，未构建、运行或测试声画和存档。玩法、性能设置和无游戏内容分发均为项目声明，不是独立复现或法律认证；保留in-progress，REA未提。

候选封存23赞、723浏览、3转发、0回复；不是项目验证成绩。
功能与AI归因以具名固定项目文档交叉核对，未验证发布包。

## 来源

- [The Gaming Emporium介绍Beta 1.2与Claude Code归因，2026-11-29 16:25:09北京时间](https://x.com/i/status/2126955612240015447)
- [补充固定项目README，提交2026-11-29 03:33:07北京时间，窗前材料；只读未运行](https://github.com/williamlavant7-dev/LM2-Recomp/blob/f83a6f791227a0db431603f1654d06174b518408/README.md)

[English](en/lm2-recomp-claude-luigis-mansion2-hd-windows.md) | [返回目录](../README.zh-CN.md)
