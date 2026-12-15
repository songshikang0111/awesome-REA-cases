# dockterm: rebuild personal Xshell workflows and debug ZMODEM bytes/backpressure with an agent

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-15
Stage: In progress

In an article shared at 14:54:19 Beijing time on December 15, 2026, nephen (@nephen5) says managing twelve servers requires mainly finding machines, passwords, fixed commands, files and a local terminal, so he wrote dockterm for daily Xshell workflows. He defines requirements/acceptance; an AI agent codes, packages and tests on real machines. No model or Xshell decompilation is claimed. He reports a December 7 first commit, 37 commits in eight days, roughly 2,000 core lines and version 0.2.8.

He reports ConPTY reducing 4 KB of random binary data to 1,637 bytes and changing 0x18 to 0x1b, prompting named pipes for SSH and ConPTY only for local terminals. Connection-time stty fixes a 0x0 remote pty. A 1.4 GB rz transfer reportedly grew to 3,846 MB and crashed; waiting for drain per block held it to 77 MB. An older path inserted 0x18 into bare **B and broke CRC. He says a real 1.4 GB SSH transfer was checked by sha256 and reproduced/fixed within half a day. Original data was not obtained for review.

The README at 4ad722c8c657fdbd0b89e5994bb8789e9aa5d6fe, committed at 15:36:02 Beijing time that day after the candidate, lists Windows OpenSSH/Node/Electron, DPAPI, remote lrzsz and reconnecting after resizing. Two-hop mode uses StrictHostKeyChecking=no and may misclassify a prompt if a jump-host password is unsaved; autofill is not audited security. The article's 129 MB portable package was not checked. Universal SSH/ZMODEM or Xshell equivalence is unestablished. Only docs were read; no installation, server connection or credential access occurred.

Candidate snapshot: 0 likes, 28 views, 0 reposts, 0 replies. Byte, memory and work-time figures are author measurements.

## Sources

- [nephen's article entry, December 15, 2026 at 14:54:19 Beijing time](https://x.com/i/status/2132730958667526473)
- [Complete dockterm article and transfer-test report](https://x.com/i/article/2132728879290941440)
- [Supplementary pinned README, committed December 15, 2026 at 15:36:02 Beijing time, after the candidate](https://github.com/nephen/dockterm/blob/4ad722c8c657fdbd0b89e5994bb8789e9aa5d6fe/README.md)

[中文](../dockterm-ai-xshell-workflow-zmodem-rebuild.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
