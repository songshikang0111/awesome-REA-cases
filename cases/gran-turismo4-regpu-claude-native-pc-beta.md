# Gran Turismo 4 ReGPU：Claude Code辅助的原生Windows beta，插帧不等于模拟加速

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-05
阶段：进行中

2026年12月5日05:25:30（北京时间），项目介绍称zer0ducksgiven推出Gran Turismo 4 ReGPU v0.1.0-beta，借Anthropic Claude Code辅助，把Polyphony Digital的2004年PS2赛车游戏移植到Windows。它建立在Gustavo Canepa及贡献者的gt4-decomp与ReGPU渲染框架之上，称将反编译C/C++编为原生代码并使用Direct3D 12，不经PS2模拟器；未把上游反编译全部归功AI。

介绍列可配置分辨率、超宽屏、shader缓存、受Forza启发的可调追车镜头、GT/Arcade模式、驾照、车行、改装、Photo Mode和回放，以及键盘、XInput、鼠标菜单、多虚拟存储卡、PCSX2或原机存档导入。120fps及以上是插帧显示，默认游戏模拟保持60Hz；另有实验性360Hz车辆物理，不将两者混作普遍物理提速。

要求Windows 10/11 64位、兼容D3D12的GPU，以及自备合法取得的美版GT4 v1.01 PS2 ISO（SCUS-97328）。所谓Linux测试是WSL2下Wine与VKD3D-Proton兼容，不是原生Linux执行。锦标赛和耐力赛大多未测，仍有图形及音频问题。帖子中的下载与源码目的页面未读，没有构建、控制器、存档或全程比赛测试；功能与Claude贡献均为这篇介绍的转述，保持进行中而非独立验证成功。

候选封存61赞、1710浏览、9转发、1回复；120fps显示、60Hz模拟与360Hz实验物理为不同口径。

## 来源

- [GT4 ReGPU v0.1.0-beta与Claude Code的项目介绍，2026-12-05 05:25:30北京时间](https://x.com/i/status/2128963932689940574)

[English](en/gran-turismo4-regpu-claude-native-pc-beta.md) | [返回目录](../README.zh-CN.md)
