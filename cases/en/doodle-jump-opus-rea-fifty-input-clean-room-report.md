# Doodle Jump clean-room promotion: an unverified report of moving from 49 to 50 matching inputs

Category: Games and preservation · REA
Record date: 2026-12-09
Stage: Needs verification

At 02:17:15 Beijing time on December 9, 2026, a quote-post promotion claims Opus 5.5 rebuilt the platform-jumping behavior of Doodle Jump clean-room in one evening. Its REA workflow starts with a plan and configuration backup, labels trace findings as observations, inferences or unknowns, follows calls with xref, then writes a behavior-only SPEC.md without addresses or copied code. Implementation follows the specification for landing and jumping, spring multipliers and breaking brown platforms.

The post gives narrative examples including game.js:212, onLand() setting vy and a spring multiplier of 1.5× the jump. It claims 412 xref calls and counts 40 observations, 16 inferences and six unknowns. Brown-platform breaking remains an inference in the text; these counts do not establish recovery of the full game. Its comparison plan feeds the same 50 inputs to original and rebuild: 30 normal, ten edge and ten malformed. It first describes 49/50 with a low-severity divergence on score +12, then says completion requires a rerun at 50/50 and zero divergences. The headline's full match is the post's claimed final outcome, not a test performed by this collection.

A closing prompt specifies authorized targets, behavioral specifications and test gates, but supplies no original version, sample, repository, SPEC.md, run logs or per-input results. Whether the detailed narrative is a recorded run or a workflow illustration cannot be established. One evening, over 25,000 stars and local-only/no-upload claims were not independently checked here. This collection accessed no target and ran neither game nor tests. Fifty finite inputs do not prove whole-game equivalence, and a clean-room label does not itself establish legal compliance. Retained as an unverified promotional report, not a reproduced achievement.

December 9, 2026 sealed snapshot: 34 likes, 476 views, 6 reposts, 8 replies. The 50/50 result, one evening and model name are post claims; no test artifacts were obtained.

## Sources

- [Doodle Jump REA clean-room workflow and 50-input comparison promotion, December 9, 2026 at 02:17:15 Beijing time](https://x.com/i/status/2130366109874290751)

[中文](../doodle-jump-opus-rea-fifty-input-clean-room-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
