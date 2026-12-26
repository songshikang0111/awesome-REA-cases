# From Dan Koe covers to an Agent Skill: rules from twelve references and the limits of pixel checks

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-22
Stage: Analysis test

At 15:02:02 Beijing time on December 4, 2026, the candidate author reports pixel-level and metaphor-level reverse-engineering of twelve Dan Koe X Article covers and releases threerocks/dan-koe-cover-style. Simply asking for black-and-white illustration can produce literal clichés such as robots, brains and dollars; the goal is translating an article's contrarian tension into nonliteral imagery, not recovering Dan Koe's private prompts.

Supplementary reading covers README and qa_check_cover.py at 120786cfa51e55f8a8865299f33f6a7fda1b50a1, committed December 1 at 11:36:34 UTC, before this window. These are supplementary source/docs, not a new December 4 experiment. The pipeline extracts an editorial core from a headline, draft or article, blacklists clichés, scores three concepts on a 25-point rubric, assembles a six-slot English prompt, uses the user's chosen image model, then performs pixel and manual visual checks including a 300px thumbnail. Documentation lists three rendering families, six cover archetypes and compatibility with Claude Code, Cursor, Antigravity and Codex.

The README totals reference-article views at 37,530,993, summarized as 37.5 million-plus in the candidate. Those are reference exposures, not Skill users, generated-image views or causal effectiveness. Documentation reports four blind tests across two image models, including a 16-word out-of-sample input, all passing five pixel and seven manual gates; the two models are not named in the reviewed document. Images were not inspected or tests rerun here. This is project-designed self-evaluation, not independent review or a click-through experiment.

The readable source confirms a Pillow dependency and tolerance-based checks. Ratios from 2.35 to 2.65 can PASS, not only exact 5:2. Black means luminance at most 18, with 35–82% overall coverage and at least 30% in the upper half. Colored pixels may reach 0.5%, with additional mean-chroma and cast limits. This is not strict zero saturation or exact per-pixel #000000. The script also cannot automatically establish metaphor quality, absence of text/watermarks or earnings; these require human judgment. Docs claim MIT licensing and no Dan Koe endorsement; the license file was not checked, and copying his original images is not authorized by this entry. Only source/docs were read; no dependency installed, script run or cover generated. REA is unmentioned.

A new candidate at 08:52:30 Beijing time on December 22, 2026, presented as 语趣提示词, describes another analysis of Dan Koe's YouTube thumbnails, claiming an evening converting their visual formula into an AI prompt, four AI-generated images and 30-second generation, with a comment-to-request prompt offer. It does not identify the threerocks repository, so it is not attributed to the same author or Skill, nor counted as repeating its four blind tests. It is supplementary reporting on the same reference target. The complete prompt, reference/output comparisons and timing environment were not obtained. Thirty seconds is the presenter's claim, not proof of arbitrary cover reconstruction, click-through gains or earnings.

Sealed candidate: 1 like, 226 views, 0 reposts, 1 reply. Reference-article exposure is not a popularity snapshot for this tool.
4/4, 5/5 and 7/7 are project reports. Source tolerances were read, but images, raw measurements and independent aesthetic/audience evaluation were not checked.
December 22 candidate from another presenter: 0 likes, 13 views, 0 reposts, 0 replies. It is not evidence of the same Skill author or new blind tests.

## Sources

- [Author describes twelve-cover analysis and the Skill, December 4, 2026 at 15:02:02 Beijing time](https://x.com/i/status/2128746632867139709)
- [Pre-window pinned README: method and four self-reported blind tests, committed December 1, 2026 at 11:36:34 UTC](https://github.com/threerocks/dan-koe-cover-style/blob/120786cfa51e55f8a8865299f33f6a7fda1b50a1/README.md)
- [Pixel-check source at the same commit: tolerances rather than exact black/zero color; read, not run](https://github.com/threerocks/dan-koe-cover-style/blob/120786cfa51e55f8a8865299f33f6a7fda1b50a1/.agents/skills/dan-koe-cover/scripts/qa_check_cover.py)
- [Another presenter's YouTube-thumbnail prompt analysis, December 22, 2026 at 08:52:30 Beijing time](https://x.com/i/status/2135176618813583843)

[中文](../dan-koe-cover-style-ai-reference-reconstruction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
