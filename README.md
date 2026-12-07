<img src="assets/rea-banner.png" alt="REA Cases — AI + Reverse Engineering" width="1280">

# Awesome REA Cases

**English (default)** | [简体中文](README.zh-CN.md)

### Explore software and hardware with AI.

A curated collection of **AI-assisted reverse-engineering projects, experiments, and ideas** for device interoperability, behavior-preserving app rebuilding and game preservation—including failed attempts and author corrections.

# 3430 cases & projects

**Latest case source update:** December 7, 2026, 07:29 · **Last maintained:** December 7, 2026, 08:13 · Beijing time (UTC+8). Counts as of this maintenance; source dates and the continuous evidence cutoff are separate.

Updates **6× daily** · [Full index](INDEX.en.md) · [Browse categories](#browse-by-category)

Covers [REA](https://github.com/morluto/rea) and other AI-assisted work. REA connects coding agents to local reverse-engineering tools through CLI and MCP.

*Based on author and project reports; not independently reproduced here. Evidence and project status are recorded in each case.*

![Cumulative case collection growth, by day](assets/case-growth.en.svg)

## Recent picks

**10 worth reading**: recover a compiler, make binary libraries testable, restore a mouse's missing buttons—or see where AI entered an eleven-year game-engine project. These documented methods remain useful starting points. The full index also follows a new Linux foot-controller report and game-port ideas with thinner evidence. Dates identify sources or author updates, not collection dates.

1. **[borland-reborn: recover a 1991 compiler](cases/en/borland-reborn-bcc20-exhume-byte-matching.md)** · `2026-11-14` report and pinned docs — Exhume's Claude Code skills support **reportedly byte-identical BCC.EXE/CPP.EXE rebuilds**. A separate modding build has 1,836 compile comparisons and 83% coverage, not every path or uniquely recovered original source. Not rebuilt here. `Unverified here`
2. **[fast-decomp: build a decompiler for agents](cases/en/fast-decomp-claude-rust-x86-64-decompiler-benchmark.md)** · `2026-11-30` author report and pinned docs — Dimitri Fourny credits weeks of **Claude work on a Rust x86-64 decompiler**. Project tests report OpenTTD exports in **6.4 seconds versus 27 minutes**, but Ghidra ran with one decompiler thread and an 8GB cap; Godot never completed. Pseudocode is not recompilable source. Methods read, not rerun. `Analysis test`
3. **[FreeCAD: build an interface instead of clicking](cases/en/aoqu-agent-native-freecad-binary-mcp-computer-use.md)** · `2026-11-26` author update and pinned study — **DeepSeek/REA exposes FreeCAD through MCP**; five tasks, three runs per setup reportedly pass every check. The 55× speed/35× token demo excludes 30–85-minute server builds, not a universal CAD speedup. Methods read, tests not rerun. `Analysis test`
4. **[nvdriver: compare reports, not just performance](cases/en/quixiai-nvdriver-v100-rea-rust-driver-research.md)** · `2026-12-02` release; `2026-12-05` review — **Eric Hartford credits REA for a Rust driver rebuild**. v0.2 separates offline and single-V100 checks; its incomplete ledger predates the release. A new review questions **same-clock decoding and Ada's simulated tests** without independently checked logs here. Higher clocks are not software-only gains; neither release claims nor criticism prove all-feature status. Not loaded here. `In progress`
5. **[DC2000 tapes: read what the drive rejects](cases/en/dmitry-brant-dc2000-claude-flux-recovery.md)** · `2026-11-28` author article, updated `2026-11-29`; `2026-12-01` retelling — Dmitry Brant credits **Claude with ROM analysis and unfamiliar flux decoding**, using a **$5 analyzer** and head sweeps. He reports complete recovery of his tapes, not every damaged cartridge; only Colorado 250 was tested. Article read, hardware and scripts not run here. `Unverified here`
6. **[IRIS Engine: recover Beyond Good & Evil's scripts](cases/en/iris-engine-beyond-good-evil-ai-script-reconstruction.md)** · `2026-12-06` report; `2026-12-05` pinned docs — ka87 credits **agentic AI for later script recovery**, after years of manual engine reversing. The project reports a 64-bit Windows/Linux runtime, not an AI-built engine from scratch. **Original GOG edition only**; beta crashes, no gamepad or remapping. Docs read, game not run here. `In progress`
7. **[TMSRecomp: bring Tokyo Mirage Sessions to PC](cases/en/tokyo-mirage-sessions-ai-pc-port-secondary-report.md)** · `2026-12-03` report and pinned v0.2.0 docs — **Claude Code handles ARM-to-C reconstruction under human direction**. The project now reports Windows RTX and AMD testing through chapter two, not a complete playthrough. Own base game 1.0.0 required; Linux is experimental, Deck untested, and Linux lacks the Windows DLSS/FSR 3 paths. Not built here. `In progress`
8. **[STITCH Rehost: make Samsung's binary libraries fuzzable](cases/en/stitch-rehost-samsung-media-libraries-llm-fuzzing.md)** · `2026-12-01` method article; `2026-12-03` team report — **Ghidra, GPT-5, instruction lifting and manual fixes** reconstruct a JPEG path for x86-64 ASan. The project reports **4,059 matching outputs and 143 known-crash replays**, not all-input equivalence; 143 functions remain unreached. Four zero-days are undisclosed and document counts differ. Methods read, tests not rerun. `Analysis test`
9. **[Tigress binaries: test more than compilable C](cases/en/gpt55-tigress-obfuscated-binaries-reconstruction-benchmark.md)** · `2026-12-03` paper; `2026-12-04` sharing — Schmidt and colleagues use **Codex/GPT 5.5 with Ghidra or Binary Ninja** on 40 programs with hidden backdoors. Their **91.7% single-layer extra-high pass rate** requires nine ordinary tests plus the trigger, not all-input equivalence. Token savings depend on the MCP setup. Paper read, tests not rerun. `Analysis test`
10. **[DeathAdder Fix: find why the side buttons send nothing](cases/en/aknahin-deathadder-essential-claude-onboard-button-fix.md)** · `2026-12-06` author report; `2026-11-19` pinned docs — AK Nahin credits **Claude with HID diagnosis and onboard button-setting repair**, without flashing firmware or keeping a remapper running. Docs limit testing to **DeathAdder Essential 1532:0098**; the demo GIF uses a fake mouse. Docs read, hardware not tested here. `Unverified here`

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
| [Games & preservation](categories/en/games.md) | **655** |
| [Hardware & interoperability](categories/en/hardware.md) | **879** |
| [Applications & clients](categories/en/apps.md) | **1404** |
| [Algorithms & feature recovery](categories/en/algorithms.md) | **492** |

[**View all cases →**](INDEX.en.md) · [Contribute (中文)](CONTRIBUTING.md) · [Maintenance (中文)](MAINTENANCE.md)

<details>
<summary><strong>Update & evidence notes</strong></summary>

- **Continuous resolved-material cutoff:** October 15, 2026, 16:00, Beijing time. Older unresolved sources can hold this cutoff back while newer entries are added; it is not a verification date for every project.
- Searches run six times daily with keyword and pagination limits; coverage is bounded, not exhaustive, and some linked evidence remains unresolved. Source dates, evidence boundaries, and engagement snapshots are recorded in case details.
- Full descriptions, sources, and language switching are available on every case page.

</details>

## Scope & license

**Unofficial collection.** Original summaries and public links only; no proprietary software, game assets, keys, or private material.

Original curation and code: **[MIT](LICENSE)**. Linked work retains its own rights; use legally obtained targets and check the relevant permissions.
