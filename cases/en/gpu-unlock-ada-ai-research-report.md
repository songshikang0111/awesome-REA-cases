# GPU-Unlock-Ada: an AI reverse-engineering report and public Ada tensor-throughput research

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-12
Stage: Needs verification

At 12:20:50 Beijing time on October 25, 2026, HKEPC reported JustAResearch using AI-assisted reverse engineering to study GeForce RTX 40 tensor-compute restrictions. It described GPU-Unlock-Ada as requiring neither vBIOS flashing nor a modified NVIDIA driver and listed benchmarks from the 4090 through 4060 Ti. The AI attribution in this entry comes from that report: no inspectable model conversation or clear evidence of REA use was found, and journalistic attribution is not independent project validation.

Supplementary reading on October 26 examined the public JustAResearcher/gpu-unlock-ada README. HEAD at lookup was d28c485418c3d9d034cd4bac19200bc33dd3453b, committed October 26 at 04:21 UTC. This is out-of-window documentation, not evidence already contained in the October 25 candidate. The README describes a Linux kernel module applying an SM speed-select override before the stock driver starts, followed by FLR and driver handoff. The AD102 payload and debug-booter analysis come from TOTORONG/AD103_win_unlocker; the Linux module and packaging derive from Zagitta/gpu-unlock. Upstream work is not attributed entirely to JustAResearch or AI.

The project reports RTX 4090 FP16-to-FP32-accumulate throughput increasing from 165.6 to 331.6 TF/s and BF16 from 165.5 to 330.6 TF/s. It also cites a matched owner run at the same 450W cap: FP16 instruction throughput of 160.4 to 320.4 TF/s and BF16 of 159.7 to 320.2. Real cuBLAS GEMM median FP16 gains were 12–34%; BF16 gained 16–20% at two shapes and was essentially unchanged at 4096³. A modified 48GB 4090 showed no benefit in an 8K-prefill quantized MoE serving workload, at 0.983×. These are project and owner records, not benchmarks rerun for this collection.

The media's universal full-series and broadly doubled matrix-performance framing is therefore not adopted. Public documentation requires per-card experimental opt-in for many Ada PCI IDs; some have only one tested board and laptop results differ. INT8, dp4a and scalar FP32 often remain near baseline. FP8 requires distinguishing instruction issue rate from application GEMM, accumulation mode and power limits, rather than inferring acceleration of every AI workload from one metric. Compatibility, extended stability and safety are not independently confirmed. No firmware or Windows tool was downloaded, module loaded, target code executed or local driver changed.

At 21:34:32 Beijing time on December 12, 2026, a new candidate owner reports GPU Unlock 2.0.0 on an RTX 4060 Ti 8GB (AD106), Linux Mint, kernel 7.0.0-31 and NVIDIA driver 580.173.02. FP16 reportedly rises from 45.26 to 83.64 TFLOPS, BF16 from 45.28 to 83.29, TF32 from 22.37 to 42.07 and FP32 from 13.01 to 13.08, with all numerical checks passing in two unlocked sessions. For SDXL at 1024×1024, 20 steps and ten measurements per configuration, reported medians are 9.215 to 7.085 seconds/image: 30.1% higher throughput and 23.1% less time, with the same 70°C peak temperature and 160–161W power. Qwen3 4B decoding changes from 88.92 to 89.16 tokens/s and prompt processing from 5,123.88 to 5,564.78 tokens/s, showing why tensor-throughput gains do not imply doubled LLM decoding. Totals for 100/1,000/10,000 images are median-based extrapolations, not logs of completed batches.

The owner says STOCK remains the default with a separate UNLOCK initramfs/GRUB entry, and complete power-off followed by STOCK is the intended recovery path, without vBIOS flashing or overclocking. This remains unofficial experimental software without guaranteed safety or long-term stability. Its short link was not resolved, so the exact relationship between GPU Unlock 2.0.0 and the baseline Ada project remains unconfirmed. It is appended as a new use report in the same class of unlocking research, not an assertion of an identical commit. Raw output was not checked, no module installed or firmware extracted, and benchmarks not repeated. AI-reversing attribution still comes from the older media source; no AI-analysis process is invented for this owner.

AI involvement is attributed by media, with REA unconfirmed; public documentation and owner benchmarks are not independent reproductions by this collection.
2× instruction throughput is not 2× inference; reuses TOTORONG's payload and Zagitta's module, and per-card experimental support is not universal Ada coverage.
New December 12, 2026 owner candidate: 0 likes, 139 views, 0 reposts, 3 replies. Application gains and hardware safety were not independently verified.

## Sources

- [HKEPC's AI reverse-engineering report on GPU-Unlock-Ada, October 25, 2026](https://x.com/i/status/2114210551413059771)
- [GPU-Unlock-Ada README at a fixed commit, supplementary reading on October 26](https://github.com/JustAResearcher/gpu-unlock-ada/blob/d28c485418c3d9d034cd4bac19200bc33dd3453b/README.md)
- [GPU-Unlock-Ada project entry and support scope, supplementary reading on October 26](https://github.com/JustAResearcher/gpu-unlock-ada)
- [RTX 4060 Ti owner's GPU Unlock 2.0.0, SDXL and Qwen3 comparisons, December 12, 2026 at 21:34:32 Beijing time](https://x.com/i/status/2131744512124838325)

[中文](../gpu-unlock-ada-ai-research-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
