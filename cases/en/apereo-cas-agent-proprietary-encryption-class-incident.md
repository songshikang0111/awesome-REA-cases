# Encryption-class reversing during an Apereo CAS intrusion: a report credits an agent using host tools in under six minutes

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-08
Stage: Needs verification

At 23:03:09 Beijing time on December 7, 2026, an incident post tagged DFIR_Radar relays a CrowdStrike investigation of three Apereo CAS SSO server intrusions on October 4–9, 2026. CAS is a single-sign-on system. The post describes a human-guided LLM agent and commands spawned as children of the Java CAS process. Initial exploitation was not directly observed; the writer only considers it consistent with unauthenticated SpEL injection in CAS theme resolution, not an independently confirmed root cause.

The direct reversing evidence concerns the third incident, against a load-balanced three-node cluster. The attacker reportedly reverse-engineered a proprietary encryption class in under six minutes using only tools already on the host. A new account at 02:15:17 on December 8 explicitly says the purpose was to decrypt credentials, adding a stated use but no corresponding operation or successful comparison. Class name, component, algorithm, inputs/outputs, decompiler or analysis tools and recovered logic remain unspecified. Implementation analysis is not presented as breaking a cryptographic algorithm. The first two intrusions are context, not separate cases without reversing evidence.

A longer account at 03:03:20 on December 8 repeats the six-minute claim, describes activity bursts separated by eight-to-twenty-one-minute pauses and says investigators interpret these as human steering at key stages. It presents dealignai/MiMo-V2.6-Flash-RL-UNCENSORED or Zhipu AI's GLM-5.3 as guesses based on command complexity and lack of refusal behavior, not identified models. No raw conversation is supplied; language and time-zone clues do not confirm a named group. About 9,000 TOTP seeds and SSO signing material are reported surrounding thefts across the three incidents. They cannot all be attributed to this unnamed encryption class, nor is all theft established to have occurred within six minutes.

The events occurred in October; December 7 and 8 are public retelling dates, not new attacks or controlled experiments in this window. The original CrowdStrike report, samples and logs were not reviewed. Six minutes, decryption purpose and agent attribution remain secondary claims. No code was executed, victims accessed or intrusion reproduced. Status remains unverified, not a demonstration of authorized research or independent reproduction.

December 7, 2026 sealed snapshot: 0 likes, 251 views, 1 repost, 1 reply. October 4–9 is the incident period; under six minutes is a relayed duration, not independently timed.
December 8, 2026 new candidates respectively: 0 likes/12 views/0 reposts/0 replies and 1/247/0/1. Eight-to-twenty-one-minute pauses and about 9,000 seeds are secondary reports, not model-identification evidence.

## Sources

- [Account of three Apereo CAS intrusions, including a proprietary encryption class reversed in the third, December 7, 2026 at 23:03:09 Beijing time](https://x.com/i/status/2129954876667101502)
- [New account says the encryption class was used to decrypt credentials, December 8, 2026 at 02:15:17 Beijing time](https://x.com/i/status/2130003227890307541)
- [Longer incident account with pauses and unconfirmed model speculation, December 8, 2026 at 03:03:20 Beijing time](https://x.com/i/status/2130015320467468774)

[中文](../apereo-cas-agent-proprietary-encryption-class-incident.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
