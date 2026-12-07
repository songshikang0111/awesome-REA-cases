# Sayo O3C's three-key studio: usb-rea finds fields, a human fixes the checksum, then Claude asks and keys answer

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-07
Stage: In progress

Between 12:48:48 and 12:48:50 Beijing time on December 7, 2026, Francois Lesage (@storagebits) introduces reversing his own three-key macropad and 3-Key Studio. Supplementary reading pins storagebits/sayo-rea's README to 30f8197ca38bbfc483e6e5c8bd856c4ce0df0632, committed 2026-12-07T00:47:13Z, before this window. The device is a SayoDevice O3C with three Hall-effect keys, a knob and OLED. VID:PID 8089:0009 and firmware 1.4.12 are project records, not the baseline's GAMEKB-K17. The README credits Claude Opus 5.5 with building and writing in one session, while the author drove hardware and checked LEDs. usb-rea is a separate project, not automatically morluto/rea because of its name.

Without usbmon or USBPcap on his Mac, Lesage wraps the configurator's WebHID send/receive methods, records timestamps and actions, and converts them into usbmon-format pcaps for usb-rea. Endpoint numbers and addresses are synthetic; captured bytes and timing are reported as real, not a native Linux bus capture. usb-rea identifies brightness and speed fields but fits two other bytes as a lookup and an offset of 30. Lesage identifies a little-endian sum of 16-bit frame words excluding itself, reporting 116/116 matches across both directions. This checks the captured set, not every command; the human correction must remain visible.

The project uses hidapi rather than pyusb, which cannot claim the Mac HID interface, and reports custom frames setting uncaptured brightness 100 and pure red. Changes remain in RAM and revert on unplug. The supplementary 12:48:49 reply and README part two extend the protocol to OLED text and six input bindings. Screen writes and saving to flash are distinct commands; the studio changes RAM only and restores settings on exit. Status stream 0x21 remains undecoded, so pressure readings or full protocol recovery are not claimed. Numbers in an early photo were actually keypress counters.

The subsequent candidate describes Claude CLI questions via JSON schema: three keys choose, the knob pages alternatives and the OLED mirrors them. Haiku prefetches visible branches; Claude Code builds and edits a single-file app in a resumed session, and recorded sessions replay without API calls. The README's Haiku 2.4 seconds, first build 90 seconds/$0.23 and edit 13 seconds are author examples, not general latency guarantees. No tool, pcap or hardware was exercised here; documentation and the author thread were read. Results remain project-reported.

The two sealed candidates have 1 like/122 views and 2 likes/42 views respectively, both with 0 reposts. The 116/116 and latency figures are project documentation, not reruns.

## Sources

- [Francois Lesage's WebHID/usb-rea reversing PoC, December 7, 2026 at 12:48:48 Beijing time](https://x.com/i/status/2129800268644823147)
- [Supplementary author thread: 16-bit checksum and RAM configuration, December 7, 2026 at 12:48:49 Beijing time](https://x.com/i/status/2129800272897777937)
- [Subsequent window candidate: 3-Key Studio, Haiku prefetch and session replay, December 7, 2026 at 12:48:50 Beijing time](https://x.com/i/status/2129800276529861001)
- [Supplementary pinned README: O3C protocol, human correction and studio, committed 2026-12-07T00:47:13Z, before the window](https://github.com/storagebits/sayo-rea/blob/30f8197ca38bbfc483e6e5c8bd856c4ce0df0632/README.md)

[中文](../storagebits-three-key-macropad-usb-rea-checksum.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
