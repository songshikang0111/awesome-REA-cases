# Stratos重建土星Sega Rally：Claude辅助逐函数移植，保留时序差异边界

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-12
阶段：待验证

2026年12月12日12:56:21（北京时间），The Gaming Emporium（@TheEmporium83）介绍danisandoval的Stratos v1.0.1：把1995年土星版Sega Rally Championship的SH-2程序反编译后移植为现代Windows原生C++游戏。补取全文确认转述明确归功Anthropic的Claude编码Agent，报告自动准确性检查和架构复核，而非只有普通游戏移植宣传。

补读公开README并固定至cde08ea3a9774a6b80639cfe5fa247f99e90b6c7，提交时间2026年12月12日08:40:45北京时间，早于候选窗口，仅作补充文档。作者说使用Claude、Ghidra反编译与人工逐函数移植，每个画面和比赛均对照BizHawk内Mednafen土星核心的逐帧与内存表现，每次修改经过架构审查。这是项目自述的检查方法，不是本合集读过完整测试记录或独立重跑。

README列Direct3D 12、最高8倍内部分辨率与4K以上、宽屏、双人Battle和原生混音器；60Hz模式每场运行游戏步并转换常数，不是插帧，也可选原30Hz。文档同时承认声音效果为原生近似、某些转换可早晚一个field、宽屏吸引模式不画排名表，CRT光束模拟需120Hz以上且属实验。不能以原作完全一致的宣传抹掉这些限制。

需Windows 10／11 64位、Shader Model 6.5显卡与自有美版CHD；其他区域不支持。仓库称不含游戏数据、BIOS或游戏二进制，运行时读光盘素材，GPLv3附第7节运行时加载NVIDIA Streamline／DLSS的额外许可不授权世嘉素材。未下载游戏或release、构建代码、运行程序、验证60Hz性能或审计网络行为；REA未提。

候选封存26赞、785浏览、3转发、0回复；60Hz是项目模式描述，不是本合集测得帧率。

## 来源

- [The Gaming Emporium介绍Stratos v1.0.1及Claude归因，2026-12-12 12:56:21北京时间](https://x.com/i/status/2131614106385834011)
- [窗口外补充固定README：方法、功能、已知问题与素材边界，2026-12-12 08:40:45北京时间提交](https://github.com/danisandoval/Stratos/blob/cde08ea3a9774a6b80639cfe5fa247f99e90b6c7/README.md)

[English](en/stratos-sega-rally-saturn-claude-native-port.md) | [返回目录](../README.zh-CN.md)
