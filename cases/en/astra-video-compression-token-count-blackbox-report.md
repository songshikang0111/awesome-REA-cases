# Black-box Astra video compression: an author reports exact token predictions on every test clip

Category: Algorithms and feature recovery · REA use unconfirmed
Record date: 2026-12-18
Stage: Analysis test

At 02:21:19 Beijing time on December 18, 2026, an English post says its author may have reverse-engineered GPT-6.3 Astra's video compression. The proposed rule greedily pairs adjacent frames from left to right, keeps the first intact and computes SSIM (structural similarity) over 32×32 patches in the second. Patches scoring above 0.95 are dropped, but the top-left and bottom-right patches are always retained. The author compares this with DIVE-Bench's GRT and says token-count predictions matched every test video exactly.

A Chinese candidate at 12:05:52 that day repeats the rules and additionally claims videos constructed on that basis make Astra misjudge consistently. This is a new publisher claim about model-input behavior, not an observed result here. No crafted samples, misjudgment task, trial counts, frequency or independent reproduction are supplied. It does not establish a general vulnerability across versions.

This is a black-box investigation of AI video-input processing and metering, not an official compression specification or recovered original source. The post links a blog, pseudocode and corner cases, but these were not obtained. It gives no test-video count, dimensions, sampling settings, complete metering records or independent reproduction. Equal token counts do not uniquely identify an implementation or establish coverage of all videos. The product name follows the author's wording without official-version verification; the author is not conflated with the researchers tagged. AI assistance in the analysis is unspecified and REA is unknown. No model was called, videos uploaded or code executed. Outcomes are attributed only to the author.

English post: 53 likes, 3,410 views, 2 reposts, 4 replies; Chinese post: 102 likes, 5,595 views, 18 reposts, 2 replies. Both are sealed December 18, 2026 circulation snapshots; clip count and misjudgment frequency are unspecified.

## Sources

- [Author's Astra video-compression rules and token-prediction comparison, December 18, 2026 at 02:21:19 Beijing time](https://x.com/i/status/2133628622401601651)
- [Chinese rules and crafted-video misjudgment claim, December 18, 2026 at 12:05:52 Beijing time](https://x.com/i/status/2133775729540342175)

[中文](../astra-video-compression-token-count-blackbox-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
