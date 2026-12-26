# Meridian Family: Android local-AI workbench adds APK research, evidence debugging and rollback claims

Category: Applications and clients · REA use unconfirmed
Record date: 2026-12-21
Stage: Related project

At 09:32:11 Beijing time on November 2, 2026, Alen Požun (@termuxSolutions) introduces the Master version of Meridian Family, combining five apps. The author says Android background and toolchain restrictions led to using the Termux Linux environment with ADB for Android access. Features include downloading local models, switching between small and large models by task, building and signing one's own apps, decompiling APKs and invoking other Termux capabilities. The inclusion concerns this combined AI/APK-research workbench, not reported reversing of a named app.

The earlier post claims 100% offline defaults without accounts or cloud, with provider requests only after voluntarily enabling online mode and supplying one's own API key. It says every function works, describes partial open source and a C++/Kotlin/Java/Python/HTML implementation, and calls the video a teaser that does not yet show Meridian Core or NullCloud. These are November author claims; Termux being open source does not make the whole system bulletproof.

On December 21 at 14:12:55, the author adds that five apps work independently, connected by Core resource and trust governance. They claim Android 11+, no root and no PC for core on-device workflows, optional GitHub KVM for larger workloads, and GPL-3.0-or-later licensing. Android Lab lists AVF, an Alpine Linux 3.25.0 aarch64 VM, hash-pinned kernel/initramfs, a 4,000-line console and HAL, driver, kernel, device-tree, SELinux, init and 16 KB shared-library-alignment tests.

The reversing-related Coder/Forge section lists APK, JAR and DEX inspection, Java decompilation, Write New, staged builds and live execution graphs. File writes and shell commands require explicit or scoped approval, with immediate Stop and individual/full undo. Fixer lists twelve-language parsing, fault localization, evidence snapshots, model-free diagnosis, ddmin minimal reproduction, Termux sandbox-verified repairs and automatic rollback. These describe a claimed evidence workflow, not proof that every patch is correct. Other listed features include deterministic media and source-driven diagrams, Core resource/rootless-debugging permission governance, gaming telemetry, NullCloud two-source research, optional GGUF/llama.cpp or LiteRT-LM, Croatian/English offline translation, approximately 3,500 knowledge cards, LAN and voice routing. The claim that voice does not auto-execute was not implementation-audited.

Both original posts were retrieved for authorship, but repository/XDA short links, source, traffic, license files and demonstrations were not inspected. No app was installed, phone connected or API credentials accessed. The newer GPL statement and earlier partial-open-source description are dated author claims, not a licensing-coverage conclusion. Offline operation, security, completeness, rollback and universal format compatibility remain unverified. REA and the actual decompiler engine are unspecified; retained as a related project.

November 2 candidate snapshot: 2 likes, 131 views, 1 repost. Five-in-one, default-offline behavior and all-functions-working are author reports.
December 21 candidate snapshot: 3 likes, 437 views, 1 repost, 0 replies. Five apps, 4,000 console lines, twelve languages, approximately 3,500 cards and safety/rollback features were not tested.

## Sources

- [Alen Požun introduces Meridian Family Master, November 2, 2026](https://x.com/i/status/2117067213660360840)
- [Alen Požun expands Android Lab, Fixer and APK research details, December 21, 2026](https://x.com/i/status/2134894865963986973)

[中文](../meridian-family-termux-offline-ai-apk-tools.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
