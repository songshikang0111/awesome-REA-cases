# A native Fo Mac client: Samarth moves from hashed web functions to APK analysis, then Beam to Claude and Swift

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-03
Stage: Needs verification

At 02:15:07 Beijing time on December 3, 2026, Samarth (@awesamarth_) reports reverse engineering Fo by @wajo_ai into a native Mac client. The TanStack website used hashed function names that could change with deployments and lacked voice mode. Instead of depending on that path, he used ADB to pull the voice-capable Android APK from his phone, decompiled it with beam free in OpenCode and recorded findings. The name beam free is preserved without guessing its underlying model.

He says Claude triggered cyber safeguards during analysis, then resumed Swift implementation after Beam completed decompilation, notes and context handoff. His explanation for the refusal is speculation, not an established model-policy finding. Needed endpoints were plaintext in the APK, supplemented by website references; visible endpoints alone do not establish leaked secrets or bypassed authentication.

Reported features include live voice, Control+Option+Space quick compose, Bluetooth headphone output that does not switch to low-quality mono HFP during calls, menu-bar/Dock icons and notifications with a custom chime, retaining most website functionality. Source, endpoint inventory, audio-routing settings, builds and comparative tests were not obtained. Nearly feature-complete and fast are the author's assessments, not coverage or benchmarks. Retrieval confirms attribution, full text and a video attachment, which was not watched. No Fo account was accessed. Lack of malicious intent is not vendor permission. No APK was extracted and no client was run here.

Sealed candidate: 10 likes, 276 views, 0 reposts, 5 replies. Features and audio improvements are author reports, not independently reproduced.

## Sources

- [Samarth's original long account of Fo APK analysis and a Swift client, December 3, 2026 at 02:15:07 Beijing time](https://x.com/i/status/2128191244899881311)

[中文](../samarth-fo-android-api-swift-mac-client.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
