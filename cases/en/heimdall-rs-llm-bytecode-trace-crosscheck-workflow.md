# heimdall-rs with agents: decompile unverified contract bytecode and cross-check execution traces

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-17
Stage: Related project

At 18:16:15 Beijing time on December 17, 2026, a four-tool Web3 security introduction specifically proposes Rust-based heimdall-rs for EVM contracts without verified source: decompile bytecode, decode transactions and read traces before giving them to Claude Code or Codex. It also claims optional LLM decompiler post-processing. The target is deployed-contract program behavior, not blockchain cryptographic algorithms. The other tools, Medusa, DeFiHackLabs and LiteSVM, are presented as general fuzzing, historical-incident reproduction and state-sandbox tools, without independent AI reversing projects; no separate cases are created for them.

Supplementary reading of Jonathan Becker's Jon-Becker/heimdall-rs README at 9de15de029ac1128c7c7566672d472f104a9747a, committed October 10 at 04:24:14 Beijing time, predates the window and identifies the project and six capabilities: disassembly, control-flow graphs, decompilation, storage dumping, calldata decoding and transaction-trace decoding. That README does not demonstrate the candidate's claimed LLM post-processing method or evaluation. AI integration and limitations remain attributed to the commentator, not accuracy validated by documentation.

The post warns that heavy inline Yul, obfuscated control flow or L2-specific precompiles can produce non-recompilable pseudocode, recommending original traces for cross-checking and rejecting heuristic names as original source. This is a concrete workflow suggestion, not a successful analysis of a particular contract or a confirmed vulnerability. No address, inputs/outputs, model revision, latency or accuracy is provided. No tools were installed, RPC accessed, PoC run or on-chain transaction executed. REA is not mentioned.

Sealed candidate: 0 likes, 55 views, 0 reposts, 0 replies. Other tools' star counts and 925 incidents are not this tool's reversing performance.

## Sources

- [heimdall-rs/LLM/trace cross-checking within a four-tool introduction, December 17, 2026 at 18:16:15 Beijing time](https://x.com/i/status/2133506552057221226)
- [Supplementary pinned README, committed October 10, 2026 at 04:24:14 Beijing time, before the window: project identity and tool scope](https://github.com/Jon-Becker/heimdall-rs/blob/9de15de029ac1128c7c7566672d472f104a9747a/README.md)

[中文](../heimdall-rs-llm-bytecode-trace-crosscheck-workflow.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
