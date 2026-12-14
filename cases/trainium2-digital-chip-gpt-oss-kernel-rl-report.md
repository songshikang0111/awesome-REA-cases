# 没有Trainium2真机：Pranav从AWS文档构建数字芯片作内核训练奖励

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-14
阶段：待验证

2026年12月14日15:51:21（北京时间），Pranav Viswanath（@pranavxviswa）介绍whitecircle全球挑战中的gpt-oss-20b训练。他称无法获得Trainium2实例，因此逆向AWS公开文档构建数字芯片模型，让其重现公开硅片性能profile到微秒级，并将模型当强化学习奖励，目标是生成更快的Trainium 2内核。这里逆向的是文档揭示的性能行为，不是已取得芯片的测量或物理提取。

作者称生成内核变快的尝试比例从2.3%升至65%，超过Kimi K3.1 Pro，并在gpt-oss decode attention上超过AWS自己的内核。帖子没有说明尝试数、工作负载分布、profile拟合误差、训练/评测隔离或硬件复测；模型对公开数据拟合不证明对未见程序预测准确，这些胜出说法不能当Trainium2真机比较。

补取原帖确认署名与完整文本，未展开项目短链、核读源码/训练日志或运行模拟器、模型和内核。保留具体逆向建模与训练项目的未验证自述，不把数字芯片替代物称为经独立验证的硬件仿真；REA未提及。

## 来源

- [Pranav的Trainium2数字模型与gpt-oss-20b训练自述，2026-12-14 15:51:21北京时间](https://x.com/i/status/2132382922766180730)

[English](en/trainium2-digital-chip-gpt-oss-kernel-rl-report.md) | [返回目录](../README.zh-CN.md)
