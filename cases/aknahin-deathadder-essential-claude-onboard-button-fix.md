# DeathAdder Essential侧键修复：AK Nahin与Claude读HID与板载设置，不刷固件

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-06
阶段：待验证

2026年12月6日07:52:58（北京时间），AK Nahin（@NahinAk）报告Razer DeathAdder Essential在macOS与Linux上侧键不工作，Mac版Synapse也不支持。先前Claude与Codex推荐的第三方映射器连点击都看不到，作者曾怀疑UGREEN集线器。后来与Claude Opus 5.5检查原始USB HID报告，发现普通键有信号，两个侧键完全没有；读取鼠标板载配置后发现均为disabled，再用Razer USB控制协议改回按钮分配，据称修复且不需要后台映射程序。作者明确说没有修改固件，并与Claude把操作整理成开源macOS小应用。

补读DeathAdder Fix固定提交96a32f331596fdfc8d9c52e07d2f8302177e19d8的README，该提交日期为2026年11月19日07:38:05北京时间，早于本窗口；它是实现背景，不能当12月6日新写出的代码。文档说明用IOKit访问90字节HID feature report，沿用Synapse与OpenRazer的协议，事务ID为0x1f，02/8c读按钮动作，02/0c写动作，CRC为字节2至87的异或。每次改动写两个板载profile并回读，不是仅拦截操作系统事件。文档推测曾在Windows Synapse配置后留下00禁用状态且由软件补偿；不能由此证明所有同款鼠标都有该原因。

项目声明Swift 5.9以上、macOS 13以上，含CLI与本机网页，可写快捷键、不改左右主键，并称设置跨重启与电脑保留。文档只测试USB 1532:0098的DeathAdder Essential；其他Razer型号的按钮和事务ID可能不同。应用为ad-hoc签名、未公证，需要输入监控权限；这些不是安全认证。README特别说明演示GIF由真实UI接假鼠标渲染，不是真机实验录像。只读帖子和文档，未审实现、运行单测、安装应用、接鼠标或验证持久化；修复效果仍为作者／项目报告。REA未提，不宣称从零发现协议或支持所有Razer设备。

候选封存0赞、7浏览、0转发、0回复；90字节协议、两个profile与回读为项目说明，未运行；演示GIF明确非真机。

## 来源

- [AK Nahin的Claude／DeathAdder Essential按钮修复报告，2026-12-06 07:52:58北京时间](https://x.com/i/status/2129363431887360127)
- [补充固定README：2026-11-19 07:38:05北京时间提交，协议、单型号限制与假设备演示说明](https://github.com/aknahin/mac-razer-deathadder-essential-fix/blob/96a32f331596fdfc8d9c52e07d2f8302177e19d8/README.md)

[English](en/aknahin-deathadder-essential-claude-onboard-button-fix.md) | [返回目录](../README.zh-CN.md)
