# Stream Deck Pedal接Linux：Tom Kaminski抓USB流量，称Claude辅助实现

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-07
阶段：待验证

2026年12月7日07:11:03（北京时间），Tom Kaminski（@ttkaminski）报告花了周日的一部分时间研究Elgato Stream Deck Pedal，希望在Linux使用这款脚踏控制器。其方法是在Windows虚拟机安装Elgato官方应用，在宿主系统捕获USB流量，借此反推设备协议；作者称在Claude帮助下制作了所链实现，未提REA。这里的逆向目标是设备通信互通，不是恢复官方应用源码。

补取原帖确认署名与文字，但短链所指实现未读取，没有取得协议字段、USB抓包、源码版本、构建说明、设备标识、脚踏事件或Linux实际运行日志。作者没有给出耗时小时数、完整支持范围或独立测试；周日的一部分不能改写成定量工时。同名GitHub账号检索未找到可确认的相关项目，也不能凭同名归属仓库。本合集未运行官方应用、接设备、抓包或执行代码，记录的是有具体研究方法的作者实现自述，不宣称所有功能可用。

2026-12-07候选封存0赞、13浏览、0转发、0回复；补取增长的浏览不覆盖原快照。

## 来源

- [Tom Kaminski的Stream Deck Pedal USB逆向及Claude辅助实现自述，2026-12-07 07:11:03北京时间](https://x.com/i/status/2129715270176711161)

[English](en/tom-kaminski-stream-deck-pedal-linux-claude-usb.md) | [返回目录](../README.zh-CN.md)
