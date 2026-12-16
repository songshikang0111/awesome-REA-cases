# Cold audit of a mosaicked address challenge: finding a real suffix is not recovering its pixels

Category: Algorithms and feature recovery · REA use unconfirmed
Record date: 2026-12-16
Stage: Analysis test

At 22:50:01 Beijing time on December 16, 2026, a Chinese reply revisits a six-character address-image challenge from about an hour earlier. It claims the real suffix ec1321 was found in 0.18 seconds and checked for nonce 4 and zero balance. Its crucial correction is that locating the real address does not mean those characters were recovered from the mosaic. The poster says a cold audit of calib_6char.png found no real suffix under the mask: pixels immediately right of the character 1 at y=12..17 and the baseline at y=24..29 were pure white 250. They allege the last twenty characters were replaced with the fake string ab0e576a32c192e4a00d before masking.

These are the candidate author's audit claims. Images, search code, chain-query logs and the challenger's confirmation were not obtained, so deception, timing scope and wallet state are not independently established. AI/DePix is challenge context without a documented LLM call; REA is unknown. Retained as an evidence-boundary case about recovery claims, not reading deleted information, obtaining keys or controlling funds. No wallet was accessed, enumeration run or image processed.

Candidate: 22 likes, 1,427 views, 1 repost, 1 reply. Timing, nonce and pixel findings were not retested.

## Sources

- [Reply auditing the six-character address challenge's suffix and pixels, December 16, 2026 at 22:50:01 Beijing time](https://x.com/i/status/2133213060848558371)

[中文](../mosaic-address-challenge-false-suffix-cold-audit.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
