# Background control fails on Soda Music: merrymoon examines five Windows AI CUA tools

Category: Applications and clients · REA use unconfirmed
Record date: 2026-12-22
Stage: Analysis test

At 10:49:34 Beijing time on December 22, 2026, merrymoon (@MerrymoonYong) reports that the previous day's background Computer Use Agent (CUA) attempt on Windows Soda Music found an empty UIA accessibility tree and had to take over the foreground mouse. The author then studied and tried the source and binaries of trycua, DeepSeek dsh, Orca, Mira and Codex. These five tools belong to one background-interoperability comparison, not five separate reversing achievements.

Supplementary posts from the same minute attribute the empty tree to lazy Electron/Chromium accessibility and identify discarded background clicks and fuzzy launching of Chinese-named applications as other problems. The author says trycua/cua-driver uses virtual touch and focus protection without moving the physical pointer when the window is unobscured, dsh uses the native Windows graphics stack, Orca handles focus-free launching, Mira favors web tasks and Codex favors foreground operation on Windows. These are the author's comparisons, not platform-wide tests here or permanent rankings.

The thread suggests enabling Electron accessibility and controlling playback through Windows SMTC, and says all five stop working after Win+L because of secure-desktop isolation, suggesting isolated virtual desktops or normal APIs instead. The lock-screen boundary is not reported as bypassed, and background operation does not imply support for every occlusion state. Versions, complete samples, timings and raw outputs are absent. This collection did not execute the music app, play media, run agents or retest APIs. Retained as reversing/interoperability analysis related to AI desktop tools. AI itself is not confirmed to have performed the source/binary analysis, so rea is unknown.

Candidate snapshot: 1 like, 226 views, 0 reposts, 2 replies. The author thread is supplementary evidence, not additional candidates.

## Sources

- [merrymoon's Soda Music problem and five-CUA comparison, December 22, 2026 at 10:49:34 Beijing time](https://x.com/i/status/2135206080196362484)
- [Supplementary author thread: Electron issues, December 22, 2026 at 10:49:35 Beijing time](https://x.com/i/status/2135206084252225616)
- [Supplementary author thread: trycua virtual-touch boundary, December 22, 2026 at 10:49:35 Beijing time](https://x.com/i/status/2135206086269702468)
- [Supplementary author thread: other CUA architectures, December 22, 2026 at 10:49:36 Beijing time](https://x.com/i/status/2135206088136077332)
- [Supplementary author thread: SMTC alternative and lock-screen limits, December 22, 2026 at 10:49:36 Beijing time](https://x.com/i/status/2135206089771880895)

[中文](../merrymoon-windows-cua-electron-background-analysis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
