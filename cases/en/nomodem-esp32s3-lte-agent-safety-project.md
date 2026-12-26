# NoModem: ESP32-S3 software LTE and agent approvals, not permission-free access through SoftSIM

Category: Hardware and interoperability · REA use unconfirmed
Record date: 2026-12-21
Stage: Related project

At 15:32:26 Beijing time on December 21, 2026, 高山仰止 (@GaoShanZkk) introduces NoModem as software LTE on an ESP32-S3 without a separate baseband or physical SIM, emphasizing README instructions for AI coding agents to confirm the environment and frequency authorization before modifying transmitting firmware. Included as a related device-protocol experiment with an agent-facing workflow. Safety instructions alone do not establish AI independently reversing or developing LTE.

The README was read at jonathanmuller/NoModem commit 9d2c0de44b8a285ef93622aacff0a7deec94aa25, committed December 24 at 06:56:50 Beijing time, after the candidate window. It credits esp-sdr for I/Q access, parts of srsRAN and onomondo-uicc SoftSIM. Removing a physical card still requires a valid SIM profile; it does not remove subscriptions, credentials or authorization. No profile or network secret was accessed here.

The project table reports nine of fourteen 4G-phone items and nine of fifteen 4G-cell items complete. Ten-minute phone stability remains partial on a special test cell. The 4G cell was tested with one Android handset and does not yet forward internet traffic. 5G support is partial scanning; sign-in misses timing and has never transmitted. SMS and calls are untried. These progress reports are not a complete commercial phone or universal network compatibility.

Documentation requires a shielded/cabled controlled lab, an authorized test cell and permission for the transmitting frequencies. Transmission defaults off and AI must obtain explicit confirmation; real operator networks are outside the supported scope. Only public posts and README sections were read. No build, flashing, transmission, network connection or hardware reproduction was performed. Retained as a related project; reading documentation is not verification here.

December 21 candidate snapshot: 10 likes, 855 views, 0 reposts, 10 replies. 4G progress, 5G limits and safety boundaries come from later documentation and are not backdated to the post.

## Sources

- [GaoShanZkk introduces NoModem and agent firmware approvals, December 21, 2026](https://x.com/i/status/2134914879547204093)
- [Later supplementary pinned NoModem README, committed December 24, 2026 Beijing time](https://github.com/jonathanmuller/NoModem/blob/9d2c0de44b8a285ef93622aacff0a7deec94aa25/README.md)

[中文](../nomodem-esp32s3-lte-agent-safety-project.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
