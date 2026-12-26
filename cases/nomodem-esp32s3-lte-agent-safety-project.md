# NoModem：ESP32-S3软件LTE与Agent审批说明，SoftSIM不是无授权入网

分类：硬件与设备互通 · 未确认使用 REA
记录日期：2026-12-21
阶段：相关项目

2026年12月21日15:32:26（北京时间），高山仰止（AI版，@GaoShanZkk）介绍NoModem，称ESP32-S3无需独立基带或实体SIM卡即可实现软件LTE，并强调README要求AI Coding Agent在修改涉及发射的固件前确认环境与频率授权。收录为面向Agent的设备协议实验相关项目，不能由安全指令推断AI独立逆向或开发了LTE栈。

补读jonathanmuller/NoModem固定提交9d2c0de44b8a285ef93622aacff0a7deec94aa25的README，提交为12月24日06:56:50北京时间，属于窗口后资料。文档归功esp-sdr提供I/Q接入、srsRAN部分协议代码与onomondo-uicc SoftSIM。没有实体卡仍需有效SIM profile，并非无需订阅、凭据或授权；本合集不读取任何profile或入网秘密。

项目表格报告4G手机9／14、4G小区9／15项完成，手机十分钟稳定性仍只在特制测试小区部分达成；4G小区仅测一台Android手机，尚不转发互联网。5G只扫描等部分支持，入网时序不够且从未发射，短信与通话未试。不能把这些进度等同完整商用手机或所有网络兼容。

文档要求屏蔽／有线受控实验室、获授权测试小区和发射频率，默认关闭发射，AI必须先征得明确确认；真实运营商网络不在支持范围。只读公开帖子及README，未构建、刷机、发射、接入网络或复测硬件。状态为related-project，已读文档不是本合集验证。

12月21日候选快照10赞、855浏览、0转发、10回复；4G进度、5G限制与安全边界来自窗口后文档，未倒填为发帖时成果。

## 来源

- [高山仰止介绍NoModem及AI固件审批边界，2026-12-21](https://x.com/i/status/2134914879547204093)
- [窗口后补充：NoModem固定README，提交2026-12-24北京时间](https://github.com/jonathanmuller/NoModem/blob/9d2c0de44b8a285ef93622aacff0a7deec94aa25/README.md)

[English](en/nomodem-esp32s3-lte-agent-safety-project.md) | [返回目录](../README.zh-CN.md)
