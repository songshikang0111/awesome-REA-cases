# Codex, REA and JADX on Ubuntu: registered tools are not an end-to-end APK reversing test

Category: Applications and clients · REA
Record date: 2026-12-21
Stage: Analysis test

At 18:51:31 Beijing time on December 21, 2026, 老炮大喇叭 (@xuanmenxiedi952) describes deploying Codex and REA on a Dell Latitude 5430 running Ubuntu 26.04 x86_64 so an agent can obtain evidence from local reversing tools through MCP. Reported versions are Node.js 24.23.0, Codex CLI 0.178.0, REA 7.2.0, OpenJDK 25, Ghidra 12.2, JADX 1.5.3 and jadx-headless-mcp 0.8.0. These identify the author's environment, not latest versions authenticated here.

The author reports REA Doctor passing Java, Ghidra headless and decompiler-component checks; JADX returning 1.5.3; and a running bridge registering Android tools in Codex. A specific diagnostic distinction is that binary_session lists Ghidra/Hopper but no JADX Provider, while Codex already exposes package/class/method inspection, class search, reference tracing, resource decoding, JNI binding and APK-signature inspection. One Provider list alone therefore cannot establish that Android integration is missing. Conversely, visible registered tools do not prove every invocation works.

The complete candidate ending explicitly says no APK was opened or executed, and no real APK end-to-end decompilation test was completed. The whole chain must not be called fully tested. Manifest, permission, component and ELF/PE analysis are proposed uses for future authorized samples, not reported sample results. The author warns readers to review installation plans, including extra tools such as Hopper, and manually check AI conclusions.

Retrieval confirmed attribution. The public record retains the environment, checks and limits without the author's local paths. No dependencies were installed, targets run, devices accessed or logs independently checked here. Retained as a deployment analysis test, not a successful malware investigation or APK crack.

December 21 sealed candidate: 184 likes, 9,255 views, 25 reposts, 10 replies. Doctor and registration outcomes are author reports, without real-APK end-to-end acceptance.

## Sources

- [老炮大喇叭's Ubuntu/Codex/REA/Ghidra/JADX setup and unfinished-test statement, December 21, 2026 at 18:51:31 Beijing time](https://x.com/i/status/2134964977740243226)

[中文](../xuanmen-ubuntu-codex-rea-ghidra-jadx-lab.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
