# duper-cves: agent-driven iOS patch maps, separating instruction receipts from CVE shape matches

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-16
Stage: Analysis test

At 01:10:02 Beijing time on December 16, 2026, a Chinese candidate introduces Ping-2o/duper-cves: compare Apple's official patches to map advisories back to functions and added checks, then look for unfixed siblings. The post claims twelve concurrent agents localized 82 CVEs and mentions an external backboardd PoC and sibling findings. This is retained as a public analysis project, without counting the retold PoC or suspected issues as vulnerabilities verified by this collection.

Supplementary reading examined the README pinned to f02216c470b8fa9635ffcab01ecdeb773ab396c2, committed December 15, 2026 at 17:20:22 UTC, or December 16 at 01:20:22 Beijing time: after the candidate but within this window. It is project evidence, not an additional candidate post. The project explicitly describes autonomous AI-agent authorship, no human writing and possible errors. Its first campaign compares iPhone17,5 iOS 27.0 RC (24A435) with 27.2 RC (24B115), using twelve parallel sweeps in three waves. It reports receipts for 82 of approximately 161 advisory lines, about 45 reaching its instruction-level PROVEN/CONFIRMED grades. WebKit and privacy/logic lines are excluded. Eighty-two lines do not mean 82 complete exploits or independent hardware reproductions.

The pinned docs also contain a 27.2 RC-to-27.3 (24C65) follow-up, reporting 86 of 137 advisory lines touched, about 67 with a located site or shape match and 19 explicitly unmapped. The opening says fourteen groups plus follow-ups, an older section still says eleven and the table lists fifteen items; these are not forced into one concurrency count. The project notes Apple does not publish a function-to-CVE mapping, so binary-shape attribution is not official confirmation. Reports retain falsifiers and honest negatives. Some macOS twin paths and device panics reportedly have runtime receipts, but this collection read only the README, without auditing each report or executing tests.

The public repository says it publishes analysis documents, excluding PoC files, firmware, complete raw disassembly and internal tools. Quoted excerpts and localization records do not mean every underlying receipt is public. It claims no original CVE-discovery credit. The candidate's claims about many zero-days remaining in the latest 27.2 cannot establish current exploitability or all-device impact while ignoring later 27.3 material. Only the high-level method and evidence grades are retained here, without trigger recipes. No firmware was downloaded, target executed, vulnerability validated or dependency installed. REA use is unspecified.

Sealed candidate snapshot: 22 likes, 1,617 views, 3 reposts, 2 replies. Engagement does not establish vulnerability validity.

## Sources

- [Chinese duper-cves introduction, December 16, 2026 at 01:10:02 Beijing time](https://x.com/i/status/2132885910676992190)
- [Supplementary pinned README, committed December 16, 2026 at 01:20:22 Beijing time, after the candidate](https://github.com/Ping-2o/duper-cves/blob/f02216c470b8fa9635ffcab01ecdeb773ab396c2/README.md)

[中文](../duper-cves-ios-agent-patch-diff-maps.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
