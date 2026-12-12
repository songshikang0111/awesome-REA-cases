# A Tmall Genie as a Mac microphone: Codex fails to find IN Sugar 6 firmware, then bridges official calls

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-12
Stage: Needs verification

At 23:36:21 Beijing time on December 12, 2026, forestkk (@forestkk1) says a Geely-customized Tmall Genie IN Sugar 6 plays audio from a Mac but exposes only output, not microphone input, and has only a power port on the back. They pressed Codex to find firmware but found none after an extended attempt. Included as interoperability research on an existing speaker and a failed firmware-acquisition path, not successful extraction or reversing.

Supplementary reading of the author's 23:36:21–23 thread describes switching to the official app's network-call feature. Codex runs an Android emulator on the Mac, installs the app and writes a small program using Core Audio to capture only emulator audio into BlackHole 2ch. The author says they disabled the emulator's own microphone, played a test sentence from the Mac mini speaker for the smart speaker to hear, and received the expected text on ChatGPT's webpage. Initially no reply was audible because Mac output still went to the speaker that was taking the call; switching output to Mac mini enabled conversation. The program, logs and image contents were not read, and source isolation was not independently tested.

This follows the official calling path rather than cracking firmware or creating native USB/Bluetooth microphone input. Each use still requires Internet access, calling and answering the speaker. The speaker-side call must be hung up afterward; merely leaving ChatGPT does not stop living-room sound reaching the Mac. A supplementary 23:39:37 reply says 6.2 Astra did not solve it but 6.3 Astra did; model names are retained as the author's attribution, not a replacement for the Codex method evidence. Thread posts only supplement evidence and do not expand the candidates. No speaker was operated, emulator installed, credential read or audio tool run. REA use is unspecified.

Sealed candidate: 0 likes, 8 views, 0 reposts, 1 reply. Both failure to find firmware and the working audio bridge are author reports.

## Sources

- [Candidate: forestkk's failed IN Sugar 6 firmware search, December 12, 2026 at 23:36:21 Beijing time](https://x.com/i/status/2131775171010941082)
- [Supplementary author thread: Codex, Android emulator, Core Audio and BlackHole, December 12, 2026 at 23:36:22 Beijing time](https://x.com/i/status/2131775172676096362)
- [Supplementary author test: disabled emulator microphone and output-routing problem, December 12, 2026 at 23:36:22 Beijing time](https://x.com/i/status/2131775174962040849)
- [Supplementary author thread: working conversation and the need to hang up for privacy, December 12, 2026 at 23:36:23 Beijing time](https://x.com/i/status/2131775177516294277)
- [Supplementary model-attribution reply, December 12, 2026 at 23:39:37 Beijing time](https://x.com/i/status/2131775991429341337)

[中文](../forestkk-tmall-in-sugar6-codex-mac-microphone.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
