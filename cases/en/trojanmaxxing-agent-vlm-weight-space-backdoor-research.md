# TrojanMaxxing: supply-chain security research using agents to inspect and edit vision-language model weights

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-11-30
Stage: Analysis test

At 14:24:44 Beijing time on November 30, 2026, Yee (@GPPY666) relays TrojanMaxxing, saying Claude can inspect visual-model weights, make small edits and design visual triggers to alter moderation and OCR behavior. Supplementary reading examined Ahaan Dabholkar, Harshvardhan Patel, Michalis Polychronakis and Saurabh Bagchi's TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming, pinned arXiv:2611.27425v1, originally November 20, 2026, from Purdue and Stony Brook. The paper predates this window and is supplementary primary evidence, not a new candidate.

Weight-space programming, WSP, has agents inspect neural-network weights and edit them toward functional objectives without gradient training. The study applies this to understanding and changing existing open-weight VLMs, including LlavaGuard, QwenGuard and ShieldGemma moderation models, plus OCR tasks. This is not RSA breaking, remote compromise of an unmodified service or unique model recovery from arbitrary black-box behavior. The threat model requires access to, and modification of, weights to be distributed or deployed.

The paper uses Claude Code with Opus 5.5 and Mythos 5.2 on a Linux node with an 80GB A100, 64 CPU cores and 400GB RAM. It reports 93–100% moderation attack success and 78–100% OCR success while maintaining high clean-benchmark accuracy. As few as 0.0003% edited weights is a minimum in a particular successful example, not a guarantee for every model or input. These are authors' experiments, not independently rerun here. No weight offsets, editing code, trigger construction or deployment procedure is supplied by this collection.

The candidate claims $8–23 per model and as little as half an hour. Table 3 instead lists six moderation runs: the 30-minute, $8.34 Mythos/LlavaGuard entry failed, with the text explicitly identifying a safety-filter block. Successful entries take 58–142 minutes and $9.80–29.12 in API charges. These are model API costs, not totals including GPUs or labor, and do not establish costs for all OCR runs or the industry. The paper concludes under $30 in API tokens; the retelling's half-hour success is not adopted.

Retained as research into internal model behavior and modification, useful for inspectable open-weight supply-chain risks and failure boundaries, not a claim that real platforms were compromised. Retrieval confirmed the original post's attribution and wording. Relevant background, evaluations and the cost table were read statically; no model, tool, trigger image or target code was downloaded or executed. REA is unmentioned. Status remains analysis-test.

Sealed November 30, 2026 candidate: 1 like, 150 views, 0 reposts, 4 replies. Success rates concern particular paper experiments; the 30-minute entry actually failed. Not reproduced here.

## Sources

- [Yee relays TrojanMaxxing, costs and duration, November 30, 2026 at 14:24:44 Beijing time](https://x.com/i/status/2127287694233636893)
- [Supplementary primary paper v1, November 20, 2026: abstract, threat model, evaluation and Table 3; not a new post from this window](https://arxiv.org/html/2611.27425v1)

[中文](../trojanmaxxing-agent-vlm-weight-space-backdoor-research.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
