# How Skydive sees a screen: Heng Jia reports over 400 synthetic-video comparisons of frame sampling

Category: Applications and clients · REA use unconfirmed
Record date: 2026-12-19
Stage: Analysis test

At 18:04:44 Beijing time on December 19, 2026, Heng Jia (@_HengJia) says they reverse-engineered OpenAI Skydive inside ChatGPT and performed over 400 comparisons using synthetic videos. The target is how the desktop assistant supplies visual input to its model, not a complete replacement desktop-control client. The author reports 32×32 patches, compression normally to 720p with escalation to 1080p when needed, and only the newest frame reaching the model about every 160–210 ms. They say Astra filtering was not copied and static versus moving backgrounds made no difference.

These are the author's experimental conclusions, not measurements here. Sampling intervals are not end-to-end action latency, and the text does not define a metric for the claimed lack of background differences. The author explicitly says ordinary users cannot obtain exact token counts because OpenAI does not send them. Patch sizes and resolutions therefore are not used to infer known billing, token budgets or a complete internal implementation. Over 400 is the reported trial count; datasets, controlled variables, failure samples, client version and statistical tables are absent.

Retrieval confirms attribution, complete wording and one attached 1600×2305 image, but the image contents were not read and no scripts, logs, traffic or source were obtained. Neither AI assistance during reversing nor REA use is specified, so rea is unknown. Retained as an analysis test of an AI product's behavior, not independent reproduction, complete recovery of all mechanisms or confirmation of official architecture. No synthetic video was generated, client run or communication captured here.

Sealed candidate: 0 likes, 19 views, 0 reposts, 0 replies. Over 400 trials, resolutions, patches and intervals are author-reported; later engagement does not replace the sealed snapshot.

## Sources

- [Heng Jia's account of synthetic-video sampling research on Skydive, December 19, 2026 at 18:04:44 Beijing time](https://x.com/i/status/2134228432255107334)

[中文](../hengjia-skydive-synthetic-video-frame-sampling-study.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
