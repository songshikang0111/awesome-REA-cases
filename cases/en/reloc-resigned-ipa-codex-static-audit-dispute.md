# A disputed audit of a re-signed Reloc IPA: Codex's static findings and the distributor's response

Category: Applications and clients · Other AI-assisted work
Record date: 2026-12-01
Stage: Analysis test

At 12:23:12 Beijing time on December 1, 2026, tutu (@tutuMochi) responds to an AI audit, describing the shared Reloc location-app backup as a free re-signed modification, not the developer's official package. The distributor attributes changes to restoring usability and discouraging resale and asks critics to identify what data was read and where it went. The target is behavior of a third-party modified IPA, separate from the collected idea of simply reviewing Reloc source.

The supplementary parent at 12:11:45 by Etienne21 (@Etiennezhou) says Codex only unpacked and statically inspected the package, without installation or execution. It reports a bundle identifier change from dev.reloc.ios to com.tutu.reloc, personal-development signing, additional encrypted data, decryption/checking code and Keychain reads/writes. Codex could not decrypt the data, found no additional injected plugins or obvious upload destination, and the analyst explicitly stopped short of confirming a Trojan while advising against installation. This parent is supplementary evidence, not a supplied candidate; the November 30 announcement at 21:50:51 is earlier context.

Neither account establishes the added code's actual purpose, and absence of an identified upload does not establish safety. Signature duration and source differences remain the analyst's report. No IPA, source comparison or audit files were obtained here; no installation, decryption or access to certificates or Keychain occurred. Risk and uncertainty are preserved without redistributing the package or declaring it malicious.

Sealed candidate: 3 likes, 198 views, 0 reposts, 0 replies. The two accounts are not independent validation of malicious behavior.

## Sources

- [tutu responds to the Reloc re-signing audit and data-theft inference, December 1, 2026 at 12:23:12 Beijing time](https://x.com/i/status/2127619500334088266)
- [Supplementary Etienne21 account of Codex's static-only audit, December 1, 2026 at 12:11:45 Beijing time; not a candidate](https://x.com/i/status/2127616617894887597)
- [Supplementary re-signed Reloc announcement, November 30, 2026 at 21:50:51 Beijing time; before the window](https://x.com/i/status/2127399965094023669)

[中文](../reloc-resigned-ipa-codex-static-audit-dispute.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/apps.md)
