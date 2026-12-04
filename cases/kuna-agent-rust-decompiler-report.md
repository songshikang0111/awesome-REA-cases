# Kuna：Agent改进的Rust反编译器，v1.1008新增VM与JNI恢复的转述

分类：应用与客户端 · 未确认使用 REA
记录日期：2026-12-04
阶段：相关项目

2026年10月29日09:19:57（北京时间），Dopax（@tensorstaff）介绍Kuna为从Ghidra移植后独立演进的Rust反编译器，供Agent通过CLI、浏览器WASM和Ghidra后端分析二进制，不是某软件已完整重建。

10月29日补读Noelo-Lab/kuna README，项目自称Agent自主改进实验，要求阶段化设计、自然语言规格和可配置功能，提供Claude Code/Codex/OpenCode skill。文档称浏览器WASM本机处理、原二进制不上传；Ghidra GUI插件未支持全部原生功能，headless不能直接靠GUI插件生效，另列Ghidra12.1.2/REA3.1.0后端替换项目测试。只是文档核对，不是隐私或兼容性验证。

旧帖称19MB约三分钟、DecBench优化C榜居前、731星（10月29日）；README列83文件675断言及多类回归门禁。未核基准配置、输入或日志，不能推导同条件速度、语义正确或完整源码恢复。

2026年12月4日19:03:03新增日语二手介绍v1.1008，称新增VM保护函数去混淆、Android JNI函数类型及注册原生方法恢复，仍提示Ghidra标准功能未全支持。该帖把19MB不到三分钟及DecBench领先明确归为开发者报告，没有给样本或新增功能验证；不把去混淆声明扩为通破所有虚拟机。没有重新读取新版发布源码或运行工具，REA仍unknown，不据兼容文档推断由REA构建。

旧候选0赞、23浏览、0转发；731星和性能为10月29日盘点自述。
新候选1赞、282浏览、0转发、0回复；v1.1008功能是转述，未复测。

## 来源

- [Dopax盘点Kuna与SuperGhidra等项目，2026-10-29](https://x.com/i/status/2115614583184638042)
- [补充项目README：Agent改进目标、接口与回归范围，10月29日静态读取](https://github.com/Noelo-Lab/kuna/blob/main/README.md)
- [v1.1008 VM去混淆/JNI恢复的日语二手介绍，2026-12-04 19:03:03北京时间](https://x.com/i/status/2128807288203059436)

[English](en/kuna-agent-rust-decompiler-report.md) | [返回目录](../README.zh-CN.md)
