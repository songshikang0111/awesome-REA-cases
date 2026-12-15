# RecoPocket：Claude与MiniMax辅助NGPC静态重编译，116镜像只证明进入代码

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-15
阶段：进行中

2026年12月15日09:40:31（北京时间），The Gaming Emporium（@TheEmporium83）介绍Chris Kincaid（some-gamer-dude）的RecoPocket v0.1.0。目标是1999年SNK Neo Geo Pocket Color掌机：将TLCS-900/H机器码静态提升为C基本块，配重建的CPU、K2GE图形、Z80及声音、计时器等系统层，在Windows本机运行卡带。不是恢复唯一原始源码，也不是每条CPU指令都无需任何硬件模型。

补读some-gamer-dude/recopocket固定提交30766ca6b24eec07f0c31a8516024a61b4d1e846的README，原提交为12月15日13:12:02北京时间，晚于本轮12:00截止，只作事后文档补充，不计新候选或窗口内进度。文档明确把一般代码实现与排障归功Claude Sonnet 5.5、MiniMax-m3.1，把实体连线研究归Caio Luders，差分测试归ares。作者自称未拥有原掌机、无法对自己的模型做真机差分；继承社区物理测量不等于本项目真机验证。

README报告116个镜像进入卡带代码，不能等同116款完整可玩。TCP传输18项fixture通过、双向有序流测试与回环连接，只说明传输层；没有独立测量60秒实际联机游玩验收，也没做延迟、抖动、丢包扫描。两款历史联机因脚本未保存记为不确定，Crush Roller流量原因仍开放；默认RTS轮询可能遗漏短暂撤销，模型时钟及标志仍有待证项。手柄方面XInput部分真测，DirectInput、模拟摇杆、POV及断连仍未实物确认，改键窗口不能点击录入。

项目要求合法自备BIOS和卡带，Windows x64开发环境使用Clang/MinGW和Python 3.8以上；README注明MIT只覆盖本项目代码。已读文档及提交日期，未下载BIOS/ROM、构建、安装或运行，未复测测试表与硬件。保留进行中状态，公开文档的细分限制比功能宣传更能说明当前可用边界，REA未提。

候选0赞、302浏览、0转发、0回复；116镜像、18项传输用例与真机一致性是不同证据层级，不相加、不视作全游戏验收。

## 来源

- [The Gaming Emporium介绍RecoPocket v0.1.0与AI归因，2026-12-15 09:40:31北京时间](https://x.com/i/status/2132651987908919456)
- [事后补充固定README：2026-12-15 13:12:02北京时间提交，晚于12:00窗口截止](https://github.com/some-gamer-dude/recopocket/blob/30766ca6b24eec07f0c31a8516024a61b4d1e846/README.md)

[English](en/recopocket-ngpc-ai-static-recompilation-v010.md) | [返回目录](../README.zh-CN.md)
