# pyDOCK: Claude-assisted Fortran docking-engine reimplementation, not prospective drug validation

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-21
Stage: Related project

At 16:00:52 Beijing time on December 21, 2026, BioAI Frontier (@BioAIFrontier) describes UCSF Shoichet Lab's pyDOCK: Claude Code (Opus 4.6) assisted in reimplementing the Fortran 77 molecular-docking program DOCK 3.8 in Python to reduce computing and local-storage requirements for large virtual screens. The model received original source, documentation and staged numerical tests; researchers reviewed and corrected its code before profiling performance. This is a source-available, behavior-preserving reimplementation related project, not recovery of an unknown algorithm from binaries.

The report separates scoring, conformational sampling and energy minimization, claiming a 2–3.5-fold speedup on the same AMD EPYC CPU across twelve extensively sampled targets. Precomputed ligand conformations are streamed in batches from the cloud instead of storing the full library locally. Reported retrospective GPCR campaigns screen 14.6 million compounds for the α2A receptor on one MacBook in about 28 hours, 51.4 million for TAAR1 on two in three days, and 93.8 million for dopamine D4 on three in seven days, including downloads. Only approximately 67.8 million of the 93.8 million were successfully scored; input volume is not completed scoring. The eleven-core M3 Pro comparison with roughly forty cluster cores is an estimated throughput comparison, not general hardware equivalence.

Across 42 DUDE-Z targets the report claims 99.95% of docking poses differ by less than 0.1 Å RMSD, 99.63% of scores agree within ±0.001 kcal/mol and 99.99% within ±0.01 kcal/mol, with identical enrichment factors at 1% and 5%. Among historical hits recoverable by original DOCK under the current conditions, pyDOCK recovers 13/13, 12/13 and 57/59, totaling 82/85. This is neither a success rate for every compound nor prospective drug discovery. The post explicitly identifies an unreviewed bioRxiv preprint, retrospective reproductions of earlier campaigns and no new prospective experimental validation.

Supplementary retrieval confirmed the presenter and image captions. Paper and source short links were not expanded, numerical artifacts were not checked and software was not run. Performance, open-source availability and agreement remain the presenter's account of research results, not independent reproduction here. REA participation is not inferred.

December 21 sealed candidate: 50 likes, 4,384 views, 10 reposts, 7 replies. Supplementary attribution checks do not replace this engagement snapshot.

## Sources

- [BioAI Frontier describes pyDOCK reimplementation, benchmarks and research limits, December 21, 2026 at 16:00:52 Beijing time](https://x.com/i/status/2134922032152261010)

[中文](../pydock-claude-fortran-dock38-reimplementation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
