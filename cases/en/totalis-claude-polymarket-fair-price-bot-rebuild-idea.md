# A Totalis fair-price bot: helicerat asks Claude to rebuild Polymarket buy-and-hold behavior

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-17
Stage: Needs verification

At 01:42:20 Beijing time on December 17, 2026, helicerat (@helicerat0x) posts a complete Claude Code prompt to transfer coin-price contract logic reportedly reverse-engineered from a Polymarket bot to Totalis on Hyperliquid: estimate probability, buy below estimated value and hold to settlement without selling. This reconstructs black-box behavior, not private source. xreach confirms attribution and full text.

The proposed Python 3.11+ fairbot first checks official data, compares volatility-formula probabilities with historical-window frequencies and skips differences above ten percentage points. It requires no future information, fees, retained losses and calibration tables. A ten-day replay precedes paper scanning every sixty seconds at $10 per question; two hundred settled, after-fee-positive trades precede consideration of manually enabled live operation. These are prompt acceptance criteria, not executed results. The author reports +5.8% over 242 trades for a simplified version but says five trades generated all profit, also calling it not proven. No repository, trades, observed bot address, logs or completed migration are supplied. The post has referral incentives. No accounts, trading links or keys were accessed, orders placed or prompt executed here; returns are not established sustainable profit or advice. This differs from the author's existing monthly BTC options skill for Polymarket. REA use is unspecified.

Sealed December 17, 2026 candidate: 2 likes, 149 views, 0 reposts, 0 replies; later retrieval's 151 views do not replace it.
The 242 trades, +5.8% and all profit coming from five trades are author reports without original trades or an independent backtest.

## Sources

- [helicerat's Totalis reconstruction prompt and unproven backtest, December 17, 2026 at 01:42:20 Beijing time](https://x.com/i/status/2133256423848972404)

[中文](../totalis-claude-polymarket-fair-price-bot-rebuild-idea.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
