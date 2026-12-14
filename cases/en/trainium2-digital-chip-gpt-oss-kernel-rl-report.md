# Without Trainium2 hardware: Pranav models a digital chip from AWS docs for kernel-training rewards

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-14
Stage: Needs verification

At 15:51:21 Beijing time on December 14, 2026, Pranav Viswanath (@pranavxviswa) describes training gpt-oss-20b for whitecircle's global challenge. Unable to obtain a Trainium2 instance, the author reports reverse-engineering AWS's public documentation into a digital chip reproducing public silicon performance profiles to microseconds, then using it as a reinforcement-learning reward to generate faster Trainium 2 kernels. The reversed target is documented performance behavior, not measurements or physical extraction from an acquired chip.

The author reports faster-kernel attempts increasing from 2.3% to 65%, outperforming Kimi K3.1 Pro and beating AWS's own kernel on gpt-oss decode attention. Attempt counts, workload distribution, profile-fitting errors, training/evaluation separation and hardware retesting are not specified. Fitting public profiles does not establish prediction accuracy on unseen programs, and these wins must not be presented as Trainium2 hardware comparisons.

A new candidate at 16:00:36 repeats the same project and percentages but describes reproducing public profiles to nanoseconds, whereas the earlier original says microseconds. Both sources are retained without silently adopting the stronger claim. No error table, measurement method or hardware test explains the unit change; it is not evidence of improved accuracy or a move to real hardware.

Retrieval confirmed attribution and full wording of the earlier post; the new one was read as supplied. The project short link, source and training logs were not examined, and no simulator, model or kernel was run. Retained as an unverified report of a concrete reverse-modeling and training project, not independently validated hardware simulation. REA is not mentioned.

## Sources

- [Pranav's Trainium2 digital-model and gpt-oss-20b training report, December 14, 2026 at 15:51:21 Beijing time](https://x.com/i/status/2132382922766180730)
- [New report on the same project describes profile precision as nanoseconds, December 14, 2026 at 16:00:36 Beijing time](https://x.com/i/status/2132385250181255216)

[中文](../trainium2-digital-chip-gpt-oss-kernel-rl-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
