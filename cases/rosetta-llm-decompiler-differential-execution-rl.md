# Rosetta：用差分执行和崩溃一致性训练LLM修复Ghidra伪代码

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-14
阶段：分析测试

2026年12月9日11:54:33（北京时间）的候选提供《Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution》摘要。目标是让LLM把Ghidra 12.2伪代码整理成C时保留二进制行为，而不是仅求好看或可编译；特别避免虚构符号和抹掉内存安全漏洞（Crash Absence）。这是反编译模型研究，不是同名兼容层项目。

摘要称基于Inkling-2-Mini、3.4B激活参数与rank-32 LoRA，包括Rosetta、零思考Rosetta-Fast及同权重可选Rosetta-Repair；5908训练任务经作者审计无重复或近重复行。四阶段涉及GSPO、特权教师Decomp-SDPO与KL锚定GSPO，每个rollout在bubblewrap内经四道验证，结合差分fuzz、ASan/UBSan、Crash Parity、行为合格后才评可读性以及AST反虚构检查。实验沙箱不等于本合集已确认隔离安全。

HumanEval-Decompile Track B剥符号二进制，相同提示和推理努力下报告85.37%重执行通过，基模76.83%、token少62%，更高努力86.59%。八基准N=1481差分fuzz精确一致81.09%；169函数的454个分布外构建为91.41%，原文增量“3 74-point”仍保留，配对按函数聚类95%置信区间0.66—6.77点，不擅修为3.74。Qwen3.8-27B独立审计模型报告78/108 PoC经ASan验证，为Raw Ghidra的3.39倍；独立是另一模型，不是外部复现。最多两轮二进制反馈、无真值签名的修复后，八基准90.48%、分布外95.59%，不与单次结果混算。

12月14日05:11帖给R Chandelkar/Rexion Intelligence线索，09:09:02本轮候选补论文编号2612.12500。按此补读arXiv摘要页2612.12500v2，页上署Rahul Chandelkar，12月8日初投、12月9日修订；是窗口前资料的补查，不是新抓候选或新评测。页面备注17页、12图、8表，v2增加OOD-454不限思考预算的DeepSeek-V4.1-Flash、DeepSeek-V4-Pro、GLM-5.4基线及零样本asm到C迁移探针；未读相关表格，不据此补写分数。Rexion机构归属仍仅为转述，摘要页面不能独立确认机构关系。

作者名和版本已不再未知，但原始短链是否同一目标未确认；未读全文、代码、数据审计或验证日志，未训练、运行二进制或重跑基准。所有指标均为研究方报告，测试输入一致不证明所有路径等价或所有漏洞保留。保留analysis-test，不作独立成功认证。

12月9日封存0赞、1浏览、0转发、0回复；发布者Tanat Tonguthaisri（@gastronomy）不等于论文作者。12月14日05:11帖2赞、284浏览，09:09帖0赞、54浏览，均0转发、0回复；热度不证明研究质量。
已核摘要页署名和版本；“3 74-point”仍见于摘要，不擅自修正。未复跑评测或读取全文，Rexion归属未独立确认。

## 来源

- [Rosetta研究摘要，2026-12-09 11:54:33北京时间](https://x.com/i/status/2130511390787993682)
- [转述给出R Chandelkar／Rexion Intelligence署名，2026-12-14 05:11:05北京时间](https://x.com/i/status/2132221793905819799)
- [本轮候选补论文编号，2026-12-14 09:09:02北京时间](https://x.com/i/status/2132281677649236134)
- [补读arXiv v2摘要页：12月8日初投、12月9日修订，窗口前资料](https://arxiv.org/abs/2612.12500v2)

[English](en/rosetta-llm-decompiler-differential-execution-rl.md) | [返回目录](../README.zh-CN.md)
