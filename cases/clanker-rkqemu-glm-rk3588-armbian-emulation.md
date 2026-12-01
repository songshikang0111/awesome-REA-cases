# clanker-rkqemu：GLM辅助重建RK3588硬件行为，Mali与NPU仍有限制

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-01
阶段：进行中

2026年12月1日06:56:42（北京时间），Vikash Mehra（@RealVikashMehra）介绍petabyt的clanker-rkqemu，称大部分RK3588 QEMU模型由GLM5.3编写，支持DDR训练、HDMI、GPIO、PMU并能启动原版Armbian。目标是为真实ARM SoC重建可运行硬件行为，使固件开发测试逐渐脱离每次都用开发板；不是RK3588设计文件或芯片物理复制。

补读固定587119a9e981a60adc3bf3b07730fc1ed3dae2aa的README，提交2026年12月1日06:27:27北京时间，早于候选，仅作项目材料。作者称给GLM5.3提供其称泄露的TRM及ARM v8a规范文本，以依次运行自制rk引导、专有DDR镜像、EDKII、ATF、最小Linux／busybox和未修改Armbian为里程碑；研究DDR细节时给模型Orange Pi5的maskrom访问。公开文档列16GB LPDDR5和DDR训练、HDMI／VOP2／eDP、GPIO／IOMUX／PMU／sha256；GPU用PCI总线VirtIO，Mali未实现，NPU未完成。测试设备是16GB Orange Pi5，不能称全程无板研究。

README给出Armbian命令及截图，是项目启动报告，不证明完整外设、时序、GPU或所有镜像等价。未取得CI通过记录或独立复现；无板固件CI是候选展望。本合集只读公开README与元数据，未读取所称泄露手册、下载固件／镜像、构建QEMU或运行目标，REA未提。

候选封存0赞、17浏览、0转发、0回复；16GB、启动及外设能力为项目文档报告，未运行模拟器，不分发所称泄露资料。

## 来源

- [Vikash Mehra介绍GLM／RK3588 QEMU项目，2026-12-01 06:56:42北京时间](https://x.com/i/status/2127537334107390017)
- [补充固定项目README，提交2026-12-01 06:27:27北京时间；方法、硬件依赖和未实现项](https://github.com/petabyt/clanker-rkqemu/blob/587119a9e981a60adc3bf3b07730fc1ed3dae2aa/README.md)

[English](en/clanker-rkqemu-glm-rk3588-armbian-emulation.md) | [返回目录](../README.zh-CN.md)
