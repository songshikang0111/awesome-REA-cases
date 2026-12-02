<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

[English](README.md) | **简体中文**

### 用 AI 读懂软件与硬件。

精选 **AI 辅助逆向的项目、实验与具体想法**：让设备互通，保留旧行为重建应用，保存游戏，也记录失败尝试与作者对旧结论的更正。

# 3181 个案例与项目

**最近案例来源更新：**2026 年 12 月 2 日 15:58 · **最近维护：**2026 年 12 月 2 日 16:13 · 北京时间（UTC+8）；数量统计截至此次维护，来源日期与连续证据截止另行标明。

**每天更新 6 次** · [完整目录](INDEX.md) · [按分类浏览](#分类浏览)

覆盖 [REA](https://github.com/morluto/rea) 与其他 AI 辅助逆向。REA 通过 CLI / MCP，让编程 Agent 调用本地逆向工具。

*据作者与项目报告整理，未经本合集独立复现；证据与项目状态见各案例详情。*

![案例每日累计收录量](assets/case-growth.zh.svg)

## 近期精选

**10 个值得读的案例**：恢复编译器、重新开放显示屏、读取拒读磁带，也看懂Rust迁移为何反而变慢。具体方法比笼统的成功宣称更值得读；日期是来源或作者更新日期，不是收录日期。

1. **[borland-reborn：重建1991年的编译器](cases/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14`介绍与固定文档 — Exhume的Claude Code skills辅助，项目报告**BCC.EXE／CPP.EXE整文件字节一致**。另有改版构建的1836次编译对照、83%覆盖，不代表所有路径或唯一原始源码。本合集未重建。`未独立核验`
2. **[OpenGlass Go：重新开放裸眼3D屏](cases/openglass-go-kimi-gemini-armbian-firmware.md)** · `2026-11-22`作者串与固定构建文档 — Megabits将**逆向和初期代码归功Kimi，Armbian固件收尾归功Gemini Neon**。公开文档列3D媒体播放、文件传输与STM32控制；真机测试为项目自报，内核bug仍待提交。本合集未构建或刷写。`进行中`
3. **[fast-decomp：为Agent造反编译器](cases/fast-decomp-claude-rust-x86-64-decompiler-benchmark.md)** · `2026-11-30`作者介绍与固定文档 — Dimitri Fourny称让**Claude数周构建Rust x86-64反编译器**。项目报告OpenTTD导出**6.4秒对27分钟**，但Ghidra受8GB上限且该项仅一个反编译线程，Godot未完成。伪代码不是可重编译源码；已读方法，未重跑。`分析测试`
4. **[FreeCAD：不点屏幕，先造接口](cases/aoqu-agent-native-freecad-binary-mcp-computer-use.md)** · `2026-11-26`作者更新与固定研究文档 — **DeepSeek／REA把FreeCAD接成MCP**，五任务各设置三次，自报全部检查通过。演示的55倍速度／35倍少Token不含30至85分钟的服务构建，并非通用CAD提速。已读方法，未重跑。`分析测试`
5. **[nvdriver：重建V100驱动，分清测试层次](cases/quixiai-nvdriver-v100-rea-rust-driver-research.md)** · `2026-12-01`报告与PR更新 — **Eric Hartford将Rust重建归功REA**，PR29合入并自报修复NVLink。Antoine Carossio另称**无GPU云机918测试约40秒通过**，不是驱动真机验证。升频收益不是同频软件收益；硬件范围与clean-room边界仍在。本合集未加载。`进行中`
6. **[DC2000磁带：驱动器拒读，也能取出磁通](cases/dmitry-brant-dc2000-claude-flux-recovery.md)** · `2026-11-28`作者文章、`2026-11-29`更新；`2026-12-01`转述 — Dmitry Brant将**ROM分析与陌生磁通解码归功Claude**，用**5美元分析仪**配合磁头扫描。他报告完整恢复自己这批磁带，不是所有损坏带；只测Colorado250。已读文章，未运行脚本或接设备。`未独立核验`
7. **[OpenFF3 Enhanced：改变最终幻想III的玩法](cases/openff3-enhanced-claude-final-fantasy3-native-port.md)** · `2026-11-30`v1.0.0发布与固定文档 — ausnick2001明确**在Zerratar的OpenFF反编译基础上，由Claude编写调试大量代码**。逐人回合、可调界面和Steam存档导入为项目功能，1.0.0新增血条与弱点提示。须自备游戏；GOG未测、Linux实验性，存档转换可能字段不符。本合集未运行。`未独立核验`
8. **[路易吉洋馆2 HD：自有文件构建Windows版](cases/lm2-recomp-claude-luigis-mansion2-hd-windows.md)** · `2026-11-29`介绍与固定文档 — 开发者披露**几乎全部编程与逆向由Claude Code完成**，人负责指导与审阅。剧情与单人ScareScraper可玩为项目报告；360fps与8K是设置，不是跑分。多人不可用，非Windows平台未测；本合集未构建。`Beta`
9. **[rust-anything：先保行为，再追速度](cases/rust-anything-claude-behavior-capture-rust-migration.md)** · `2026-12-02`转述；`2026-11-30`v5.1.0发行 — **录制旧程序答案，约束Agent编写Rust。**新长文解释批处理收益，也保留Java加速撤回：漏测Unicode差异，更公平对比反而Java快。已核发行；性能与**json-server的514例**未在此重跑。`未独立核验`
10. **[ida-ttd：倒退到写缓冲区的那条指令](cases/ida-ttd-claude-time-travel-debugger-plugin.md)** · `2026-12-02`介绍；`2026-11-30`固定README — HullaBrian明确**以Claude编写插件代码**。把TTD记录带入IDA追踪值、查询API与寻找解包代码，Sogen记录还可分叉。要求**Windows x64／IDA 9.5**；只按维护者自身用途测试，本合集未运行。`未独立核验`

## 经典案例

- **[Universal Modder](cases/universal-modder.md)** — AI 辅助跨游戏 Mod，把 Minecraft 内容放进 GTA V 等游戏。
- **[Firefighter：DOS 二进制到 Rust](cases/firefighter-rust.md)** — 作者报告先恢复 Pascal 逻辑，再转写为 Rust。
- **[Underworld Exhumed](cases/underworld-exhumed-ultima-claude-skills-byte-matching.md)** — Claude技能辅助重建两部DOS游戏，字节一致为项目报告；原生／Web移植另按录制行为检查，本合集未重跑。
- **[《现代战争 2》](cases/mw2-decompilation.md)** — 作者报告多 Agent 重建，**83% 函数字节级匹配**；代码未公开，未独立复现。
- **[Mac 菜单栏控制智能马桶](cases/smart-toilet.md)** — 作者报告研究蓝牙通信，并扩展到其他家居设备。
- **[Apple TV 遥控器接入 Linux](cases/siri-remote-linux.md)** — 蓝牙互通与公开实现，未确认使用 REA。
- **[Plustek 扫描仪与 ThinkPad 相机](cases/schaller-opticfilm-thinkpad-linux.md)** — 用Windows参考行为改善Linux驱动，公开测量仍保留低光与曝光缺陷。
- **[Fireface UCX接Linux](cases/johan-fireface-ucx-linux-rea-claude-driver.md)** — Johan报告REA／Claude研究驱动、终端混音器与**48kHz往返3.5ms**，仅一台第一代设备，本合集未复现。
- **[LG PlxNative](cases/lg-plxnative.md)** — 原生 Plex 客户端；作者报告用户选择时间从 **30 秒降到 3 秒**。

## 分类浏览

| 分类 | 数量 |
| :--- | ---: |
| [游戏与游戏保存](categories/games.md) | **625** |
| [硬件与设备互通](categories/hardware.md) | **826** |
| [应用与客户端](categories/apps.md) | **1312** |
| [算法与功能重建](categories/algorithms.md) | **418** |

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
