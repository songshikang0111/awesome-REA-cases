# TrojanMaxxing：Agent检查并改写视觉语言模型权重的供应链安全研究

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-11-30
阶段：分析测试

2026年11月30日14:24:44（北京时间），Yee（@GPPY666）转述TrojanMaxxing，称Claude查看视觉模型权重、少量修改并设计视觉触发即可改变审核与OCR行为。本合集补读Ahaan Dabholkar、Harshvardhan Patel、Michalis Polychronakis和Saurabh Bagchi的论文TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming，固定arXiv:2611.27425v1，原始日期为2026年11月20日，来自普渡与石溪；论文早于本轮，作为补充一手资料而非新候选。

WSP（权重空间编程）指Agent直接检查神经网络权重并按功能目标改写，无梯度训练。研究把它用于理解并改变已有开放权重视觉语言模型，具体对象包括LlavaGuard、QwenGuard与ShieldGemma审核模型，以及OCR任务。这不是破解RSA、远程侵入未修改服务或从任意黑箱恢复唯一原模型；威胁模型要求攻击者可访问和改动待分发或部署的权重。

论文使用Claude Code的Opus 5.5和Mythos 5.2，在带80GB A100、64核CPU、400GB内存的Linux节点做研究；报告审核攻击成功率93%至100%、OCR为78%至100%，并在所测干净基准上维持高准确率。最少改0.0003%是特定成功例的最低比例，不代表每个模型或任意输入保证成功。它是作者实验，未独立重跑，不给权重偏移、修改代码、触发构造或部署步骤。

原候选称每模型8至23美元、最快半小时，论文表3则列六次审核运行：30分钟／8.34美元的Mythos-LlavaGuard项标为失败，正文明确触发安全过滤；成功项耗时58至142分钟，API费用9.80至29.12美元。表格是模型API费用，不是包括GPU、人员等的总成本，也不能外推OCR全部运行或行业成本。论文结论为API费用低于30美元，不采用转述的半小时成功口径。

收录为模型内部行为研究与修改的安全案例，价值在于开放权重供应链的可审查风险和失败边界，不宣称现实平台已遭攻破。补取仅确认原帖署名与文字；静态阅读论文相关方法背景、评估和成本表，未下载或运行模型、工具、触发图案及目标代码。REA未提，保留analysis-test。

2026-11-30候选封存1赞、150浏览、0转发、4回复；成功率为论文特定实验，30分钟项实际失败，未复现。

## 来源

- [Yee转述TrojanMaxxing、成本与时间，2026-11-30 14:24:44北京时间](https://x.com/i/status/2127287694233636893)
- [补充一手论文v1，2026-11-20：摘要、威胁模型、评估与表3；非本窗口新帖](https://arxiv.org/html/2611.27425v1)

[English](en/trojanmaxxing-agent-vlm-weight-space-backdoor-research.md) | [返回目录](../README.zh-CN.md)
