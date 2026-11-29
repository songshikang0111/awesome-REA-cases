# fast-decomp: Dimitri Fourny credits weeks of Claude work for a Rust decompiler with a bounded Ghidra comparison

Category: Applications and clients · Other AI-assisted work
Record date: 2026-11-30
Stage: Analysis test

At 01:28:53 Beijing time on November 30, 2026, Dimitri Fourny (@DimitriFourny) says weeks of Claude work on a VPS produced fast-decomp in Rust. He claims 200–500 times Ghidra's speed, about six seconds versus 27 minutes on OpenTTD, and 28 seconds on the 133MB Godot editor where Ghidra produced nothing after six and a half hours. The goal is searchable, annotatable C-like function pseudocode for people or agents studying large programs, not recovered recompilable original source or a game port.

Link entities identify DimitriFourny/fast-decomp. Supplementary static reading covered README and benchmark methods, results and caveats at b64727aded1f6bcd60d866de425a349978522f7b, committed at 00:55:37 Beijing time on November 30. These documents predate the candidate; their Ghidra tests were run November 24 and fast-decomp was remeasured November 25, not new experiments in this window. The experimental x86-64 PE/ELF static decompiler offers CLI, persistent JSON sessions and MCP. It stores names, types and comments, infers C++ structure from RTTI, vtables and program strings, marks guesses likely and prints unknown operations explicitly. Output is pseudocode, not recompilable source. Other architectures are not decompiled, with explicit x87, MMX and AVX-512 gaps. MIT is the documentation's license statement, with separate dependency/runtime-data terms; the license text was not separately audited here.

The benchmark compares the same stripped files on a six-core, 11GB Haswell-generation VM: Ghidra 12.2 import, auto-analysis and decompile-all versus fast-decomp export. OpenTTD 14.1 is documented at 6.4 versus 1,637 seconds, with text for 112,712 functions from fast-decomp and 44,851 from Ghidra plus six timeouts. Different function-discovery counts are not correctness scores. Ghidra ran in an 8GB cgroup; OpenTTD finished with only one decompiler thread after multithreaded runs exceeded the cap. fast-decomp used six threads and a 6GB cap. One Godot run exceeded memory; another ended in an internal error after six hours 28 minutes of analysis. There is no completed Ghidra result, so 28 seconds versus the failed duration is not a general speed ratio. README separately lists bench timings without file writing: 3.9 seconds for OpenTTD and 22.6 for Godot. These are not export timings.

The project acknowledges that the inputs were also development/tuning data; small-sample readings and another model's blind reviews are not independent human reproduction. The benchmark found wrong statements even while all checks passed and reports subsequent fixes. README still reports errors in about one in ten MSVC C++ sample texts, mostly call arguments. Reported random selfchecks without failures across 29 binaries and 862,105 functions are not formal proof. Ghidra remains ahead in architecture breadth, GUI, debugging and some typing/readability. This collection checked the post, documentation and method only; it did not build, install, execute targets or rerun benchmarks. Analysis-test status does not imply independent validation.

Sealed candidate on November 30, 2026: 4 likes, 208 views, 0 reposts, 0 replies. Weeks describes the author's elapsed run span, not human work hours; performance is project-measured.

## Sources

- [Dimitri Fourny on Claude development and speed comparisons, November 30, 2026 at 01:28:53 Beijing time](https://x.com/i/status/2127092446010151215)
- [Pinned project README, committed November 30, 2026 at 00:55:37 Beijing time; supplementary static evidence](https://github.com/DimitriFourny/fast-decomp/blob/b64727aded1f6bcd60d866de425a349978522f7b/README.md)
- [Benchmark at the same commit: November 24/25 methods, failures and comparison limits](https://github.com/DimitriFourny/fast-decomp/blob/b64727aded1f6bcd60d866de425a349978522f7b/docs/BENCHMARK.md)

[中文](../fast-decomp-claude-rust-x86-64-decompiler-benchmark.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
