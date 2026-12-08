# Oblivion Remastered Performance Fix：Claude 辅助引擎补丁与开发者基准转述

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-08
阶段：待验证

2026年10月21日01:30（北京时间）的转述介绍Oblivion Remastered Performance Fix：约40项引擎补丁改善CPU、内存、渲染与流送，而非主动降低画质。05:16报道引文点名LTSharpe，称在两周内由人指导Claude研究Unreal、原Gamebryo与AMD帧生成代码，制作基准并用机器码补丁对照游戏行为；旧原始日志未取得。这不是AI无人指导修好游戏。

旧转述列4K帝都开帧生成平均72到102 FPS（来源称41.7%），另一次1%低帧26到43；最高48%增长、少90%卡顿是旧标题口径，缺跨系统独立证据。12月8日14:03:28的新候选转述2.0发布，补读LTSharpe仓库README固定6cb716ab23ec504a8b38fcb6747fb7a69b837b91（12月6日15:18:52 UTC提交）及v2.0.0发布说明（12月6日14:59:01 UTC发布），均早于本窗口。README明确Claude Code做profiling、逆向、修复、基准及文档，LTSharpe定目标、规则、每项决定并逐版试玩，且有其他代码贡献者。

2.0项目基准是在Ryzen 7 5800X、RX 9070 XT、32GB RAM上，帝都正午飞行、4K、FSR Performance、光追开启、阴影High其余Ultra、无帧生成及无帧率上限。作者报告平均51到64 FPS、1%低帧18到46，33.3ms及以上帧302到0。发布说明限定原版为两次飞行均值，2.0数据来自一段可见录制；另两次隐藏运行65 FPS／48低帧，仍有一个37至40ms帧。因此零卡顿只是所录路径的观测，不是所有运行保证，且不能与旧开帧生成数字串作同一实验。

发布标Steam build 19115871，Game Pass仍实验性；README宣传多平台与AMD／NVIDIA／Intel支持，不等于本合集逐一验证。代码称MIT、内存内修改及不改变外观，但2.0发布明确有默认关闭的FoliageDetailTrim可能简化植被几何、UnfreezeClothCarry可能短暂改变布料运动；不把不降设置升级为所有可选项像素与行为完全相同。现已取得公开仓库与作者文档，纠正旧无确切硬件／构建信息的缺口，但未审源码、校验许可文件、运行发布物或基准，亦未观看录制、重现安全与兼容声明。REA未明示，保留unverified；性能与正确性仍为项目报告。

2026-12-08候选封存1赞、81浏览、0转发、1回复；未下载或运行Mod与测试包。

## 来源

- [Oblivion Remastered Performance Fix 的 Claude 工作与基准转述](https://x.com/i/status/2112597320084996380)
- [05:16报道引文：LTSharpe、人类指导、两周基准与机器码补丁](https://x.com/i/status/2112654176735928651)
- [本窗2.0版本、硬件与无帧生成测试转述，2026-12-08 14:03:28北京时间](https://x.com/i/status/2130181447667581057)
- [补充固定README，2026-12-06T15:18:52Z提交，窗口前：Claude归因与单机测试](https://github.com/LTSharpe/OblivionRemasteredPerformanceFix/blob/6cb716ab23ec504a8b38fcb6747fb7a69b837b91/README.md)
- [补充v2.0.0作者发布说明，2026-12-06T14:59:01Z，窗口前：录制与隐藏运行、默认项限制](https://github.com/LTSharpe/OblivionRemasteredPerformanceFix/releases/tag/v2.0.0)

[English](en/oblivion-remastered-claude-performance-fix.md) | [返回目录](../README.zh-CN.md)
