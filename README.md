<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

[![Featured by Awesome REA](https://raw.githubusercontent.com/reacher-z/Awesome-REA/main/assets/featured-by-awesome-rea-inline.svg)](https://github.com/reacher-z/Awesome-REA)

**English (default)** | [简体中文](README.zh-CN.md)

### Explore software and hardware with AI.

A curated collection of **AI-assisted reverse-engineering projects, experiments, and ideas** for device interoperability, behavior-preserving app rebuilding and game preservation—including failed attempts and author corrections.

# 3739 cases & projects

**Latest case source update:** December 12, 2026, 19:58 · **Last maintained:** December 12, 2026, 20:14 · Beijing time (UTC+8). Counts as of this maintenance; source dates and the continuous evidence cutoff are separate.

Updates **6× daily** · [Full index](INDEX.en.md) · [Browse categories](#browse-by-category)

Covers [REA](https://github.com/morluto/rea) and other AI-assisted work. REA connects coding agents to local reverse-engineering tools through CLI and MCP.

*Based on author and project reports; not independently reproduced here. Evidence and project status are recorded in each case.*

![Cumulative case collection growth, by day](assets/case-growth.en.svg)

## Recent picks

**10 worth reading**: rebuild an old compiler, trace answers to bytes, keep devices useful and examine an authenticator inside a sandbox. Concrete targets and checkable evidence matter more than promotional reach; reported outputs are not tests run here. Dates identify sources or author updates, not collection dates.

1. **[borland-reborn: recover a 1991 compiler](cases/en/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14` report and pinned docs — Exhume's Claude Code skills support **reportedly byte-identical BCC.EXE/CPP.EXE rebuilds**. A separate modding build has 1,836 compile comparisons and 83% coverage, not every path or uniquely recovered original source. Not rebuilt here. `Unverified here`
2. **[Zword: trace an agent's answer back to bytes](cases/en/zword-agent-binary-evidence-reverse-engineering-engine.md)** · `2026-12-12` reports — **Rust and paged MCP** connect functions to evidence. A user reports **21,000 functions in 7.80 seconds at 59.29 MiB**, without naming the binary or supplying semantic checks. A separate 0.2.1 account warns that old sweeps need preparing again after upgrading. Neither export success nor speed proves correct recovered code; not rerun here. `Analysis test`
3. **[USB Blaster clones: trace the CPLD's origin](cases/en/doug-brown-usb-blaster-cpld-fuse-identical-claude.md)** · `2026-12-06` author article; `2026-12-07` retelling — Doug Brown has **Claude iterate Quartus designs**, then supplies ixo-jtag context after a first result misses 90 fuses. He reports **all 30,682 fuses matching on each of two clones**; not unique source recovery or a GPL ruling. Article read, comparison not rerun. `Analysis test`
4. **[Oxo Synth2: keep Synth1 patches playable](cases/en/oxo-synth2-synth1-claude-audio-black-box-recreation.md)** · `2026-12-07` report; `2026-12-03` pinned docs — chab credits **Claude-assisted audio measurement, not decompilation**, for a modern plugin with .sy1 imports. Docs list **4,270 reference renders** and cross-platform formats, not proof of identical sound for every patch. MIT code excludes names and icons. Docs read, audio comparisons not run. `In progress`
5. **[Lawnbreak: replace the cloud module, keep the sprinkler](cases/en/rain-bird-claude-local-module-firmware-iphone.md)** · `2026-12-06` author article; `2026-12-07` report — Nicholas Page credits **Claude, prior community handshake work and his own hardware tests** with a local ESP-Me3 replacement. He reports **57 matching messages and real watering**, but also a rectifier pinout failure; only his controller was tested and the app remains in review. Article read, not reproduced. `In progress`
6. **[Oblivion Remastered: repair the engine, then measure it](cases/en/oblivion-remastered-claude-performance-fix.md)** · `2026-12-06` release and pinned docs; `2026-12-08` report — LTSharpe credits **Claude Code for profiling and reversing**, with human decisions and playtests. One 4K recording without frame generation reports **51→64 average FPS, 18→46 at the 1% low**; hidden runs still show a long frame, and optional tweaks can change visuals. Docs read, not run here. `Unverified here`
7. **[HybridLink: replace closed debug-probe firmware](cases/en/stm32world-hybridlink-claude-usb-stlink-firmware.md)** · `2026-12-10` retelling and pinned docs — STM32World reportedly used **Claude Code and USB captures** for an initial ST-Link-compatible version in four hours, not all subsequent work. Project docs record **CubeIDE debugging and runtime CMSIS-DAP switching**, but warn of insufficient testing and possible SWD recovery after failed flashing. Not shipping on production probes yet. Docs read, hardware not tested here. `In progress`
8. **[Aegis: inspect the APK, keep the experiment isolated](cases/en/aegis-totp.md)** · `2026-12-12` author report — Jegan Lab credits **Muse and bubblewrap** with unpacking an authenticator: **15.4 seconds for Apktool, 76.1 seconds and 3,075 Java files for JADX**. Isolation checks are requested, not supplied as logs; no INTERNET permission is not a full security audit. Separate from the earlier REA TOTP comparison; neither experiment rerun here. `Analysis test`
9. **[NemesIIS: one shared flaw, different access requirements](cases/en/nemesiis-codex-daybreak-exchange-sharepoint-analysis.md)** · `2026-12-08` researcher and OpenAI articles; `2026-12-09` report — **Codex analyzes Exchange and SharePoint binaries**, then the team checks its own systems: the tested Exchange needed no login; SharePoint required site-editing permission. Codex also helped test temporary protections. Not a complete version matrix or a reproduction here; detailed exploit research remains withheld. `Analysis test`
10. **[Stratos: bring Saturn Sega Rally to Windows](cases/en/stratos-sega-rally-saturn-claude-native-port.md)** · `2026-12-12` report and pinned docs — danisandoval credits **Claude, Ghidra and hand-porting SH-2 logic to C++**, with project-reported frame/memory comparisons. **60 Hz game logic is not frame interpolation**; sound effects are approximated and some transitions differ by one field. Requires an owned USA disc image. Docs read, not played here. `Unverified here`

## Classic cases

- **[Universal Modder](cases/en/universal-modder.md)** — AI-assisted cross-game mods, including Minecraft content in GTA V; a `2026-12-05` workflow account adds reusable field notes and explicit asset costs, not proof of support for every game.
- **[Firefighter](cases/en/firefighter-rust.md)** — Recover Pascal logic from a DOS binary, then rewrite it in Rust, according to the author.
- **[Underworld Exhumed](cases/en/underworld-exhumed-ultima-claude-skills-byte-matching.md)** — Project-reported byte-identical rebuilds of two DOS games with Claude skills; native/web ports use recorded-behavior checks, not independently rerun here.
- **[Modern Warfare 2](cases/en/mw2-decompilation.md)** — Author-reported multi-agent reconstruction; **83% function byte matches**, no public code or independent reproduction here.
- **[Smart toilet from the Mac menu bar](cases/en/smart-toilet.md)** — Author-reported Bluetooth research and home-device control.
- **[Apple TV remote on Linux](cases/en/siri-remote-linux.md)** — Bluetooth interoperability with a public implementation; REA use unconfirmed.
- **[OpenGlass Go](cases/en/openglass-go-kimi-gemini-armbian-firmware.md)** — Megabits credits Kimi for reversing and Gemini Neon for Armbian firmware on a glasses-free 3D display; hardware results remain project-reported.
- **[Fireface UCX on Linux](cases/en/johan-fireface-ucx-linux-rea-claude-driver.md)** — Johan reports REA/Claude driver work, a terminal mixer and **3.5 ms round-trip audio at 48 kHz** on one first-generation unit; not reproduced here.
- **[LG PlxNative](cases/en/lg-plxnative.md)** — Native Plex client; user-selection time reportedly falls from **30 seconds to 3 seconds**.

## Browse by category

| Category | Entries |
| :--- | ---: |
| [Games & preservation](categories/en/games.md) | **696** |
| [Hardware & interoperability](categories/en/hardware.md) | **956** |
| [Applications & clients](categories/en/apps.md) | **1495** |
| [Algorithms & feature recovery](categories/en/algorithms.md) | **592** |

[**View all cases →**](INDEX.en.md) · [Contribute (中文)](CONTRIBUTING.md) · [Maintenance (中文)](MAINTENANCE.md)

<details>
<summary><strong>Update & evidence notes</strong></summary>

- **Continuous resolved-material cutoff:** October 15, 2026, 16:00, Beijing time. Older unresolved sources can hold this cutoff back while newer entries are added; it is not a verification date for every project.
- Searches run six times daily with keyword and pagination limits; coverage is bounded, not exhaustive, and some linked evidence remains unresolved. Newer reports do not resolve older pending evidence or advance the cutoff above. Source dates and engagement snapshots are recorded in case details.
- Full descriptions, sources, and language switching are available on every case page.

</details>

## Scope & license

**Unofficial collection.** Original summaries and public links only; no proprietary software, game assets, keys, or private material.

Original curation and code: **[MIT](LICENSE)**. Linked work retains its own rights; use legally obtained targets and check the relevant permissions.
