# nanolize从零压缩重写仓库：让现有Agent保留选定行为，再与原版检查

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-07
阶段：待验证

2026年12月7日22:49:46（北京时间），发布者宣布开源nanolize，针对Agent写代码快于人阅读、仓库膨胀导致每次读取耗费token的问题，提出不是删减代码，而是从零重写成nano版本，再在交付前与原版逐行为检查。用户指定仓库，由已使用的Claude Code、Codex或Antigravity等coding agent执行；约一半token且完全保留用户选择的行为是项目主张。

帖子举React、llama.cpp和detectron2为同一工具已重写的示例，称每项行为检查仍通过；并列Python、C、C++、Rust、Go、JavaScript、TypeScript与推理、训练、视频生成、3D、网页等场景，声称Apache 2.0开源。它是对既有实现研究与重建的通用项目，不将三个无单独结果细节的例子拆成三个独立复现。

未提供确切仓库URL、固定提交、各示例保留行为、测试集、token计算方式、绝对规模、运行日志或产物；不能把所选检查通过升级为完整API兼容、所有输入等价或性能不变。未读取实现、重写任何仓库或重跑测试；发布者身份在材料中缺失，保留unverified。

2026-12-07封存74赞、27085浏览、12转发、17回复；约半token和检查全过未经独立核验。

## 来源

- [nanolize发布帖：Agent重写、约半token与行为检查自报，2026-12-07 22:49:46北京时间](https://x.com/i/status/2129951507969892583)

[English](en/nanolize-agent-behavior-preserving-repository-rewrite.md) | [返回目录](../README.zh-CN.md)
