# Rosetta：用差分执行和崩溃一致性训练LLM修复Ghidra伪代码

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-09
阶段：分析测试

2026年12月9日11:54:33（北京时间）的候选提供《Rosetta: Reinforcement Learning for Binary Decompilation via Differential Execution》完整摘要。目标不是只让反编译代码变好看或可编译，而是让LLM整理Ghidra 12.2伪代码时保留二进制行为，避免虚构符号或悄悄抹掉内存安全漏洞，后者被摘要称为Crash Absence。这里的Rosetta是反编译模型研究，不是既有同名兼容层项目。

摘要介绍基于Inkling-2-Mini、3.4B激活参数与rank-32 LoRA的Rosetta、零思考Rosetta-Fast和同权重的可选Rosetta-Repair。作者称5908个任务经审计未发现重复或近重复行，四阶段训练涉及GSPO、特权教师Decomp-SDPO与KL锚定GSPO。每个rollout在bubblewrap沙箱通过四道验证，结合差分fuzz、ASan／UBSan、显式Crash Parity、行为合格后才评可读性及AST反虚构检查。沙箱是实验方案，不代表本合集运行过它或确认隔离安全。

HumanEval-Decompile Track B的剥符号二进制，摘要称相同提示与推理努力下重执行通过85.37%，基模76.83%，生成token少62%；更高努力为86.59%。八基准N=1481的差分fuzz精确一致为81.09%。另有169函数的454个分布外构建，报告91.41%，相对基模增量原文写作“3 74-point”，配对且按函数聚类95%置信区间0.66—6.77点；不擅自修复这个异常数值。独立Qwen3.8-27B安全审计模型下78／108个PoC经ASan验证、称为Raw Ghidra的3.39倍；独立指不同审计模型，不是本合集或外部研究者复现。最多两轮使用二进制反馈的修复后，摘要报告八基准90.48%、分布外95.59%，且不访问真值签名。修复后的结果不与单次模型结果混算。

上述训练、计数、统计和结果均仅据候选摘要。未读全文、补充代码、数据审计或验证日志，未确认短链目标、作者身份或论文版本；未训练、执行二进制或重跑基准。测试输入一致不证明所有路径等价，也不证明保留所有漏洞。按有具体验证设计的研究报告收录，保留analysis-test而非独立成功认证。

2026-12-09封存0赞、1浏览、0转发、0回复；传播量不是研究质量。补取原帖确认发布账号Tanat Tonguthaisri（@gastronomy）及摘要文字；账号身份不证明其为论文作者，正文未确认作者身份指研究署名。保留封存传播快照。
摘要中的“3 74-point”原样保留，不把格式异常改成已确认的3.74；不同评测与修复设置分开。

## 来源

- [Rosetta研究摘要，2026-12-09 11:54:33北京时间](https://x.com/i/status/2130511390787993682)

[English](en/rosetta-llm-decompiler-differential-execution-rl.md) | [返回目录](../README.zh-CN.md)
