# redec: Claude triages with a Rust decompiler before handing addresses to IDA or Ghidra

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-07
Stage: Related project

At 08:32:34 Beijing time on December 7, 2026, کدنامه (@CodNameh) introduces redec in Persian: a multithreaded Rust x86/x64 decompiler producing pseudo-C, connecting Claude through MCP alongside IDA and Ghidra. Supplementary review identifies Componentopierce/redec and pins a0c6c7e1e8d5043b7e4aaba62873d2c8d8fb3f04, originally committed 2026-12-06T17:10:07Z, or December 7 at 01:10:07 Beijing time, before the window. It confirms identity and methods, not another candidate. That documentation-update commit credits Claude Opus 5.5, establishing collaboration on that update, not an entirely AI-developed decompiler.

README positions it as fast headless triage of Windows PE files: Claude queries strings, cross-references, callers and pseudo-C over MCP, then hands addresses to IDA or Ghidra for deeper decompilation, types and renaming. Exports are optional; ordinary queries do not modify their databases. It is distinct from Dimitri Fourny's fast-decomp, explicitly described as a comparison target, not the same project.

On a 16-core release build, the project reports 23,805 halo3.dll functions in 1.1 seconds. A November 22 run on 368MB Edge reports 1,661,840 functions in 51 seconds, but a December 4 run on Edge 158.0.4370.45 yields 907,859 functions in 152 seconds, with the discrepancy unexplained. Different counts, inputs and analysis scope do not establish a universal speedup. UE5.3+ reflection reads static executable tables for classes, property offsets and native functions without running the game. The December 5 Hunger sample reports 6,078 classes, 6,035 structs, 42,448 properties and 0.32 seconds; the native-function count is 12,412 after a December 6 naming fix. Of the classes, 4,856 lack sizes because they have no bool property of their own. Blueprint-only classes live in pak files and are excluded.

Pseudo-C is not recompilable original source. Type recovery is lightweight, argument arity heuristic, and current scope limited to x86/x64 and UE5.3+ table layouts. Pinned README and commit metadata were read, but no target binary was downloaded, project built, demo run or benchmark repeated. All performance, coverage and reflection counts remain project claims. REA is unmentioned.

Sealed candidate: 0 likes, 31 views, 0 reposts, 1 reply. Performance comes from project docs, not this collection's tests.

## Sources

- [کدنامه introduces redec/Claude MCP, December 7, 2026 at 08:32:34 Beijing time](https://x.com/i/status/2129735786996306342)
- [Supplementary pinned README: triage, reflection, timing discrepancies and limits; committed 2026-12-06T17:10:07Z, before the window](https://github.com/Componentopierce/redec/blob/a0c6c7e1e8d5043b7e4aaba62873d2c8d8fb3f04/README.md)
- [Supplementary Claude-credited demo-README update, 2026-12-06T17:10:07Z; not proof of whole-project AI authorship](https://github.com/Componentopierce/redec/commit/a0c6c7e1e8d5043b7e4aaba62873d2c8d8fb3f04)

[中文](../redec-rust-x86-mcp-claude-secondary-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
