# Gravity Linux M4 Alpha: reports of LLM-assisted GPU reversing and driver rebuilding

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-15
Stage: In progress

At 11:00 and 11:19 Beijing time on December 14, 2026, two posts describe Gravity Linux as an Asahi Linux fork using LLMs for GPU profiling, reversing and kernel-driver rebuilding. The second cites Cody's December 13 article, Support for M4 Class Macs with Vulkan 1.4; Significant M5 Progress; Release/Progress Update. That date is before-window background reported by the post: the original article was not read here, and its cited title is not independent verification.

The posts report an alpha for M4-class Macs and MacBook Neo, Vulkan 1.4, KDE/GNOME/Sway, Elden Ring at roughly 40–45 fps at 1080p on a base M4 Mac mini, and a driver more than twice as fast as the old version. These are secondary reports, not benchmarks run here. Pinned builds, matched configurations and full performance data are absent; AI cannot be isolated as the cause of the speedup.

Completed M5 reversing and ready ray tracing/mesh shading are claims. Missing M5 Pro/Max hardware and support for the whole family within weeks are conditional forecasts, not verified releases. An earlier background post reports broken fingerprint support, Neo 6 GHz Wi-Fi problems, developer-mode gating for untested machines and a screenshot of the same M4 demonstration at about 42 fps. Those caveats are also secondary; the screenshot was not read. Work is reportedly not upstreamed. The broad claim that Asahi rejects LLMs was not checked against its full contribution policy.

A new candidate at 17:00:01 the same day adds a rebuilt audio subsystem and GUI installer, plus USB compatibility problems, unreliable HDR and higher power use than macOS; Touch ID remains unavailable and Neo 6 GHz Wi-Fi unstable. Its claims of support for the entire M4 family, M5 Pro/Max being blocked only by missing hardware and future M6 support arriving soon remain secondary reports and roadmap predictions, not per-model tests. Michael Larabel's planned M4 Mac mini benchmarks are not a published performance comparison.

Included as in-progress hardware-interoperability research, not installation advice. No curl installer was run, system downloaded, source read or Mac tested. Models, prompts and the actual scope of AI edits remain unknown. REA is not mentioned.

The December 15 report at 07:54:09 lists core-team tests of a 16-inch M4 Max Pro, 13-inch M4 Air, M4 mini and Neo; community tests cover a 15-inch M4 Air and M4 Pro mini. Other iMacs and 14-inch Pros remain untested. Family-wide alpha access is not per-model testing.
It attributes beatdropd user-space audio, kernel and boot changes to black-box macOS audio-stack research, including board/per-unit calibration, DSP and fail-closed behavior. AI participation in audio research is unspecified and cannot be inferred from GPU attribution. It also reports a Swift GUI/TUI installer.
An M5 Air image reportedly passed integration tests on macOS 27.3 beta, with alpha awaiting the stable OS. Missing M5 Pro/Max hardware, roughly $10,000 for devices followed by one to two weeks for adaptation, and a future M6 week of reversing plus one to two weeks of integration are conditional forecasts. Test logs were not read.
December 15 candidate snapshot: 1 like, 312 views, 1 repost, 0 replies. The text was read through its ending; no installer was run or shortened-link target read.

## Sources

- [Report of LLM-assisted GPU research and M4 Alpha, December 14, 2026 at 11:00 Beijing time](https://x.com/i/status/2132309602477994203)
- [Cody article title, December 13 date and hardware caveats relayed December 14, 2026 at 11:19 Beijing time](https://x.com/i/status/2132314384223653946)
- [Same-window background on alpha, fingerprint and Wi-Fi limitations, December 14, 2026 at 10:06 Beijing time](https://x.com/i/status/2132296033761968274)
- [New report: audio, GUI installer and USB/HDR/power limitations, December 14, 2026 at 17:00:01 Beijing time](https://x.com/i/status/2132400203462304047)
- [Retelling of per-model tests, black-box audio and M5 release conditions, December 15, 2026 at 07:54:09 Beijing time](https://x.com/i/status/2132625221941067799)

[中文](../gravity-linux-m4-alpha-ai-gpu-driver-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
