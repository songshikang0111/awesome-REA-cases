# Cap recording failures: mingzi206 reports Gemini inspecting the executable and switching to CPU encoding

Category: Applications and clients · Other AI-assisted work
Record date: 2026-11-30
Stage: Needs verification

At 16:45:00 Beijing time on November 30, 2026, mingzi206 (@mingzi206) reports Cap recording failures: unsaved recordings, 0.05-second outputs and crashes. They say Gemini 4 Carbon inspected the local 94MB Cap.exe and 28 days of logs without consulting the source repository, finding 111,833 ffmpeg I/O errors. They attribute the issue to Intel integrated-GPU encoding combined with a MuMu virtual-display placeholder, old drivers and capture-region dimensions under 150% scaling.

The author further says a null-address crash prevented the application's fallback module from activating. The model reportedly followed machine-code cross-references to infer the configuration loader's JSON structure, disabled hardware encoding and selected CPU encoding; restarting resolved the issue. At 17:40:32 the author again confirms a longstanding problem was fixed. A few minutes is an unlogged author estimate. No Cap version, disassembly, original logs, configuration diff, recording or before/after rerun is supplied, so neither every proposed cause nor applicability to all Cap installations is established. Retrieval confirmed attribution and thread text. No executable was run or system changed here; status remains unverified, not independently reproduced.

Sealed candidate: 12 likes, 2,614 views, 0 reposts, 2 replies. The 111,833 errors and 94MB size are author-reported; the target file was not read.

## Sources

- [mingzi206's Cap.exe/Gemini troubleshooting report, November 30, 2026 at 16:45 Beijing time](https://x.com/i/status/2127322993751670837)
- [Author confirms resolution in the thread, November 30, 2026 at 17:40:32 Beijing time; supplementary source](https://x.com/i/status/2127336968757612944)

[中文](../cap-exe-gemini-carbon-encoder-fallback-repair-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
