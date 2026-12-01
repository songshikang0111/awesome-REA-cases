# CoT-Factory: synthesizing reasoning backward from agent actions, not recovering a closed model's true thoughts

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-01
Stage: Analysis test

A Chinese introduction at 15:57:52 Beijing time on December 1, 2026 attributes CoT-Factory to JD and Tsinghua University's Shenzhen International Graduate School. It conditions on target actions to synthesize chains of thought from closed-agent trajectories or human histories lacking explicit reasoning. The goal is reasoning-training material from existing behavior without rebuilding environments or rerunning tasks. This reconstructs explanations of behavior, not model weights or true hidden thoughts.

The post describes Tree-SFT sharing historical prefixes, supporting roughly 260,000 tokens, reducing computation to 1/11.51 and training from 471 to 85.89 GPU-hours. Action-conditioned CFG guides generation toward a known action, while structured verification checks facts, logic, historical evidence and action consistency so future outcomes are not treated as known. Reported candidate acceptance is 89.36% at Pass@1 and 99.84% at Pass@8, not task success. On Terminal-Bench 2.1, Qwen3.5-4B reportedly rises from 18.35% to 26.96%, compared with 28.46% under original-CoT supervision, a reported comparison rather than a universal ceiling.

Other reported changes are VITA-Cross 10% to 19%, AutomationBench 19.71% to 27.23%, and DeepPlanning 21.25% to 23.96%. All figures are secondary claims. The paper, code, data splits and full evaluation were not obtained; prompts, compute conditions and retest variance were not checked. No training or benchmark execution occurred here. A plausible synthetic explanation is not the original actor's true reasoning. REA is unmentioned.

Sealed candidate: 3 likes, 74 views, 0 reposts, 2 replies; all training and benchmark figures are secondary research reports.
A new account at 16:53:36 Beijing time on December 1 cites arXiv:2611.37703 and says CoT-free fine-tuning reduces 4B TB-2.1 avg@3 from 18.35% to 3.33%. It reports 70,724 branch steps from 1,341 trajectories, three epochs on sixteen B200s and CFG w=2; synthesis costs 623 GPU-hours versus Forward's 1,243. Average recovery across eight benchmarks is reportedly 68.12%/64.24% for 4B/9B, with GAIA falling 1.82/3.88 percentage points. Validation is limited to synthetic trajectories and v1 has no released code or weights; neither paper reading nor reruns occurred here. Sealed snapshot: 5 likes, 216 views, 0 reposts, 12 replies.

## Sources

- [Chinese secondary account of CoT-Factory's method and benchmarks, December 1, 2026 at 15:57:52 Beijing time](https://x.com/i/status/2127673520956309684)
- [New account: CoT-free degradation, GAIA declines and synthetic-trajectory limitation, December 1, 2026 at 16:53:36 Beijing time](https://x.com/i/status/2127687547090608499)

[中文](../cot-factory-action-conditioned-reasoning-reconstruction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
