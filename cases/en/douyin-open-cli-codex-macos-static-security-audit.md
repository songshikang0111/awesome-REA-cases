# A Douyin CLI static audit: lencx uses Codex to separate signing, updates and device registration

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-04
Stage: Analysis test

At 12:15 Beijing time on December 4, 2026, the candidate author reports installing macOS ARM64 douyin-open-cli 1.0.0 and using Codex to statically inspect the binary and embedded SDK. Another candidate at 15:14:53 identifies the original analyst as lencx; author-profile retrieval was unavailable, so that attribution rests on the secondary account. The goal is understanding publisher authentication, updates and device information when connecting an official CLI to AI agents, not cracking a private account API.

The author reports that the installed file matches a newly downloaded package byte for byte and passes SHA-256 verification, but has only linker-generated ad hoc signing, no verifiable Developer ID, and a rejected Gatekeeper assessment. Byte identity and a same-origin checksum do not independently authenticate a publisher. Ordinary commands can check for updates every 24 hours, download a release and SHA-256 list from the same CDN, replace the CLI and Skill, and rerun the command with the new binary. The author says DOUYIN_OPEN_CLI_NO_UPDATE_CHECK no longer disables checks. This is a statically identified supply-chain exposure, not an observed malicious or tampered update.

The reported Go 1.25.11 build contains net/url and encoding/asn1 functions covered by advisories, with fixes reportedly in 1.25.13. Those advisories were not independently checked and resource exhaustion through CLI paths was not demonstrated, so an exploitable vulnerability is not established. HTTPS command telemetry reportedly includes OS, architecture, version, installation channel, subcommand, mode, time, duration, result and invocation ID; some events add error/HTTP categories and OpenAPI log IDs. OpenID becomes user_unique_id when available, otherwise a device ID or installation ID is used, allowing logged-out events to be associated.

Device registration is a separate path that can run before a QR code appears. The author says its URL and body include a Mac hardware UUID and serial number; the body can also contain MAC address, model, resolution, language, region and timezone. Logging a full URL could retain those identifiers. DOUYIN_OPEN_CLI_TELEMETRY=0 disables command telemetry only, not registration triggered by login and other operations. QR authorization requests default permissions; writes separately require confirmation and --yes. The 15:14 retelling summarizes this as default hardware-data transmission, but that must not erase the distinction between registration and everyday telemetry.

The author found no file content, full command-line or access-token fields in the two examined payload classes; this is not proof of no exfiltration anywhere in the program. Actual local transmissions, server retention and the bundled Skill remain unexamined. This collection downloaded no package, executed no CLI, logged into no account and accessed no credentials; the static analysis was not independently repeated and REA is unmentioned.

Original candidate: 3 likes, 1,002 views, 0 reposts, 2 replies. Secondary account: 0 likes, 31 views, 0 reposts, 0 replies.
Static payload fields do not establish observed transmission. Signing, update-chain and Go-version issues were not independently retested here.

## Sources

- [Original candidate reporting Codex static analysis, December 4, 2026 at 12:15 Beijing time](https://x.com/i/status/2128704597791502837)
- [Same-window secondary account naming lencx, December 4, 2026 at 15:14:53 Beijing time](https://x.com/i/status/2128749869603143881)

[中文](../douyin-open-cli-codex-macos-static-security-audit.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
