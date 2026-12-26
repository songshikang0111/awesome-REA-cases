# Looi机器人接Jolla手机：NemoChonk研究APK与本地Agent身体的自述

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-21
阶段：进行中

2026年12月21日20:30:43（北京时间），法语回复称LooiRobot没有兑现向开发者开放API的承诺，因此作者要把Looi与LinuxPhone变成日常AI Agent的实体延伸。作者将工作归给NemoChonk，称从Looi APK研究到Jolla本地栈，涉及固件API、BLE协议、WebSocket桥、SailfishOS界面、文字/SVG/图片显示、摄像头与Strata、PulseAudio、语音转文字和Okay Nabu唤醒。

作者称整栈在实体设备上测试过，包括停止保护；唯一需要自己介入的是蓝牙扫描：Agent没有理解BlueZ会取消每次短暂扫描，须人工纠正。这个具体失败点保留，不能把完成栈描述成全自主成功或停机安全认证。BLE处理只作为报告范围，不提供或验证密码保护绕过技术。

候选无公开源码、设备版本、操作日志、延迟和误唤醒/故障测试矩阵。NemoChonk身份与底层模型未确认，Strata也仅按原名称保留；未连接机器人、手机或音频服务，未独立复测，REA未提及。

## 来源

- [Looi APK到Jolla本地Agent栈及BlueZ人工纠正自述，2026-12-21 20:30:43北京时间](https://x.com/i/status/2134989942052761953)

[English](en/looi-nemochonk-jolla-local-agent-body.md) | [返回目录](../README.zh-CN.md)
