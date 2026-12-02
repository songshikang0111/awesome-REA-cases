# ESP32-OS：Claude参与Rust重建KolibriOS系统接口，原C程序重编译到P4

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-02
阶段：待验证

2026年12月2日10:47:47（北京时间），三项目合集称Claude Code花六七十小时为微雪ESP32-P4五寸触屏做ESP32-OS，以Rust重写KolibriOS系统调用而非套模拟器，称5.4MB、3.5秒桌面、Doom55fps和Quake27.5fps。工时与5.4MB是转述口径，不据此断言已覆盖全部KolibriOS。

补读TheUnkn0wnC0DE/ESP32-OS固定提交433c44f7699847a615dde44d94bae78f1244570d的README，原日期2026-11-29T16:58:16Z，窗口前资料。它明确归因Claude Code，说明原KolibriOS C程序重新编译给RISC-V后不改源码运行，不是执行原x86二进制。文档称在Waveshare ESP32-P4-WIFI6-Touch-LCD-5、v1.x芯片360MHz上，1.0.7镜像为5.7MiB（5957424字节），不同于候选5.4MB；保留版本差异，不强行统一。另报3.5秒桌面、Doom55和Quake27.5帧/秒。两次75分钟稳定运行属于1.0.6阶段，1.0.7未新做，不能冒充新版本耐久测试。

文档列NetSurf/QuickJS-ng、PDF与音乐等功能，但浏览器只分配10.5MB，大型Web应用不加载；Wi-Fi密码明文保存，所有程序共享地址空间，故障程序仍可干扰系统。预编译镜像面向v1.x，v3.x要另行源码构建，构建流程仅Windows。文档还明确GPL-2.0与ESP-IDF Apache-2.0组合镜像的分发许可仍在澄清，不能写成已消除许可问题。

这是具体系统接口重建与AI辅助移植项目；数值与兼容性是项目报告，不是本合集复现。未安装依赖、构建、刷写或下载游戏数据，REA未提。

合集整帖封存5赞、422浏览、0转发、0回复；六七十小时仅转述，无执行账本。

## 来源

- [ESP32三项目合集中的ESP32-OS介绍，2026-12-02 10:47:47北京时间](https://x.com/i/status/2127957874844541009)
- [补充固定ESP32-OS README，2026-11-29T16:58:16Z提交，窗口前](https://github.com/TheUnkn0wnC0DE/ESP32-OS/blob/433c44f7699847a615dde44d94bae78f1244570d/README.md)

[English](en/esp32-os-claude-rust-kolibrios-syscalls.md) | [返回目录](../README.zh-CN.md)
