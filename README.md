<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

[![Featured by Awesome REA](https://raw.githubusercontent.com/reacher-z/Awesome-REA/main/assets/featured-by-awesome-rea-inline.svg)](https://github.com/reacher-z/Awesome-REA)

**English (default)** | [简体中文](README.zh-CN.md)

### Explore software and hardware with AI.

A curated collection of **AI-assisted reverse-engineering projects, experiments, and ideas** for device interoperability, behavior-preserving app rebuilding and game preservation—including failed attempts and author corrections.

# 4017 cases & projects

**Latest case source update:** December 17, 2026, 07:29 · **Last maintained:** December 17, 2026, 12:04 · Beijing time (UTC+8). Counts as of this maintenance; source dates and the continuous evidence cutoff are separate.

Updates **6× daily** · [Full index](INDEX.en.md) · [Browse categories](#browse-by-category)

Covers [REA](https://github.com/morluto/rea) and other AI-assisted work. REA connects coding agents to local reverse-engineering tools through CLI and MCP.

*Based on author and project reports; not independently reproduced here. Evidence and project status are recorded in each case.*

![Cumulative case collection growth, by day](assets/case-growth.en.svg)

## Recent picks

**10 worth reading**: recover an old compiler, put an N64 online, map iOS patch sites and inspect CNC ladder programs—alongside a video remake that still struggles after substantial reported work. These picks favor concrete uses and inspectable comparisons over launch claims or automation scores. Dates identify sources or author updates, not collection dates.

1. **[borland-reborn: recover a 1991 compiler](cases/en/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14` report and pinned docs — Exhume's Claude Code skills support **reportedly byte-identical BCC.EXE/CPP.EXE rebuilds**. A separate modding build has 1,836 compile comparisons and 83% coverage, not every path or uniquely recovered original source. Not rebuilt here. `Unverified here`
2. **[Zword: trace an agent's answer back to bytes](cases/en/zword-agent-binary-evidence-reverse-engineering-engine.md)** · `2026-12-16` user/reply exchange; `2026-12-13` pinned GUI docs — **Rust and paged MCP** connect pseudocode to instructions. A MacBook/OpenCode user comparing IDA reports **8 of 18 functions partial**, not an accuracy score or a demonstrated workaround. The unsigned Windows GUI needs 0.2.2; Ask Agent only copies prompts. Not run here; sample text can inject agents. `Analysis test`
3. **[SC64 Link: put an original N64 online](cases/en/sc64-link-summercart64-claude-esp32-usb-wifi.md)** · `2026-12-12` author thread; `2026-12-05` pinned docs — Hudson Brendon credits **Claude-assisted SummerCart64 research and new ESP32-S3 firmware** for Wi-Fi, achievements and cloud saves without a nearby PC. Netplay was tried only with Mario Kart 64; achievement sampling can miss frames, and password-free defaults need care. Docs read, hardware not tested here. `In progress`
4. **[USB Blaster clones: trace the CPLD's origin](cases/en/doug-brown-usb-blaster-cpld-fuse-identical-claude.md)** · `2026-12-06` author article; `2026-12-07` retelling — Doug Brown has **Claude iterate Quartus designs**, then supplies ixo-jtag context after a first result misses 90 fuses. He reports **all 30,682 fuses matching on each of two clones**; not unique source recovery or a GPL ruling. Article read, comparison not rerun. `Analysis test`
5. **[duper-cves: map patches back to iOS code](cases/en/duper-cves-ios-agent-patch-diff-maps.md)** · `2026-12-16` report and pinned docs — The project credits **twelve agent sweeps** with mapping **82 advisory lines, about 45 at instruction level** on iPhone17,5. Its 27.3 follow-up retains shape matches and unmapped cases. AI-written reports can be wrong; localization is not an official CVE mapping or 82 verified zero-days. Docs read, no vulnerability tests here. `Analysis test`
6. **[syntec-plc-ladder: read a machine's binary ladder program](cases/en/syntec-plc-ladder-mcp-binary-offline-maintenance.md)** · `2026-12-14` introduction; `2026-11-04` pinned docs and CI — An MCP exposes **SYNTEC .lad topology and coil conditions** to AI clients while preserving untouched rows. Eleven public samples and four successful CI jobs are documented; private machine programs were not obtained. Offline validation is not production-machine safety. `In progress`
7. **[Lawnbreak: replace the cloud module, keep the sprinkler](cases/en/rain-bird-claude-local-module-firmware-iphone.md)** · `2026-12-06` author article; `2026-12-07` report — Nicholas Page credits **Claude, prior community handshake work and his own hardware tests** with a local ESP-Me3 replacement. He reports **57 matching messages and real watering**, but also a rectifier pinout failure; only his controller was tested and the app remains in review. Article read, not reproduced. `In progress`
8. **[Salman's video remake: complex motion still resists](cases/en/rea-video-greg-animation-reference-rebuild.md)** · `2026-12-16` author update — After his Greg-animation remake, Salman describes **Claude coordinating, Codex executing and rea-video inside Instabox**. He reports **185 million tokens and about 26 active hours**, with motion still imperfect; those totals are not audited work on one film. No frame comparison or workflow reproduction here. `Unverified here`
9. **[DuskLight 3DS: fit Twilight Princess onto a handheld](cases/en/dusklight-3ds-beta03-codex-claude-native-port.md)** · `2026-12-16` introduction; `2026-12-14` Beta 03 release — EstebanPdN credits **Codex and Claude-assisted research and porting** atop existing decompilation. Release notes report **25.3 → 28 fps across the same 80 rooms**, plus a dual-screen UI; large areas still drop to 22–25 fps. New 3DS only, own disc required. Docs read, hardware not tested here. `In progress`
10. **[Freefall: study Skydive, rebuild voice control](cases/en/freefall-skydive-astra-fable-open-source-alternative.md)** · `2026-12-16` reports and v0.2.0 release notes — Walid credits **Skydive research, Astra and Fable**; thirty minutes is not total work. Official notes now list **Windows MSI and Linux AppImage previews**, still needing real-machine testing. A Gemini user reports interruptions and drift, not a controlled comparison. Local software can send screens to cloud models; Live remains a preview. Notes read, no desktop tests here. `In progress`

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
| [Games & preservation](categories/en/games.md) | **737** |
| [Hardware & interoperability](categories/en/hardware.md) | **1017** |
| [Applications & clients](categories/en/apps.md) | **1594** |
| [Algorithms & feature recovery](categories/en/algorithms.md) | **669** |

[**View all cases →**](INDEX.en.md) · [Contribute (中文)](CONTRIBUTING.md) · [Maintenance (中文)](MAINTENANCE.md)

<details>
<summary><strong>Update & evidence notes</strong></summary>

- **Continuous resolved-material cutoff:** October 15, 2026, 16:00, Beijing time. Older unresolved sources can hold this cutoff back while newer entries are added; it is not a verification date for every project.
- Searches run six times daily with keyword and pagination limits; coverage is bounded and partial, not exhaustive, and some linked evidence remains unresolved. Newer reports do not resolve older pending evidence or advance the cutoff above. Source dates and engagement snapshots are recorded in case details.
- Full descriptions, sources, and language switching are available on every case page.

</details>

## Scope & license

**Unofficial collection.** Original summaries and public links only; no proprietary software, game assets, keys, or private material.

Original curation and code: **[MIT](LICENSE)**. Linked work retains its own rights; use legally obtained targets and check the relevant permissions.
