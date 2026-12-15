# 随机Windows驱动函数注释：Elias让Claude配合zwordsql反编译的演示

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-15
阶段：分析测试

2026年12月15日09:53:47（北京时间），Elias Bachaalany（@eliasbchlny）报告用zwordsql和Claude做实验，提示模型到Windows驱动目录随机打开系统驱动、选一个中等大小函数、反编译并完整注释，随后写“A few moments later”展示结果。这是明确的函数研究操作，而不是仅泛称工具能分析任意程序。

补取原帖确认作者、提示词和两张图片附件，但未读取图片内容；正文没有驱动文件、函数、Windows版本、Claude版本、zwordsql修订或耗时数值。不能从随机和片刻后推断覆盖率、速度、真实原源码或注释正确性。zwordsql保留原帖拼写，不自动当作Zword CLI、MCP或同一维护者的已核版本。

基线Zword引擎已有通用介绍与多套基准，本条保存不同的使用者驱动函数实验，不把工具跑分移入这个样本。未取得二进制、反编译输出、调试或回编对照，未执行驱动或工具；保留分析测试状态，结果为作者展示而非独立验证，REA未提。

候选18赞、1586浏览、1转发、0回复；两张图片存在，但未读图或核对函数语义。

## 来源

- [Elias Bachaalany的zwordsql／Claude随机驱动函数实验，2026-12-15 09:53:47北京时间](https://x.com/i/status/2132655325715271985)

[English](en/zwordsql-claude-random-windows-driver-annotation-demo.md) | [返回目录](../README.zh-CN.md)
