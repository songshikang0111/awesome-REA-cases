# llm.asm bare-metal GPU inference: Qwen4 hot-reload reports and a correction to Linux comparison boundaries

Category: Hardware and interoperability · REA use unconfirmed
Record date: 2026-12-06
Stage: Related project

At 07:01:05 Beijing time on December 6, 2026, Yisaner relays a single RTX 3090 running a model from motherboard firmware. Replies at 07:01:21 and 07:01:54 describe 64K context in about 22G VRAM, more than 140 characters per second, Tiny C and hot reload, explicitly without validating the author's work. Another candidate at 07:47:22 names llm.asm and claims Qwen4-35B, 150 tok/s, 26,641 SM86 SASS instructions and zero scheduling violations, then suggests industry deployments and prices. Those suggestions are not existing customers, revenue or production auditability guarantees. Identical copy at 07:54:56 is not an independent reproduction.

Supplementary research locates alesha-pro/llm.asm and reads its README at ac8685a0aa4b676d90ecd4ad006153501ab0cf0c, committed December 6, 2026 at 07:02:56 Beijing time. This is background documentation for the candidate's project, not another candidate or a test here. It lists flagship Qwen4-35B-A3B with UD-IQ4_XS and an 11 GiB PLE table, 64K FP16 KV, 22,398/24,576 MiB total RTX 3090 usage, 145–150 tok/s short-context decode, a 153.5 peak and 3,093 pp512. Its reported 26,641 SASS slots with zero violations do not establish semantic correctness or full-model validation. Tiny C actually compiles a Standard-C subset into bounds-checked eight-byte bytecode, with 32 KiB each of code/data, a 500,000-step guard and sixteen RAM file slots. Promotional wording does not mean arbitrary native C programs or unrestricted kernel modification. Model-written apps and themes use AI but do not establish AI participation in the original GPU reversing.

Earlier evidence is retained: at 01:44:35 Beijing time on December 3, 2026, Alexey Fateev (@superalesha) reports a single 528 KB UEFI file using x86-64 NASM/SM86 SASS for Qwen3.6-35B-A3B with 64K context, without Linux, nvidia.ko, CUDA or libc. He describes VBIOS parsing, NVIDIA's signed R610 GSP firmware booted through BAR0, GMMU v2 page tables, 20.5 GB GGUF streamed over BlockIO, a 1280×800 TUI and Intel e1000 TCP/IPv4, DHCPv4 and HTTP SSE for a LAN interface. He then reported 19,778 SASS slots checked by nvdisasm. New docs still invoke signed GSP firmware: no driver does not mean no NVIDIA firmware. Model input is still required; zero disk does not mean weights need no storage.

The old post reports three-run means against llama.cpp CUDA on the same RTX 3090: Qwen3.5 tg64 224.55 versus 153.51, pp512 5,610 versus 5,111; Qwen3.6 222.14 versus 154.43 and 5,754 versus 5,273. It claims 46%/44% decode and 9.8%/9.1% prefill gains, plus LAN chat at 204–234 tok/s. The pinned README now explicitly assigns Qwen3.5's 224.55, 5,609.5 and 46.3%/9.8% to Linux Static ELF, separately listing UEFI Qwen3.5 at 194–226 tok/s. Correction: the earlier 46% is not established bare-metal-versus-CUDA improvement. New Qwen4's 145–150 is not a comparable regression experiment against the older model. How the old Qwen3.6 numbers relate to the new table is unexplained; they remain older claims rather than silently renamed or merged measurements.

Repository docs provide an MIT declaration, UEFI ISO build examples and links to RTX 4090/5090/AMD porting guides. License text, implementation, logs and guide validation were not reviewed. Full configuration, quantization, prompt lengths and comparison revisions still do not support an independent rerun. No build, UEFI boot, firmware or GPU execution occurred; porting guides do not establish support on other cards. Retained as a related project reconstructing GPU initialization and instructions, with REA classification unknown, not an independently validated driver replacement or AI-assisted reversing success.

December 3 sealed candidate: 1,390 likes, 43,917 views, 119 reposts, 126 replies. Historical dissemination snapshot retained, not validation.
December 6 sealed candidates respectively: 0 likes/11 views/0 reposts/2 replies and 1 like/43 views/0 reposts/1 reply. Roughly 6,000 stars, 150 tok/s and commercialization benefits were not independently checked.

## Sources

- [Alexey Fateev's original RTX 3090/UEFI/SASS report, December 3, 2026 at 01:44:35 Beijing time](https://x.com/i/status/2128183560922444243)
- [Yisaner's bare-metal RTX 3090 retelling and thread, December 6, 2026 at 07:01:05–07:01:54 Beijing time](https://x.com/i/status/2129350374134055259)
- [llm.asm Qwen4/hot-reload retelling and non-factual sales suggestions, December 6, 2026 at 07:47:22 Beijing time](https://x.com/i/status/2129362024551632935)
- [Supplementary pinned README, committed December 6, 2026 at 07:02:56 Beijing time: separate bare-metal/Linux static-ELF tables, restricted bytecode and model distinctions](https://github.com/alesha-pro/llm.asm/blob/ac8685a0aa4b676d90ecd4ad006153501ab0cf0c/README.md)

[中文](../superalesha-rtx3090-uefi-sass-qwen-inference.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
