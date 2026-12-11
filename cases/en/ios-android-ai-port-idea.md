# iOS on Android hardware: from a porting idea and old rumors to REDMI K90 HackiOS documentation

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-11
Stage: Needs verification

The original post at 22:24 Beijing time on October 16, 2026 conditionally proposes that AI-reversed iOS on Android hardware might run more smoothly and reduce the value of hardware upgrades. It reports no personal experiment, kernel, drivers, boot chain, device or implementation plan. Smoothness, deeper understanding than Apple and the end of hardware progress are untested inferences. The existing ID retains this cross-hardware target and later evidence without identifying the original poster as a later project's author.

The October 16 HACKIOS promotion at 22:59, Redmi post at 23:03 and October 17 account at 06:22 then supplied only group links, praise and skepticism, with no checkable device, boot log or source. Claims about a Linux kernel with iOS userland, an Android theme or an impending Apple announcement were speculation. At 16:07 on October 17, another reader said 64-bit iOS apps on Android require extensive reversing even with AI and that they were trying, without an app name, code or logs. At 16:17 on October 19, a secondary report named makrotasuss (Makr), ios-topaz and Redmi Note 12 booting iOS 16, with touch/volume working but Wi-Fi unfinished. No identifiable repository was located then. New documentation does not prove these old leads describe one implementation; app compatibility is not a full OS port.

The new December 11 candidate at 22:30:17 by arror (@arror_x) names hackios-redmi-k90-annibale, credits community DeepSeek and Gemini use for driver fixes, and says a missing-baseband-image fix is planned for the next version. Supplementary posts at 22:30:16 and 22:30:17 describe Bilibili creator iiiiol running iOS 26 on the standard REDMI K90, claiming Honor of Kings at 120 fps, a usable desktop, Wi-Fi, camera and speakers, but no working cellular data, calls, SMS, Bluetooth pairing, location or Apple ID/App Store access. Model attribution remains a retelling, not proof AI independently implemented the kernel or drivers. K90 Pro Max/iOS 17 is only earlier context in the conversation, not a separately added case.

Supplementary research located iola1999's public repository and read README and troubleshooting/collaboration documentation at pinned commit ea6ebbd7d48921332fd9d54afdd2c2aa77242c7f. The commit dates to December 11 at 02:51:21 Beijing time, before this window, and is supplementary only. Project docs claim unmodified iOS 26.6.2 (23G90) userland with XNU 12377 on one K90 (SM8750/annibale), retaining an Android slot. They report 120 Hz hardware rendering, 110–112 fps desktop scrolling and up to 120 fps in Honor of Kings, with some UI at 69–73 fps and occasional rendering issues. Wi-Fi, camera and recording/playback reportedly work. SIM network registration does not establish cellular data, calls or SMS; Bluetooth, location and other features remain in development.

Docs list December 9 release v0.2.8 as fixing a kmem_alloc boot crash caused by mapping large baseband segments. The candidate's next-release claim is therefore not used as the current documented state, nor are the two necessarily the same defect. Native FairPlay and App Store support are outside project goals; app installation uses TrollStore, not Apple-authorized support. The manual describes idalib MCP for specific binaries, separate source/build/device checks and host tests, but does not independently establish what DeepSeek or Gemini each did. Docs credit OOSEX GANG's HackiOS and Project Silicium's UEFI, preserving prior community work. Only documentation was read: no build, flashing, iOS/firmware download, game execution or performance test. Identifiable source documentation corrects the old no-repository limitation, but hardware results and model attribution remain independently unverified; REA use is unconfirmed.

New K90 docs do not establish that older ideas and rumors were one implementation. K90 documentation is now identifiable, but no device result was reproduced here.
Two October 16 posts are older-material reviews; October 17 at 06:22 is a prior-window candidate. A shared author or implementation is not confirmed.
A reader's October 17 reply at 16:07 Beijing time says running 64-bit iOS apps on Android requires extensive reverse engineering even with AI help, and that they are trying it. They require a credible third party before believing the full-iOS rumor. No app name, code, logs or success is supplied. App compatibility must not be conflated with an OS port; REA involvement is unconfirmed.
The October 19 candidate at 16:17 Beijing time names developer makrotasuss (Makr) and ios-topaz, claiming AI assistance booted iOS 16 on Redmi Note 12, with touch and physical volume buttons working while Wi-Fi and peripherals still need adaptation. It also claims a public GitHub release. This is secondary text, not a verifiable boot process or original developer code inspected here. Searching public repositories by project name did not locate an identifiable target; unrelated same-name results cannot establish open-source availability. A shared implementation with HACKIOS is unconfirmed. System authenticity, drivers, model involvement and daily usability remain unverified. Snapshot: 26 likes, 2,466 views and 4 reposts.

## Sources

- [Conditional idea for iOS across Android hardware](https://x.com/i/status/2111100973238329497)
- [Older-material review: unverified HACKIOS promotion of a port to any phone](https://x.com/i/status/2111109883210907945)
- [Older-material review: Redmi/iOS claim and skeptical discussion](https://x.com/i/status/2111110778854252986)
- [Earlier October 17 window: secondary account of the Redmi rumor](https://x.com/i/status/2111221283929436658)
- [October 17 at 16:07: reader reports attempting 64-bit iOS app compatibility](https://x.com/i/status/2111368604331749618)
- [October 19 at 16:17: secondary account of ios-topaz and Redmi Note 12](https://x.com/i/status/2112095905583370409)
- [Current candidate: arror relays K90 and DeepSeek/Gemini driver assistance, December 11, 2026 at 22:30:17 Beijing time](https://x.com/i/status/2131396154738741647)
- [Supplementary thread: iOS 26 on K90 and a 120-fps claim, 22:30:16](https://x.com/i/status/2131396152566137338)
- [Supplementary thread: usable features and cellular/account limitations, 22:30:17](https://x.com/i/status/2131396153820213454)
- [Supplementary pinned README: commit dated December 11, 2026 at 02:51:21 Beijing time, before this window](https://github.com/iola1999/hackios-redmi-k90-annibale/blob/ea6ebbd7d48921332fd9d54afdd2c2aa77242c7f/README.md)
- [Supplementary troubleshooting/collaboration manual at the same commit: header dated November 13, 2026, not a window candidate](https://github.com/iola1999/hackios-redmi-k90-annibale/blob/ea6ebbd7d48921332fd9d54afdd2c2aa77242c7f/docs/plan/debugging-and-collaboration.md)

[中文](../ios-android-ai-port-idea.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
