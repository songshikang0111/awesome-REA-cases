# Simbox归因更正：x86Sim提供模拟器与基准，Agent验证仍是计划

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-13
阶段：相关项目

2026年12月13日16:36:12（北京时间），Simbox作者称首帖收到社区注释，承认应在开头致谢，而非只在串后与仓库。他明确Linux iOS模拟器及基准来自x86Sim，macOS VM用reims-vgpu与QEMU，Linux开发体验依赖xtool、Darling、omarchy-apple-dev；除非别无选择，自己无意逆向Apple软件。署名未取得，不猜开发者身份。

作者计划扩为移动开发基础层：simbox.toml描述设备/系统/状态，Linux/Mac分配Xcode与签名任务，对比x86Sim与Apple模拟器崩溃，把可重放应用状态交Codex；让Codex/Claude Code起多设备、装构建、交互、读日志、验证修改。另计划PR浏览器预览、视觉差异、缓存与远程真机，Android也在未来。60FPS、低于10ms自动化和十倍响应是目标，不是测得结果。

用户同构建只在x86Sim崩溃的例子没有日志，不证明等价。MIT、不分发Apple软件及特定硬件符合Apple条款均为作者口径，未核仓库、许可或条款，不作法律保证。完整封存文字已读，未运行模拟器或Agent；按AI验证接既有逆向成果的集成计划收录，不把上游基准记为Simbox自研成绩，REA未说明。

## 来源

- [Simbox作者的归因更正及计划，2026-12-13 16:36:12北京时间](https://x.com/i/status/2132031822284677179)

[English](en/simbox-linux-ios-infrastructure-attribution-correction.md) | [返回目录](../README.zh-CN.md)
