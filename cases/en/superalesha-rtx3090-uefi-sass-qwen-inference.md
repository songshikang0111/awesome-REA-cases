# Qwen from a 528 KB UEFI file: Alexey Fateev reports bare-metal RTX 3090 SASS inference

Category: Hardware and interoperability · REA use unconfirmed
Record date: 2026-12-03
Stage: Related project

At 01:44:35 Beijing time on December 3, 2026, Alexey Fateev (@superalesha) reports a single 528 KB UEFI file using x86-64 NASM and Ampere SM86 SASS to run Qwen3.6-35B-A3B with 64K context without Linux, nvidia.ko, CUDA or libc. The related research is taking over GPU initialization, page tables and native instructions. AI is primarily the inference workload; the post does not credit AI with analysis or coding, so REA classification is unknown.

The author says BOOTX64.EFI parses VBIOS, boots NVIDIA's signed R610 GSP firmware through BAR0, sets up GMMU v2 page tables and streams 20.5 GB of GGUF over BlockIO. A 1280×800 TUI has a monitoring HUD, and the same file implements Intel e1000 TCP/IPv4, DHCPv4 and HTTP SSE for a LAN OpenAI-compatible API and web chat. He reports 19,778 SASS slots checked by nvdisasm with zero violations: a claimed check, not a proof of semantic correctness.

Against llama.cpp CUDA on the same RTX 3090, three-run means are reported as Qwen3.5 tg64 224.55 versus 153.51 and pp512 5,610 versus 5,111; Qwen3.6 222.14 versus 154.43 and 5,754 versus 5,273. The post claims 46%/44% decode and 9.8%/9.1% prefill gains, plus 204–234 tok/s in LAN chat. Full configuration, quantization accounting, logs and comparison revision were not obtained; these do not generalize to every GPU or model. The author's zero-disk-space phrase does not mean weights need no storage: 20.5 GB must still be supplied.

Retrieval confirms attribution and full text. MIT licensing, an ISO builder and RTX 4090/5090/AMD porting guides remain post claims; a repository location, license text and guide verification were not obtained. No UEFI, firmware or GPU code was executed. Guides do not establish support on other cards.

Sealed candidate: 1,390 likes, 43,917 views, 119 reposts, 126 replies. Neither dissemination nor author benchmarks are validation by this collection.

## Sources

- [Alexey Fateev's original RTX 3090/UEFI/SASS report, December 3, 2026 at 01:44:35 Beijing time](https://x.com/i/status/2128183560922444243)

[中文](../superalesha-rtx3090-uefi-sass-qwen-inference.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
