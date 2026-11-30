# BINNY: public beta of a multi-model reverse-engineering harness

Category: Applications and clients · Other AI-assisted work
Record date: 2026-11-30
Stage: Related project

BINNY's October 16 announcement introduces a public-beta agent harness for reverse engineers and security researchers: a framework organizing model tools and execution workflows. October 19 candidates from @ainotesus at 12:59 and @QingQ77 at 13:47 explain that BINNY is not the model. Users connect Claude, GPT, DeepSeek, Qwen or local models to read decompiled functions, strings and imports, producing a report draft through a triage/investigate/draft loop. The purpose is reducing repetitive binary research, not replacing human acceptance review.

Earlier supplementary reading checked the public openbin-ai/binny README at commit 000b6aca8c9d266b38252470102ac16c98575cd8, dated October 18 at 00:28 Beijing time. It documents STIX 2.1 malware classification, local Ghidra decompilation, per-step autosave/resume, token budgets, three autonomy levels and draft-report review. Go implementation and AGPL-3.0-or-later are project-documentation statements. The README retains older wording calling the repository private; platform status is not inferred from that. BINNY supports OpenBin/OpenAPK projects and local files. Local processing without upload does not mean the model provider receives no findings.

The README describes scripts running in Docker without networking, with read-only root and sample mounts, dropped capabilities and resource limits. Only documentation was checked: no installation, build, sample execution or container-boundary test was performed. Isolation safety, report accuracy, universal model compatibility and successful analysis of a specific target are not certified. The older entry's lack of public project and license contents was previously corrected, without claiming a source-code implementation audit. REA remains unconfirmed. The supplementary README is earlier project background, not a new candidate post.

At 22:18:50 Beijing time on November 30, 2026, @OpenBinAI announces BINNY as an orchestrator with six specialists, each having its own prompt, tools and fresh context. Supplementary author-thread reading identifies Siggy for first-sweep triage, Twine for strings and IOCs, Trace for call paths and source-to-sink tracing, Hex for crypto/config decryption and unpacking, Dex for Android, and Parity for confirming, downgrading or rejecting findings before reporting. A mission is a saved, reorderable pipeline of steps with checkpoints and tasking, run through /investigate in the terminal or Desktop. Desktop can also address an individual specialist, whose answer joins the shared thread. The project continues to claim support for user-selected cloud or local models.

The six roles, missions and Parity are new author feature descriptions, not six independent reproductions or a report-accuracy experiment. New-version source, installation, sample execution and specialist isolation were not checked. Earlier documentary limitations remain, and October 2026 documentation is not automatically implementation evidence for November features.

October 16 candidate snapshot: 96 likes, 3,548 views, 9 reposts; attention is not feature validation.
Sealed November 30 candidate: 2 likes, 328 views, 2 reposts, 1 reply. Six roles are feature claims; mission execution and review quality were not tested.

## Sources

- [BINNY public-beta announcement](https://x.com/i/status/2110767491286716525)
- [October 19 candidate: STIX, Ghidra and checkpoints](https://x.com/i/status/2112045894359027776)
- [October 19 candidate: Go harness, user-supplied models and budgets](https://x.com/i/status/2112057908573675756)
- [Public README: analysis loop, sandbox design and licensing statement](https://github.com/openbin-ai/binny/blob/000b6aca8c9d266b38252470102ac16c98575cd8/README.md)
- [OpenBinAI announces six-specialist orchestration, November 30, 2026 at 22:18:50 Beijing time](https://x.com/i/status/2127407005870739838)
- [Supplementary author thread: six specialist roles, November 30, 2026 at 22:18:51 Beijing time](https://x.com/i/status/2127407009649791245)
- [Supplementary author thread: mission pipelines and /investigate, November 30, 2026 at 22:18:51 Beijing time](https://x.com/i/status/2127407012405469451)
- [Supplementary author thread: Desktop questions and shared thread, November 30, 2026 at 22:18:52 Beijing time](https://x.com/i/status/2127407015458980156)
- [Supplementary author thread: continued cloud/local model support, November 30, 2026 at 22:18:52 Beijing time](https://x.com/i/status/2127407017576833203)

[中文](../binny-agentic-reverse-harness.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
