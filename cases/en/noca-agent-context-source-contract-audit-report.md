# Do NOCA's agent manuals match its code? zhangsheng reports static auditing and a blinded-test design

Category: Applications and clients · REA use unconfirmed
Record date: 2026-12-20
Stage: Analysis test

At 18:54:31 Beijing time on December 20, 2026, @zhangsheng5w posts a detailed audit account of the NVIDIA/NOCA desktop computer-use agent framework. It asks whether sandbox and credential-isolation claims match deployment scripts and whether natural-language manuals fed to agents match actual execution paths. The author reports retrieving c0b61d3, with 3,918 tracked files and 81.66 MB, without executing the target, and designing preregistered 3×3 blinded ablations across nine single-commit copies.

The author reports static risks involving shell-interpolated passwords, readable target-side environment configuration, relaxed X11 access, Linux lock-file races and mutable Actions tags. No code, reproduction records or vendor confirmation was inspected here. These are not established successful exploits, real-key leaks or impacts on every deployment. This account summarizes defensive audit subjects without attack payloads.

The specific agent-context reconstruction problem is a reported 69 executor routes, with 45 absent from actions.md embedded in the Go CLI and 44 absent from a skill package. The author also counts 137 documentation files totaling roughly 2.66 MB and 9,141 claims, categorizing most as replaceable by code or mechanical contracts and leaving only four sentences, 424 bytes, of deduplicated irreducible judgment. All counts and classifications belong to the author, not an inventory here. The article gives no model, tasks, results table or preregistration artifact for the nine runs. The design does not establish improved efficiency or accuracy, nor that all judgments were AI-produced.

Retrieval confirms attribution and complete wording only. The linked repository was not resolved, the short commit not checked, and no code inspected, audit run or framework installed. Retained as an analysis report related to AI execution boundaries and reverse reconstruction of agent context. The extent of AI assistance in auditing and REA use are unspecified, so the tool label is unknown.

Sealed candidate: 5 likes, 2,192 views, 2 reposts, 3 replies. c0b61d3, 69/45/44 routes and 424 bytes are unchecked author counts; experiment artifacts were not obtained.

## Sources

- [zhangsheng5w's NOCA static-audit, documentation-route comparison and blinded-test-design account, December 20, 2026 at 18:54:31 Beijing time](https://x.com/i/status/2134603347554353334)

[中文](../noca-agent-context-source-contract-audit-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
