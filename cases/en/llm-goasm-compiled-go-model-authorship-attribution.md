# LLM-GoAsm: attributing compiled Go assembly to a model, with 64.32% reported ensemble accuracy

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-15
Stage: Analysis test

At 19:58 Beijing time on December 15, 2026, lingxuan zhu (@ZhuLingxuan) introduces LLM-GoAsm, using AI classifiers to infer which model generated Go code from assembly. Supplementary reading checks the abstract and submission history of arXiv:2612.22549v1 by Richard A. Dubniczky, Lajos Balkányi, Tamás Bisztray and Norbert Tihanyi. The original submission was December 14, 2026 at 15:49:54 UTC, before this window: an original source for the candidate's research, not another candidate.

The abstract describes 5,000 compilable programs from GPT-5 Mini, Gemini 2.5 Flash, Grok Code Fast, Llama 4 Scout and Qwen 3 Coder, across 1,000 task/modifier combinations derived from 327 tasks. Four representations are source, source-linked assembly, simplified source-linked assembly and non-optimized simplified assembly. Five traditional classifiers and six fine-tuned transformers are compared with sliding-window/long-context strategies. Source-level Longformer reaches 90.21%; assembly reaches roughly 60%, with the highest individual classifier at 60.96% without optimization. XGBoost plus a fine-tuned CodeT5 encoder reaches 64.32% on simplified assembly, 5.1 percentage points above its stronger individual component. Distinct representations and configurations are not one accuracy measure.

These are paper-reported five-class model attribution results against a 20% random baseline, not proof of human identity, infringement, responsibility or attribution to arbitrary unseen models. Full-text splits, leakage controls, cross-compiler behavior and optimization generalization were not audited. The abstract says data, training scripts and analysis code are available through an Open Science appendix; that appendix was not checked and classifiers were not run. Reading the post and abstract does not turn partial stylistic survival into reliable general forensic attribution.

Sealed candidate: 0 likes, 3 views, 0 reposts, 0 replies. Accuracy is paper-reported, not rerun here.

## Sources

- [lingxuan zhu relays LLM-GoAsm, December 15, 2026 at 19:58 Beijing time](https://x.com/i/status/2132807382292168799)
- [Supplementary arXiv v1 abstract, originally submitted December 14, 2026 at 15:49:54 UTC, before the window](https://arxiv.org/abs/2612.22549v1)

[中文](../llm-goasm-compiled-go-model-authorship-attribution.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
