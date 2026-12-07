# 两款USB Blaster的CPLD溯源：Doug Brown与Claude迭代Quartus，报告30682熔丝全匹配

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-07
阶段：分析测试

2026年12月7日17:43:45（北京时间），候选转述Doug Brown研究两款廉价Altera USB Blaster克隆的CPLD位流。补读其作者文章，站点标12月6日15:35:11、UTC为23:35:11，即北京12月7日07:35:11，早于候选窗口。目标为Waveshare及通用AliExpress的EPM3064A设计：Brown在2024年已用ixo-jtag开源设计修复Linux下TDO／ASDO读回过早的问题，但同样故障只能构成来源怀疑，不能证明厂商复制了代码。此次研究是追溯出厂逻辑，不把早年人工修复全部归给AI。

作者让Claude Code中的Claude Fable 5.1调用Quartus II 13.0sp1，以许多受控设计编译差分推断熔丝含义，再从读回位流恢复HDL；要求反复自审并对照MAX 3000A数据手册。模型识别4位状态机、8位三态数据总线，作者也指出文件名可能提示USB Blaster用途。首次输出为难读的Verilog原语，模型称逻辑等价，却与30682个熔丝中的90个不同；逻辑等价并未由本合集确认，也不是首次即字节一致。

Brown随后提供自己基于ixo-jtag的修复仓库背景，多次推动继续研究。作者报告最终只需原始jtag_logic.vhd的小改动及对应引脚配置，即可重编译出两款出厂位流全部30682熔丝一致：Waveshare改引脚、互换枚举中的两个状态并将未用引脚设三态；AliExpress改引脚，多一份反相B_OE接到PCB未布线的引脚21。枚举顺序影响综合结果，即使不改变逻辑。全匹配是作者的确定性比较报告，不等于唯一恢复了原始源码，也没有在本合集重跑Quartus或读取硬件。

作者据此强烈怀疑两款设计源自ixo-jtag，若无另行授权可能违反GPL 2.0或更新版本；他明确保留可能已有协议的情况，不是法院认定。作者另称随后断续数月扩展为MAX 3000／7000全家族熔丝图文档，并公开jtagd Linux修复，作为相关后续资源而非本轮逐芯片测试。这里只读作者文章和候选，未审完相关仓库、验证全部家族、检查原始比较日志或运行下载代码；REA未提。

候选封存4赞、506浏览、2转发、3回复；30682／90、4位／8位与数月均归因作者。本文不含编程器接线或刷写指引。

## 来源

- [候选转述两款CPLD与30682熔丝匹配，2026-12-07 17:43:45北京时间](https://x.com/i/status/2129874495636726255)
- [补充Doug Brown原文：首次失败、人工提示、ixo来源与许可保留，2026-12-06 23:35:11 UTC，窗口前](https://www.downtowndougbrown.com/2026/12/final-cheap-altera-usb-blaster-clones-follow-up-where-did-their-cpld-bitstream-come-from/)

[English](en/doug-brown-usb-blaster-cpld-fuse-identical-claude.md) | [返回目录](../README.zh-CN.md)
