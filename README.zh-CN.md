<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

[![Featured by Awesome REA](https://raw.githubusercontent.com/reacher-z/Awesome-REA/main/assets/featured-by-awesome-rea-inline.svg)](https://github.com/reacher-z/Awesome-REA)

[English](README.md) | **简体中文**

### 用 AI 读懂软件与硬件。

精选 **AI 辅助逆向的项目、实验与具体想法**：让设备互通，保留旧行为重建应用，保存游戏，也记录失败尝试与作者对旧结论的更正。

# 3739 个案例与项目

**最近案例来源更新：**2026 年 12 月 12 日 19:58 · **最近维护：**2026 年 12 月 12 日 20:14 · 北京时间（UTC+8）；数量统计截至此次维护，来源日期与连续证据截止另行标明。

**每天更新 6 次** · [完整目录](INDEX.md) · [按分类浏览](#分类浏览)

覆盖 [REA](https://github.com/morluto/rea) 与其他 AI 辅助逆向。REA 通过 CLI / MCP，让编程 Agent 调用本地逆向工具。

*据作者与项目报告整理，未经本合集独立复现；证据与项目状态见各案例详情。*

![案例每日累计收录量](assets/case-growth.zh.svg)

## 近期精选

**10 个值得读的案例**：重建旧编译器、让答案追到字节、让设备继续可用，也在沙箱里研究验证器。具体目标与可核对证据比宣传热度更重要；作者报告的输出不等于本合集实际运行。日期是来源或作者更新日期，不是收录日期。

1. **[borland-reborn：重建1991年的编译器](cases/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14`介绍与固定文档 — Exhume的Claude Code skills辅助，项目报告**BCC.EXE／CPP.EXE整文件字节一致**。另有改版构建的1836次编译对照、83%覆盖，不代表所有路径或唯一原始源码。本合集未重建。`未独立核验`
2. **[Zword：让Agent的答案追到原始字节](cases/zword-agent-binary-evidence-reverse-engineering-engine.md)** · `2026-12-12`报告 — **Rust与分页MCP**把函数接回证据。用户称**2.1万函数7.80秒、59.29MiB**，但未提供二进制名或语义对照；另有0.2.1转述提醒升级后旧sweep需重新prepare。导出成功与速度不等于恢复代码正确，本合集未重跑。`分析测试`
3. **[USB Blaster克隆：追溯CPLD来自哪里](cases/doug-brown-usb-blaster-cpld-fuse-identical-claude.md)** · `2026-12-06`作者文章；`2026-12-07`转述 — Doug Brown让**Claude迭代Quartus设计**，首次差90个熔丝，再由人提供ixo-jtag背景。作者报告**两款克隆各30682熔丝全匹配**，不等于唯一原始源码或GPL判决。已读文章，未重跑对照。`分析测试`
4. **[Oxo Synth2：让Synth1音色继续可用](cases/oxo-synth2-synth1-claude-audio-black-box-recreation.md)** · `2026-12-07`介绍；`2026-12-03`固定文档 — chab将现代插件重建归功**Claude辅助音频测绘，而非反编译**，支持.sy1导入。文档列**4270份参考录音**与跨平台格式，不证明所有音色声音完全一致。MIT代码不含名称与图标授权；已读文档，未运行音频对照。`进行中`
5. **[Lawnbreak：换掉云模块，保留喷灌控制器](cases/rain-bird-claude-local-module-firmware-iphone.md)** · `2026-12-06`作者文章；`2026-12-07`介绍 — Nicholas Page将本地ESP-Me3替代方案归功**Claude、社区先行握手研究与自己的硬件测试**，报告**57条消息吻合并实际开阀**，也记录整流器引脚错误；只测自己的控制器，App仍在审核。已读文章，未复现。`进行中`
6. **[Oblivion Remastered：修引擎，再量实际效果](cases/oblivion-remastered-claude-performance-fix.md)** · `2026-12-06`发布与固定文档；`2026-12-08`转述 — LTSharpe将**性能分析与逆向归功Claude Code**，人决定并逐版试玩。单次4K无帧生成录制报告**平均51→64 FPS、1%低帧18→46**；隐藏运行仍有长帧，可选项可能改变画面。已读文档，未运行。`未独立核验`
7. **[HybridLink：替换封闭的调试器固件](cases/stm32world-hybridlink-claude-usb-stlink-firmware.md)** · `2026-12-10`转述与固定文档 — 转述称STM32World用**Claude Code与USB抓包**四小时做出ST-Link兼容初版，不是全部后续功能工时。文档记录**CubeIDE调试与运行时切换CMSIS-DAP**，也警告测试不足、刷写失败可能需SWD恢复，尚未随量产探针出货。已读文档，未测硬件。`进行中`
8. **[Aegis：研究APK，也隔离研究工具](cases/aegis-totp.md)** · `2026-12-12`作者报告 — Jegan实验室称用**Muse与bubblewrap**拆验证器，**Apktool 15.4秒、JADX 76.1秒与3075个Java文件**。隔离检查是验收要求，尚无日志；没有INTERNET权限不等于完整安全审计。与早期REA的TOTP对照是两次工作，本合集均未重跑。`分析测试`
9. **[NemesIIS：同一缺陷，不同认证前提](cases/nemesiis-codex-daybreak-exchange-sharepoint-analysis.md)** · `2026-12-08`研究者与OpenAI文章；`2026-12-09`转述 — **Codex分析Exchange与SharePoint二进制**，团队再在自有系统验证：测试的Exchange无需登录，SharePoint需编辑站点权限。Codex也辅助测试临时防护。不是完整版本矩阵或本合集复现；详细利用研究仍暂缓公开。`分析测试`
10. **[Stratos：把土星Sega Rally带到Windows](cases/stratos-sega-rally-saturn-claude-native-port.md)** · `2026-12-12`转述与固定文档 — danisandoval归功**Claude、Ghidra与人工逐函数移植SH-2逻辑到C++**，逐帧／内存对照为项目报告。**60Hz游戏逻辑不是插帧**；音效为近似，部分转换差一个场，需自有美版光盘镜像。已读文档，未试玩。`未独立核验`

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
| [游戏与游戏保存](categories/games.md) | **696** |
| [硬件与设备互通](categories/hardware.md) | **956** |
| [应用与客户端](categories/apps.md) | **1495** |
| [算法与功能重建](categories/algorithms.md) | **592** |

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
