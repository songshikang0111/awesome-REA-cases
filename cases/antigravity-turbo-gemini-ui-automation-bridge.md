# Antigravity Turbo：研究Gemini客户端差异，用原生辅助接口做后台任务桥接

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-15
阶段：相关项目

2026年12月15日16:07:45（北京时间），克劳没有德（@Keep_Liu）分享Antigravity Turbo文章。补取全文确认项目keepliu28/antigravity-turbo，作者称基于hejingzhouai/geminidock重构，让Antigravity把长日志、调研等任务交给官方Gemini桌面客户端后台执行，而不是代理模型私有API。AI参与安装与工作调度是明确用途，未证明AI完成接口研究本身；REA未知，按接口研究相关项目收录。

作者报告macOS用AXUIElement、Windows重写C# UIAutomation helper；称检查Windows Electron v1.27.4后发现本地目录能力存在但账号灰度不同，因此分W1-Local本地文件与W1-Bridge结果桥接路径，结果落盘result.md。列自动分诊、dispatch_async／collect／stats及多槽任务；文章同时出现4槽与6槽描述，不自行认定统一并发上限。其Mac两任务73.84与38.86秒、合112.7秒及约8816 Token节省是作者测量，未提供原始日志，也不是总墙钟延迟或额度翻倍证明。

Windows系统csc编译、双平台CI、备份卸载及完全不接触Cookie／Token均为作者声明，未另审源码、CI或配置。通过辅助功能不等于免封、平台授权或无数据泄漏；不采用文章彻底放心的安全结论。仅阅读帖子与文章，未克隆、安装、运行helper、授权桌面或访问账号。

候选封存0赞、217浏览、0转发、0回复；六处重构与MIT均为作者描述，未审仓库。

## 来源

- [克劳没有德的Antigravity Turbo文章入口，2026-12-15 16:07:45北京时间](https://x.com/i/status/2132749440645496954)
- [完整文章：Windows客户端差异与后台任务测量自述](https://x.com/i/article/2132747487119065088)

[English](en/antigravity-turbo-gemini-ui-automation-bridge.md) | [返回目录](../README.zh-CN.md)
