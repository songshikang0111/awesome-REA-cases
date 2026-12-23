# DeskDive: a reported single-binary Rust rebuild of Skydive-style desktop control

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-18
Stage: Related project

At 10:49:47 Beijing time on December 17, 2026, CARV1N (@BonoDJblack) introduces DeskDive as an open-source Rust alternative to the Skydive desktop-control experience. It claims a 16.3 MB binary without Electron, support for DeepSeek, Gemini Live or local Ollama, and an MCP interface through which Claude Code/Codex can observe a real browser and operate the desktop. Retained as a related project rebuilding an existing desktop-agent experience, not a claim of Skydive decompilation or private-protocol compatibility.

The post claims sub-6 ms 1080p captures, 10–15 ms clicks and 49 ms complete steps, with macOS/Windows/Linux support, fully offline Ollama plus Whisper, and confirmation pauses for dangerous clicks. Two days to 1,264 stars and dual MIT/Apache-2.0 licensing are also the commentator's claims. Original-post retrieval confirms attribution, but the project short link was not expanded, source audited or methodology obtained. Package size, end-to-end model latency, offline boundaries and confirmation coverage remain unchecked. No evidence establishes AI use during development; AI involvement here is runtime models and agent access. Nothing was installed, granted desktop permissions or run. REA use is unspecified.

A candidate at 17:32:11 that day adds a v0.2.0 retelling: Windows is unsigned, macOS needs quarantine handling and permissions, and Wayland still relies on XWayland. It claims destructive actions require a local Confirm button and physical mouse/keyboard input pauses automation. Crucially, DeepSeek mode sends screenshots each round while Gemini Live continuously sends microphone audio and periodic screenshots: local execution is not no transmission. Offline claims apply to Ollama with local Whisper. The 16,306,952-byte size, 5.74 ms capture, 49.32 ms control loop, 10.74 ms emergency-stop confirmation and 1,447 stars are unchecked figures quoted by the post. Model-planning coverage of the control-loop timing is unspecified, so it is not treated as end-to-end latency. Proposed service prices are ideas, not earnings. No source audit, all-platform implementation check or execution of those checks was performed; the new retelling is not safety certification.

Sealed December 17 snapshot: 0 likes, 39 views, 0 reposts, 0 replies. The 1,264 repository stars are quoted by the post, not rechecked here.
Sealed 17:32 candidate: 0 likes, 89 views, 0 reposts, 4 replies. Its 1,447 stars and precise millisecond figures are retellings, not replacements for the earlier snapshot or real-task performance evidence.
December 18 at 08:30 retelling of v0.3.0: about 17 MB, Windows x64, both Mac chip families, Linux x86_64/ARM64 and Rust 1.89+. It claims 5.74 ms 1080p capture, 10.74 ms clicks/emergency stop, a 49 ms control loop and under 25 ms per step for Dexter-1-0.8B pointing on an RTX 4090. It says destructive actions freeze in Reviewing until local Confirm, with neither MCP nor synthetic input able to bypass it; double Escape or HUD Stop releases keys, and physical input pauses automation. No source review or execution establishes bypass resistance or end-to-end latency. It says local Ollama plus Whisper sends nothing and cloud mode sends screenshots without the overlay plus text, without explaining the difference from earlier continuous Gemini Live audio transmission. The new wording does not establish a narrower privacy boundary. Three days to 2,168 stars is a retelling; the candidate has 0 likes, 40 views, 0 reposts and 2 replies.

## Sources

- [CARV1N introduces DeskDive Rust/MCP desktop alternative, December 17, 2026 at 10:49:47 Beijing time](https://x.com/i/status/2133394195314553249)
- [Retelling of DeskDive v0.2.0 platform, pausing and cloud-data limits, December 17, 2026 at 17:32:11 Beijing time](https://x.com/i/status/2133495463156539403)
- [Retelling of v0.3.0, local confirmation and the Dexter pointer model, December 18, 2026 at 08:30:00 Beijing time](https://x.com/i/status/2133721406382940224)

[中文](../deskdive-rust-skydive-style-desktop-mcp-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
