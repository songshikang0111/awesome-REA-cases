<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

**English (default)** | [简体中文](README.zh-CN.md)

### Explore software and hardware with AI.

A curated collection of **AI-assisted reverse-engineering projects, experiments, and ideas** for device interoperability, behavior-preserving app rebuilding and game preservation—including failed attempts and author corrections.

# 3950 cases & projects

**Latest case source update:** December 16, 2026, 06:42 · **Last maintained:** December 16, 2026, 08:11 · Beijing time (UTC+8). Counts as of this maintenance; source dates and the continuous evidence cutoff are separate.

Updates **6× daily** · [Full index](INDEX.en.md) · [Browse categories](#browse-by-category)

Covers [REA](https://github.com/morluto/rea) and other AI-assisted work. REA connects coding agents to local reverse-engineering tools through CLI and MCP.

*Based on author and project reports; not independently reproduced here. Evidence and project status are recorded in each case.*

![Cumulative case collection growth, by day](assets/case-growth.en.svg)

## Recent picks

**10 worth reading**: recover an old compiler, put an N64 online, map iOS patch sites, modernize GameCube controls and inspect CNC ladder programs. These picks favor concrete uses and inspectable evidence over automation claims. Patch localization is not exploit validation; passing samples establish neither universal compatibility nor machine safety. Dates identify sources or author updates, not collection dates.

1. **[borland-reborn: recover a 1991 compiler](cases/en/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14` report and pinned docs — Exhume's Claude Code skills support **reportedly byte-identical BCC.EXE/CPP.EXE rebuilds**. A separate modding build has 1,836 compile comparisons and 83% coverage, not every path or uniquely recovered original source. Not rebuilt here. `Unverified here`
2. **[Zword: trace an agent's answer back to bytes](cases/en/zword-agent-binary-evidence-reverse-engineering-engine.md)** · `2026-12-15` trial digest; `2026-12-13` pinned GUI docs — **Rust and paged MCP** connect pseudocode to instructions. A tar 1.35 trial reports **1,038 functions in 1.12–1.17 seconds, 29 partial**: speed is not correctness. The unsigned Windows GUI needs 0.2.2; Ask Agent only copies prompts. Not run here; sample text can inject agents. `Analysis test`
3. **[SC64 Link: put an original N64 online](cases/en/sc64-link-summercart64-claude-esp32-usb-wifi.md)** · `2026-12-12` author thread; `2026-12-05` pinned docs — Hudson Brendon credits **Claude-assisted SummerCart64 research and new ESP32-S3 firmware** for Wi-Fi, achievements and cloud saves without a nearby PC. Netplay was tried only with Mario Kart 64; achievement sampling can miss frames, and password-free defaults need care. Docs read, hardware not tested here. `In progress`
4. **[USB Blaster clones: trace the CPLD's origin](cases/en/doug-brown-usb-blaster-cpld-fuse-identical-claude.md)** · `2026-12-06` author article; `2026-12-07` retelling — Doug Brown has **Claude iterate Quartus designs**, then supplies ixo-jtag context after a first result misses 90 fuses. He reports **all 30,682 fuses matching on each of two clones**; not unique source recovery or a GPL ruling. Article read, comparison not rerun. `Analysis test`
5. **[duper-cves: map patches back to iOS code](cases/en/duper-cves-ios-agent-patch-diff-maps.md)** · `2026-12-16` report and pinned docs — The project credits **twelve agent sweeps** with mapping **82 advisory lines, about 45 at instruction level** on iPhone17,5. Its 27.3 follow-up retains shape matches and unmapped cases. AI-written reports can be wrong; localization is not an official CVE mapping or 82 verified zero-days. Docs read, no vulnerability tests here. `Analysis test`
6. **[syntec-plc-ladder: read a machine's binary ladder program](cases/en/syntec-plc-ladder-mcp-binary-offline-maintenance.md)** · `2026-12-14` introduction; `2026-11-04` pinned docs and CI — An MCP exposes **SYNTEC .lad topology and coil conditions** to AI clients while preserving untouched rows. Eleven public samples and four successful CI jobs are documented; private machine programs were not obtained. Offline validation is not production-machine safety. `In progress`
7. **[Lawnbreak: replace the cloud module, keep the sprinkler](cases/en/rain-bird-claude-local-module-firmware-iphone.md)** · `2026-12-06` author article; `2026-12-07` report — Nicholas Page credits **Claude, prior community handshake work and his own hardware tests** with a local ESP-Me3 replacement. He reports **57 matching messages and real watering**, but also a rectifier pinout failure; only his controller was tested and the app remains in review. Article read, not reproduced. `In progress`
8. **[Star Fox Assault: modern aiming on a native PC port](cases/en/star-fox-assault-gcn-recomp-v020.md)** · `2026-12-15` report; `2026-12-14` v0.2.0 release (Beijing time) — bossman-CT's gcn-recomp port documents **120 fps game updates, free aiming and FSR1**. AI-assisted foundations are a commentator's attribution, not autonomous completion. Experimental bots get stuck and cannot use vehicles; no online play. Windows, own USA disc required; docs read, not played here. `In progress`
9. **[Wave Race: Blue Storm: take the GameCube racer into VR](cases/en/wave-race-blue-storm-claude-gcn-static-recompilation.md)** · `2026-12-15` introduction; `2026-10-28` pinned docs and commit — Ethan Nicholas uses **PowerPC-to-C recompilation and virtual hardware** for native play, VR and motion-platform telemetry. Claude co-author tags support attribution, not autonomous completion. **Only USA GWRE01** is documented; 60 fps has known issues. Docs read, no game or headset tested here; own disc required. `In progress`
10. **[Freefall: study Skydive, rebuild voice control](cases/en/freefall-skydive-astra-fable-open-source-alternative.md)** · `2026-12-15` author report, pinned docs and privacy commentary — Walid credits **Skydive research, Astra and Fable** with a macOS alternative. **Thirty minutes is his claim**, not total work; Live is a preview and OpenAI Realtime remains untested against the live API. A later commentary warns of full-display transmission and disableable confirmations. Open source is not offline; no desktop tests here. `In progress`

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
| [Games & preservation](categories/en/games.md) | **731** |
| [Hardware & interoperability](categories/en/hardware.md) | **1004** |
| [Applications & clients](categories/en/apps.md) | **1573** |
| [Algorithms & feature recovery](categories/en/algorithms.md) | **642** |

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
