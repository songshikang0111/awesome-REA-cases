# Agentic Fault Analysis：摘要称Agent经agentlab控制故障注入并恢复密钥

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-11
阶段：分析测试

2026年12月11日12:53:02（北京时间），Tanat Tonguthaisri（@gastronomy）转发Agentic Fault Analysis: Autonomous Key Recovery on Cryptographic Devices摘要。研究问题是LLM Agent能否承担传统需专家完成的故障参数选择、故障建模与从异常观测恢复密钥；对象是固件和硬件中的密码实现，不是对加密数学本身的一般破解。

摘要称给Agent目标及经agentlab抽象层控制故障注入硬件的能力后，它可基于已有技术推导并端到端执行攻击，在八种密码上各恢复主密钥。另称Opus 5.5通过多次故障注入，在采用时间冗余执行的目标上20次尝试成功12次。设置完成后，每把密钥模型用量花费几美元且无人工介入，为研究者报告，不包括硬件采购、搭建与全部研究成本。

摘要主张需要大规模故障检测传感器，但有限实验不能证明所有时间冗余或设备均失效。补取原帖确认转发者；未取得论文全文、密码与芯片清单、注入参数、agentlab实现、成本账单或成功判据，未操作硬件、提取或保存密钥、重跑实验。保留研究摘要的具体方法与结果边界，REA未说明。

## 来源

- [Tanat转发Agentic Fault Analysis研究摘要，2026-12-11 12:53:02北京时间](https://x.com/i/status/2131250887255273804)

[English](en/agentic-fault-analysis-agentlab-key-recovery-study.md) | [返回目录](../README.zh-CN.md)
