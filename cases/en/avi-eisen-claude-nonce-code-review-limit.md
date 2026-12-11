# Claude misses a nonce issue: Avraham Eisenberg reports a code-review failure and firmware-visibility limits

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-11
Stage: Analysis test

At 21:03:24 Beijing time on December 11, 2026, Avraham Eisenberg (@avi_eisen) reports asking Claude to inspect nonce-generation code with existing hints. It still failed to find an issue reported by others and insisted generation was secure. A nonce is a one-time value used in cryptographic operations such as signing. This is a failed attempt to understand existing code and its analytical blind spots, not a new cryptographic break. The quoted target is not named in the obtainable text; same-day wallet news is not used to guess Ledger or a firmware version.

The author says Claude speculated that the issue might lie in closed firmware it could neither fetch nor decompile because it is sent only to devices. This is a model hypothesis, not a confirmed root cause. In a supplementary author reply at 21:05:27, he says a slight hint suffices to identify an issue in Coldcard, even with Opus 4.8, but replicating the attack is harder. Available materials, hints and difficulty are not controlled between targets. No model accuracy, wallet-security ranking or successful key recovery follows.

The post and conversation were retrieved. Other users' nonce-bias and attack-path suggestions remain speculation and are not adopted as validation. The examined code, chat transcript, firmware and actual output were not obtained. No wallet, signature or key was accessed. The main post is the window candidate; the author's follow-up only supplements the same experiment. REA use is unspecified.

Sealed December 11, 2026 candidate: 32 likes, 8,888 views, 0 reposts, 4 replies; not a model success rate or exploit count.

## Sources

- [Candidate: Avraham Eisenberg reports Claude missing a nonce issue, December 11, 2026 at 21:03:24 Beijing time](https://x.com/i/status/2131374290008166647)
- [Supplementary author reply: a slight hint identifies the Coldcard issue, but replication is harder, 21:05:27](https://x.com/i/status/2131374804754166142)

[中文](../avi-eisen-claude-nonce-code-review-limit.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
