# iDroid runs iOS natively: the compatibility layer is documented, AI and weeks of work remain speculation

Category: Applications and clients · REA use unconfirmed
Record date: 2026-12-10
Stage: Needs verification

At 20:36:45 Beijing time on December 10, 2026, a Chinese candidate describes iDroid running iOS 27 natively inside an ordinary Android app and speculates that reversing once requiring years of team effort was probably done in weeks with AI. This entry records a concrete compatibility project and disputed AI attribution, not an admission by tiann or the authors that AI completed it. Running existing iOS is not AI recreating the entire closed-source system.

The README was read at tiann/iDroid revision 9460bbffd16e3bb4590cbd13909673abb925a033, committed December 10 at 19:02:43 Beijing time, before this candidate window. It describes direct arm64 execution, with ikernel intercepting XNU calls through seccomp, including BSD, Mach IPC and IOKit. Each iOS process remains a Linux process in the Android app sandbox. Supported GPUs translate Metal to Vulkan through reims-vgpu/metal2vulkan, with CPU fallback. Docs claim subsequent boots to the Home Screen in under a minute, touch/sound and unencrypted IPA support; encrypted App Store applications do not run.

Requirements include arm64 with LSE, Linux 5.13 or later (5.10 on some devices), 8 GB RAM and 50 GB free storage. Setup downloads roughly 11 GB of iPhone 14 iOS 27.2.1 firmware from Apple. The project is explicitly work in progress. Up to 120 FPS depends on supported GPUs and display refresh, not measured performance on all phones/apps. The project says it distributes no Apple firmware or proprietary code while acknowledging names from open-source XNU tables and other work with separate licenses. GPLv3-or-later licensing does not grant users rights to Apple's firmware.

The README supports architecture and capability claims but supplies no evidence for this candidate's AI involvement, model or weeks of work. The repository's full provenance, demo, APK and firmware were not audited or run here, and performance/compatibility were not verified. REA is unknown; AI attribution remains the reteller's speculation.

Sealed candidate: 0 likes, 25 views, 0 reposts, 0 replies. 120 FPS is the project's conditional ceiling; AI, weeks of work and complete experience recreation remain unconfirmed.

## Sources

- [Chinese candidate connects iDroid to AI and weeks of work, December 10, 2026 at 20:36:45 Beijing time](https://x.com/i/status/2131005194888691715)
- [Supplementary pinned README, committed December 10, 2026 at 19:02:43 Beijing time before the window; architecture/limits, not AI attribution](https://github.com/tiann/iDroid/blob/9460bbffd16e3bb4590cbd13909673abb925a033/README.md)

[中文](../idroid-ios-android-ai-attribution-speculation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
