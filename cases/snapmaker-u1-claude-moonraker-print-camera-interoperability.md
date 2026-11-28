# Snapmaker U1接Claude：作者称用Moonraker上传G-code、开印与取画面

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-11-29
阶段：待验证

2026年11月29日02:13:25（北京时间），一位Snapmaker U1用户回复@RhysSullivan，称原厂固件运行Klipper，Moonraker在局域网开放且无需登录，因此其Claude能够自行上传G-code、开始打印和抓取相机帧。Klipper是打印机控制软件，Moonraker提供接口，G-code是打印指令；该报告的具体用途是Agent经已有接口操作自有3D打印机并查看过程。

按为AI实现设备互通的报告收录，未将它描述成逆向专有协议、破解固件或从零重建打印驱动。没有接口调用日志、固件版本、权限配置、打印对象、完整打印验收或安全检查，不能把开始打印写成整件成功，也不能外推所有U1或公网无需认证。

只有用户自述，保持unverified；REA未提及。本合集未连接设备、发送打印指令、读取相机或核查其局域网；局域网可达不等于适合无监督物理控制。

候选封存0赞、67浏览、0转发、0回复；未提供代码、日志或打印验收。

## 来源

- [Snapmaker U1用户报告Claude经Klipper/Moonraker控制与取相机帧，2026-11-29 02:13:25北京时间](https://x.com/i/status/2126741265886957650)

[English](en/snapmaker-u1-claude-moonraker-print-camera-interoperability.md) | [返回目录](../README.zh-CN.md)
