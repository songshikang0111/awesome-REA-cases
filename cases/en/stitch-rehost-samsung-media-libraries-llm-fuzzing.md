# STITCH Rehost: rebuild Samsung media libraries with Ghidra and an LLM, then constrain wrong-but-compilable code against the binary

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-03
Stage: Analysis test

At 19:32:32 Beijing time on December 3, 2026, MobileHackingLab (@MobileHackLab) introduces STITCH Rehost. Samsung media libraries ship as binaries, while upstream STITCH requires source for instrumentation. Ghidra decompiles, a generator repairs declarations and data layout, an LLM repairs selected functions, and the result compiles for x86-64 Linux with AddressSanitizer for fuzzing. The linked Djini article is dated December 1: outside-window method evidence, not an additional candidate. The repository README was also read, pinned to ba699cb8cf804a29e2c5fe75efd9b78b03b80338, committed December 2 at 20:44:51 Beijing time. No Samsung library was downloaded or target code executed.

The main experiment targets libimagecodec.quram.so from a Galaxy S25 (SM-S931B), build S931BXXSCCZH1 with the August 5, 2026 security patch: only 282 functions and 474,684 machine-code bytes reachable through two platform JPEG entry points, excluding PNG, BMP and other formats. Three color formats and four scales over 341 JPEGs yield 4,059 reference output hashes. The reference runs the same library file on an arm64 emulator; crash ground truth runs separately on the phone. The project reports 4,059/4,059 matching outputs for standalone arm64, individual swap-ins to the original and x86-64. This is corpus-based output comparison, not recovered original source or formal all-input equivalence. The corpus never reaches 143 functions, so not every function individually passes.

Roles are separated: 200 functions retain mechanically modified Ghidra output, 38 receive LLM rewrites, 39 use instruction-level lifting, and five are fixed by hand. The model is openai/gpt-5 through OpenRouter; 133 calls costing $30.44 are project-ledger figures, not total labor cost. The fuzzing loop does not call a model. The LLM turns a NEON kernel into an incorrect scalar implementation four times before non-LLM lifting resolves it; the largest JPEG parser needs manual repair. An early build compiles all 257 files yet correctly decodes only one of 302 images and crashes on 238. Standalone whole-library tests also expose wrong stubs, showing that neither compilation nor individual swap-ins alone establish behavior.

For known-bug validation, 143 of 207 inputs reportedly crash the phone and the rebuild reports CVE-2026-21096 at the same root cause for all 143. ASan flags another 32 overflows that do not crash the phone. Neither fuzzer rediscovers this CVE in the short JPEG campaigns: seeds lack the required malformed progressive-scan combination, while x86 emulation and a 2,048-byte output cap also limit STITCH. Replaying known crashes is not credited as fresh fuzzer discovery. The candidate claims four reproduced known CVEs and four reported zero-days. The article's table lists four reproduced identifiers across JPEG, Matroska, subtitles and AVI, but its summary still says two; the pinned README link title says three zero-days rather than the article/post's four. These version discrepancies are retained, not reconciled into an independently verified total. Four zero-days are the team's claim of vendor reports awaiting fixes and disclosure, without public details. The repository says it contains no third-party binaries, decompiled code or crash inputs. Only methods and documentation were read here; no library, fuzzer or device test was rerun.

December 3 sealed candidate: 26 likes, 1,111 views, 2 reposts, 1 reply. Retrieval confirms attribution without replacing the snapshot.
4,059 outputs, 143 crashing inputs and $30.44 are project-reported; 143 functions are unreached and four zero-days undisclosed. The article summary/table and README title disagree on counts.

## Sources

- [MobileHackingLab introduces STITCH Rehost for Samsung media libraries, December 3, 2026 at 19:32:32 Beijing time](https://x.com/i/status/2128452319020822613)
- [Supplementary Djini author article, dated December 1, 2026; outside-window methods, tests and limitations](https://djini.ai/posts/stitch-rehost-samsung-zero-days/)
- [Pre-window pinned README, committed December 2, 2026 at 20:44:51 Beijing time; title counts differ from the article](https://github.com/mobilehackinglab/stitch-rehost/blob/ba699cb8cf804a29e2c5fe75efd9b78b03b80338/README.md)

[中文](../stitch-rehost-samsung-media-libraries-llm-fuzzing.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
