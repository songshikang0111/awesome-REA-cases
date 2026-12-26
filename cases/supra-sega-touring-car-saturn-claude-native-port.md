# Supra重建土星Sega Touring Car：Claude／Ghidra逐函数移植与30／60Hz边界

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-26
阶段：分析测试

2026年12月22日07:10:53（北京时间），候选介绍danisandoval的Supra v1.0.0：把1996年街机Sega Touring Car Championship的1997年土星版本重建为Windows原生C++／Direct3D 12程序，称首版于12月21日发布。作者另有Stratos土星Sega Rally项目，但两者游戏目标独立。候选明确归功Claude辅助开发、Ghidra逆向和自动精度比较，不把移植等同由AI独立完成。

补读固定于3c146e76的README，更新时间为12月26日18:42:25北京时间，晚于候选窗口。文档称SH-2程序由Ghidra反编译，再逐函数人工移植，Claude编码Agent在严格自动检查下工作；每个模式与界面均以BizHawk中的Mednafen土星核心作参考，按帧和内存比较，存档也逐字节核对。没有在此重跑比较、审查全部检查代码或取得独立复测，不能把项目的every／exactly措辞解释为所有输入路径均证明一致。

文档列锦标赛、Time Attack、双人分屏、调车、回放和存档，提供4K以上至原分辨率8倍、超宽屏、远景和CRT模式。默认GAME LOGIC=60将原版30Hz步进及常量换算为60Hz，不是插帧；30Hz才是原始速率。跨逻辑帧率录制与播放的回放／ghost会轻微漂移，同速率准确仍为项目声明；CPU小时间差未建模，转场可早晚一场，时钟检查画面被跳过。原分辨率渲染、HD浮点渲染与默认增强逻辑也不可混成同一精度指标。

只支持自备美国版CHD、Windows10／11 x64与D3D12 Shader Model6.5，无需土星BIOS，项目称不分发游戏内容。自有混音器近似主机效果、音乐来自用户光盘，CRT扫描束仍实验性。代码GPLv3不授权原游戏资产；本合集仅阅读公开文档，未下载游戏、运行构建或测试硬件。

候选2026-12-22快照257赞、9498浏览、56转发、8回复；后补文档不是窗口内新候选，也不是独立复现。

## 来源

- [Supra v1.0.0、Claude／Ghidra与功能介绍，2026-12-22 07:10:53北京时间](https://x.com/i/status/2135151045441733105)
- [补充固定README：逐函数移植、参考对照与已知差异，更新2026-12-26 18:42:25北京时间（窗口后）](https://github.com/danisandoval/Supra/blob/3c146e76aa9bc79e277f609f0d95aed9780a6bae/README.md)

[English](en/supra-sega-touring-car-saturn-claude-native-port.md) | [返回目录](../README.zh-CN.md)
