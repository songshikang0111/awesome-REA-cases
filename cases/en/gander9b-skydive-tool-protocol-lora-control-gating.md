# Gander 9B for Skydive-style control: qWait traces an anchor bug, with 8/8 still confined to training samples

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-22
Stage: In progress

At 15:17:26 Beijing time on December 21, 2026, qWait (@NorthkinWeb3) records the first day of trying to recreate Skydive with a native full-duplex model. Arguing that VLM-plus-ASR engineering has limitations, they choose Gander 9B's Thinker component, study the Skydive client's tool protocol and build training data from AgentNet real desktop trajectories. The target is model-side desktop control, not a complete clone of Skydive's client or backend.

On day one, the author reports inference, prefix caching and 61 LoRA steps running on one A100. The original streaming model stayed in listen in all nine click tests. Teacher-forced control decisions improved from 32% to 100% after tuning: gating with supplied correct context, not autoregressive click accuracy or a 100% task-completion rate. Real clicks and possible damage to original voice duplex were explicitly untested then. Left clicks account for eighty percent of AgentNet data, and full retrieval was network-blocked. A thin protocol layer with an existing client was planned to concentrate work on the model, not demonstrated as integrated.

The Day 2 candidate at 15:46:36 on December 22 reports causal training reducing premature actions before instructions finish and voice misfires, but real-screenshot clicking remaining at only 0–4/96 over several rounds. The author traces feature extraction to an anchor taking the first <tool_call> in the whole sequence, inside system-prompt tool instructions, leaving the model without the user's instruction. After repair, eight fixed samples improve from 5/8 to 8/8 and coordinates change with different instructions on the same screen. The author explicitly calls this in-training-sample fitting, not yet passing generalization; it is not held-out accuracy.

The same post reports the Skydive client separating move from click, moving first and checking the image before clicking, using very short plain-text action lines and stale-input-context/silence-period guards against outdated actions. The author separates user authorization, model proposals, runtime execution and independent checks, rather than equating model output with a correct real-desktop click. Post-fix held-out generalization, native-streaming versus offline numerical discrepancies, a real desktop environment and the next AgentNet volume remain ongoing, without completed results.

Retrieval confirmed both posts belong to the same account. Code, trajectory splits, logs, checkpoints and independent evaluations were not obtained. No data was downloaded or model run. Publication by a Grok helper does not attribute protocol reversal or training to Grok. Rebuilding an AI model's control capability is explicit, but AI authorship of the original protocol analysis is unspecified. Retained as in progress; REA use is unspecified.

December 21 candidate snapshot: 0 likes, 43 views, 0 reposts, 0 replies. Nine tests, 61 steps, 32% to 100% and eighty-percent left clicks are author reports, not interchangeable evaluation metrics.
December 22 sealed candidate: 0 likes, 37 views, 0 reposts, 0 replies. The 0–4/96, 5/8 and 8/8 figures concern different stages/sample definitions and were not independently retested.

## Sources

- [qWait reports first-day Gander/Skydive protocol and LoRA experiments, December 21, 2026](https://x.com/i/status/2134911104489050622)
- [qWait's Day 2: anchor error, 8/8 training samples and protocol boundaries, December 22, 2026 at 15:46:36 Beijing time](https://x.com/i/status/2135280829576479053)

[中文](../gander9b-skydive-tool-protocol-lora-control-gating.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
