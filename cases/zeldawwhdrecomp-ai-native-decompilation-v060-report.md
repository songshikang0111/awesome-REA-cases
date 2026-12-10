# Wind Waker HD v0.6.0：介绍帖称AI辅助开发，新增实验性原生反编译构建

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-10
阶段：待验证

2026年12月10日04:08:13（北京时间）的介绍帖报道ZeldaWWHDRecomp v0.6.0，把Wii U的《The Legend of Zelda: The Wind Waker HD》带到其他平台。帖子将开发归于lschaupp与贡献者，明确建立在Wind Waker HD社区反编译项目之上，并披露AI辅助开发；没有说明模型、哪些函数由AI恢复，不能归功AI从零独立重建。

据帖，原有静态重编译仍为默认选项，新实验性构建可以直接编译22705个重建C++函数，游戏逻辑按60或120FPS运行，不依赖动画插值或帧生成。另列90FPS选项、CAS锐化、光影和文字改善、可做岛屿/地牢/任务的编辑器、游戏内随机化设置，以及Steam Deck陀螺仪和输入修复。支持平台声明包括Windows与Linux的x64/ARM64、Steam Deck、Steam Machine、Apple Silicon macOS和Android 13+。这些是介绍帖的发布范围，不是本合集测量的兼容或性能结果。

原生反编译构建据称目前只支持USA版；需自行合法取得Wii U游戏。未读取项目源码、发布说明、构建日志、逐函数比较或帧时间记录，未下载游戏或运行移植。22705是重建函数数量，不等于逐函数字节匹配或所有玩法已验证；高频逻辑也不自动保证行为等价。按明确目标与AI披露的未核转述收录，REA未提及。

2026-12-10封存237赞、6687浏览、23转发、1回复；22705函数和帧率均为介绍帖主张，不是独立测量。

## 来源

- [候选介绍帖：ZeldaWWHDRecomp v0.6.0、AI披露与实验构建限制，2026-12-10 04:08:13北京时间](https://x.com/i/status/2130756421377572945)

[English](en/zeldawwhdrecomp-ai-native-decompilation-v060-report.md) | [返回目录](../README.zh-CN.md)
