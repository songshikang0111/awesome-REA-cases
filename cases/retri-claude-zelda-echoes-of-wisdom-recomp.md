# ReTri Beta2：Claude辅助将《塞尔达智慧的再现》静态重编译到原生平台

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-02
阶段：进行中

2026年12月2日22:18:12（北京时间），候选转述peiikai的ReTri v0.2.0 Beta2，把2024年Switch《塞尔达传说：智慧的再现》静态重编译为原生Windows、Linux与Apple Silicon macOS应用，并提供实验性移动版。补读固定36be50c77d08165d8e5584e825abc0a42567b853的README，原提交为12月1日06:08:46北京时间、窗口前；其明确几乎全部代码、工具、逆向与文档由Claude Code编写维护，人负责指导、测试与审阅。REA未说明。

补查发行页确认v0.2.0于12月2日13:26:42北京时间发布，早于候选与本窗口，属于补充项目记录。说明列按用户点击的桌面更新、存档编辑器且先备份、作弊与外观选项、移动速度最高2.5倍、镜像与伤害设置、11语言菜单、可选去景深模糊、2至8倍超采样改进，以及NVIDIA RTX50、AMD RADV与着色器准备的修复。发行存在与文字已核，不代表各项功能已在此运行或硬件问题均解决。

固定文档要求合法自备1.0.0、1.0.1、1.0.2或1.1.0的exefs／romfs，首次在本机重编译；不附游戏文件、资产或字体。Windows/Linux桌面需x86-64 AVX2/FMA与Vulkan1.3，Mac仅Apple Silicon。Android、iOS和ARM桌面为nightly、测试不足；宽屏图形问题与崩溃仍可能出现。30/60fps是设置且游戏速度绑帧率，低于目标会慢动作，不是稳定60fps保证。未下载发行物、构建、执行或重测性能。

候选封存16赞、605浏览、4转发、0回复；读取文档和发行记录，未复现游戏。

## 来源

- [候选：ReTri Beta2功能与Claude归因转述，2026-12-02 22:18:12北京时间](https://x.com/i/status/2128131621807100020)
- [补充固定README，2026-12-01 06:08:46北京时间提交，窗口前](https://github.com/peiikai/ReTri/blob/36be50c77d08165d8e5584e825abc0a42567b853/README.md)
- [补充v0.2.0发行说明，2026-12-02 13:26:42北京时间，窗口前](https://github.com/peiikai/ReTri/releases/tag/v0.2.0)

[English](en/retri-claude-zelda-echoes-of-wisdom-recomp.md) | [返回目录](../README.zh-CN.md)
