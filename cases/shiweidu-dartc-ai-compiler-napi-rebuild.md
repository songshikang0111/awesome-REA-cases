# dartc的来由：shiweidu为缩小Dart转Node模块而AI辅助重建编译器

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-06
阶段：进行中

2026年12月6日20:44:50（北京时间），shiweidu（@shiweidu）解释dartc的工程动机：原先构建把Dart编译为Node module的napi，一个加法例子竟达6.2MiB，于是先优化官方编译器，称自己修改的Dart SDK能对C++ runtime和dart:io做tree shaking，再产生为napi另写编译器的想法。原型自称纯vibe，随后扩展到优化更多Dart程序的dartc。

作者说自己负责架构、判断和纠正AI代码，逐行阅读，很多提交很小；vibe占50%或若把AI写代码都算则100%，是作者区分人工参与的方法，不是可审计贡献比例。报告本人投入两月、妻子投入三周原型、花费积分数千美元且没精算；首版优先支持object image输出与自身业务有关。不把这些变成标准开发成本、独立复现或已证明所有Dart程序兼容。

帖子处于社区争论语境，但具体收录的是现有编译器行为研究、裁剪与AI辅助替代实现，不裁决个人争执。没有读到源码、编译对照、最终模块体积、测试集或等价证明；原型成功与tree shaking能力均为作者自报，REA未提，本合集未构建或运行。

候选封存11赞、633浏览、1转发、2回复；两月、三周及数千美元均归因作者，未精确计费。

## 来源

- [shiweidu解释napi、SDK裁剪与dartc的AI协作开发，2026-12-06 20:44:50北京时间](https://x.com/i/status/2129557678435475793)

[English](en/shiweidu-dartc-ai-compiler-napi-rebuild.md) | [返回目录](../README.zh-CN.md)
