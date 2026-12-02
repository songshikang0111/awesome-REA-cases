# Antigravity fails without TUN: Codex reportedly diagnoses language-server proxy behavior

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-02
Stage: Needs verification

At 12:58:05 Beijing time on December 2, 2026, a user reports Clash TUN slowing Windows Sunlogin/ToDesk remote control, while disabling TUN disconnects Antigravity's backend. They use the still-working Codex from a phone to inspect logs. The author attributes the problem to Antigravity's frontend reading the system proxy while its Go language_server ignores that proxy and ALL_PROXY, instead reading HTTP_PROXY and HTTPS_PROXY. This entry concerns AI-assisted reconstruction of runtime behavior, not decompilation of the whole application.

Codex allegedly first restored access with a temporary desktop .cmd launcher, leaving taskbar launches broken. The user then had the restored Antigravity write permanent user variables and local addresses in NO_PROXY, routing model requests through the proxy and remote control directly. The author reports resolving both symptoms and provides an automation prompt for AI diagnostics.

There is no application version, original log, packet capture or before/after benchmark. The Go backend's variable rules are the author's conclusion for this environment, not an established fact for every release. The prompt's LAN ranges, domains, fake-IP and sniffing settings are not a universally verified remedy. No supplied prompt was executed and no proxy or global configuration was changed here. REA is unmentioned.

Sealed candidate: 2 likes, 161 views, 0 reposts, 0 replies. Logs and performance comparisons were not obtained.

## Sources

- [User account of Codex diagnosing Antigravity proxy behavior, December 2, 2026 at 12:58:05 Beijing time](https://x.com/i/status/2127990667247063041)

[中文](../antigravity-codex-language-server-proxy-diagnosis.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
