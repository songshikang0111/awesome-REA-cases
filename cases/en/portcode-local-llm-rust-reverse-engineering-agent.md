# PortCode: local-model Rust ports with evidence gates, but scripted demonstrations are not model benchmarks

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-22
Stage: Related project

At 03:25:36 Beijing time on December 22, 2026, a candidate introduces LakoMoor/portcode, a local/self-hosted-model terminal agent for reverse engineering and Rust ports, advertised as Port anything to Rust, with proof. Supplementary reading uses README at commit 3782da30a809baf33b7afc397532a8edccc60f84, dated November 21, 2026 at 02:00:32 Beijing time. It is earlier project documentation, not another candidate.

The README describes pinning original-program fingerprints, an append-only ledger of observations/inferences/unknowns, slice-by-slice ports and comparisons against original golden outputs. Parity includes numeric tolerances, PNG differences and differential fuzzing; build and behavior gates must pass separately before stopping, and edits reopen gates. External-observation clean-room and disassembly/emulation deep modes list Ollama, LM Studio, llama.cpp, vLLM and engines including Kuna. Listed tools do not prove compatibility with every model or target, and the clean-room label is not legal certification.

Crucially, it explicitly says the UI and wordstat example use a scripted-replay model and end-to-end tests use a scripted server. Specific DeepSeek/Qwen releases have not been benchmarked; this is alpha software. With proof denotes artifacts and comparisons here, not general formal equivalence. Dependencies were not installed, tools not executed and tests not rerun. REA is unmentioned; retained as a related project.

## Sources

- [PortCode local-model reverse-engineering/Rust-port introduction, December 22, 2026 at 03:25:36 Beijing time](https://x.com/i/status/2135094352586383485)
- [Earlier pinned README: scripted demonstrations, evidence gates and alpha limits, November 21, 2026 at 02:00:32 Beijing time](https://github.com/LakoMoor/portcode/blob/3782da30a809baf33b7afc397532a8edccc60f84/README.md)

[中文](../portcode-local-llm-rust-reverse-engineering-agent.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
