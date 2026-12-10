<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

[English](README.md) | **简体中文**

### 用 AI 读懂软件与硬件。

精选 **AI 辅助逆向的项目、实验与具体想法**：让设备互通，保留旧行为重建应用，保存游戏，也记录失败尝试与作者对旧结论的更正。

# 3634 个案例与项目

**最近案例来源更新：**2026 年 12 月 10 日 15:36 · **最近维护：**2026 年 12 月 10 日 16:30 · 北京时间（UTC+8）；数量统计截至此次维护，来源日期与连续证据截止另行标明。

**每天更新 6 次** · [完整目录](INDEX.md) · [按分类浏览](#分类浏览)

覆盖 [REA](https://github.com/morluto/rea) 与其他 AI 辅助逆向。REA 通过 CLI / MCP，让编程 Agent 调用本地逆向工具。

*据作者与项目报告整理，未经本合集独立复现；证据与项目状态见各案例详情。*

![案例每日累计收录量](assets/case-growth.zh.svg)

## 近期精选

**10 个值得读的案例**：恢复旧程序、让答案追到字节、让设备继续可用，也替失落游戏换掉 Flash 音频。精选优先看具体对照与明确限制；较新的idea与初步报告仍可在完整目录阅读。日期是来源或作者更新日期，不是收录日期。

1. **[borland-reborn：重建1991年的编译器](cases/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14`介绍与固定文档 — Exhume的Claude Code skills辅助，项目报告**BCC.EXE／CPP.EXE整文件字节一致**。另有改版构建的1836次编译对照、83%覆盖，不代表所有路径或唯一原始源码。本合集未重建。`未独立核验`
2. **[Zword：让Agent的答案追到原始字节](cases/zword-agent-binary-evidence-reverse-engineering-engine.md)** · `2026-12-08`使用者报告；`2026-12-07`固定文档 — **Rust与分页MCP**把函数接回证据。项目报告**1600项回放1203项通过**；使用者称Python3.13六秒导出，也指出**22工具描述占75KB**。导出成功不等于语义正确，版本与配置口径不同；本合集未重跑。`分析测试`
3. **[USB Blaster克隆：追溯CPLD来自哪里](cases/doug-brown-usb-blaster-cpld-fuse-identical-claude.md)** · `2026-12-06`作者文章；`2026-12-07`转述 — Doug Brown让**Claude迭代Quartus设计**，首次差90个熔丝，再由人提供ixo-jtag背景。作者报告**两款克隆各30682熔丝全匹配**，不等于唯一原始源码或GPL判决。已读文章，未重跑对照。`分析测试`
4. **[Oxo Synth2：让Synth1音色继续可用](cases/oxo-synth2-synth1-claude-audio-black-box-recreation.md)** · `2026-12-07`介绍；`2026-12-03`固定文档 — chab将现代插件重建归功**Claude辅助音频测绘，而非反编译**，支持.sy1导入。文档列**4270份参考录音**与跨平台格式，不证明所有音色声音完全一致。MIT代码不含名称与图标授权；已读文档，未运行音频对照。`进行中`
5. **[Lawnbreak：换掉云模块，保留喷灌控制器](cases/rain-bird-claude-local-module-firmware-iphone.md)** · `2026-12-06`作者文章；`2026-12-07`介绍 — Nicholas Page将本地ESP-Me3替代方案归功**Claude、社区先行握手研究与自己的硬件测试**，报告**57条消息吻合并实际开阀**，也记录整流器引脚错误；只测自己的控制器，App仍在审核。已读文章，未复现。`进行中`
6. **[Oblivion Remastered：修引擎，再量实际效果](cases/oblivion-remastered-claude-performance-fix.md)** · `2026-12-06`发布与固定文档；`2026-12-08`转述 — LTSharpe将**性能分析与逆向归功Claude Code**，人决定并逐版试玩。单次4K无帧生成录制报告**平均51→64 FPS、1%低帧18→46**；隐藏运行仍有长帧，可选项可能改变画面。已读文档，未运行。`未独立核验`
7. **[IRIS Engine：恢复Beyond Good & Evil脚本](cases/iris-engine-beyond-good-evil-ai-script-reconstruction.md)** · `2026-12-06`介绍；`2026-12-05`固定文档 — ka87将**后期脚本恢复归功agentic AI**，此前已有多年人工引擎逆向。项目报告64位Windows／Linux运行时，不是AI从零造引擎。**只支持GOG原版**；Beta可能崩溃，尚无手柄或按键重映射。已读文档，未运行游戏。`进行中`
8. **[PPSSPP 2.0：模拟固件，保留人工审核](cases/ppsspp20-claude-reviewed-firmware-emulation-release.md)** · `2026-12-09`官方发布；`2026-12-10`介绍 — Henrik Rydgård称**Claude辅助且生成代码逐行审核**，不是AI独立造模拟器。项目报告**安装PSP固件后运行XMB与PS1游戏**，并修CPU与图形行为；部分工作仍完全人工完成。已读发布文，未运行游戏。`未独立核验`
9. **[NemesIIS：同一缺陷，不同认证前提](cases/nemesiis-codex-daybreak-exchange-sharepoint-analysis.md)** · `2026-12-08`研究者与OpenAI文章；`2026-12-09`转述 — **Codex分析Exchange与SharePoint二进制**，团队再在自有系统验证：测试的Exchange无需登录，SharePoint需编辑站点权限。Codex也辅助测试临时防护。不是完整版本矩阵或本合集复现；详细利用研究仍暂缓公开。`分析测试`
10. **[Bounce Ball：恢复地图与Flash循环点](cases/chris-stanchak-bounce-ball-gemini-web-audio-rebuild.md)** · `2026-12-10`作者串 — Chris Stanchak称用**Antigravity／Gemini 4 Carbon**研究归档JS与sound.swf，重建**1734列地图并将12个MP3迁到Web Audio**，另修帧率bug。浏览器可玩与完美自动通关均为作者报告，不是本合集核验的物理或音频等价。`未独立核验`

## 经典案例

- **[Universal Modder](cases/universal-modder.md)** — AI 辅助跨游戏 Mod，把 Minecraft 内容放进 GTA V；`2026-12-05`工作流介绍补充可复用研究笔记与素材成本，不证明所有游戏都支持。
- **[Firefighter：DOS 二进制到 Rust](cases/firefighter-rust.md)** — 作者报告先恢复 Pascal 逻辑，再转写为 Rust。
- **[Underworld Exhumed](cases/underworld-exhumed-ultima-claude-skills-byte-matching.md)** — Claude技能辅助重建两部DOS游戏，字节一致为项目报告；原生／Web移植另按录制行为检查，本合集未重跑。
- **[《现代战争 2》](cases/mw2-decompilation.md)** — 作者报告多 Agent 重建，**83% 函数字节级匹配**；代码未公开，未独立复现。
- **[Mac 菜单栏控制智能马桶](cases/smart-toilet.md)** — 作者报告研究蓝牙通信，并扩展到其他家居设备。
- **[Apple TV 遥控器接入 Linux](cases/siri-remote-linux.md)** — 蓝牙互通与公开实现，未确认使用 REA。
- **[OpenGlass Go](cases/openglass-go-kimi-gemini-armbian-firmware.md)** — Megabits将裸眼3D屏的逆向归功Kimi，Armbian固件归功Gemini Neon；真机结果仍为项目自报。
- **[Fireface UCX接Linux](cases/johan-fireface-ucx-linux-rea-claude-driver.md)** — Johan报告REA／Claude研究驱动、终端混音器与**48kHz往返3.5ms**，仅一台第一代设备，本合集未复现。
- **[LG PlxNative](cases/lg-plxnative.md)** — 原生 Plex 客户端；作者报告用户选择时间从 **30 秒降到 3 秒**。

## 分类浏览

| 分类 | 数量 |
| :--- | ---: |
| [游戏与游戏保存](categories/games.md) | **682** |
| [硬件与设备互通](categories/hardware.md) | **925** |
| [应用与客户端](categories/apps.md) | **1463** |
| [算法与功能重建](categories/algorithms.md) | **564** |

[**查看全部案例 →**](INDEX.md) · [贡献案例](CONTRIBUTING.md) · [维护方法](MAINTENANCE.md)

<details>
<summary><strong>更新时间与证据说明</strong></summary>

- **连续已解决材料的证据截止：**2026 年 10 月 15 日 16:00，北京时间。往期未解决来源会使截止时间暂缓，较新的案例仍可收录；这不是每个项目的验证日期。
- 每天检索 6 次，受关键词和分页限制，属于有界覆盖，不代表全网全量，部分链接证据仍待核实。新报告不代表往期待补证材料已解决，也不推进上述截止；来源日期与热度快照见各案例详情。
- 每个案例均提供完整介绍、公开来源及中英文切换。

</details>

## 范围与许可

**非 REA 官方项目。**只整理原创摘要与公开链接，不分发原软件、游戏资产、密钥或私人材料。

原创整理与代码采用 **[MIT](LICENSE)**。链接内容保留各自权利；研究和复现请使用合法取得的目标，并确认相应授权。
