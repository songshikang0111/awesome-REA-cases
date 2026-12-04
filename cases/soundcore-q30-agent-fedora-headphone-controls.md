# Soundcore Q30不再只靠手机：Vlad Tarko称Agent试出设置，Fedora脚本控制模式

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-04
阶段：待验证

2026年12月4日06:48:58（北京时间），Vlad Tarko（@vladtarko）说Soundcore Q30耳机多数设置依赖手机应用，自己不喜欢，因此请AI Agent研究。作者称Agent通过试错找到具体设置触发，现在可以从电脑配置耳机；脚本面向Fedora，其他系统容易适配是其预期，不是已经完成的跨平台测试。没有给出模型名称或原始试错会话。

短链指向vladtarko/Soundcore-Q30。补读固定ea18eacd73fe7bdee4bd7dcfadc0fd8e72a5f619 README，提交于同日06:40:44北京时间、早于候选。文档把目标限定为Life Q30 A3028：通过蓝牙RFCOMM的控制服务，提供命令行、rofi菜单，以及连接时自动切回普通模式的可选用户服务。模式是普通、户外降噪、完全通透；另有模式、固件、序列号与电量查询。发送设置后等待设备ACK再报告成功，不是仅按发送成功判断生效。

README称在固件05.24、Fedora与BlueZ 5.87测试；手机Soundcore应用可能占用控制通道。该范围不能推广为全部Soundcore型号、均衡器或所有配置均已恢复，也没有成功率或延迟测量。只读公开文档，没有安装依赖、启用服务、配对耳机或执行脚本；文档测试是项目自报，非本合集复现。REA未提。

封存1赞、131浏览、0转发、0回复；固定文档自报固件05.24／BlueZ 5.87，未作独立真机测试。

## 来源

- [Vlad Tarko的Agent试错与Fedora耳机配置自述，2026-12-04 06:48:58北京时间](https://x.com/i/status/2128622548665385467)
- [候选前06:40:44固定README：A3028、三模式、ACK与测试环境](https://github.com/vladtarko/Soundcore-Q30/blob/ea18eacd73fe7bdee4bd7dcfadc0fd8e72a5f619/README.md)

[English](en/soundcore-q30-agent-fedora-headphone-controls.md) | [返回目录](../README.zh-CN.md)
