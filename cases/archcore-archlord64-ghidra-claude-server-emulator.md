# archcore：Ghidra研究Archlord64位客户端、Claude署名的Rust服务模拟介绍

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-21
阶段：进行中

2026年12月21日22:07:18（北京时间），英文帖介绍archcore，一个从头实现的Rust/MariaDB服务端模拟器，目标是Archlord游戏64位Episode8客户端。帖子称协议由Ghidra研究客户端二进制重建，近期提交有Claude Opus5.5共同作者署名。署名是AI参与线索，不证明整个协议均由AI恢复。

报告已对真实客户端跑通握手、登录、十个职业的角色创建、567个NPC与商店，另有内置客户端模拟器和Rust伴生模块archbot，提供自主服务端玩家机器人。握手只作为功能互通范围记录，不提供密码分析或破解方法；NPC数量不表示全部行为已验收。

介绍称GPL-3.0，用户须自备64位客户端，没有给仓库URL、固定提交、测试日志、战斗/持久化覆盖或并发数据。未核提交署名与许可、取得客户端、运行服务或验证机器人；这些均是项目介绍者报告，非独立复现，REA未提及。

## 来源

- [archcore的Archlord协议重建、Claude署名与客户端互通介绍，2026-12-21 22:07:18北京时间](https://x.com/i/status/2135014251035287906)

[English](en/archcore-archlord64-ghidra-claude-server-emulator.md) | [返回目录](../README.zh-CN.md)
