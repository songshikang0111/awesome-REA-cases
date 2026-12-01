# FullDex v1.8：AI辅助宝可梦单屏增强，明确不是全原生反编译

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-01
阶段：待验证

2026年12月1日09:45:05（北京时间），The Gaming Emporium（@TheEmporium83）介绍mamesj的FullDex v1.8，披露AI辅助开发，但不点名模型或具体AI任务。目标是把自有宝可梦掌机游戏放进统一启动器，以单屏宽屏、快速菜单、自由飞行、云存档／交换与ROM hack支持改善现代设备体验。帖子明确它结合仿真与逐游戏增强，不是完整原生反编译。

补读固定a4f84d397f0c8c63ca81d81bf22aeaa3dc5c7e87 README，提交12月1日07:01:03北京时间，早于候选。其How it works以DS部分说明内置melonDS，加一层识别当前屏幕、菜单与战斗状态的逻辑，把画面重排为16:9；60fps来自原30fps间的中间帧，不代表原逻辑帧率翻倍。文档列PC／Mac／Linux／Steam Deck／Android／iOS／改装Switch，但3DS仅Windows、Linux、Android和Switch为beta，Mac在测，iPhone／iPad稍后；部分语言未验证完整通关，Diamond／Pearl实验性。

帖子及文档列GBA、DS和3DS多部作品与增强；不据此声称所有游戏、语言与平台已完整测通，也不为每部游戏伪造独立逆向成果。AI归因仍来自介绍帖，所读文档未提供逐项Agent研究轨迹、性能测试或源码恢复验收。本合集未安装启动器、下载ROM、连接云存档或运行目标；须自备合法取得游戏，保留未核验。

候选封存83赞、3002浏览、6转发、1回复；60fps和4K是项目描述，不是本合集实测。

## 来源

- [The Gaming Emporium介绍FullDex v1.8与AI归因，2026-12-01 09:45:05北京时间](https://x.com/i/status/2127579707440877647)
- [补充固定README：仿真／增强架构与beta范围，提交2026-12-01 07:01:03北京时间](https://github.com/mamesj/fulldex/blob/a4f84d397f0c8c63ca81d81bf22aeaa3dc5c7e87/README.md)

[English](en/fulldex-ai-game-aware-emulation-launcher.md) | [返回目录](../README.zh-CN.md)
