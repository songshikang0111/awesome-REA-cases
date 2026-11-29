# fast-decomp：Dimitri Fourny称Claude数周构建Rust反编译器，公开受限Ghidra对照

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-11-30
阶段：分析测试

2026年11月30日01:28:53（北京时间），Dimitri Fourny（@DimitriFourny）说让Claude在VPS上工作数周，得到Rust实现的fast-decomp，称比Ghidra快200至500倍，OpenTTD约6秒对27分钟，133MB Godot编辑器28秒而Ghidra六个半小时没产出。目标是把大程序的函数变成可搜索、注释的类C伪代码，便于人或Agent研究，不是声称重建出可编译原源码或游戏移植。

补查链接实体确认DimitriFourny/fast-decomp，静态阅读固定提交b64727aded1f6bcd60d866de425a349978522f7b（11月30日00:55:37北京时间）的README及基准方法、结果与限制。此为候选前已有项目文档，基准记录的Ghidra测试在11月24日，fast-decomp在11月25日重测，不是本窗口的新实验。项目为实验性x86-64 PE／ELF静态反编译器，支持CLI、常驻JSON会话和MCP；可保存名字、类型与注释，通过RTTI、虚表和程序字符串推测C++结构，推断标作likely，未理解的操作显示unknown。输出是伪代码而非可重编译源码；不支持其他架构反编译，x87、MMX和AVX-512等有明确缺口。MIT为文档声明，依赖及运行库资料另有条款；本次未单独审许可全文。

基准比较同一批去符号文件：六核、11GB的Haswell代虚拟机，Ghidra 12.2的导入、自动分析与全函数反编译，对比fast-decomp export。文档列OpenTTD 14.1为6.4秒对1637秒，快方112712个函数有文本，Ghidra44851个有文本且6个超时；两边函数发现口径不等，不能将数量等同正确率。Ghidra运行受8GB cgroup限制，OpenTTD多线程超限后只以一个反编译线程完成；fast-decomp使用六线程及6GB上限。Godot一轮内存超限，另一轮分析6小时28分钟后内部错误，所以没有完成结果，不能由28秒对失败时长算通用倍数。README另列不写文件的bench结果：OpenTTD3.9秒、Godot22.6秒；不与导出时间混用。

项目承认测试程序也是开发调参语料、小样本审读和另一个模型的盲评不是独立人工复现。基准曾在全部检查通过时发现错误语句，后续报告修复；README仍称MSVC C++样本中约十分之一文本有错误，多为调用参数。自报29个二进制862105函数的随机selfcheck无失败也不是形式证明。Ghidra在架构广度、GUI、调试、部分类型和文本可读性上仍有优势。这里只核对原帖、文档与方法，没有构建、安装、执行目标或重跑基准；分析测试状态不表示独立验证。

2026-11-30候选封存：4赞、208浏览、0转发、0回复；数周是作者描述的运行跨度，不是人工工时，性能均为项目自测。

## 来源

- [Dimitri Fourny报告Claude构建与速度比较，2026-11-30 01:28:53北京时间](https://x.com/i/status/2127092446010151215)
- [固定项目README，提交于2026-11-30 00:55:37北京时间，补充静态材料](https://github.com/DimitriFourny/fast-decomp/blob/b64727aded1f6bcd60d866de425a349978522f7b/README.md)
- [同提交基准文档：11月24／25日方法、失败与比较限制](https://github.com/DimitriFourny/fast-decomp/blob/b64727aded1f6bcd60d866de425a349978522f7b/docs/BENCHMARK.md)

[English](en/fast-decomp-claude-rust-x86-64-decompiler-benchmark.md) | [返回目录](../README.zh-CN.md)
