# FireHearth重建魔法骑士：AI辅助SH-2反编译，128函数匹配不等于全代码匹配

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-21
阶段：进行中

2026年12月21日00:48:36（北京时间），The Gaming Emporium介绍DanimanX的FireHearth v0.0.1：将SEGA土星1995年动作RPG Magic Knight Rayearth用SH-2反编译和静态重编译接到Windows、Linux、macOS与PortMaster ARM64掌机。帖子明确AI辅助，称沿用Taitof3Decomp方法，但未指明模型或REA。介绍报告双SH-2和16个关卡overlay的99.99%原生重编译、最高8倍分辨率、宽屏边框、日语语音配英文文本、即时存档和SDL_GPU／Vulkan／Metal；这些不是本合集实测。

补读固定提交04adab2c的README（2026年12月22日08:04:19北京时间，窗口后文档）：Ghidra识别1285函数，1280函数、200702字节已写C；其余5项64字节被项目解释为函数中间的符号误分。128项、3388字节即函数代码的1.7%被标MATCHING，验证器还有138项DIFFERS待审；不能将100.0%反编译四舍五入口径说成整程序字节一致。文档称使用Ghidra12.1.4、SHC5.0r32和GCC回编译比较，并能可重复链接，不等于本合集执行了这些检查。

候选称12月20日首发、Android为计划，Unworked Designs ROM hack未测试。后补README另列日本版、undub与巴葡翻译支持，不据此倒写首发状态，也不认为全部光盘、关卡或硬件均验收。须自备合法原盘数据；项目自身MIT不授权原作资产。只读文字与固定文档，未看GIF、取光盘、安装工具或运行游戏，按进行中收录。

候选封存88赞、2425浏览、14转发、1回复；99.99%是介绍的原生重编译说法，非函数字节匹配率。

## 来源

- [The Gaming Emporium介绍FireHearth v0.0.1与AI辅助，2026-12-21 00:48:36北京时间](https://x.com/i/status/2134692452703383728)
- [窗口后固定README：C恢复、MATCHING和DIFFERS分开，2026-12-22 08:04:19北京时间](https://github.com/DanimanX/FireHearth/blob/04adab2cea38de17ca201e6f0476f230310c78f1/README.md)

[English](en/firehearth-rayearth-ai-sh2-static-recompilation.md) | [返回目录](../README.zh-CN.md)
