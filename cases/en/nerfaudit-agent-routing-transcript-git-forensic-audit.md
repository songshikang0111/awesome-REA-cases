# NERFAudit: reconstruct what agents actually did from model routing, tool records and code diffs

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-08
Stage: Analysis test

A ten-project list at 22:00:01 Beijing time on December 8, 2026 describes nanogenomic/NERFAudit as an open-source forensic auditor for coding-agent downgrades. Following that candidate, this collection read the public README and the API-returned pinned commit 2fc8d06b4605a0a2a9e8947672eb0236297b8cf0f1d7ee81e7784d5314fc146c, dated December 8 at 06:11:55 UTC (14:11:55 Beijing time). It precedes the candidate and is supplementary evidence only. Zword in the same list already has a case and is not added again.

The project aims to reconstruct actual behavior from agents' externally recorded traces: compare requested and responding model IDs for routing, correlate tool calls, exit codes, AST diffs and Git history, and flag stubs, weakened tests, unwired parameters and completion claims unsupported by successful checks. The README also describes client-masked blind grading with an AI rubric to calibrate alerts. This does not recover model internals from weights, nor establish hidden routing merely from worse output.

The README reports 597 core blind-graded episodes, 356 checked against raw bytes with SHA-256, and explicitly says grading used a single read-only frontier AI verifier, without a human or multi-model agreement study yet. It acknowledges an observational production audit, workload and harness confounding, no comparable covert grading of screen-negative samples, and distinctions between limited cohorts and controlled Suite v2 runs. This records method and self-reported scale, not endorsement of intentional 'sabotage', model rankings, causal explanations or allegations about providers.

This collection read relevant README sections and public commit metadata only. It did not inspect original conversations or bills, verify every table's mathematics, or run verifiers. It accessed no local agent logs, installed no hooks, submitted no telemetry and executed no target code. Alerts, inspectable public records and independent reproduction are distinct evidence levels; status remains analysis-test.

December 8, 2026 candidate snapshot: 0 likes, 13 views, 0 reposts, 0 replies. The 597 and 356 counts are project-document figures, not episodes audited by this collection.

## Sources

- [Candidate tool list including NERFAudit, December 8, 2026 at 22:00:01 Beijing time](https://x.com/i/status/2130301373468049917)
- [Pinned public README: forensic method, blind grading and limitations; commit December 8, 2026 at 14:11:55 Beijing time](https://github.com/nanogenomic/NERFAudit/blob/2fc8d06b4605a0a2a9e8947672eb0236297b8cf0f1d7ee81e7784d5314fc146c/README.md)

[中文](../nerfaudit-agent-routing-transcript-git-forensic-audit.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
