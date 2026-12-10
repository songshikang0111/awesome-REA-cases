# Claris firmware-source taint research: LLM-recovered constraints and 167 reported vulnerabilities

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-10
Stage: Analysis test

At 11:45:42 Beijing time on December 10, 2026, Tanat Tonguthaisri (@gastronomy) shares the abstract of When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code. Claris addresses the difficulty of recovering externally reachable sources and precise taint flows from firmware binaries by analyzing source during vendor development. Included as reversing-related semantic and constraint-recovery research, not recovery of source from closed firmware.

The abstract says LLMs model complex data structures, boundary constraints and project-specific sanitization, converting semantics into checkable constraints. Backward constraint analysis checks whether candidate sources are reachable from exposed services; agent-based symbolic verification checks feasible source-to-sink paths. Evaluation covers 36 firmware codebases from five vendors and six device types, comparing SaTC, FirmAgent, Semgrep, CodeQL and models including Claude-Opus-4.7 and Codex-5.5.

On a manually validated subset, it reports finding 707 of 762 ground-truth sources, 92.8% recall and 92.9% precision. The best traditional baseline reportedly finds 349 at 35.3% precision; an asserted 53.0% F1 improvement is not identified as relative percentage or percentage points. It also reports 167 real vulnerabilities at 90.3% precision, versus 47 for FirmAgent, 28 for OctopusTaint, 16 for Claude and 19 for Codex; 132 previously unknown vulnerabilities include 38 assigned CVEs. These figures are not treated as independent sets to add together.

The complete candidate abstract was read and attribution retrieved. The full paper, source, dataset, manual labeling rules, baseline configurations and CVE inventory were not inspected, and nothing was rerun. Metrics, vulnerability confirmation and CVE attribution remain researcher claims in an abstract, not validation by this collection; support for all vendor devices or binary inputs is not inferred. REA is not mentioned.

December 10, 2026 sealed snapshot: 0 likes, 1 view, 0 reposts, 0 replies. Abstract figures were not retested here and the 38 CVEs were not individually checked.

## Sources

- [Tanat shares the Claris paper abstract and evaluation figures, December 10, 2026 at 11:45:42 Beijing time](https://x.com/i/status/2130871552467968475)

[中文](../claris-llm-iot-source-taint-constraints.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
