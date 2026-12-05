# Bonereaper to Quant Drift Kelly: a Gemini strategy explanation is not replicated profit

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-05
Stage: Needs verification

At 17:23:55 Beijing time on November 30, 2026, Alad (@0xAlad) says someone attempted to reverse-engineer Polymarket trader Bonereaper's five-minute Bitcoin up/down strategy with Gemini 4 Neon. The goal is inferring pricing and sizing from observed trading, not obtaining source. The older post reports nearly 200,000 markets and over $285 million turnover, proposing Kalman drift estimation, probabilities based on volatility/market price/time remaining, and quarter-Kelly sizing. It separately lists $1.47 million before fees, $1.63 million fees, roughly $160,000 loss after fees, and $685,700 rewards for approximately $525,900 net profit. These rounded author figures remain without forcing a precise ledger reconciliation.

Two candidates at 06:32:00 and 06:48:00 on December 5 claim building/recreating a Quant Drift Kelly terminal after giving complete trade records to Gemini; the latter names bonereaper. Both report 196,960 markets, $285.5 million turnover and $1,471,631.19 profit. Neither separates fees/rebates, so these figures do not replace the earlier net-profit caveat or describe earnings from the recreated strategy. They propose x̂ₜ = x̂ₜ₋₁ + Kₜ(rₜ − x̂ₜ₋₁) for drift from one-second BTC returns, p_Up = Φ[(ln(S / K) + x̂ₜ·τ) / (σ√τ)] for fair probability, and f = λ × (p − c) / (1 − c), λ=0.25, for sizing. Cost c is said to include fees; no edge means no trade, with positions held until settlement.

Examples are a 64% probability and $0.58 cost giving 3.57% of capital, plus historical trades of $375.32 to $12,265.25 (claimed $11,889.93 gain), $550.91 to $10,995.82 and $289.47 to $9,584.43. Formulas, examples and trades are recorded as supplied, without validating data, derivations or complete strategy conditions. They do not establish that the original account used this algorithm, future effectiveness or a working terminal. Both promote PolyCop; the service was neither accessed nor endorsed. No verified address, original trades, complete Gemini logs, terminal code, backtest or new live results were obtained. Attribution/thread retrieval belongs to the older source; the new accounts rely on sealed text. No trading was performed; status remains unverified without investment promises.

Older sealed candidate: 3 likes, 259 views, 0 reposts, 1 reply. Gross profit, fees, rewards and net profit are unaudited.
December 5 candidates respectively: 0 likes/31 views/0 reposts/0 replies and 0 likes/45 views/0 reposts/0 replies. Similar promotion is not two independent reproductions.

## Sources

- [Alad's Bonereaper/Gemini strategy and fee analysis, November 30, 2026 at 17:23:55 Beijing time](https://x.com/i/status/2127332788391334089)
- [Account of a Quant Drift Kelly terminal and strategy formulas, December 5, 2026 at 06:32:00 Beijing time](https://x.com/i/status/2128980667530657822)
- [Same-strategy account explicitly naming Bonereaper, December 5, 2026 at 06:48:00 Beijing time](https://x.com/i/status/2128984693693423704)

[中文](../bonereaper-polymarket-gemini-neon-strategy-secondary-study.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
