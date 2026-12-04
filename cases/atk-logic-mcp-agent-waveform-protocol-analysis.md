# ATK-Logic MCP：把逻辑分析仪协议与波形存档接给Agent，保留触发缺陷

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-04
阶段：相关项目

2026年12月4日18:01:03（北京时间），候选介绍atk-logic-mcp，让Codex、Claude Code采集正点原子ATK-Logic-Analyzer波形、统计并解码总线、读写.atkdl。补查定位hugelzhang/atk-logic-mcp，读取固定77320addfb34d3973d09a7af663de76023034587的README及测试报告；提交2026年9月12日18:48:14 UTC，为窗口前补充材料，不是本轮新实验。

文档称以厂商源码逆向、USBPcap对照及真机校准帧格式、触发和RLE，并用Python重建sigrok解码器宿主。支持16通道、1至200MHz、13个MCP工具、分层UART→Modbus/I²C→EEPROM及按时间输出事务；208个解码器从已安装厂商目录加载，不随仓库分发，不是逐一验证208种协议。真机需要设备及Windows WinUSB等配置，不暗示任意平台即插即用。

9月11日项目测试自报17项真机通过、0失败，CH0接自带PWM0，其余悬空；当前在线UART因未接而跳过。200MHz档用1kHz周期确认；RLE示例200MHz/800万点从约15.9MB/3.48秒降到99632字节/0.10秒，系同机同信号报告，不推广所有波形。报告另保留7月31日UART历史记录，两代测试不混作本轮复现。

关键限制是该机固件在恒定电平下仍录满，等待触发不是数据闸门；请求深度后残流曾导致频率虚高，项目改用截断及周期中位数；设备须独占。文档为MIT非官方项目，第三方驱动/解码器另有许可。这里只读文档，未运行测试、安装驱动或接设备；Agent接口用途明确，但AI是否参与最初协议研究未获证明。

候选封存0赞、13浏览、0转发、0回复；4 Stars为帖子快照，未重查。
17项真机、200MHz和RLE性能为项目报告；只接CH0，未独立复现。

## 来源

- [atk-logic-mcp候选介绍，2026-12-04 18:01:03北京时间](https://x.com/i/status/2128791685048008792)
- [窗前固定README，提交2026-09-12 18:48:14 UTC](https://github.com/hugelzhang/atk-logic-mcp/blob/77320addfb34d3973d09a7af663de76023034587/README.md)
- [同提交项目测试报告：9月11日回归与7月31日历史UART；未复跑](https://github.com/hugelzhang/atk-logic-mcp/blob/77320addfb34d3973d09a7af663de76023034587/atk-logic/TEST-REPORT.md)

[English](en/atk-logic-mcp-agent-waveform-protocol-analysis.md) | [返回目录](../README.zh-CN.md)
