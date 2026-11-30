# HuB-J: infer judge preferences from human/model disagreements, then test same-content style edits

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-11-30
Stage: Analysis test

At 17:28:55 Beijing time on November 30, 2026, @leo114119 introduces HuB-J research into why LLM judges prefer some rejected answers. Supplementary reading examined Koo et al.'s Auditing the Judge, arXiv:2611.33065v1, originally November 24, 2026, from Yonsei University and Microsoft Research Asia. This is pre-window primary evidence, not another candidate. The target is interpretable stylistic preference mechanisms inferred from human/model disagreement, not weight recovery or service circumvention.

The paper collects 1,830 cases where all five judges agree with one another but disagree with human labels, splitting 1,464/366 for discovery training/testing. With multiple human annotations, only at least 50% agreement is required, not unanimous human rejection. Another all-judge/human agreement set provides 100 calibration and 500 held-out cases. GPT-4o is the default generator for factors and style rewrites of rejected responses. Semantic preservation is a goal checked separately through human and embedding evaluations; swapping candidate order mitigates position bias. Judges are GPT-4o, Haiku 4.5, Gemini 3 Flash Preview, Qwen-Plus and DeepSeek V3.2.

At calibration-selected factor intensities, held-out mean flip rates are 28.6% for Comprehensive List, 19.6% for Implementation Focus and 15.4% for Professional Tone. GPT-4o's list entry is 39.4%. Training-free regression calibration reportedly corrects an average 31.8% of bias-driven preference deviations, not all judging errors or a 31.8-percentage-point accuracy gain. The paper notes model-based discovery, injection and judging can propagate biases, entail extra calls and require human preference labels; semantic checks do not remove every error. Methods, tables and limitations were read statically, not rerun. Retained as an attributed research analysis-test.

Sealed candidate: 11 likes, 892 views, 0 reposts, 5 replies. The 28.6% is a five-judge held-out mean and 31.8% a bias-correction share, neither measured here.

## Sources

- [leo114119 relays HuB-J preference research, November 30, 2026 at 17:28:55 Beijing time](https://x.com/i/status/2127334047500447910)
- [Supplementary primary paper v1, November 24, 2026: data, human labels, Table 3 and limitations](https://arxiv.org/html/2611.33065v1)

[中文](../hub-j-llm-judge-style-bias-discovery-calibration.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
