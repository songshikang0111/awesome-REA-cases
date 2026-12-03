# Reading X ranking code with Claude: loop0hole on engagement-bait labels, reply exemptions and negative-feedback weights

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-03
Stage: Analysis test

At 19:18:37 Beijing time on December 3, 2026, loop0hole (@loop0hole) describes in Portuguese reading a new release of X's open recommendation code with Claude, reporting 211 files and roughly 15,000 added lines. The aim is to explain home-feed ranking and spam behavior from public code, not recover every model weight or prove changes to every user's live feed.

The author says X checks engagement-bait labels for replies, shares and clicks on the top 200 candidate posts, excluding corresponding predicted engagement scores when labeled. Mutual replies and shares are each described as worth 20 points. However, the final ranking configuration is not public: activation is the author's inference, explicitly unconfirmed. A new spam-label exemption reportedly covers an author replying to someone else's reply to them, not replying to themselves; large accounts were already exempt. The predicted negative-feedback weight reportedly changes from -53.07 to -55.72 while likes remain 0.708, described as equivalent to 78.7 likes. This weights predicted disinterest, not a fixed per-click penalty. The November 19/24 label timeline remains author-reported, not confirmed live configuration.

At 20:46:01 that day, a Spanish post by PabloEvans0 repeats the same 211-file analysis and says they read releases with Claude. Retrieval confirms a different account: it is not a loop0hole follow-up or independent experiment. It elaborates the language-testing claim previously confined to the Portuguese introduction: new original posts from accounts below 50,000 followers may be tested near position sixteen with strangers, now limited to readers of the post's language, in a claimed first-two-hours or 200-view window. Emoji/image-only posts potentially losing that opportunity is the writer's inference. The post also says followers who mute an account no longer get its post notifications. Built-but-disabled features reportedly include a 70% reduction for stranger posts with unusual repost/click ratios, retaining only the highest-ranked copy of a shared image, and a completion score for videos over thirty seconds that is present in the formula but weighted zero. Disabled paths are not live behavior; this post also explicitly lacks the final public switch.

The older Portuguese attribution and Claude credit were confirmed; the Spanish post supplies narrative detail, not independent corroboration of figures. A pinned revision, full diff, sessions, production experiments and independent review were not obtained. No account backend or feed was operated here.

Older Portuguese sealed candidate: 0 likes, 18 views, 0 reposts, 0 replies. Weights, file counts and activation speculation are author reports.
Spanish sealed candidate: 2 likes, 956 views, 1 repost, 1 reply; attributed to PabloEvans0, without checked source or production configuration.

## Sources

- [loop0hole's Portuguese account of reading X's open algorithm with Claude, December 3, 2026 at 19:18:37 Beijing time](https://x.com/i/status/2128448817313751509)
- [PabloEvans0's Spanish account of the same subject, December 3, 2026 at 20:46:01 Beijing time; not an original-author follow-up or independent validation](https://x.com/i/status/2128470813791998329)

[中文](../loop0hole-claude-x-feed-ranking-source-analysis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
