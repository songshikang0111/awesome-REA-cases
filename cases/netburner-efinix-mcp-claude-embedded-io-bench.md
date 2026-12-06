# 给Claude一双硬件手：NetBurner／Efinix MCP台架，作者报告烧写与双串口验证

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-06
阶段：进行中

2026年12月6日13:07:19（北京时间），作者介绍为AI编程工具自动化上板与测试而自制的硬件台架。16路IO分四电压域，每域可选1.2、2、2.5、3、3.3、5V、供电750mA并测电流，每针可编程4.7K上拉。Efinix FPGA作交叉开关，把IO路由至RS-232 DCE／DTE、隔离USB串口、可配置终端的RS485与CAN、板载CPU、I2C主机及SWDIO。

逆向用途有把DB9收发信号分流到CPU UART嗅探串口、定时捕获以测波特率，以及16路50MHz、4K深度逻辑捕获。HTTP上的MCP让Claude Code控制真实电平和协议。作者还列PoE或12V供电、四个2A／60V固态继电器及480×240 LVGL触屏；屏可用但界面未写。

具体测试是告知Claude接了MSPM0C1104和SWCLK、SWDIO、复位、TX引脚，要求3.3V识别芯片，写入9600波特Hello World，同时在PC COM1与USB COM16查看输出，再降至1.8V复位确认串口仍工作。作者称Claude完成；没有日志、固件、抓波形或本合集真机测试，不视为所有目标均可自主逆向。

作者询问是否众筹，预计每台150至250美元，不是已开售价格。FPGA与自写代码拟MIT开源，但NetBurner核心网络与RTOS不开源；CPU为基于NXP1061的NetBurner SOMRT1061，若众筹才计划附NNDK开发许可。不能把整机写成完全开源。REA未提，未安装依赖或执行设备代码。

12月6日候选快照3赞、305浏览、0转发、1回复；测试为作者自报，售价及开源为未来计划。

## 来源

- [作者的MCP硬件台架规格、MSPM0C1104测试与众筹提问，2026-12-06 13:07:19北京时间](https://x.com/i/status/2129442540529279409)

[English](en/netburner-efinix-mcp-claude-embedded-io-bench.md) | [返回目录](../README.zh-CN.md)
