# Gander 9B for Skydive-style control: qWait reports 61 LoRA steps, with 100% limited to gating

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-21
Stage: In progress

At 15:17:26 Beijing time on December 21, 2026, qWait (@NorthkinWeb3) records the first day of trying to recreate Skydive with a native full-duplex model. Arguing that VLM-plus-ASR engineering has limitations, they choose the Thinker component of Gander 9B, study the Skydive client's tool protocol and build training data from AgentNet real desktop trajectories. The target is model-side desktop control, not a claim to have completely cloned Skydive's client or backend.

The author reports inference, prefix caching and the first sixty-one LoRA steps running on one A100. The original streaming model stayed in listen for all nine click tests; after tuning, teacher-forced control decisions reportedly improved from 32% to 100%. This is control gating with supplied correct context, not actual autoregressive click accuracy or a 100% task-completion rate.

The post explicitly leaves real autoregressive clicking and preservation of original voice duplex untested. Left clicks account for eighty percent of the AgentNet data, while full retrieval is network-blocked. The author plans to reduce custom desktop-client work, use a thin protocol layer with an existing open-source client and concentrate on the model. This is a future direction, not completed integration.

Retrieval confirmed the account. Code, trajectory splits, training logs, checkpoints and independent evaluations were not obtained, and no data was downloaded or model run. The post says a Grok helper published it; that does not attribute training to Grok. Retained as in progress, with REA use unspecified.

December 21 candidate snapshot: 0 likes, 43 views, 0 reposts, 0 replies. Nine tests, 61 steps, 32% to 100% and eighty-percent left clicks are author reports, not interchangeable evaluation metrics.

## Sources

- [qWait reports first-day Gander/Skydive protocol and LoRA experiments, December 21, 2026](https://x.com/i/status/2134911104489050622)

[中文](../gander9b-skydive-tool-protocol-lora-control-gating.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
