# BMDS: a Claude-assisted DOS-like P4 desktop, with no inter-program memory isolation in the docs

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-02
Stage: Related project

At 10:47:47 Beijing time on December 2, 2026, a three-project roundup introduces BMDS (Bare Metal Do Stuff), crediting an embedded engineer and Claude for a DOS-like desktop on Olimex ESP32-P4-PC with a terminal, BusyBox, SSH and signed packages. It identifies hardware and traditional desktop-function reconstruction, but no reversing of a proprietary system. This is a related AI-assisted embedded adaptation project, not established DOS binary compatibility. Claude participation is secondhand without author execution logs.

Supplementary reading checks README at jthwho/bmds commit ef05be9fc8bd8bbd9762befd7dd07bf0aa7bbed4, originally dated 2026-11-22T04:49:33Z, before the window. It uses ESP-IDF/FreeRTOS as kernel and supplies drivers, filesystems, windows, shell, program loading and a stable C interface, implemented in C++20. DOS means a single-user service model, not Linux. Docs list 1280×720, Ethernet, SSH/SFTP, packages and signed updates, limited to pre-v3.0 silicon; a separate v3 build is untried. The candidate's 60fps was not confirmed as a measured performance result in that README.

Important correction: the candidate claims RISC-V hardware memory protection prevents one program from crashing the machine. The README explicitly states that programs share one address space, with no memory protection between them, and faulty programs can crash the whole system. That pinned-document account takes precedence over the safety assurance. Release packages use a publicly available development signing key; docs say signatures prove integrity, not author identity. Signed packages therefore do not establish trusted-source authentication. The board has no radio and offers no Wi-Fi or Bluetooth.

This collection read documentation only, not key files, and installed, flashed or ran nothing. Stability and compatibility were not verified here. REA is unmentioned.

Whole three-project post: 5 likes, 422 views, 0 reposts, 0 replies at sealing. Conflicting documentation and retellings do not establish a safety feature.

## Sources

- [BMDS and memory-protection claims in an ESP32 roundup, December 2, 2026 at 10:47:47 Beijing time](https://x.com/i/status/2127957874844541009)
- [Supplementary pinned BMDS README: shared address space and development-signature limits, committed 2026-11-22T04:49:33Z](https://github.com/jthwho/bmds/blob/ef05be9fc8bd8bbd9762befd7dd07bf0aa7bbed4/README.md)

[中文](../bmds-claude-esp32p4-dos-desktop.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
