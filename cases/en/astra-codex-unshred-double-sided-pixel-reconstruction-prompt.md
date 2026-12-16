# Unshred prompt: an Astra/Codex idea for double-sided pixel reconstruction and a virtual blind test

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-16
Stage: Needs verification

At 05:56:26 Beijing time on December 16, 2026, a long English post says thijs demonstrated Astra 6.3 reconstructing shredded documents and derives a test prompt for GPT-6.3 Astra in Codex from that demonstration. The target is reconstructing an unknown number of potentially double-sided personal documents from top and bottom photos of one shred layout. The specified input uses P-4 cross-cut shreds roughly 4 by 38 mm, a transparent sheet and four colored alignment dots. Requested outputs are page images, per-shred positions and confidence, a report of leftovers and uncertainty, and an assembly replay. This is a research-specification idea, not a record of scans or software completed by the poster.

The prompt first calls for a virtual shredder test with hidden ground truth using a photo, form, invoice and card. It then mirrors and aligns the back image, segments pieces, corrects lighting and uses cutter-tooth shape to estimate orientation and height before learning offsets between neighboring columns. Join scoring learns adjacency probabilities from artificial cuts inside intact pieces and combines front/back evidence. Assembly grows from mutually consistent triangular neighbors and undoes conflicting merges. Finally, the model reads candidate pages to suggest joins, but pixels must confirm them. Generative filling, retyping and treating blank pieces as evidence are forbidden; uncertain pieces should leave gaps.

Sub-half-pixel alignment error, at least 95% correct joins and placement of 90% of printed shreds are requested acceptance conditions, not measured outcomes. The candidate supplies no scans, code, test denominator, outputs or actual report. The thijs demonstration and linked material were not read and the poster's identity is not supplied. A derived prompt is not the original author's algorithm, an independent reproduction or proof that arbitrary shredded documents can be recovered. No documents were processed, prompt executed or dependencies installed here. REA is not mentioned.

Supplied snapshot: 25 likes, 2,930 views, 2 reposts and 7 replies; this does not establish that the prompt was run.

## Sources

- [Unshred test prompt derived from a thijs demonstration, December 16, 2026 at 05:56:26 Beijing time](https://x.com/i/status/2132957982648340509)

[中文](../astra-codex-unshred-double-sided-pixel-reconstruction-prompt.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
