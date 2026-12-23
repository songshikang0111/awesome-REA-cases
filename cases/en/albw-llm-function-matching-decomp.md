# A Link Between Worlds: the v0.6.2 native port on AI-assisted decompilation and older matching limits

Category: Games and preservation · Other AI-assisted work
Record date: 2026-12-17
Stage: In progress

The Legend of Zelda: A Link Between Worlds is a 2013 3DS game. At 15:42 Beijing time on October 22, 2026, yibie introduces its LLM-assisted per-function decompilation. Earlier supplementary review read 7akeem0/albw-decomp-ai's README, docs/LESSONS.md and tools/fn.py at ee841b32311d39154be05bc978a45170e918e0b3. Originally committed October 15 at 08:10:28, it is pre-window supporting evidence, with Claude Opus 5.5 co-authorship but no stated REA use. It targets USA-release C/C++ functions compiled with the original compiler, not an already completed PC port.

The pinned README reports 16,544 source-included matches among 25,986 functions (63.7%): 15,662 project-defined honest entries (60.3%) and 882 using hacks such as weak declarations, scheduling barriers, inline assembly or unused locals (3.4%). Another 127 older matches lack source: 92 lost sources, 26 unredistributable third-party libraries, six prebuilt middleware/SDK entries and three duplicate interior addresses. Methods include a custom machine-code-to-C translator, permuters and similar-function reuse, not just LLM work. The checker was read statically only: it compiles functions and parses ELF instruction words, allowing differences for some relocations, absolute literal addresses, linker inlining and out-of-function branches. Byte-exact/MATCH is that checking convention, not proof of every raw byte, call target or whole-program runtime equivalence; honest is not a security audit.

LESSONS reports local repair matching only 18/233 random unmatched medium functions, 1/119 large and 0/30 huge; 250 sample pairs yielded no reusable rules. Remaining problems are attributed to shared-header forms including inlined constructors, setters and temporary strings. Tests were not rerun. Rechecking needs legally obtained code.bin and ARM Compiler 4.1 build 1049; the older pinned repository includes neither game nor compiler and has no license file. The 63.7% is neither playable completion nor all original source recovered.

A December 2, 22:16:41 introduction describes spacestate1's v0.2.26: AI-assisted albw-decomp-ai underlies SDL3/OpenGL reconstruction of graphics, audio and input, widescreen, flexible screen layouts, control mapping and save states. It adds RecompLauncher, ROM checks, Android secondary-screen/control improvements and Lorule-cave lighting fixes. Substantial campaign playability and Steam Deck support remain relayed claims; Windows/Android were experimental and AYN Thor dual screens untested on physical hardware then.

The new December 17, 08:50:14 candidate introduces ALBW-native v0.6.2, explicitly crediting spacestate1/community, 7akeem0's albw-decomp-ai foundation and matthis's decompilation contributions, rather than an unrelated port without AI context. Since v0.2.26 it reports rebuilt pause menus, scalable text, searchable settings, live previews and controller navigation, plus single-screen inventory/map use and adjustable camera zoom. Developer tests reportedly improved demanding Pixel 6 areas from 30–48 to 59–60 fps, with frame delivery reducing input latency by about one frame at 60 Hz; neither is measured here. Other listed changes are dual-motor vibration, RGB, quick item selection, save-state thumbnails, automatic backups and recovery of individual corrupted saves. Windows leaves experimental status, with HD textures including Henriko Magnifico's 4K pack, full Arabic and English/French/German/Italian/Spanish support, update rollback, color-vision filters and Steam Deck improvements.

The candidate retains up to 8x internal scaling, native widescreen, dual-screen layouts, RomFS mods and RecompLauncher. Listed platforms are Windows 10/11, Linux x64/Steam Deck, Android with 32-bit ARM app support, and experimental source builds on ARM Linux. A legally obtained decrypted European .3ds is required; USA/Japanese versions are unsupported. The developer reports Windows/Linux playability through the final boss, but two post-boss cinematic crashes remain and higher-refresh interpolation is not enabled. Older save states may be incompatible, so a normal in-game save is recommended before updating. GPL-2.0-or-later for new port code is this introduction's claim, not a retroactive license for the older pinned decompilation repository.

This round uses the full candidate text only. No ROM, release package, source or measurement logs were obtained and no game compiled or run. The European native port and older USA function matches are different build paths; performance, support and playability claims do not validate whole-game semantics or the older matching rate.

Earlier candidate date: 2026-10-22T15:42:53+08:00; supplementary code originally dated 2026-10-15T08:10:28+08:00.
63.7%, 60.3% and 3.4% are older README figures; MATCH includes linking/relocation exemptions and was not independently recomputed.
December 2 sealed candidate: 72 likes, 1,389 views, 5 reposts, 0 replies. v0.2.26 and playability are not independently verified.
Sealed December 17 candidate: 72 likes, 1,937 views, 10 reposts, 0 replies. Pixel 6 frame rates and roughly one-frame latency improvement relay developer tests, not cross-device validation or measurements here.

## Sources

- [Candidate: yibie on per-function reconstruction and hack counts](https://x.com/i/status/2113174237251084670)
- [Supplementary: README at the original commit](https://github.com/7akeem0/albw-decomp-ai/blob/ee841b32311d39154be05bc978a45170e918e0b3/README.md)
- [Supplementary: project lessons and failure measurements](https://github.com/7akeem0/albw-decomp-ai/blob/ee841b32311d39154be05bc978a45170e918e0b3/docs/LESSONS.md)
- [Supplementary: checker and its accepted differences](https://github.com/7akeem0/albw-decomp-ai/blob/ee841b32311d39154be05bc978a45170e918e0b3/tools/fn.py)
- [Supplementary: original commit date and Claude co-authorship](https://github.com/7akeem0/albw-decomp-ai/commit/ee841b32311d39154be05bc978a45170e918e0b3)
- [New candidate: spacestate1 v0.2.26 native port and limitations, December 2, 2026 at 22:16:41 Beijing time](https://x.com/i/status/2128131240398098840)
- [Full ALBW-native v0.6.2 introduction: performance, single-screen use, AI-decompilation foundation and remaining crashes, December 17, 2026 at 08:50:14 Beijing time](https://x.com/i/status/2133364110804840504)

[中文](../albw-llm-function-matching-decomp.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/games.md)
