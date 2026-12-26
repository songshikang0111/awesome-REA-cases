# NVDRIVER的计算与显示落差：MarsDoge转述AI辅助Rust驱动测试

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-22
阶段：待验证

2026年12月22日10:19:32（北京时间），MarsDoge（@MarsDogeCo）介绍NVDRIVER，称它以AI逆向辅助编写Rust Linux内核驱动，并转述Michael Larabel／Phoronix的测试。目标是替换NVIDIA内核模块及探索部分消费卡软件限制，不是从零恢复整个GPU软件栈；具体AI模型与贡献没有给出。

按帖主转述，RTX4080连接HDMI／DisplayPort、4K／6K显示器都黑屏，只能远程跑计算。对比官方620.73.04开源内核模块，SHOC、PhysX、FluidX3D、Blender CUDA和Lemonade多项接近，Darktable四项OpenCL更快；SHOC Reduction则611.51GB/s对982.70GB/s，OptiX五场景官方快1%—4%。RTX5080同样黑屏并出现Blackwell固件相关内核错误，更换固件未解决。数字是报道中的测试转述，不是本合集量测或普遍性能保证。

帖文解释上层CUDA／OpenGL／Vulkan等仍用官方闭源用户态库，下层仍加载闭源GSP固件，因此计算跑分接近不能推导为显示、初始化或全部硬件兼容已实现。没有取得Phoronix原文、公开代码固定提交、构建配置、日志或原始成绩；只补取确认这条帖的完整文字与作者。未运行驱动、改显卡、解除限制或访问固件，保留unverified，不把转述冠以独立复现；REA未提及。

候选快照0赞、95浏览、0转发、0回复；Phoronix测试只经本帖转述，未读原测评。

## 来源

- [MarsDoge转述NVDRIVER的Phoronix计算／黑屏测试，2026-12-22 10:19:32北京时间](https://x.com/i/status/2135198522186010830)

[English](en/nvdriver-rust-ai-nvidia-compute-display-limits-report.md) | [返回目录](../README.zh-CN.md)
