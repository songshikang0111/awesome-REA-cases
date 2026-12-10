# lean-us-law rule reconstruction: none of 1,516 logic faults is marked proved by Lean

Category: Algorithms and feature recovery · REA use unconfirmed
Record date: 2026-12-09
Stage: Analysis test

At 22:03:31 Beijing time on December 9, 2026, the candidate article examines Lexifina's lean-us-law project reconstructing US federal law as Lean 4 rules. The target is extracting structure, references and rules from natural-language law and finding conflicts, not software decompilation. The article contrasts an earlier 2,365-logic-error claim with a later 1,516-item logic category and emphasizes that reading judgments are not semantic proofs. Federal-law scope is distinct from the baseline Lexifina tax-code entry; the old record is not rewritten.

Supplementary reading here uses pre-window commit 715f0c4dc28b577fc60adf6a6a27e456bdeb356d, dated December 8, 2026 at 18:35:07 UTC: README, results/summary.json, UsLaw/Kernel/Norm.lean and REPRODUCE.md. The repository lists 65,288 faults: 26,199 proved, 7,577 mechanical and 31,512 reading. Of 1,516 logic faults, 1,514 are reading-based and two mechanically found, with none proved. This is static checking of pinned files, not execution of lake build.

Norm keeps who/what/when/amt/scope as String and conditions/exceptions as string lists, with separate Loc reference checks. README explicitly limits proofs to structural statements about parsed text, not correctness of a reading or legal interpretation; a second reading does not become semantic proof. REPRODUCE says per-section first readings are not in the repository, while generated rules and faults retain quotes and reasons. Article claims about parser-misplaced paragraphs, withdrawn false positives and legal interpretation rules remain attributed to that article, not individually audited against official law here.

The article infers that LLMs may perform federal-law reading from the author's earlier tax work and third-party commentary. This project's model, prompts, operators and first readings were not established here, so rea is unknown rather than upgrading inference into a confirmed Claude/REA call. No target code, Lean build or full legal reconstruction was run, and not every alleged legal error was checked. This is not legal advice; static code/summary checks are not complete independent reproduction.

Sealed candidate: 5 likes, 693 views, 1 repost, 6 replies. The article's roughly 1.48 million views for the original project are neither this candidate's engagement nor correctness evidence.

## Sources

- [Candidate article on lean-us-law structure and semantic-proof limits, December 9, 2026 at 22:03:31 Beijing time](https://x.com/i/status/2130664642930176226)
- [Supplementary pinned README, commit dated December 8, 2026 at 18:35:07 UTC, before the window](https://github.com/lexifina/lean-us-law/blob/715f0c4dc28b577fc60adf6a6a27e456bdeb356d/README.md)
- [Pinned results summary by family and basis](https://github.com/lexifina/lean-us-law/blob/715f0c4dc28b577fc60adf6a6a27e456bdeb356d/results/summary.json)
- [Pinned Norm structure and reference-check source, statically read only](https://github.com/lexifina/lean-us-law/blob/715f0c4dc28b577fc60adf6a6a27e456bdeb356d/UsLaw/Kernel/Norm.lean)
- [Pinned reproduction documentation: first readings not supplied in the repository](https://github.com/lexifina/lean-us-law/blob/715f0c4dc28b577fc60adf6a6a27e456bdeb356d/REPRODUCE.md)

[中文](../lexifina-lean-us-law-semantic-proof-boundary.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
