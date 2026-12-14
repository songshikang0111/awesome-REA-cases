# Claude Android and Sift: reported fields and an unimplemented REA patch idea

Category: Applications and clients · REA use unconfirmed
Record date: 2026-12-14
Stage: Related project

At 19:58:10 Beijing time on October 29, 2026, Qian Duoduo (@Peterxvip) relays Claude Android Sift research, claiming SIM-country, carrier, interface-IP and installed-app-list collection and reporting before login. Only the relayer and text were confirmed then, without an original researcher, build, hash, code locations, permissions, OS version or traffic evidence.

A November 17 candidate at 16:28:22 says an independent GitHub audit targets APK 1.260930.20, reading ANDROID_ID, SIM country/carrier, enumerating interface addresses and recording pre-login cold-start Sift traffic. The repository and traffic remain unread and secondary. The new post does not repeat installed-app-list collection, so all older fields are not assigned to that build. getSimCountryIso differs from getNetworkCountryIso: a Chinese SIM roaming in Japan can yield CN/JP. The post saw SIM collection, not evidence of both country values being sent. Local IPv6 can differ from a VPN exit. None establishes the cause of a KYC event or ban. Verification after login is anecdotal; risk weights and thresholds are unknown. Desktop also has telemetry, without guaranteed desktop safety or inevitable Android KYC. The author requests newer-build reproduction and controlled verification.

At 09:03:56 on December 14, Abraham Jim (@lijn55788013) suggests reversing with REA and removing the features. Parent-thread retrieval identifies Claude App device checks. The 08:15 parent by @Hengji1more claims 49 additions, listing VPN, DNS, routing, Wi-Fi signal, motherboard, baseband, carrier and IMEI TAC. It supplies target/request context, not an independent candidate, and no build, field inventory or capture supports its count. The 49 checks are not all confirmed as Android, Sift or the older build. The candidate proposes a REA patch idea, without evidence of analysis starting, successful removal or continued functionality.

The record remains organized around its existing Android target, distinct from desktop research. rea stays unknown: the new post recommends REA but does not demonstrate use, and earlier research did not attribute reversing to AI. Static SDK presence does not prove all fields are transmitted. No original audit was read, APK executed, check modified, identifier/account configuration accessed or user traffic captured here. No evasion or ban-prevention guarantee is offered.

October 29 candidate: 0 likes, 3 views, 0 reposts. No APK or traffic inspection here; AI assistance and banning causality are unknown.
November 17 sealed candidate: 0 likes, 163 views, 0 reposts, 0 replies. The build and cold-start traffic are secondhand reports.
December 14 sealed candidate: 1 like, 13 views, 0 reposts, 1 reply. REA is proposed, not demonstrated running.

## Sources

- [Qian Duoduo relays Claude Android Sift and field research, October 29, 2026](https://x.com/i/status/2115775197496365511)
- [Candidate supplement: 1.260930.20, SIM fields and KYC limits, November 17, 2026 at 16:28:22 Beijing time](https://x.com/i/status/2122607766976205099)
- [Abraham Jim proposes removing checks with REA, December 14, 2026 at 09:03:56 Beijing time](https://x.com/i/status/2132280392799617077)
- [Supplementary parent identifies Claude App and the 49-check claim, December 14, 2026 at 08:15 Beijing time; not a candidate](https://x.com/i/status/2132268078587126079)

[中文](../claude-android-sift-secondary-analysis-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
