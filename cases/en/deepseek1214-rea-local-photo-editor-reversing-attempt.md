# DeepSeek 1214 with REA on a photo editor: from a three-hour expectation to reported 1.5-hour static findings

Category: Applications and clients · REA
Record date: 2026-12-22
Stage: In progress

At 23:45:27 Beijing time on December 21, 2026, an author reports DeepSeek 1214/REA research on an unnamed photo editor, listing forty layers, all 6/6 experts, native MXFP4+FP8 weights, four enclosures with 512 GB VRAM and 8,280 T FP4, a custom Rust/CUDA/TMR inference engine rather than vLLM/SGLang, and 90–125 tokens/s. Finishing within three hours was then an expectation. No quantization and official-equivalent intelligence are not controlled capability measures; native low-precision weights and the no-quantization wording are not silently reconciled.

A December 22 follow-up quote post at 01:06:28 claims completion in 1.5 hours with DeepSeek 1214 and REA. It instead describes native BF16 experts, four LazyCat AI compute enclosures, Thor T5000, 512 GB and 8,280 T, at 85–130 tokens/s. Listed tools are REA, Ghidra, pefile, objdump, strings and c++filt, with disassembly of several binaries taking substantial time. These remain the author's figures, not silent replacement of earlier configuration claims or certification of hardware/precision.

Concrete observations are a Qt5/CEF application, Baidu PP OCR v5 and most AI features making vendor-cloud requests. Upgrading to v6 is a suggestion, not an implemented upgrade. Uploads on every edit lack traffic logs; most features does not establish every path.

The software name, revision, authorization scope, function output, specification, reconstructed code and task tests remain absent. The 1.5 hours is an author's research-completion claim, not recovery of every editing feature, a replacement app, authorization removal or offline AI. REA, the inference engine and target were not run here. Status remains in progress with unverified evidence limits.

Earlier sealed snapshot: 19 likes, 2,426 views, 0 reposts, 1 reply; follow-up: 79 likes, 7,799 views, 8 reposts, 4 replies. The three-hour expectation and 1.5-hour report are not independent timing.

## Sources

- [DeepSeek 1214/REA photo-editor research and local-inference configuration report, December 21, 2026 at 23:45:27 Beijing time](https://x.com/i/status/2135038948888248774)
- [Follow-up report of 1.5 hours, Qt5/CEF and cloud features, December 22, 2026 at 01:06:28 Beijing time](https://x.com/i/status/2135059337060253933)

[中文](../deepseek1214-rea-local-photo-editor-reversing-attempt.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
