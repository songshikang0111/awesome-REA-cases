# clanker-rkqemu: GLM-assisted RK3588 behavior modeling, with Mali and NPU limits

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-01
Stage: In progress

At 06:56:42 Beijing time on December 1, 2026, Vikash Mehra (@RealVikashMehra) introduces petabyt's clanker-rkqemu, crediting GLM 5.3 with most of an RK3588 QEMU model covering DDR training, HDMI, GPIO, PMU and stock Armbian booting. The target is reconstructing executable behavior of a real ARM SoC so firmware development/testing may need a board less often, not recovering chip design files or physically copying silicon.

Supplementary reading covers README at 587119a9e981a60adc3bf3b07730fc1ed3dae2aa, committed December 1 at 06:27:27 Beijing time, before the candidate and used only as project material. The author says GLM 5.3 received what he calls a leaked TRM and ARM v8a specification text, with milestones for his rk bootloader, a proprietary DDR image, EDKII, ATF, minimal Linux/busybox and unmodified Armbian. He gave the model maskrom access to an Orange Pi 5 to investigate DDR details. Public docs list 16GB LPDDR5 and training, HDMI/VOP2/eDP, GPIO/IOMUX/PMU/sha256; GPU acceleration uses PCI VirtIO, not Mali, and NPU is unfinished. A 16GB Orange Pi 5 is the test device, so this was not board-free investigation.

README commands and a screenshot are project boot reports, not full peripheral, timing, GPU or arbitrary-image equivalence. No passing CI record or independent reproduction was obtained; board-free firmware CI is the candidate's outlook. Only public README and metadata were read. The alleged leaked manual, firmware/images, QEMU builds and target execution were not accessed here; REA is unmentioned.

Sealed candidate: 0 likes, 17 views, 0 reposts, 0 replies. 16GB, boot and peripheral capabilities are project documentation reports; the emulator was not run and alleged leaked material is not distributed.

## Sources

- [Vikash Mehra introduces the GLM/RK3588 QEMU project, December 1, 2026 at 06:56:42 Beijing time](https://x.com/i/status/2127537334107390017)
- [Supplementary pinned README, committed December 1, 2026 at 06:27:27 Beijing time; method, hardware dependence and unimplemented features](https://github.com/petabyt/clanker-rkqemu/blob/587119a9e981a60adc3bf3b07730fc1ed3dae2aa/README.md)

[中文](../clanker-rkqemu-glm-rk3588-armbian-emulation.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
