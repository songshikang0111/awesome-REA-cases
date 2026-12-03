# Reading X ranking code with Claude: loop0hole on engagement-bait labels, reply exemptions and negative-feedback weights

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-03
Stage: Analysis test

At 19:18:37 Beijing time on December 3, 2026, loop0hole (@loop0hole) describes in Portuguese reading a new release of X's open recommendation code with Claude, reporting 211 files and roughly 15,000 added lines. The aim is to explain home-feed ranking and spam behavior from public code, not recover every model weight or prove changes to every user's live feed.

The author says X checks engagement-bait labels for replies, shares and clicks on the top 200 candidate posts, excluding the corresponding predicted engagement scores when labeled. Mutual replies and shares are each described as worth 20 points. However, the final ranking configuration is not public: activation is the author's inference, explicitly unconfirmed. The author also describes a new spam-label exemption for an author replying to someone else's reply to them, not replying to themselves; large accounts were already exempt.

The predicted negative-feedback weight reportedly changes from -53.07 to -55.72 while likes remain 0.708, described as equivalent to 78.7 likes. This weights the predicted probability of disinterest, not a fixed penalty per click. The introduction also claims new posts from accounts below 50,000 followers are initially tested with same-language readers, but the supplied body does not elaborate its evidence. All numbers and the November 19/24 label timeline remain attributed to the author, not confirmed live configuration. Original-post retrieval confirms identity and Claude attribution. A pinned code revision, complete diff, model session, production experiment and independent review were not obtained. No account backend or feed was operated here.

Sealed snapshot: 0 likes, 18 views, 0 reposts, 0 replies. Weights, file counts and activation speculation are author reports.

## Sources

- [loop0hole's Portuguese account of reading X's open algorithm with Claude, December 3, 2026 at 19:18:37 Beijing time](https://x.com/i/status/2128448817313751509)

[中文](../loop0hole-claude-x-feed-ranking-source-analysis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
