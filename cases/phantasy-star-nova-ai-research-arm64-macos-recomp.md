# 梦幻之星Nova接Apple Silicon：AI辅助研究的Vita静态重编译预览

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-19
阶段：进行中

2026年12月19日06:41:29（北京时间）的候选介绍Myu-Unix的Phantasy Star Nova macOS重编译预览，称12月18日公开，开发中使用AI辅助研究。目标是让SEGA／tri-Ace于2014年推出的PlayStation Vita动作RPG在Apple Silicon Mac原生运行，并为后续Android移植留下可能基础；后者只是作者建议，不是已有Android移植。

补读固定5544e7f729e720042bc3876f848bb82df61204c0 README，仓库快照为12月24日00:47:02北京时间；README最近修改为12月20日03:19:20，均为窗口后材料。文档描述将ARMv7 Thumb-2／ARM及VFP／NEON函数提前提升成C，再由clang编译，系统导入用高层替代实现，SceGxm与GXP着色器转Vulkan／SPIR-V，通过MoltenVK显示，SDL3负责输入、窗口与音频。它报告已启动、到标题并进入游戏，也承认研究代码仍有bug、崩溃和缺项；所有导入已实现是项目覆盖说法，不保证每个路径语义完整。文档列有对Unicorn的差分测试目录，但本合集没有读取结果或运行测试。

可选英文文本承接aggc01及Arks-Layer翻译，着色器转换承接Vita3K；不将这些社区成果归功AI。较晚文档指出过场保留用户副本字幕，从已有民间汉化／翻译副本处理时仍有8行日文、一张被删UI贴图无法恢复。候选的AI参与归因没有模型、提示或工作量清单，不能说AI独立完成所有逆向。

须自备日版PCSG00351基础v1.00与v1.05补丁，没有预编译包，不能分享包含重编译游戏的本地产物。仓库GPL-2.0-or-later、构建程序GPLv3的说明不授权原游戏资产。补读仅确认文档与日期，未取游戏、下载依赖、编译、运行或验证帧率／完整通关，REA未提及。

候选封存16赞、664浏览、3转发、1回复；12月18日预览日期与AI研究归因来自候选，未核独立公告。
较晚README列测试目录不等于取得通过记录；未根据启动或导入覆盖主张宣布全游戏正确。

## 来源

- [候选介绍Myu-Unix的AI辅助Phantasy Star Nova预览，2026-12-19 06:41:29北京时间](https://x.com/i/status/2134056485168513181)
- [补充固定README：静态重编译路线、游戏数据要求与实验状态，README修改于2026-12-20 03:19:20北京时间](https://github.com/Myu-Unix/Myu-Unix-phantasy-star-nova-macOS-arm64/blob/5544e7f729e720042bc3876f848bb82df61204c0/README.md)

[English](en/phantasy-star-nova-ai-research-arm64-macos-recomp.md) | [返回目录](../README.zh-CN.md)
