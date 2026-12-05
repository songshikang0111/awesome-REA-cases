# Tracing NIST curve seeds: unverified AI/lrand48 accounts, now with three reported timestamp pairs

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-05
Stage: Needs verification

At 23:26 Beijing time on December 4, 2026, a post comparing secp256k1 and P-256 transparency claims an October 2026 team used AI to trace the P-256 seed to an August 16, 1997 computer timestamp fed into lrand48, yielding result 1,842 and reproducible in one second with a dozen or so lines. It admits that skipping equally eligible candidate 876 and selecting the curve base point remain unexplained. Dates, positions and timing are the old post's account, not an experiment in this window.

The new candidate at 05:32:40 on December 5 credits its explanation to Grok and the research to Claude. It lists P-256 seed c49d360886e704936a6678e1139d26b7819f7e90, timestamp 871696354 (claimed 1997-08-16 01:52:34), 1,842 retries; P-224 seed bd71344799d5c7fcdc45b59fa3b9ab8f6a948bc5, 891607927 (claimed 1998-04-03 12:52:07), 7,026 retries; and P-384 seed a335926aa319a27a1d00896a6773a4827acdac73, 872952608 (claimed 1997-08-30 14:50:08), 2,688 retries. No timezone is specified. Hex strings and time mappings are preserved exactly as supplied, without validating encoding, length, time conversion or the random sequence. The post interprets this as generating seeds until a curve meets the criteria and contrasts Bitcoin's secp256k1. This remains a model-assisted secondary explanation, not an original research record.

The target is parameter-generation history, not private-key recovery. No team, original paper, prompts, exact lrand48 calls/seed encoding, executable code or test vectors are supplied. More precise numbers do not resolve candidate 876 or the base-point question in the earlier account. The older post largely excludes a backdoor; the new opening instead calls this an AI break of an NSA backdoor. Neither is adopted as a cryptographic conclusion: tracing parameters neither discovers nor breaks a backdoor, automatically proves system security, nor excludes every risk to Bitcoin. No code, original study or independent reproduction was checked here.

Older sealed candidate: 0 likes, 143 views, 0 reposts, 0 replies. The 1,842, 876 and one-second claims remain unchecked.
December 5 sealed candidate: 0 likes, 23 views, 0 reposts, 0 replies. Three seed/timestamp/retry sets are recorded as supplied, without validation.

## Sources

- [Secondary claim of AI-assisted P-256 seed tracing and unresolved details, December 4, 2026 at 23:26 Beijing time](https://x.com/i/status/2128873491885895793)
- [Relayed Grok explanation: Claude, three NIST curve seeds and timestamps, December 5, 2026 at 05:32:40 Beijing time](https://x.com/i/status/2128965736081056203)

[中文](../p256-seed-lrand48-ai-origin-secondary-claim.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
