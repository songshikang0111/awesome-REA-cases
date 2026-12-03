# TapeSwarm: AI writes generators while tools verify equivalent circuits and reduce BCD depth

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-03
Stage: In progress

At 15:38:35 Beijing time on December 3, 2026, Blonskr (@Blonskr) reports the previous day's TapeSwarm circuit search and reconstruction. The goal is to preserve function while reducing depth, gate count or overall cost, not recover a particular chip's original layout. The author describes 500 concurrent compute units in 25 teams, splitting circuits into overlapping sliding-window block, region and integration tasks. Most teams concentrate on new records while five free teams retain other search paths to avoid a shared local optimum.

The author reports 40,603 direction assignments and 14,301 submissions, of which 14,275 circuits reportedly passed server-side all-input verification. Listed contributions are 9,023 AI block rewrites, 1,818 AI whole-task reconstructions and 3,425 whole-task walks. These sum to 14,266, nine short of the stated correct total. The post does not explain the gap; no missing category or reconciled accounting is invented. Submissions are not necessarily distinct problems. Fingerprint-before-circuit submission, signed accounting and traceability are project claims without the corresponding ledger or logs.

Instead of hand-writing netlists, AI proposes structures and writes generator programs using fast adders, compressor trees and small-function exact-synthesis tools. Tools handle generation, line-by-line verification and depth calculation. The author claims millisecond-scale tool steps and a reduction from 160,000 to under 10,000 tokens per block, but supplies no model version, billing records or reproducible timings. Concrete reported results include one output of a two-digit BCD (binary-coded decimal)-to-binary problem falling from nine layers to five, and a separate same-cost change reducing critical gates from 61 to 54. These are different metrics and do not establish improvement for every output or task.

The author also reports 45 new equal-cost, structurally different relay-tree nodes, 2,628 new shared-memory entries and 21,391 process records, explicitly acknowledging a gap from the intended final result and unresolved economic rules. Retrieval of the same original post confirmed attribution and full text only. No public repository, netlist, complete input domain, equivalence proof or raw test records were obtained. Author-reported all-input validation is not independent reproduction or an optimality proof. No target program was run here.

December 3 sealed snapshot: 81 likes, 3,700 views, 18 reposts, 22 replies. Retrieval confirms attribution and text without replacing that snapshot.
The stated correct-circuit total exceeds the three contribution subtotals by nine, unexplained in the post. Performance, cost and equivalence figures are all project-reported.

## Sources

- [Blonskr's TapeSwarm circuit reconstruction and reported verification, December 3, 2026 at 15:38:35 Beijing time](https://x.com/i/status/2128393446130102709)

[中文](../tapeswarm-ai-equivalent-circuit-reconstruction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
