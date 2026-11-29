# Winamp Enhancer on a Mac: Codex reconstructs a DSP and menu-bar app using DLL probes

Category: Applications and clients · Other AI-assisted work
Record date: 2026-11-29
Stage: Needs verification

Between 06:57:33 and 06:57:46 Beijing time on November 29, 2026, Richard Dingwall (@dingwallr) describes restoring Winamp's Enhancer DSP plugin with Codex. Winamp is a Windows music player. He liked the plugin's treatment of drum and bass and other music, but after moving to a Mac and Spotify/Soundcloud, years of attempts with eqMac and similar tools were unsatisfying. To his knowledge Enhancer had no releases after 2001 or versions for other platforms; that history was not independently checked. The two within-window candidates introduce the native Apple Silicon app goal and explain finding an archived x86 DLL and having Codex decompile it into C-like pseudocode with Ghidra.

Supplementary retrieval of the complete author thread explains that pseudocode alone was insufficient. Codex traced parameters, arithmetic, lookup tables, buffers and DSP state to infer names, types and intent. It wrote a 32-bit Windows host to load the DLL, feed controlled audio and measure changes sample by sample. It then rebuilt the interface using the JUCE C++ audio framework, packaged an Audio Unit and compiled natively for Apple Silicon with CMake and Xcode. Dingwall reports a quick Ableton listening test that brought back the Enhancer sound, then a standalone menu-bar app using Core Audio process taps to process other applications' audio, with login startup and a video-call pause option. The 511-sample lookahead and approximately 11.6 ms latency are his figures for automatic gain processing, not measurements here or total audio-chain latency.

He claims details including the old help text were reproduced, but supplies no public sample-by-sample differential results, tolerance, test corpus, source, build records or cross-application compatibility matrix. Listening and screenshot descriptions are author reports, not proof of bit-identical DSP or universal application support. The final post says the reconstruction reuses the original name and assets and cannot be released on GitHub in its current form. Recreating it in a few prompts is his assessment, not measured labor or permission. Retrieved thread posts are supplementary sources, not additional candidates. REA is unmentioned and status remains unverified. This collection obtained no DLL or assets, ran no host, built no plugin and performed no listening test.

Sealed main candidate: 0 likes, 27 views, 0 reposts, 2 replies. DLL candidate: 0 likes, 3 views, 0 reposts, 1 reply. Changing views on retrieval do not overwrite these snapshots.

## Sources

- [Richard Dingwall's Codex/Winamp reconstruction introduction, November 29, 2026 at 06:57:33 Beijing time](https://x.com/i/status/2126812770704269796)
- [Within-window follow-up candidate: archived DLL and Ghidra decompilation, November 29 at 06:57:38 Beijing time](https://x.com/i/status/2126812790849683941)
- [Supplementary author thread: 32-bit host and sample-by-sample audio probes, November 29 at 06:57:39 Beijing time](https://x.com/i/status/2126812797988229262)
- [Supplementary author thread: JUCE and Audio Unit, November 29 at 06:57:41 Beijing time](https://x.com/i/status/2126812803914985942)
- [Supplementary author thread: native compilation and Ableton listening report, November 29 at 06:57:42 Beijing time](https://x.com/i/status/2126812808704909370)
- [Supplementary author thread: Core Audio process-tap menu-bar tool, November 29 at 06:57:44 Beijing time](https://x.com/i/status/2126812817781354992)
- [Supplementary author thread: 511-sample/approximately 11.6 ms lookahead and call pause, November 29 at 06:57:45 Beijing time](https://x.com/i/status/2126812819811086763)
- [Supplementary author thread: original name/assets reused, not currently public, November 29 at 06:57:46 Beijing time](https://x.com/i/status/2126812824336752806)

[中文](../dingwall-enhancer-winamp-codex-apple-silicon-reconstruction.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
