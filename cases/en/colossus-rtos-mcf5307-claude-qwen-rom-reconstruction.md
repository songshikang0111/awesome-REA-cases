# Reviving Colossus RTOS: Claude/Qwen-assisted ColdFire emulation and missing-ROM reconstruction

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-15
Stage: Needs verification

At 16:49:25 Beijing time on December 15, 2026, a long Chinese post relays Miron Vranjes's (Reddit u/MironV) revival of Colossus RTOS. He and three classmates wrote the C++ system for the University of Waterloo's ECE354 course in 2008, running on a Freescale ColdFire MCF5307 board. With board and original ROM lost but code and binaries remaining, the article credits Claude and Qwen-assisted software archaeology: JavaScript CPU-opcode emulation and reconstruction of missing ROM from kernel system calls.

The post points to a browser site and describes switching between a GCC 3.4.6-built 2008 binary and a 2026 expansion with preemptive tasks, IPC, an editor, Snake, BASIC, Z-Machine and a stories260K story model. Supplementary retrieval only confirms that the site returns a page; no emulator or feature was exercised. The article reports 16 MB RAM, roughly 260,000 parameters, per-row INT8 quantization, fast inverse square root and RoPE lookup tables, with one word every 2–4 seconds. These are the commentator's reports, not original-board, FPGA or collection benchmarks, and word is not a checked token unit.

Hardware MAC instructions, fully integer Softmax, IPC-linked Zork/LLM narration, load-controlled temperature, speech synthesis and a learned scheduler in the latter half are suggestions, not implemented features. Original development records, ROM diffs, instruction coverage and compatibility comparisons were not obtained. Unique original-ROM recovery and equivalence of all applications are not established. Only the complete candidate and a static web response were read, without downloading or executing target code. REA use is unspecified; status remains unverified.

Sealed candidate: 1 like, 372 views, 0 reposts, 2 replies. Eighteen years is the article's 2008–2026 background, not development time.

## Sources

- [Long Colossus RTOS/Claude/Qwen software-archaeology report, December 15, 2026 at 16:49:25 Beijing time](https://x.com/i/status/2132759926410010979)
- [Supplementary project site; only a static response checked, original content date unverified](https://rtos.mironv.com/)

[中文](../colossus-rtos-mcf5307-claude-qwen-rom-reconstruction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
