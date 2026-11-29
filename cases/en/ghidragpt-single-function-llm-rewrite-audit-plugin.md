# GhidraGPT: single-function LLM explanations, name/type rewriting and bounded audits

Category: Applications and clients · Other AI-assisted work
Record date: 2026-11-29
Stage: Related project

At 11:52:03 Beijing time on November 29, 2026, a Japanese post introduces GhidraGPT: analysts can invoke an LLM from Ghidra's Decompiler or Listing view instead of copying functions into another application. Supplementary reading covers weirdmachine64/GhidraGPT's README at 364e3f51e97736bea752132a2db06f8c7a6a10e4, crediting Mohamed Benchikh. The commit is dated July 22, 2026 at 13:45:28 UTC and v1.4.0 was released at 13:46:38 UTC. Both are pre-window background, not a release on the candidate's date.

The docs list Explain for function summaries; Rewrite for inferred function/variable names, parameter types, prototypes and comments written into the database; and Audit for likely security issues, with streamed responses in a dedicated console. Each action uses only the current function's decompiled C. There is no cross-function dataflow, call graph or whole-program analysis. Audit supplies leads to verify, not sound static analysis or vulnerability proof. Ten provider types include OpenAI, Anthropic, Gemini, Cohere, Mistral, DeepSeek, Grok, OpenRouter, local Ollama and a generic OpenAI-compatible interface; equal model performance is not implied.

Requirements are Ghidra 12.1.x, JDK 21+ and Maven; compatibility is declared against the Ghidra version used to build the extension, not tested here on other versions. The README warns that local API keys receive light XOR obfuscation, not encryption, recommending protected access and rotatable keys. The v1.4.0 release notes list a type-coercion fix, a JSON Lines edit stream and comments anchored to real instruction addresses. This documents a release, not independent verification of fixes.

Included as a related project helping analysts read functions and annotate databases, not as successful reversing of a specific target. REA is unmentioned. This collection read only documentation and release metadata, installed no plugin, accessed no keys, called no models, changed no Ghidra database and reran no tests.

Sealed candidate: 1 like, 102 views, 0 reposts, 0 replies. No task-time or accuracy comparison.
Audit output and automatic name/type writeback require human review. Writeback capability is not proof of semantic correctness.

## Sources

- [Japanese GhidraGPT introduction, single-function limits and key-storage warning, November 29, 2026 at 11:52:03 Beijing time](https://x.com/i/status/2126886884819488870)
- [Pre-window pinned README, committed July 22, 2026 at 13:45:28 UTC](https://github.com/weirdmachine64/GhidraGPT/blob/364e3f51e97736bea752132a2db06f8c7a6a10e4/README.md)
- [Pre-window v1.4.0 release notes, July 22, 2026 at 13:46:38 UTC](https://github.com/weirdmachine64/GhidraGPT/releases/tag/v1.4.0)

[中文](../ghidragpt-single-function-llm-rewrite-audit-plugin.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
