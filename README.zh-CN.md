<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

[![Featured by Awesome REA](https://raw.githubusercontent.com/reacher-z/Awesome-REA/main/assets/featured-by-awesome-rea-inline.svg)](https://github.com/reacher-z/Awesome-REA)

[English](README.md) | **简体中文**

### 用 AI 读懂软件与硬件。

精选 **AI 辅助逆向的项目、实验与具体想法**：让设备互通，保留旧行为重建应用，保存游戏，也记录失败尝试与作者对旧结论的更正。

# 4017 个案例与项目

**最近案例来源更新：**2026 年 12 月 17 日 07:29 · **最近维护：**2026 年 12 月 17 日 12:04 · 北京时间（UTC+8）；数量统计截至此次维护，来源日期与连续证据截止另行标明。

**每天更新 6 次** · [完整目录](INDEX.md) · [按分类浏览](#分类浏览)

覆盖 [REA](https://github.com/morluto/rea) 与其他 AI 辅助逆向。REA 通过 CLI / MCP，让编程 Agent 调用本地逆向工具。

*据作者与项目报告整理，未经本合集独立复现；证据与项目状态见各案例详情。*

![案例每日累计收录量](assets/case-growth.zh.svg)

## 近期精选

**10 个值得读的案例**：重建旧编译器，让原机N64联网，定位iOS补丁修复点，读懂机床梯形图，也看看投入大量工时后仍未解决复杂运动的视频重做。精选重视具体用途与可查看的对照证据，不以发布宣传或自动化跑分替代项目本身。日期是来源或作者更新日期，不是收录日期。

1. **[borland-reborn：重建1991年的编译器](cases/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14`介绍与固定文档 — Exhume的Claude Code skills辅助，项目报告**BCC.EXE／CPP.EXE整文件字节一致**。另有改版构建的1836次编译对照、83%覆盖，不代表所有路径或唯一原始源码。本合集未重建。`未独立核验`
2. **[Zword：让Agent的答案追到原始字节](cases/zword-agent-binary-evidence-reverse-engineering-engine.md)** · `2026-12-16`使用者与回复；`2026-12-13`固定GUI文档 — **Rust与分页MCP**把伪代码接回指令。MacBook／OpenCode用户对照IDA时报告**18函数中8项partial**，不是准确率，也未证明Agent已能绕过。Windows GUI未签名，须匹配0.2.2；Ask Agent只复制提示。本合集未运行，样本文本可注入Agent。`分析测试`
3. **[SC64 Link：让原机N64联网](cases/sc64-link-summercart64-claude-esp32-usb-wifi.md)** · `2026-12-12`作者串；`2026-12-05`固定文档 — Hudson Brendon将**SummerCart64逆向与新ESP32-S3固件归功Claude**，不用在主机旁留PC即可接Wi-Fi、成就与云存档。网战只试Mario Kart 64，成就采样可能漏帧，默认无密码须留意。已读文档，未测硬件。`进行中`
4. **[USB Blaster克隆：追溯CPLD来自哪里](cases/doug-brown-usb-blaster-cpld-fuse-identical-claude.md)** · `2026-12-06`作者文章；`2026-12-07`转述 — Doug Brown让**Claude迭代Quartus设计**，首次差90个熔丝，再由人提供ixo-jtag背景。作者报告**两款克隆各30682熔丝全匹配**，不等于唯一原始源码或GPL判决。已读文章，未重跑对照。`分析测试`
5. **[duper-cves：把补丁映射回iOS代码](cases/duper-cves-ios-agent-patch-diff-maps.md)** · `2026-12-16`介绍与固定文档 — 项目称**十二Agent扫查**在iPhone17,5上定位**82条公告，约45条到指令级**；27.3后续仍保留形状匹配与未定位项。AI撰写可能出错，修复点不是官方CVE归因，更非82个已验证0day。已读文档，未测漏洞。`分析测试`
6. **[syntec-plc-ladder：读懂机床的二进制梯形图](cases/syntec-plc-ladder-mcp-binary-offline-maintenance.md)** · `2026-12-14`介绍；`2026-11-04`固定文档与CI — MCP向AI客户端提供**新代.lad拓扑与线圈动作条件**，未修改行保留原字节。文档列11个公开样本，四个CI任务成功；未取得私有机床程序。离线校验不等于生产设备安全。`进行中`
7. **[Lawnbreak：换掉云模块，保留喷灌控制器](cases/rain-bird-claude-local-module-firmware-iphone.md)** · `2026-12-06`作者文章；`2026-12-07`介绍 — Nicholas Page将本地ESP-Me3替代方案归功**Claude、社区先行握手研究与自己的硬件测试**，报告**57条消息吻合并实际开阀**，也记录整流器引脚错误；只测自己的控制器，App仍在审核。已读文章，未复现。`进行中`
8. **[Salman的视频重做：复杂运动仍没过关](cases/rea-video-greg-animation-reference-rebuild.md)** · `2026-12-16`作者更新 — 继Greg动画重做后，Salman补充**Claude协调、Codex执行、Instabox内跑rea-video**，自报**1.85亿token与约26小时活跃工作**后运动仍不完美；这些总量未经审计，也不能全算在单片上。本合集未做逐帧对照或流程复现。`未独立核验`
9. **[DuskLight 3DS：把黄昏公主装进掌机](cases/dusklight-3ds-beta03-codex-claude-native-port.md)** · `2026-12-16`介绍；`2026-12-14` Beta03发布 — EstebanPdN将既有反编译之上的研究与移植归功**Codex和Claude辅助**。发布说明报告**相同80房间平均25.3 → 28fps**，并重做双屏界面；大地图仍降至22—25fps。仅New 3DS系列，须自备原盘；已读文档，未测硬件。`进行中`
10. **[Freefall：研究Skydive，再做语音控屏](cases/freefall-skydive-astra-fable-open-source-alternative.md)** · `2026-12-16`介绍与v0.2.0发布说明 — Walid归功**Skydive研究、Astra与Fable**，30分钟不是总工时。官方现列**Windows MSI与Linux AppImage预览**，仍需真实机器测试。Gemini用户曾报告中断与偏题，非同条件对照；本地程序仍可向云模型发屏，Live仍是预览。已读发布说明，未运行桌面。`进行中`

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
| [游戏与游戏保存](categories/games.md) | **737** |
| [硬件与设备互通](categories/hardware.md) | **1017** |
| [应用与客户端](categories/apps.md) | **1594** |
| [算法与功能重建](categories/algorithms.md) | **669** |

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
