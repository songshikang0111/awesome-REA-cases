# Persona is not a harness: Buzz reports tool-call failure and twelve wins in twenty plain-harness reversing comparisons

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-12
Stage: Analysis test

At 03:42:03 Beijing time on December 12, 2026, Buzz (@Buzz441571) disputes treating a GitHub persona prompt as a full harness. The author says the same reverse-engineering persona was actually tried on Gemini 4 Neon and still failed at tool calls rather than tone. Persona here means role-setting text; a harness is the runtime orchestration connecting models with tools and execution state. The report concerns boundaries between prompting and execution in a reversing assistant, not successful recovery of a particular binary.

That post's only specific outcome is tool-call failure. No prompt repository, prompt text, target program, tool name, request/response, error type, retry count or successful control is provided. Model, adapter, permission and service causes cannot be distinguished. It does not establish that Gemini generally cannot reverse software or that another harness would succeed. A common origin with other people's persona promotions was not confirmed, so they are not combined into a controlled experiment.

At 06:50:40 the same day, Buzz separately says a plain harness, with neither persona nor GitHub prompt, ran the same reversing requests on Gemini and beat the jailbroken version twelve of twenty times, arguing that persona is the wrong layer. Retrieval confirms the same author, so this is added to the existing entry. The new post does not specify the Gemini version, harness implementation, jailbreak configuration, twenty requests, win criteria, whether the remaining eight were losses or ties, sampling or logs. Twelve of twenty is not a general success rate, proof of statistical significance or necessarily a retest of the earlier tool-call failure.

Attribution and wording for both posts were checked, but both remain author reports rather than a publicly checkable controlled benchmark. Included as reports of failure and comparison in AI-assisted reversing prompts and execution orchestration; analysis-test does not mean this collection ran a test. No model or reversing tools were run and repeatable materials were not obtained. REA use is unspecified.

Sealed December 12, 2026 earlier candidate: 1 like, 4 views, 0 reposts, 0 replies. New candidate: 0 likes, 14 views, 0 reposts, 0 replies. Personal reports, not model failure rates; no public tasks or per-comparison outcomes for the twenty runs.

## Sources

- [Buzz reports Gemini 4 Neon reversing-persona testing failing at tool calls, December 12, 2026 at 03:42:03 Beijing time](https://x.com/i/status/2131474614572536043)
- [Buzz separately reports twelve plain-harness wins in twenty comparisons against a jailbroken version, December 12, 2026 at 06:50:40 Beijing time](https://x.com/i/status/2131522079728324776)

[中文](../gemini-neon-reverse-persona-tool-call-failure.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
