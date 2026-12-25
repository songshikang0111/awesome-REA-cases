# OMDU Revival：Claude Code辅助重建关服塔防游戏的后端与代理DLL

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-19
阶段：进行中

2026年12月19日20:16:18（北京时间），候选转述OMDU Revival：Orcs Must Die! Unchained是一款塔防动作游戏，官方服务于2019年关闭，原Steam客户端卡在登录界面。项目从头重建.NET 8后端，并用C++／MinHook代理DLL把UE3客户端变成房主监听服务器，目标是保留原菜单、账号、卡组、任务、奖励与最终运营版本的进度流程，而非分发游戏本体。

补读mustafaefe488-hub/omdu-revival固定提交df59dba的README，提交时间为2026年12月18日07:46:31北京时间，早于候选，作为项目文档补证，不冒充新窗口帖子。文档明确将逆向、实现和测试归功Claude Code，称登录、序章、生存地图波次与结算已在游戏内验证；主菜单、英雄、商店和任务等标为自动测试通过。测试工具据称每轮驱动约700个包，不是700项独立功能测试。Endless、Chaos Trials、每周挑战、LAN／VPN好友联机和Sabotage虽称已实现，游戏内验证仍进行中；不能把客户端能登录或本地流程跑通升级为完整多人复活。

仓库称只提供原创代码和配置，需用户自有Steam安装，并在本地用ILSpy提取客户端消息类；MIT仅适用于项目代码，游戏及第三方材料保留原权利。文档承认仍有GUESS估值，专用常驻服务器与英文安装指南在路线图。已读固定README，未读全部实现、测试日志或游戏内录像，未安装、执行代码、获取游戏文件或验证协议。封存作者字段为空，不把转述者当项目作者；状态为项目报告的进行中，不是本合集独立复现。

候选封存1赞、117浏览、0转发、0回复；约700包为文档对单轮测试流量的描述，不是本合集测量。

## 来源

- [OMDU Revival／Claude Code后端重建转述，2026-12-19 20:16:18北京时间](https://x.com/i/status/2134261538257080513)
- [补充固定README，提交于2026-12-18 07:46:31北京时间；区分真机、自动测试与待验证模式](https://github.com/mustafaefe488-hub/omdu-revival/blob/df59dba7d9b5573b691ba5cc4de192ed747183af/README.md)

[English](en/omdu-revival-claude-server-emulator-proxy.md) | [返回目录](../README.zh-CN.md)
