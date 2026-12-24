<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

[English](README.md) | **简体中文**

### 用 AI 读懂软件与硬件。

精选 **AI 辅助逆向的项目、实验与具体想法**：让设备互通，保留旧行为重建应用，保存游戏，也记录失败尝试与作者对旧结论的更正。

# 4084 个案例与项目

**最近有明确日期的案例来源更新：**2026 年 12 月 19 日 15:46（补充项目文档）· **最近维护：**2026 年 12 月 24 日 08:32 · 北京时间（UTC+8）；数量统计截至此次维护，查阅无日期产品页不刷新其来源日期，也不推进连续证据截止。

**每天更新 6 次** · [完整目录](INDEX.md) · [按分类浏览](#分类浏览)

覆盖 [REA](https://github.com/morluto/rea) 与其他 AI 辅助逆向。REA 通过 CLI / MCP，让编程 Agent 调用本地逆向工具。

*据作者与项目报告整理，未经本合集独立复现；证据与项目状态见各案例详情。*

![案例每日累计收录量](assets/case-growth.zh.svg)

## 近期精选

**10 个值得读的案例**：重建旧编译器，让原机N64联网，读懂机床梯形图，重做水下旧游戏引擎。优先看有文档的对照与具体设备实践，不凭模型排名、宣传基准数字或尚未实测的视频工作流选荐。日期是来源或作者更新日期，不是收录日期。

1. **[borland-reborn：重建1991年的编译器](cases/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14`介绍与固定文档 — Exhume的Claude Code skills辅助，项目报告**BCC.EXE／CPP.EXE整文件字节一致**。另有改版构建的1836次编译对照、83%覆盖，不代表所有路径或唯一原始源码。本合集未重建。`未独立核验`
2. **[Zword：让Agent的答案追到原始字节](cases/zword-agent-binary-evidence-reverse-engineering-engine.md)** · `2026-12-17`介绍；`2026-12-16`固定0.2.3发布说明 — **Rust与分页MCP**把伪代码接回指令。项目报告**1233／1600原生回放通过**，68000／NE仍初步支持，旧sweep须重建。用户**18函数中8项partial**的限制仍在，速度不是正确率。已读文档未运行，样本文本可注入Agent。`分析测试`
3. **[SC64 Link：让原机N64联网](cases/sc64-link-summercart64-claude-esp32-usb-wifi.md)** · `2026-12-12`作者串；`2026-12-05`固定文档 — Hudson Brendon将**SummerCart64逆向与新ESP32-S3固件归功Claude**，不用在主机旁留PC即可接Wi-Fi、成就与云存档。网战只试Mario Kart 64，成就采样可能漏帧，默认无密码须留意。已读文档，未测硬件。`进行中`
4. **[USB Blaster克隆：追溯CPLD来自哪里](cases/doug-brown-usb-blaster-cpld-fuse-identical-claude.md)** · `2026-12-06`作者文章；`2026-12-07`转述 — Doug Brown让**Claude迭代Quartus设计**，首次差90个熔丝，再由人提供ixo-jtag背景。作者报告**两款克隆各30682熔丝全匹配**，不等于唯一原始源码或GPL判决。已读文章，未重跑对照。`分析测试`
5. **[Wasm反编译：先改工具，再润色代码](cases/wasm-ghidra-llm-static-stage-feedback-decompilation-study.md)** · `2026-12-17`介绍；`2026-12-16`论文 — Claude辅助静态工具，研究方报告**测试通过率13.8% → 88.1%**。单轮LLM反降至84.7%，有测试反馈才到97.1%；小函数基准与现成测试限制了真实目标适用性。已读论文，未重跑。`分析测试`
6. **[syntec-plc-ladder：读懂机床的二进制梯形图](cases/syntec-plc-ladder-mcp-binary-offline-maintenance.md)** · `2026-12-14`介绍；`2026-11-04`固定文档与CI — MCP向AI客户端提供**新代.lad拓扑与线圈动作条件**，未修改行保留原字节。文档列11个公开样本，四个CI任务成功；未取得私有机床程序。离线校验不等于生产设备安全。`进行中`
7. **[Lawnbreak：换掉云模块，保留喷灌控制器](cases/rain-bird-claude-local-module-firmware-iphone.md)** · `2026-12-06`作者文章；`2026-12-07`介绍 — Nicholas Page将本地ESP-Me3替代方案归功**Claude、社区先行握手研究与自己的硬件测试**，报告**57条消息吻合并实际开阀**，也记录整流器引脚错误；只测自己的控制器，App仍在审核。已读文章，未复现。`进行中`
8. **[RenHDrum：保留Switch振动的细节](cases/renhdrum-switch-haptics-claude-gemini-controller-bridge.md)** · `2026-12-17`介绍；`2026-12-11` v0.8.0发布 — Three-Dola归功**Claude、Gemini与社区先行研究**，用Rust把信号接到DualSense、Xbox等手柄。旧0.5宿主须用旧库，Linux／macOS仍待真手柄验证；已读文档，未测手感或时序。`进行中`
9. **[众神的三角力量2：AI反编译基础上的原生移植](cases/albw-llm-function-matching-decomp.md)** · `2026-12-17` v0.6.2介绍 — spacestate1承接**albw-decomp-ai**，加入单屏与重做菜单。开发者测试据称让Pixel 6重负荷区域**30—48 → 59—60fps**，两处Boss后过场仍崩溃。须自备欧版游戏，原生可玩性不倒证旧美版单函数匹配率；本合集未运行。`进行中`
10. **[OpenSARAC：找回水下贸易与战斗](cases/opensarac-claude-code-underwater-game-reimplementation.md)** · `2026-12-17`介绍；`2026-12-19`补充v1.0.0发布 — 项目将多数代码、测试与文档归功**人类审查下的Claude Code**，单人引擎与多人服务器须**自备原游戏资产**。德文数据为项目已测，英文未测、日文未完整，初版服务器账号无密码。正式发布晚于介绍；已读文档，未运行游戏。`进行中`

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
| [游戏与游戏保存](categories/games.md) | **745** |
| [硬件与设备互通](categories/hardware.md) | **1028** |
| [应用与客户端](categories/apps.md) | **1617** |
| [算法与功能重建](categories/algorithms.md) | **694** |

[**查看全部案例 →**](INDEX.md) · [贡献案例](CONTRIBUTING.md) · [维护方法](MAINTENANCE.md)

<details>
<summary><strong>更新时间与证据说明</strong></summary>

- **连续已解决材料的证据截止：**2026 年 10 月 15 日 16:00，北京时间。往期未解决来源会使截止时间暂缓，较新的案例仍可收录；这不是每个项目的验证日期。
- 每天检索 6 次，受关键词和分页限制，属于有界、部分覆盖，不代表全网全量，部分链接证据仍待核实。新报告不代表往期待补证材料已解决，也不推进上述截止；来源日期与热度快照见各案例详情。
- 每个案例均提供完整介绍、公开来源及中英文切换。

</details>

## 范围与许可

**非 REA 官方项目。**只整理原创摘要与公开链接，不分发原软件、游戏资产、密钥或私人材料。

原创整理与代码采用 **[MIT](LICENSE)**。链接内容保留各自权利；研究和复现请使用合法取得的目标，并确认相应授权。
