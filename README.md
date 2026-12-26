<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

[![Featured by Awesome REA](https://raw.githubusercontent.com/reacher-z/Awesome-REA/main/assets/featured-by-awesome-rea-inline.svg)](https://github.com/reacher-z/Awesome-REA)

**English (default)** | [简体中文](README.zh-CN.md)

### Explore software and hardware with AI.

A curated collection of **AI-assisted reverse-engineering projects, experiments, and ideas** for device interoperability, behavior-preserving app rebuilding and game preservation—including failed attempts and author corrections.

# 4227 cases & projects

**Latest dated case source update:** December 25, 2026, 05:03 (supplementary Reverse API Engineer documentation) · **Last maintained / counts as of:** December 26, 2026, 16:19 · Beijing time (UTC+8). Later project documentation does not advance the continuous evidence cutoff.

Updates **6× daily** · [Full index](INDEX.en.md) · [Browse categories](#browse-by-category)

Covers [REA](https://github.com/morluto/rea) and other AI-assisted work. REA connects coding agents to local reverse-engineering tools through CLI and MCP.

*Based on author and project reports; not independently reproduced here. Evidence and project status are recorded in each case.*

![Cumulative case collection growth, by day](assets/case-growth.en.svg)

## Recent picks

**10 worth reading**: recover a compiler, connect an N64 and inspect CNC ladders—while separating a matching binary, passing tests and a working device. Concrete uses and documented limits matter more than broad AI claims. Dates identify sources or author updates, not collection dates.

1. **[borland-reborn: recover a 1991 compiler](cases/en/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14` report and pinned docs — Exhume's Claude Code skills support **reportedly byte-identical BCC.EXE/CPP.EXE rebuilds**. A separate modding build has 1,836 compile comparisons and 83% coverage, not every path or uniquely recovered original source. Not rebuilt here. `Unverified here`
2. **[Zword: trace an agent's answer back to bytes](cases/en/zword-agent-binary-evidence-reverse-engineering-engine.md)** · `2026-12-17` report; `2026-12-16` pinned 0.2.3 release notes — **Rust and paged MCP** connect pseudocode to instructions. The project reports **1,233/1,600 native replays**, with preliminary 68000/NE support and old sweeps needing regeneration. A user's **8 of 18 partial functions** still cautions against equating speed with correctness. Docs read, not run; sample text can inject agents. `Analysis test`
3. **[SC64 Link: put an original N64 online](cases/en/sc64-link-summercart64-claude-esp32-usb-wifi.md)** · `2026-12-12` author thread; `2026-12-05` pinned docs — Hudson Brendon credits **Claude-assisted SummerCart64 research and new ESP32-S3 firmware** for Wi-Fi, achievements and cloud saves without a nearby PC. Netplay was tried only with Mario Kart 64; achievement sampling can miss frames, and password-free defaults need care. Docs read, hardware not tested here. `In progress`
4. **[USB Blaster clones: trace the CPLD's origin](cases/en/doug-brown-usb-blaster-cpld-fuse-identical-claude.md)** · `2026-12-06` author article; `2026-12-07` retelling — Doug Brown has **Claude iterate Quartus designs**, then supplies ixo-jtag context after a first result misses 90 fuses. He reports **all 30,682 fuses matching on each of two clones**; not unique source recovery or a GPL ruling. Article read, comparison not rerun. `Analysis test`
5. **[Wasm decompilation: improve the tools before polishing the code](cases/en/wasm-ghidra-llm-static-stage-feedback-decompilation-study.md)** · `2026-12-17` report; `2026-12-16` paper — Claude-assisted static tools reportedly raise **test passing from 13.8% to 88.1%**. One LLM pass drops it to 84.7%; test feedback reaches 97.1%. Small benchmark functions and available tests limit transfer to real targets. Paper read, not rerun. `Analysis test`
6. **[syntec-plc-ladder: read a machine's binary ladder program](cases/en/syntec-plc-ladder-mcp-binary-offline-maintenance.md)** · `2026-12-14` introduction; `2026-11-04` pinned docs and CI — An MCP exposes **SYNTEC .lad topology and coil conditions** to AI clients while preserving untouched rows. Eleven public samples and four successful CI jobs are documented; private machine programs were not obtained. Offline validation is not production-machine safety. `In progress`
7. **[Lawnbreak: replace the cloud module, keep the sprinkler](cases/en/rain-bird-claude-local-module-firmware-iphone.md)** · `2026-12-06` author article; `2026-12-07` report — Nicholas Page credits **Claude, prior community handshake work and his own hardware tests** with a local ESP-Me3 replacement. He reports **57 matching messages and real watering**, but also a rectifier pinout failure; only his controller was tested and the app remains in review. Article read, not reproduced. `In progress`
8. **[Nitro-Native: nine DS Pokémon games, with their provenance intact](cases/en/nitro-native-pokemon-ds-claude-nine-ports.md)** · `2026-12-21` v0.2.8 report; `2026-12-22` pinned README — The Gaming Emporium credits **somefosterkid and Claude Code** for native ports built on **pokebw2, pret and libntr**. The project reports scripted completions for seven games; Black's 96% function matching is not a nine-game score. Diamond/Pearl mobile hardware remains untested. Own ROMs required; docs read, not played here. `In progress`
9. **[Power Stone 2: distinguish a file match from recovered C](cases/en/power-stone2-yandre-ai-byte-matching-decompilation.md)** · `2026-12-21` author thread; `2026-12-14` pinned README — Yan credits **Neon/Opus agents** for a reportedly byte-matching Dreamcast rebuild. Docs count **96.71% of function bytes from C**, while 194 functions and original data still come from the user's disc. Whole-file matching is not all-C recovery or GCC behavior validation. Docs read, not rebuilt here. `Unverified here`
10. **[Nokia 6600: emulate the phone, not just its screen](cases/en/bookazoid-nokia6600-ai-arm-dsp-gsm-emulation.md)** · `2026-12-20` author report; `2026-09-13–14` supporting thread — bookazoid_ credits **five months of AI-assisted research** for ARM/Symbian, DSP and I/Q emulation, reporting **calls and incoming texts through a real GSM base station**. Models repeatedly got stuck; older C55/Sail notes still allow for missing instructions and untried CSD. Posts read, not run here. `In progress`

## Classic cases

- **[Universal Modder](cases/en/universal-modder.md)** — AI-assisted cross-game mods, including Minecraft content in GTA V; a `2026-12-05` workflow account adds reusable field notes and explicit asset costs, not proof of support for every game.
- **[Firefighter](cases/en/firefighter-rust.md)** — Recover Pascal logic from a DOS binary, then rewrite it in Rust, according to the author.
- **[Underworld Exhumed](cases/en/underworld-exhumed-ultima-claude-skills-byte-matching.md)** — Project-reported byte-identical rebuilds of two DOS games with Claude skills; native/web ports use recorded-behavior checks, not independently rerun here.
- **[Modern Warfare 2](cases/en/mw2-decompilation.md)** — Author-reported multi-agent reconstruction; **83% function byte matches**, no public code or independent reproduction here.
- **[Smart toilet from the Mac menu bar](cases/en/smart-toilet.md)** — Author-reported Bluetooth research and home-device control.
- **[Apple TV remote on Linux](cases/en/siri-remote-linux.md)** — Bluetooth interoperability with a public implementation; REA use unconfirmed.
- **[OpenGlass Go](cases/en/openglass-go-kimi-gemini-armbian-firmware.md)** — Megabits credits Kimi for reversing and Gemini Neon for Armbian firmware on a glasses-free 3D display; hardware results remain project-reported.
- **[Fireface UCX on Linux](cases/en/johan-fireface-ucx-linux-rea-claude-driver.md)** — Johan reports REA/Claude driver work, a terminal mixer and **3.5 ms round-trip audio at 48 kHz** on one first-generation unit; not reproduced here.
- **[OMDU Revival](cases/en/omdu-revival-claude-server-emulator-proxy.md)** — Claude Code-assisted backend and proxy for a closed online game; login, survival and rewards are project-reported, while co-op and Sabotage still await in-game verification.

## Browse by category

| Category | Entries |
| :--- | ---: |
| [Games & preservation](categories/en/games.md) | **770** |
| [Hardware & interoperability](categories/en/hardware.md) | **1065** |
| [Applications & clients](categories/en/apps.md) | **1674** |
| [Algorithms & feature recovery](categories/en/algorithms.md) | **718** |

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
