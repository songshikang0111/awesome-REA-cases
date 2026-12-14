# Unlocking a SCAR17's RTX 3080: an idea to give Neon the Linux diagnostic record to reproduce

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-14
Stage: Needs verification

At 02:00:17 Beijing time on December 14, 2026, the author publishes Linux diagnostics for a 2021 ASUS ROG Strix SCAR17 G733QSA with BIOS 331, a 5900HX, 16 GB GA104M RTX 3080 Laptop GPU and stock 240 W adapter, explicitly suggesting readers give the post to Google's Neon or another agent to reproduce on their hardware. The AI component is a concrete device-research reproduction idea; AI participation in the original work is unspecified. Mint 22.3, kernel 7.0.0-30-generic, 595.84 open drivers, CUDA 13.2 and PyTorch 2.7.1 are reported, not checked for authenticity or compatibility.

The author describes RTD3 sleep erasing in-memory changes, modprobe precedence, udev/TLP and persistence settings, and a missing nvidia-powerd service. Zagitta/gpu-unlock v2.0.0 reportedly addresses GPU restrictions at early boot, followed by NVML clock tuning within 130 W without VBIOS flashing. Claimed cold-boot 4096×4096 GEMM figures are BF16/FP32 accumulation 41.30→69.74 TFLOPS (68.9%); FP16/FP32 40.73→66.67 (63.7%); TF32 20.10→33.18 (65.1%); and FP16/FP16 37.59→67.32 (79.1%). The headline 79% belongs to the last path, not all training or inference.

Gemma4-12B Q4_K_M is separately reported at pp512 1,800.60 tok/s and tg128 49.00, with 129.5–129.9 W, 61–64°C, no hybrid battery drain, and zero max_abs_diff in three FP16/BF16 matrix comparisons. All are one-device author claims, without raw logs, pinned code or comparable repeated trials; three checks do not establish long-term reliability or all-operator correctness. Power, firmware and boot changes risk loss of access, data and hardware damage, so this is not a universal copy-and-run guide. No package, code, system change or retest was performed here. REA use is unspecified.

## Sources

- [SCAR17/RTX 3080 Linux diagnostics, cold-boot figures and proposed Neon reproduction, December 14, 2026 at 02:00:17 Beijing time](https://x.com/i/status/2132173780986273967)

[中文](../scar17-rtx3080-neon-gpu-unlock-reproduction-idea.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
