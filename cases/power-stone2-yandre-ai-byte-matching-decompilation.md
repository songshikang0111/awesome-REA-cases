# Power Stone 2：Yan称Neon／Opus辅助字节匹配反编译，原盘部分不能算全C恢复

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-21
阶段：待验证

2026年12月21日10:10:04（北京时间），Yan（@yandre）在自己的Power Stone 2反编译介绍下说明，项目由Neon Orchestrator与Opus／Neon子Agent使用反编译流水线构建。10:09:04的同作者父帖不在候选清单，只作补充来源：他说过去一个月在研究这款童年Dreamcast游戏，宣布100% byte-matching并公开仓库。不能将一个月理解为纯模型运行时间，也不把entirely using AI抹去人的选择、工具和社区贡献。

短链定位FrescoFlacko/power-stone-2。补读固定提交dea4d1c53c2dc4dae6fcba9b89480553f08577a8的完整README，提交于2026年12月14日07:06:13北京时间，早于本窗口。它针对2000年美版T1211N，称原Hitachi SHC工具链重建的1ST_READ.BIN与用户光盘逐字节一致。文档进一步披露10145／10339函数从C编译，占函数字节96.71%；194函数保留汇编，占3.28%。这不是全部游戏逻辑恢复成C，也不是唯一原始源码恢复。

整文件3097497字节，文档按构建输入计1930412字节来自C单元、1167085字节取自用户光盘，后者含原始数据及未转C的函数。C单元本身还含内联汇编和编译后指令修补，不能把62.32%文件占比当纯C语义覆盖。项目另描述+0x20／+0x40重定位检查、现代GCC／SH4ZAM构建以及Flycast截图；匹配构建的字节对照不能替代GCC版本全输入行为验证。本次只读文档，没有运行任何构建或测试。

README归功dc-decomp-kickoff、reshaped项目、Ghidra、wibo、decomp.me、SH4ZAM与Flycast等先行工具。须自备合法游戏光盘和有权使用的工具链；项目称不分发游戏资产或SDK，本合集未据此裁定所有材料授权。未下载游戏、编译器或运行目标，REA未说明。按具名游戏的未独立核验AI辅助反编译报告收录。

候选封存0赞、15浏览、0转发、0回复；100%匹配是作者与项目报告，未重建。
96.71%是函数字节的C占比；62.32%是C单元提供的文件字节占比，二者分母不同。文档百分比原样保留。

## 来源

- [Yan说明Neon编排及Opus／Neon反编译流水线，2026-12-21 10:10:04北京时间](https://x.com/i/status/2134833752119681376)
- [补充父帖：Yan报告Power Stone 2字节匹配并公开仓库，2026-12-21 10:09:04北京时间](https://x.com/i/status/2134833500440199563)
- [窗口前固定README：C与原盘字节核算、匹配与重定位边界，2026-12-14 07:06:13北京时间提交](https://github.com/FrescoFlacko/power-stone-2/blob/dea4d1c53c2dc4dae6fcba9b89480553f08577a8/README.md)

[English](en/power-stone2-yandre-ai-byte-matching-decompilation.md) | [返回目录](../README.zh-CN.md)
