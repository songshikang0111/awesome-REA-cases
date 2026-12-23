# RenHDrum：Claude／Gemini辅助把Switch细腻振动带到不同手柄

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-17
阶段：进行中

2026年12月17日15:27:01（北京时间），The Gaming Emporium（@TheEmporium83）介绍Three-Dola（trzz1214）的RenHDrum v0.8.0。目标是在模拟器和原生PC重编译项目中保留Switch HD Rumble的频率、幅度与细节，而非仅压成普通强弱振动。补读固定提交493dfddc7967bd184423d16b84287882e0e363ec的README，作者明确致谢Claude与Gemini，同时承认Switchbrew、DualSense、SDL及模拟器社区先行研究；不能把协议发现全部归功AI。

项目称Rust引擎每5毫秒重建信号，通过C ABI给C／C++／C#宿主接入。DualSense结合触觉、扬声器和反应式扳机；Xbox One／Series转为四电机，v0.8.0增加DualShock 4与Xbox 360等双电机转换，以及25种单次效果、6层连续效果和音调通道。宣传列Brontide、Longshot和数款游戏重编译项目，但兼容取决于各宿主集成版本，不代表这些游戏均已由本合集测试。

补查v0.8.0发布页：首次发布时间为12月11日01:38:04北京时间，早于窗口，只用于核对版本与范围。发布说明称0.6／0.7宿主可直接换0.8库，旧0.5桥接只接受0.5.0；不能把新库通用于所有旧构建。列有Windows x64、Linux x64／ARM64与macOS ARM64产物，本合集未下载。README将Windows列Tier 1、Linux／macOS列CI构建的Tier 2；介绍帖明确后两者仍实验性，待真实手柄测试。Switch 2 Pro和2026 Steam Controller也有实验性限制。

已核读文档与发布文字，未运行库、模拟器或游戏，未测5毫秒周期、振动波形、蓝牙传输或真实手感。核心许可MIT OR Apache-2.0，文档／网站为CC BY 4.0，补丁各沿用上游许可；不是全部文件统一双许可。REA未提及，AI具体编写或研究份额未说明。

候选封存1赞、152浏览、1转发、0回复；5毫秒与效果数量为项目声明，不是本合集测量。

## 来源

- [The Gaming Emporium介绍RenHDrum v0.8.0，2026-12-17 15:27:01北京时间](https://x.com/i/status/2133463963744506014)
- [补充固定v0.8.0提交README，2026-12-11北京时间；AI致谢、平台及许可](https://github.com/trzz1214/RenHDrum/blob/493dfddc7967bd184423d16b84287882e0e363ec/README.md)
- [补充v0.8.0发布说明，首次发布2026-12-11 01:38:04北京时间；兼容边界](https://github.com/trzz1214/RenHDrum/releases/tag/v0.8.0)

[English](en/renhdrum-switch-haptics-claude-gemini-controller-bridge.md) | [返回目录](../README.zh-CN.md)
