# iosmux：Linux模拟、远程Mac与真机验收合一的Rust／MCP相关工作台

分类：应用与客户端 · 未确认使用 REA
记录日期：2026-12-21
阶段：相关项目

2026年12月21日13:24:33（北京时间），Nathan AI Lab（@KOF97AI）介绍据称12月20日建仓的iosmux v0.8.0。目标是让Linux服务器上的编码Agent通过一套Rust单程序与MCP接口调度苹果应用构建、兼容环境和验收，而不是在多个模拟器与远程脚本间切换。

帖子列本地无虚拟机x86sim、SSH远程Mac xcodebuild与跨进程flock锁、USB／Tailscale零WDA真机控制、网页控制台、失败UI流程缩减、多种外观／字体矩阵和静态.app／.ipa检查；默认15核心工具，全量49。转述仓库数字为Linux x86_64截图约3.7毫秒，USB-C真机列216应用约62.6毫秒；不能把两个操作的耗时合成通用Agent速度。

18星、MIT及外部GPL或非商业运行时独立进程调用均为介绍者口径，未审仓库、许可边界或测试日志。补取原帖确认署名，未运行模拟器、构建应用或连接真机。本条是AI兼容性与静态包检查相关项目，不声称AI独立逆向iOS、无需Mac完成所有构建或所有应用可运行。

12月21日候选快照4赞、207浏览、1转发、9回复；18星及15／49工具、3.7／62.6毫秒均为转述。

## 来源

- [Nathan AI Lab介绍iosmux的Rust与MCP验收入口，2026-12-21](https://x.com/i/status/2134882696430264808)

[English](en/iosmux-rust-mcp-ios-validation-workbench.md) | [返回目录](../README.zh-CN.md)
