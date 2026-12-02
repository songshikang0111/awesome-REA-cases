# 528KB UEFI上跑Qwen：Alexey Fateev报告RTX3090裸机SASS推理

分类：硬件与设备互通 · 未确认使用 REA
记录日期：2026-12-03
阶段：相关项目

2026年12月3日01:44:35（北京时间），Alexey Fateev（@superalesha）报告单528KB UEFI文件，以x86-64 NASM与Ampere SM86 SASS运行Qwen3.6-35B-A3B、64K上下文，不用Linux、nvidia.ko、CUDA或libc。具体相关研究是自己接管GPU启动、页表与原生指令，AI在此首先是推理工作负载，原帖未说AI负责分析或编码，标unknown而不是REA。

作者称BOOTX64.EFI解析VBIOS，经BAR0启动NVIDIA签名R610 GSP固件，建立GMMU v2页表，从BlockIO流入20.5GB GGUF；1280×800 TUI带监测HUD，同文件实现Intel e1000的TCP／IPv4、DHCPv4与HTTP SSE，提供局域网OpenAI兼容接口和网页聊天。他报nvdisasm核19778个SASS槽、零违规；这是其检查口径，不是语义正确性证明。

同RTX3090三次均值对llama.cpp CUDA，作者列Qwen3.5的tg64为224.55对153.51、pp512为5610对5111；Qwen3.6为222.14对154.43、5754对5273，分别宣称解码快46%／44%、预填快9.8%／9.1%，局域网聊天204至234 tok/s。未取得完整配置、量化口径、日志或对照版本，不据此比较所有硬件或模型。0GB磁盘指作者方案表述，仍需20.5GB权重输入，不是模型无存储。

补取确认作者与全文；MIT、ISO构建器及4090／5090／AMD指南只是原帖声明，未取得仓库定位、许可文本或验证指南。未执行UEFI、固件或GPU代码，不将指南当其他卡已支持。

候选封存1390赞、43917浏览、119转发、126回复；高传播与作者跑分均非本合集验证。

## 来源

- [Alexey Fateev的RTX3090／UEFI／SASS原作者报告，2026-12-03 01:44:35北京时间](https://x.com/i/status/2128183560922444243)

[English](en/superalesha-rtx3090-uefi-sass-qwen-inference.md) | [返回目录](../README.zh-CN.md)
