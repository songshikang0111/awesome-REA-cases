# OpenSidecar：Windows接iPad内置副屏，AI Agent辅助复现文档不等于AI完成逆向

分类：硬件与设备互通 · 未确认使用 REA
记录日期：2026-12-21
阶段：相关项目

2026年12月21日03:18:00（北京时间），候选介绍opensidecar/OpenSidecar：Windows经一根USB-C线把桌面送到未经改装的iPad，使用系统内置Sidecar接收端，不在iPad装应用，并回传Pencil、触控和键盘输入。帖子报告2732×2048、436.8秒内12860访问单元及29.44fps，且称各协议阶段分别验证。这些是来源报告，不是本合集连接硬件或计时。

补读固定8b276836 README及easy_agent_setup.md，README提交为2026年12月14日07:25:34北京时间，早于本轮，仅作背景。runbook明确写给AI Agent：让人执行硬件步骤，Agent解释与检查脱敏输出，分开离线构建、传输、认证、显示接纳、视频、输入，不得将构建通过称显示已工作。这构成AI辅助复现的相关项目证据，但没有指明原始逆向由AI或REA完成，因此不写成已证实AI破解Sidecar。

项目称参考Windows11／iPadOS26硬件路径工作，多点触控／手势仍仅自测、待现场确认，不支持所有系统组合。需要用户自己的、已经信任iPad的Mac身份作一次性准备，不能据零iPad应用推成不需Mac、绕过信任或通用即插即用；主图也明确为概念插图。测试签名内核驱动与USB改动有系统风险。本条只作非操作性互通与Agent复现流程摘要，不提供身份、密钥、抓取指令或认证绕过。未读取私有记录、取得凭据、安装驱动、构建或连接任何设备。

候选封存1赞、95浏览、0转发、0回复；帧率与运行长度为来源声称，未独立计量。
只确认AI Agent复现文档的存在，不确认AI参与原始协议恢复；加密实现互通不等于攻破密码保护。

## 来源

- [候选的OpenSidecar显示与输入互通报告，2026-12-21 03:18:00北京时间](https://x.com/i/status/2134730052034252998)
- [窗口前固定README：参考硬件状态、信任要求与概念图声明，2026-12-14 07:25:34北京时间提交](https://github.com/opensidecar/OpenSidecar/blob/8b27683644e370dcbbb736482fdc105cc0c767a7/README.md)
- [同一固定提交的AI Agent复现runbook，仅作AI辅助复现证据](https://github.com/opensidecar/OpenSidecar/blob/8b27683644e370dcbbb736482fdc105cc0c767a7/easy_agent_setup.md)

[English](en/opensidecar-windows-ipad-ai-reproduction-runbook.md) | [返回目录](../README.zh-CN.md)
