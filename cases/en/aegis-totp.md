# Aegis: code-calculation comparisons and a separate Muse sandbox-unpacking report

Category: Algorithms and feature recovery · REA
Record date: 2026-12-12
Stage: Analysis test

Aegis is an open-source Android two-factor authenticator that generates time-based login codes. The original REA contribution traces code-display and copy calls in the APK, extracts the time counter, HMAC, truncation and zero padding, and creates comparison implementations in Python and browser WebCrypto. The records report identical results across three implementations for 133 inputs, including standard reference vectors. The goal is recovering and checking this feature, not recovering users' keys or bypassing authentication; the original APK was not run in that record. Original sources and historical evidence are retained. The new unpacking work is not a reproduction of the algorithm comparison.

At 19:19:56 Beijing time on December 12, 2026, Jegan实验室 (Jegan Lab, @JeganZhao1995) separately reports asking Muse to examine an Aegis APK in bubblewrap: tools offline, samples read-only, a single writable output directory, no PATH installation and no persistent processes. The list includes Zword, JADX, Apktool, DexRepair, baksmali and APKiD, with a claimed 33-tool allowlist for Zword. Explicit outputs are Apktool unpacking in 15.4 seconds, JADX decompilation in 76.1 seconds producing 3,075 Java files, and an observation of no INTERNET permission. Listing six tools does not establish that all completed analysis; file count does not prove decompilation semantics.

Retrieval confirms the author and wording, without APK revision, hash, commands, sandbox configuration, timing environment, file list or manifest. The supplied acceptance prompt asks for failed host writes, an offline test and unchanged sample hashes, but no actual logs of those checks are attached. Tool isolation does not prove the entire Muse/model chain is offline. The reported absence of INTERNET permission is not a full privacy or security audit. The author's claim that textual skills carry zero risk is not adopted: skills can still influence agent actions. A 17-second Chrome verification-page account in the same post is unrelated to the APK result and is not counted as another reversing result. All new numbers are author reports. This collection did not install tools, download the APK, unpack protected code or rerun TOTP and unpacking tests. The REA label comes from the original contribution; the new experiment names Muse without establishing REA participation.

New sealed candidate: 0 likes, 31 views, 0 reposts, 1 reply. The 15.4 seconds, 76.1 seconds and 3,075 files are author reports, not collection measurements.
The original REA comparison on 133 TOTP inputs and Muse unpacking are experiments reported in different sources. No revision in the new report establishes that the APK is identical.

## Sources

- [Case PR](https://github.com/morluto/rea/pull/1266)
- [Evidence record](https://github.com/morluto/rea/blob/main/website/evidence/aegis-login-code.md)
- [New separate experiment: Jegan Lab reports Muse sandbox analysis of Aegis, December 12, 2026 at 19:19:56 Beijing time](https://x.com/i/status/2131710640972796054)

[中文](../aegis-totp.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/algorithms.md)
