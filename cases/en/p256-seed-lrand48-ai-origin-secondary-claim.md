# Tracing the P-256 seed: unverified secondary claims involving AI, a 1997 timestamp and lrand48

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-04
Stage: Needs verification

At 23:26 Beijing time on December 4, 2026, a post comparing secp256k1 and P-256 parameter transparency claims an October 2026 research team used AI to trace the P-256 seed to a computer timestamp on August 16, 1997 fed into lrand48, producing result 1,842. It claims reproduction in under a second with a dozen or so lines. The post also admits insufficient explanation for skipping equally eligible candidate 876 and for selecting the curve's base point.

The target is the generation history of cryptographic parameters, not private-key recovery. No team, paper, model, exact seed/time encoding, code or test vectors are provided. Dates and sequence positions are the candidate's account of earlier research, not a new experiment in this window. Its claim that seed manipulation for a backdoor has largely been excluded is not accepted as a mathematical conclusion on this evidence. Simple parameters also do not automatically establish security of a complete cryptosystem. No reproduction code, random sequence or original study was verified here.

Sealed: 0 likes, 143 views, 0 reposts, 0 replies. The 1,842, 876, date and one-second timing are unverified secondary claims, not independent reproduction.

## Sources

- [Secondary claim of AI-assisted P-256 seed tracing and unresolved details, December 4, 2026 at 23:26 Beijing time](https://x.com/i/status/2128873491885895793)

[中文](../p256-seed-lrand48-ai-origin-secondary-claim.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
