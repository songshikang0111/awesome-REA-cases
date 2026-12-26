# NVDRIVER's compute/display gap: MarsDoge relays tests of an AI-assisted Rust driver

Category: Hardware and interoperability · Other AI-assisted work
Record date: 2026-12-22
Stage: Needs verification

At 10:19:32 Beijing time on December 22, 2026, MarsDoge (@MarsDogeCo) introduces NVDRIVER as a Rust Linux kernel driver developed with AI-assisted reversing and relays tests attributed to Michael Larabel/Phoronix. The target is replacing NVIDIA's kernel module and exploring some consumer-card software restrictions, not recovering the entire GPU software stack. The AI model and precise contributions are unspecified.

According to the post, HDMI/DisplayPort with 4K/6K monitors remained black on an RTX 4080, so only compute tests could run remotely. Against official 620.73.04 open kernel modules, several SHOC, PhysX, FluidX3D, Blender CUDA and Lemonade tests were close, and all four Darktable OpenCL tests were faster. SHOC Reduction instead scored 611.51 GB/s versus 982.70 GB/s; the official driver led all five OptiX scenes by 1–4%. An RTX 5080 also had black displays and Blackwell firmware-related kernel errors unresolved by changing firmware. These are relayed test figures, not measurements here or general performance guarantees.

The post explains that upper CUDA/OpenGL/Vulkan components still use proprietary NVIDIA userspace libraries and the lower layer still loads proprietary GSP firmware. Similar compute scores therefore cannot establish display, initialization or complete hardware compatibility. The original Phoronix article, a pinned public-code commit, build configuration, logs and raw scores were not obtained. Retrieval only confirmed this post's complete wording and attribution. No driver was run, GPU modified, restrictions removed or firmware accessed here. Status remains unverified, without labeling a retelling as independent reproduction. REA is unmentioned.

Candidate snapshot: 0 likes, 95 views, 0 reposts, 0 replies. Phoronix testing is available here only through this post, not the original review.

## Sources

- [MarsDoge relays NVDRIVER Phoronix compute/black-display tests, December 22, 2026 at 10:19:32 Beijing time](https://x.com/i/status/2135198522186010830)

[中文](../nvdriver-rust-ai-nvidia-compute-display-limits-report.md) | [Back to editor picks](../../README.md) | [Full index](../../INDEX.en.md) | [Category](../../categories/en/hardware.md)
