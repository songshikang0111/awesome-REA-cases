# Ablation v3.3.0: multi-ISA static analysis and optional local LLMs; repeatability is not semantic proof

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-21
Stage: Related project

An existing source at 03:53:05 Beijing time on October 25, 2026, introduces Ablation as an AI-assisted reverse-engineering framework. October 26 lookup found Ablation-Tool/ablation and its framework/LLM Analyst Loop README; later documentation does not backdate every capability to October 25. This is not the historical same-name Pintool tool. Binary context and session caches retain functions, cross-references and prior analysis; a bounded LLM loop selects tools, names functions, reconstructs structures and proposes vulnerabilities. Disassembly, IR/control/dataflow, symbolic/taint analysis, version comparison, exports and multiple architecture modules are listed for authorized targets.

At 19:55:59 on October 27, Dan Kornas (@DanKornas) describes natural-language function search, hypotheses with competing interpretations/confidence and cross-target learning. Earlier reading of README commit e42766f96238ed037f138960814c87b95e7d8ad7, dated 18:46:41 that day, confirms Semantic Code Search, Vulnerability Hypothesis Tracking, Evidence Scoring & Validation, and Cross-Target Learning entries: vector-ranked functions, cross-session state, expected-information-gain probes and approved adapters, and reuse of productive findings/queries/vendor sink patterns while discarding unproductive ones. Mechanism documentation is not module acceptance or evidence of the same vulnerability in a new target.

At 01:54:48 on November 2, Nicholas Michael Kloster (@showxlate) introduces GUIAI: humans keep decisions while AI does analysis, with visual memory of targets, sources, unknowns and explored paths to reduce history reconstruction after session changes or compaction. A source at 23:27:41 on November 3 distinguishes the Ablation framework from GEM (Graphics Environment Manager), its graphical environment/shared Lab UI: AI proposes probabilistically; Ablation/GEM executes, records and verifies deterministically, under human direction and judgment. Calling this bicameral cooperation is a design description, not proof that deterministic execution makes model inferences correct. GEM is not assumed to be identical to, or a renaming of, GUIAI.

At 05:43:57 on December 18, a self-described developer claims Ablation works with any AI agent, listing Kimi k3, Google Antigravity, Codex and Claude, with a specific instruction to use Claude 4.6. They also claim a token-conserving native AI, free availability and optimization for disabled users, without MCP, Ghidra or IDA. Model names and version requirements follow the post, without verification of all agents or an inferred reason for the Claude limitation. No compatibility matrix, accessibility standard, token comparison, concrete target or analysis result is supplied. Any does not establish universal compatibility or accessibility certification, and free does not establish that external model calls cost nothing. Sealed author attribution is empty, so identity with the earlier Nicholas attribution is not assumed.

The v3.3.0 introduction at 19:14:46 on December 21 emphasizes pure-Python multi-ISA static binary analysis without target execution. It claims over forty CPU ISAs, listing x86/x64, ARM/ARM64, PPC32/64/LE, SPARC/64, MIPS, IA-64, PA-RISC, DEC Alpha, s390x, VAX, m88k and x86-16. Formats include HP-UX SOM, AIX XCOFF/BFF/<bigaf>, Tru64 Alpha ECOFF, OS/2 LX, Win16 NE, OpenVMS BACKUP/PCSI, z/OS AMATERSE/GIMDTS/REXX, macOS Fat Mach-O and ELF ET_REL kernel modules. Claimed mechanisms include 1999 Nielson three-queue SCC dataflow, Edmonds-Karp CFG min-cut slicing, optional Qwen4 plus Ollama local LLM triage and SHA-384 Merkle receipts. Listing support is not per-architecture acceptance. The post's two-pass byte-identical proofs (DIFF_RC=0, STDERR=0B) at most claim repeatable output, not correct analysis semantics, safe handling of every format or zero cost.

Both earlier Nicholas lookups only confirmed attribution; demos, GUI implementation, tokens and time were not tested. The December 21 update relies only on announcement text, without rechecking old documentation or short links. No installation, targets, module/architecture counts, benchmarks, CVEs, standards badges, Cisco PSIRT adoption or real-world results were validated. Retained as a related project, not universal decompilation success, safety certification, efficiency improvement or REA integration.

The existing source belongs to the October 25, 00:00–04:00 window. This update uses a new candidate, not a rereview of the historical queue.
No tools, CVEs, adoption, standards compliance or support counts were independently verified. REA is unspecified.
October 27 candidate snapshot: 0 likes, 374 views, 0 reposts. Documentation entries do not establish independently verified analysis capability.
November 2 GUIAI candidate snapshot: 5 likes, 147 views, 4 reposts. The memory/navigation design has no efficiency test here.
November 3 GEM candidate snapshot: 0 likes, 1 view, 0 reposts. Deterministic execution does not guarantee correct model proposals.
December 18 sealed candidate: 0 likes, 55 views, 0 reposts, 0 replies. Compatibility, token savings and accessibility are poster claims without comparative tests.
December 21 v3.3.0 sealed candidate: 0 likes, 57 views, 0 reposts, 0 replies. ISA/format lists and two-pass agreement are announcement claims without acceptance testing.

## Sources

- [Existing source: Ablation AIARE introduction, October 25 at 03:53:05](https://x.com/i/status/2114082773392929214)
- [Earlier supplementary context: Ablation-Tool/ablation public README and module links](https://github.com/Ablation-Tool/ablation)
- [October 27 candidate: Dan Kornas on semantic search, hypothesis tracking and cross-target learning](https://x.com/i/status/2115049870092354024)
- [Supplementary pinned README: documentation commit at 18:46 Beijing time, October 27, 2026](https://github.com/Ablation-Tool/ablation/blob/e42766f96238ed037f138960814c87b95e7d8ad7/README.md)
- [Nicholas introduces GUIAI visual investigation memory/navigation, November 2, 2026](https://x.com/i/status/2116952108314263921)
- [Nicholas explains Ablation/GEM and human/AI roles, November 3, 2026, 23:27:41 Beijing time](https://x.com/i/status/2117639859514785863)
- [Self-described developer on multiple agents, native AI and accessibility, December 18, 2026 at 05:43:57 Beijing time](https://x.com/i/status/2133679618578161791)
- [v3.3.0 multi-ISA static analysis and local LLM announcement, December 21, 2026 at 19:14:46 Beijing time](https://x.com/i/status/2134970832363364473)

[中文](../ablation-tool-ai-reverse-engineering-framework.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
