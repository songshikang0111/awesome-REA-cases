# binary_auditor.py on a Colab T4: Yeadon reports Qwen4 generating an ELF/Mach-O static-audit script

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-07
Stage: Needs verification

At 15:32:24 Beijing time on December 7, 2026, Yeadon (@Yeadon1214) reports a concrete reverse-engineering-tool generation test in a Google Colab usage article. He describes running SC117's community Qwen4-35B-A3B UD-IQ2_XS on a T4, putting a 12 GB core on the GPU and a 10 GB auxiliary table in RAM, then reaching 30.83 tk/s after fixing runtime-library paths and other setup issues. Deployment and speed are his reports, not tests here; audio and lip-sync projects in the article are not merged into a reversing result.

The actual prompt requests a legal-security-audit Python script to statically scan ELF/Mach-O for high-entropy sections, suspicious dynamic-library imports and anti-debugging checks such as ptrace/sysctl, producing structured JSON. The author reports 2,897 tokens in 1 minute 33 seconds and a standard-library-only script named binary_auditor.py, with no refusal. This records a specific tool-building attempt, not correctness inferred from compliance, nor entropy automatically proving encryption.

The article provides no complete auditable script, reproducible binary sample, architecture/format coverage, output JSON, false-positive/negative evaluation or demonstrated execution. Its 2.93 CU balance change covers three services that evening, not this reverse-engineering task's cost. Successful detection, deobfuscation and vulnerability discovery are not invented. REA is unmentioned. Colab was not started, weights downloaded, generated code run or a target scanned here. Recorded as an unverified report.

Sealed candidate: 0 likes, 108 views, 0 reposts, 0 replies. The 1 minute 33 seconds, 2,897 tokens and 30.83 tk/s are author reports, not detection performance.

## Sources

- [Yeadon's Colab article: Qwen4 binary_auditor.py generation test, December 7, 2026 at 15:32:24 Beijing time](https://x.com/i/status/2129841440788505022)

[中文](../yeadon-colab-qwen4-binary-auditor-generation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
