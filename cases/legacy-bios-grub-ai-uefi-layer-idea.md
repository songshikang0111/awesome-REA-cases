# 旧BIOS机器继续启动Windows？借GRUB引导AI编写UEFI层的idea

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-16
阶段：待验证

2026年12月16日09:04:46（北京时间），一条中文回复假设微软彻底移除Legacy BIOS启动支持，讨论传统BIOS电脑如何继续启动Windows 11。作者先区分GRUB2自身支持BIOS与GRUB不能直接启动已删除BIOS路径的Windows，再提出用GRUB2或Syslinux引导一个开源UEFI固件模拟层，并问能否用AI编写。目标是为旧硬件重建启动环境的兼容接口，作为具体AI辅助固件兼容idea保留，不是已有启动成果。

本条未核验微软是否实际移除相关路径；没有机器型号、Windows构建、现成固件项目、模型、源码、内存映射、驱动兼容或启动测试。UEFI层存在不自动满足Windows全部要求，也不代表安全启动、TPM或所有老硬件可兼容。作者未具名、REA未说明；没有下载固件、引导设备或修改机器，保持未验证设想。

## 来源

- [GRUB2／UEFI层与AI编写的中文idea，2026-12-16 09:04:46北京时间](https://x.com/i/status/2133005380251009132)

[English](en/legacy-bios-grub-ai-uefi-layer-idea.md) | [返回目录](../README.zh-CN.md)
