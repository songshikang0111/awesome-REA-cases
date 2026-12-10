# Black-box MT5 trading research: EA Forex LAB credits ChatGPT with log reconstruction and a 58,912-tick experiment

Category: Algorithms and feature recovery · Other AI-assisted work
Record date: 2026-12-11
Stage: In progress

At 00:51:28 Beijing time on December 11, 2026, EA Forex LAB (@EA_ForexLAB) says they and ChatGPT tested MetaTrader 5's built-in AI agent to investigate trading algorithms without access to an EA's source. An EA is the platform's automated trading program, and Strategy Tester is its strategy-testing facility. The goal is to observe reactions under controlled artificial market conditions instead of waiting years for historical markets to present them.

After several hours, the author reports reconstructing the entire sequence of pending-order, SL (stop-loss) and TP (take-profit) modifications from standard Strategy Tester logs. In a separate reported experiment, they fed the tester 58,912 custom-generated ticks and received exactly the same sequence without discrepancies. The post does not specify the comparison target or fields for that identical sequence. Tick-replay agreement must not be interpreted here as equivalent trading decisions, profitability or complete EA logic, nor as recovery of original source.

The author frames this as a research project for the coming months and explicitly acknowledges technical limitations still to explore. Retrieval confirmed attribution and the full text, but the attached image, EA identity, logs, tick generator, code, model version and acceptance records were not inspected. No trading software was run or profits verified. Several hours and 58,912 ticks are self-reported, not independent measurements; REA is not mentioned. This log/behavior black-box experiment has a different target from the existing MT5 network-protocol research and is included separately as work in progress.

Sealed candidate: 6 likes, 266 views, 0 reposts, 1 reply. Several hours and 58,912 ticks are the author's account, not profitability or whole-strategy equivalence tests.

## Sources

- [EA Forex LAB reports MT5 log and synthetic-tick experiments, December 11, 2026 at 00:51:28 Beijing time](https://x.com/i/status/2131069295337652601)

[中文](../mt5-ea-forex-lab-chatgpt-log-synthetic-tick-research.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
