# HybridLink替代调试器固件：转述Claude从USB流量重建，项目仍提醒刷写风险

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-10
阶段：进行中

2026年12月10日19:41:25（北京时间），Embedded Systems／Embedsys Weekly（@embedsys）介绍STM32World的HybridLink：因ST未允许其分发ST-Link固件，团队用Claude Code根据嗅探的USB流量重写兼容实现。帖子称四小时得到初版，之后继续调整，不能把四小时写成当前全部功能的工时，也不能把转述当本合集观看并核验演示。

目标是让STM32World自己的STM32F103调试探针Jolt Connect、Streamline Connect能被STM32CubeIDE当作ST-Link使用，同时切换CMSIS-DAP去调试RP2350等非ST目标。帖子报告烧录、断点、live expressions、运行时换模式和可配置报告版本；还称可装ST官方固件再切回开放实现。固件独立实现bootloader与application，底层寄存器级编写；公开README同时明确建立在TinyUSB之上，因此不是没有任何第三方代码。

补读固定提交c665ba5fdbcfc2f13c51568085c7f0c25ca7d51b的完整README和MIT许可。提交时间为12月10日14:07:29北京时间，早于本候选窗口，作为项目背景而非新抓实验。文档声明不使用ST代码、HAL、CMSIS设备头、库，也不采用Arm CMSIS-DAP参考实现或SEGGER/WCH代码；J-Link协议由真机观察重建。文档列ST-Link、CMSIS-DAP、J-Link，以及默认不编译的WCH-Link模式，但J-Link仅面向OpenOCD开源驱动，SEGGER官方Commander的许可/真伪检查不在支持目标内。上述是不含厂商代码的项目声明，未做全库代码溯源或法律认定。

README的Status列Jolt Connect对STM32F407的连接、烧录校验、硬件断点和SWV等测试；CMSIS-DAP对RP2354报告80KB镜像烧录校验4.0秒，同硬件DAPLink CMSIS-DAP v1为8.2秒。还有STM32H562/C551、一个便宜ST-Link/V2克隆和CH32V307的有限测试记录；它们不是所有探针、芯片或系统的支持证明。ST-Link模式本身不能调试RP2350，应换CMSIS-DAP或J-Link。

项目仍警告测试不足、尚未随量产Jolt/Streamline出货，转换由用户自担风险，中断可能需要SWD重刷，退回DAPLink总需SWD。JTAG、SWIM与USB大容量存储拖放尚未实现，Windows及multidrop TARGETSEL未测；网页管理只在Linux Brave测过。转述还提醒该团队销售探针。这里只读公开文档和原帖，没有安装依赖、构建固件、刷探针或重跑测试，按进行中互通项目收录。

候选封存2赞、164浏览、0转发、0回复；四小时为转述的首版时间，4.0秒与8.2秒为项目特定测试，不是本合集复测。

## 来源

- [Embedsys转述Claude四小时初版与演示限制，2026-12-10 19:41:25北京时间](https://x.com/i/status/2130991272592568336)
- [补充固定README，提交2026-12-10 14:07:29北京时间，早于候选窗口](https://github.com/STM32World/hybridlink/blob/c665ba5fdbcfc2f13c51568085c7f0c25ca7d51b/README.md)
- [同提交MIT许可，仅说明项目原创代码许可](https://github.com/STM32World/hybridlink/blob/c665ba5fdbcfc2f13c51568085c7f0c25ca7d51b/LICENSE)

[English](en/stm32world-hybridlink-claude-usb-stlink-firmware.md) | [返回目录](../README.zh-CN.md)
