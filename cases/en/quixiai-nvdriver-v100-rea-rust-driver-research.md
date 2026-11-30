# nvdriver: Eric Hartford credits REA for V100 driver research; the project reports a Rust rebuild and hardware comparisons

Category: Hardware and interoperability · REA
Record date: 2026-11-30
Stage: In progress

At 05:29:12 Beijing time on November 28, 2026, Eric Hartford (@QuixiAI) introduces QuixiAI/nvdriver. Unable to use NVIDIA's open driver on V100s, he reverse-engineers it to gain control of driver behavior and explicitly thanks morluto's REA. He says he fixed it and attributes restrictions on older hardware to a push for upgrades. That commercial motivation is his interpretation, not verified vendor intent; lack of support is not automatically deliberate throttling.

Supplementary reading uses commit 6543601569a1af4a9da65b84ec458ba65635caeb, dated 07:59:02 Beijing time that day. Its README describes reconstructing a no_std Rust kernel core with a small Linux C adapter against NVIDIA 580.178.04's nv-kernel.o_binary, targeting behavioral, register and ABI compatibility with unmodified CUDA userspace and stock companion modules. It reports 82 Unicorn binary oracles, 2,096 controls and 6,288 multi-state cases, plus stock-driver comparisons on eight physical Tesla V100-SXM2-32GB cards in disposable VFIO VMs, claiming no differences for CUDA, PyTorch/NCCL, llama.cpp and other workloads. An oracle here uses the original binary's execution as a reference, not an independent audit.

A four-GPU PyTorch report at the same commit marks passed, device_count 4 and device_name Tesla V100-SXM2-32GB, listing PyTorch 2.5.1+cu124, cuDNN 9.1.0, NCCL 2.21.5, collective digests and clean_unload=true. This is a project-submitted record; its environment and stock comparison were not checked through execution here. The support matrix labels Maxwell, Pascal and Turing through Blackwell as offline HAL/Unicorn checks; non-Volta and display-attached hardware still need live testing, and Tegra is unsupported. Different README sections also retain different offline-check counts; no single total establishes all-path coverage.

The November 30, 14:35:44 candidate describes performance, clocks and architecture coverage. Supplementary reading checked README at ca94124c0ffd89b8a67ae90a6e7c1e80c4532305, committed November 30 at 04:38:17 Beijing time, before the candidate and not a separate candidate. Against stock 580.178.04, its table reports single-GPU 768MiB STREAM Triad at 821.85 to 1,041.72GB/s, labeled +26.8%; 512MiB D2D at 819.01 to 1,013.65GB/s, +23.8%; FP16 GEMM at 97.69 to 107.17TFLOPS; and llama.cpp pp512 at 31,067 to 34,884tok/s. Two-GPU NVLink bidirectional/unidirectional bandwidth is 96.98/48.49GB/s versus 94.0/48.1. Separate eight-GPU bare-metal results list aggregate STREAM at 8,334.1GB/s, DDP Transformer at 497,072tok/s and layer-split llama.cpp pp512/tg128 at 30,169.8/492.28tok/s. Eight-GPU throughput is not single-GPU performance or proof of every application speeding up.

The new docs explicitly raise default V100 HBM2 from 877.5 to 1,107MHz with dynamic P0 boost: these are not same-clock, software-only comparisons. The introduction separately says 26.2%, unlike the table's 26.8%; each is retained in its own context, not silently unified. CUDA Graph 50-operation replay is also listed at 80.20 microseconds versus stock 76.17, contradicting universal speedup claims. Although the matrix now extends through Rubin, Maxwell/Pascal and Turing through Rubin explicitly await physical testing; live eight-card verification concerns Volta. The docs' safety, rollback and thermal-protection claims are not a safety audit by this collection.

Status remains in progress, without claiming every GPU works, complete feature equivalence or production safety. No driver was installed, kernel module loaded, target binary downloaded or repository code executed here. New figures are project-documentation reports, not measurements here, and do not erase the earlier four-GPU report's independent-verification limits.

November 28, 2026 sealed candidate: 21 likes, 2,403 views, 5 reposts, 1 reply. Repository validation figures are project reports, not reproductions by this collection.
Sealed November 30, 2026 candidate: 16 likes, 1,108 views, 4 reposts, 0 replies. Higher-clock performance is not a same-clock comparison; other architectures await live testing.

## Sources

- [Eric Hartford's V100/REA research account, November 28, 2026 at 05:29:12 Beijing time](https://x.com/i/status/2126428149378388330)
- [Supplementary pinned README: support matrix, validation and limitations; commit November 28, 2026 at 07:59:02 Beijing time](https://github.com/QuixiAI/nvdriver/blob/6543601569a1af4a9da65b84ec458ba65635caeb/README.md)
- [Four-GPU PyTorch/NCCL project report at the same commit, not independently rerun](https://github.com/QuixiAI/nvdriver/blob/6543601569a1af4a9da65b84ec458ba65635caeb/reports/final-7cd1-pytorch-nccl-4gpu-rust.json)
- [Secondary account of nvdriver performance, clocks and architecture coverage, November 30, 2026 at 14:35:44 Beijing time](https://x.com/i/status/2127290465120907666)
- [Supplementary pinned README: performance tables and pending-hardware matrix, committed November 30, 2026 at 04:38:17 Beijing time, before the candidate](https://github.com/QuixiAI/nvdriver/blob/ca94124c0ffd89b8a67ae90a6e7c1e80c4532305/README.md)

[中文](../quixiai-nvdriver-v100-rea-rust-driver-research.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
