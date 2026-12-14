# Weavon rebuilds Pandoc: black-box tests, permissive reuse and the limits of clean-room claims

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-14
Stage: In progress

At 19:50:09 Beijing time on December 14, 2026, Weavon author deyvium (@deyvium) responds to an analogy about rewriting someone else's work. The author says Pandoc's GPL Haskell source was never fed to a model or translated; document-conversion behavior was rebuilt from the Pandoc manual, public format specifications and a compiled binary used as a black-box oracle. The goal is a single Rust binary replacing Pandoc, plus an embedded PDF engine requiring no TeX. Models and development time are unspecified; REA is not mentioned.

The author does not claim every foundation was written from scratch: BSD/MIT foundations released by John MacFarlane were reportedly ported with attribution, while GPL reference Office documents, epub.css, translations, shell completions and texmath were deliberately excluded in favor of original styles and data. THIRD_PARTY_NOTICES at December 14's 19:53:40 commit 3dfaadd0 lists sources and licenses for pandoc-types, doclayout, citeproc, doctemplates and Lua-related material, as well as permissively reusable Pandoc default templates. Individual files need not all have the overall Pandoc project's license. The existence of this inventory was checked, not each file's provenance or legal status.

The pinned README dates v0.3.1 to December 12 and reports matching all 67,041 Pandoc 3.14 baseline test units, including 66,908 byte-identical units and zero regressions. It lists 56 input/83 output formats in native mode and 52/77 in compatibility mode. It also reports a 53-fold geometric-mean speedup across 11 workloads on a macOS ARM64 GitHub Actions runner, a 28–125-fold range and a 10.19 MB binary. These are project-defined samples and benchmarks, not arbitrary-document compatibility, equal-semantics speedups or complete Pandoc equivalence. Raw test artifacts were not audited and the converter was not run here. The author notes that a circulating chart describes v0.2.0 rather than the current version.

The author explicitly avoids a strict clean-room label: frontier LLMs may have trained on public code, so textbook two-room isolation cannot be promised. Companies must judge the repository's provenance record against their own compliance requirements. The author reply, pinned README version/test sections and complete third-party inventory were read. No target code was executed, dependencies installed or results independently reproduced. Retained as in progress; license statements are not a legal ruling.

December 14, 2026 candidate snapshot: 1 like, 14 views, 0 reposts, 0 replies. The author's clarification and project documentation are not independent reproduction or legal advice.

## Sources

- [deyvium clarifies AI-assisted black-box rebuilding and GPL boundaries, December 14, 2026 at 19:50:09 Beijing time](https://x.com/i/status/2132443021987680599)
- [Pinned README: v0.3.1 and project test definitions; commit December 14, 2026 at 19:53:40 Beijing time](https://github.com/weavon/weavon/blob/3dfaadd0d20f5aebbce91e99b0db1fc6ecd80447/README.md)
- [Third-party provenance and license inventory at the same commit](https://github.com/weavon/weavon/blob/3dfaadd0d20f5aebbce91e99b0db1fc6ecd80447/THIRD_PARTY_NOTICES.md)

[中文](../weavon-pandoc-ai-blackbox-provenance.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
