# Silent Hill Rust Remaster：Claude辅助社区反编译到原生Mac，v1.5保留构建边界

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-14
阶段：进行中

2026年12月14日05:37:04（北京时间），The Gaming Emporium（@TheEmporium83）介绍Majbal87的Silent Hill Rust Remaster v1.5：把1999年PlayStation《寂静岭》的社区反编译C代码转为Rust，连接自写Metal引擎，原生运行于Apple Silicon Mac。帖称Claude大量协助翻译、引擎、自动测试和优化，作者亲自调视觉与手柄反馈；不能把社区最初反编译也全部归功AI。补取确认发布者与完整正文，未观看视频。

补读项目README固定提交605a4444742fcb2d308179d5a3b248f3f1bee5a7，提交于12月14日04:36:14北京时间，早于候选；另读v1.5发布说明，发布时间12月13日07:44:56北京时间，是窗口前补充资料而非新候选。文档称最初版本仍依赖模拟PlayStation，11月重做为原生引擎；当前游戏规则约18万行（含测试与笔记），引擎约5万行，读盘约1.9万行，末期两周优化，约1800项自动测试并逐发布完整通关对照。计数、工期和通过情况均为项目报告，不是本合集统计或复跑。社区silent-hill-decomp作者未参与也不背书此移植。

v1.5说明原生宽屏扩展场景而非拉伸，绘距翻倍，增加Original音频模式，改善房间缺口、地图缩放与DualSense反馈。原游戏模拟仍30步每秒，60至240Hz只是画面刷新，上限4K不证明每台机器稳定达到。Original画面也不是逐像素PS1复现，仍用深度缓冲。由1.4更新保留存档和设置但须再选一次光盘；未测兼容。

发布说明称GitHub Actions按v1.5标签构建并提供来源attestation，但两份预编译绘图程序／烘焙接地文件沿用1.4发布镜像并校验哈希，因生成需要用户光盘与Mac GPU；不能称整个DMG仅靠公开源码在干净runner完整重建。本合集未下载DMG、验证attestation、编译或通关。

须自备美版SLUS-00707 v1.1 Redump BIN/CUE，macOS 14以上Apple Silicon，约2GB空间；应用未签Apple开发者签名，不支持Windows、Linux或Intel Mac。文档声明GPL-3.0不授权游戏资产；未单独审完整许可。收录为进行中的游戏保存移植，非官方重制、精确等价或独立安全认证。

候选封存196赞、4132浏览、27转发、7回复；补取200赞、4151浏览不覆盖封存。约1800测试与通关是项目口径，构建来源证明不等于游戏正确或安全。

## 来源

- [The Gaming Emporium转述Claude参与及v1.5功能，2026-12-14 05:37:04北京时间](https://x.com/i/status/2132228335296196863)
- [补充固定README，2026-12-14 04:36:14北京时间提交，早于候选](https://github.com/majbal87/silent-hill-rust-remaster/blob/605a4444742fcb2d308179d5a3b248f3f1bee5a7/README.md)
- [v1.5发布说明，2026-12-13 07:44:56北京时间发布，窗口前补充](https://github.com/majbal87/silent-hill-rust-remaster/releases/tag/v1.5)

[English](en/silent-hill-rust-remaster-majbal87-claude-v15.md) | [返回目录](../README.zh-CN.md)
