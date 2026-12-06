<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

[![Featured by Awesome REA](https://raw.githubusercontent.com/reacher-z/Awesome-REA/main/assets/featured-by-awesome-rea-inline.svg)](https://github.com/reacher-z/Awesome-REA)

[English](README.md) | **简体中文**

### 用 AI 读懂软件与硬件。

精选 **AI 辅助逆向的项目、实验与具体想法**：让设备互通，保留旧行为重建应用，保存游戏，也记录失败尝试与作者对旧结论的更正。

# 3396 个案例与项目

**最近案例来源更新：**2026 年 12 月 6 日 11:35 · **最近维护：**2026 年 12 月 6 日 12:12 · 北京时间（UTC+8）；数量统计截至此次维护，来源日期与连续证据截止另行标明。

**每天更新 6 次** · [完整目录](INDEX.md) · [按分类浏览](#分类浏览)

覆盖 [REA](https://github.com/morluto/rea) 与其他 AI 辅助逆向。REA 通过 CLI / MCP，让编程 Agent 调用本地逆向工具。

*据作者与项目报告整理，未经本合集独立复现；证据与项目状态见各案例详情。*

![案例每日累计收录量](assets/case-growth.zh.svg)

## 近期精选

**10 个值得读的案例**：恢复编译器、让二进制库可测试、找回鼠标失灵的侧键，也重建视频特效函数、对照它的验证边界。精选优先看有文档的方法与明确的限制，不以醒目宣称代替证据；日期是来源或作者更新日期，不是收录日期。

1. **[borland-reborn：重建1991年的编译器](cases/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14`介绍与固定文档 — Exhume的Claude Code skills辅助，项目报告**BCC.EXE／CPP.EXE整文件字节一致**。另有改版构建的1836次编译对照、83%覆盖，不代表所有路径或唯一原始源码。本合集未重建。`未独立核验`
2. **[fast-decomp：为Agent造反编译器](cases/fast-decomp-claude-rust-x86-64-decompiler-benchmark.md)** · `2026-11-30`作者介绍与固定文档 — Dimitri Fourny称让**Claude数周构建Rust x86-64反编译器**。项目报告OpenTTD导出**6.4秒对27分钟**，但Ghidra受8GB上限且该项仅一个反编译线程，Godot未完成。伪代码不是可重编译源码；已读方法，未重跑。`分析测试`
3. **[FreeCAD：不点屏幕，先造接口](cases/aoqu-agent-native-freecad-binary-mcp-computer-use.md)** · `2026-11-26`作者更新与固定研究文档 — **DeepSeek／REA把FreeCAD接成MCP**，五任务各设置三次，自报全部检查通过。演示的55倍速度／35倍少Token不含30至85分钟的服务构建，并非通用CAD提速。已读方法，未重跑。`分析测试`
4. **[nvdriver：不只比性能，也对照报告](cases/quixiai-nvdriver-v100-rea-rust-driver-research.md)** · `2026-12-02`发布、`2026-12-05`审阅 — **Eric Hartford将Rust驱动重建归功REA**。v0.2分列离线与单V100检查，未完成账本早于发布。新审阅质疑**同频解码与Ada模拟测试**，本合集未独立核验其日志；升频收益不是纯软件收益，发布与批评均不能代替全功能裁决。本合集未加载。`进行中`
5. **[DC2000磁带：驱动器拒读，也能取出磁通](cases/dmitry-brant-dc2000-claude-flux-recovery.md)** · `2026-11-28`作者文章、`2026-11-29`更新；`2026-12-01`转述 — Dmitry Brant将**ROM分析与陌生磁通解码归功Claude**，用**5美元分析仪**配合磁头扫描。他报告完整恢复自己这批磁带，不是所有损坏带；只测Colorado250。已读文章，未运行脚本或接设备。`未独立核验`
6. **[TMSRecomp：把幻影异闻录带到PC](cases/tokyo-mirage-sessions-ai-pc-port-secondary-report.md)** · `2026-12-03`报道与固定v0.2.0文档 — **Claude Code在人指导下做ARM到C重建**。项目新增Windows RTX与AMD测到第二章的自报，不是完整通关。须自备基础版1.0.0；Linux实验性、Deck未测，Linux没有Windows的DLSS／FSR3路径。本合集未构建。`进行中`
7. **[STITCH Rehost：让三星二进制库能做fuzz](cases/stitch-rehost-samsung-media-libraries-llm-fuzzing.md)** · `2026-12-01`方法文章；`2026-12-03`团队报告 — **Ghidra、GPT-5、指令提升与人工修复**重建JPEG路径，交x86-64 ASan测试。项目报告**4059项输出一致、143个已知崩溃回放**，不是所有输入等价；143函数未触达。4零日尚未披露，文档计数有差异。已读方法，未重跑。`分析测试`
8. **[Tigress二进制：不只检查C能否编译](cases/gpt55-tigress-obfuscated-binaries-reconstruction-benchmark.md)** · `2026-12-03`论文；`2026-12-04`分享 — Schmidt等让**Codex／GPT 5.5配Ghidra或Binary Ninja**重建40个带隐藏后门的程序。项目报告**单层extra-high通过率91.7%**，须过九项普通测试与后门触发，不是全输入等价；Token节省受MCP配置影响。已读论文，未重跑。`分析测试`
9. **[DeathAdder Fix：侧键为什么什么都没发出](cases/aknahin-deathadder-essential-claude-onboard-button-fix.md)** · `2026-12-06`作者报告；`2026-11-19`固定文档 — AK Nahin将**HID诊断与板载按钮配置修复归功Claude**，不用刷固件或常驻映射器。文档只测**DeathAdder Essential 1532:0098**，演示GIF用假鼠标。已读文档，未接硬件测试。`未独立核验`
10. **[After Effects wiggle：函数重建不等于视频裁决](cases/after-effects-wiggle-claude-python-version-validation-question.md)** · `2026-12-05`转述与固定项目更新 — Mick West归因**Claude重建、Codex复查**，项目记录报告**现代AE 78/78对照、旧噪声4576点仿真**；2014应用仍未运行。视频拟合和AI主持的外部复查不等于人工盲核。已读方法，未重跑。`未独立核验`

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
| [游戏与游戏保存](categories/games.md) | **649** |
| [硬件与设备互通](categories/hardware.md) | **872** |
| [应用与客户端](categories/apps.md) | **1386** |
| [算法与功能重建](categories/algorithms.md) | **489** |

[**查看全部案例 →**](INDEX.md) · [贡献案例](CONTRIBUTING.md) · [维护方法](MAINTENANCE.md)

<details>
<summary><strong>更新时间与证据说明</strong></summary>

- **连续已解决材料的证据截止：**2026 年 10 月 15 日 16:00，北京时间。往期未解决来源会使截止时间暂缓，较新的案例仍可收录；这不是每个项目的验证日期。
- 每天检索 6 次，受关键词和分页限制，属于有界覆盖，不代表全网全量，部分链接证据仍待核实。来源日期、证据边界与热度快照见各案例详情。
- 每个案例均提供完整介绍、公开来源及中英文切换。

</details>

## 范围与许可

**非 REA 官方项目。**只整理原创摘要与公开链接，不分发原软件、游戏资产、密钥或私人材料。

原创整理与代码采用 **[MIT](LICENSE)**。链接内容保留各自权利；研究和复现请使用合法取得的目标，并确认相应授权。
