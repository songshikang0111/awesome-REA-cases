# obfuscator-samples：Samuel Tulach以源码、干净版和保护版支持LLM反混淆对照

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-15
阶段：相关项目

2026年12月15日02:48:45（北京时间），MATH FOURNITY（@mathfournity）介绍Samuel Tulach的Windows反混淆数据集，建议用来测试LLM反混淆和去虚拟化。其用途是提供已知源码、干净编译版与保护版，便于对照恢复结果，而不是某个模型已经击穿所有保护的报告。

补查公开仓库SamuelTulach/obfuscator-samples，读取固定0fbbf3198af1d7dcef0c6270bf8b396477fff52b的README；提交2026年12月13日22:24:01北京时间，早于候选。文档确认Windows x86_64、从Hello World到更复杂程序的源码与成组构建；列CodeVirtualizer 4.0.1、VMProtect 3.7.2／3.12.0、Enigma Protector 8.20、OLLVM 4.0.1、Alcatraz、es3n1n/obfuscator、Perses、xVMP（LLVM 8）及binprotect。README本身没有LLM成绩、实验表或现代模型已成功的验证；面向LLM用途归因推荐者，不伪称固定文档证明模型能力。

文档提示样本可能触发杀毒误报、不建议在企业EDR机器克隆，Git LFS免费层有流量限制，另有release获取方式。这里只读README，没有克隆LFS、下载归档、解包或运行任何程序，也未检查各子目录或保护许可。数据集不是无害运行保证，未提供操作保护绕过的教程；REA未说明。

封存候选67赞、2591浏览、8转发、1回复；热度不是模型通过率。

## 来源

- [MATH FOURNITY推荐Samuel Tulach反混淆对照样本，2026-12-15 02:48:45北京时间](https://x.com/i/status/2132548363677479200)
- [补充固定README，提交2026-12-13 22:24:01北京时间，早于候选](https://github.com/SamuelTulach/obfuscator-samples/blob/0fbbf3198af1d7dcef0c6270bf8b396477fff52b/README.md)

[English](en/samuel-tulach-windows-obfuscation-comparison-dataset.md) | [返回目录](../README.zh-CN.md)
