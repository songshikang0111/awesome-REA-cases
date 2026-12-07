# Sayo O3C三键工作室：usb-rea找到字段，人补16位校验和，再让Claude问、按键答

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-07
阶段：进行中

2026年12月7日12:48:48至12:48:50（北京时间），Francois Lesage（@storagebits）介绍自有三键宏键盘逆向与3-Key Studio。补读storagebits/sayo-rea README，固定30f8197ca38bbfc483e6e5c8bd856c4ce0df0632，提交2026-12-07T00:47:13Z，早于本窗口。设备为SayoDevice O3C，三颗霍尔键、旋钮和OLED，VID:PID 8089:0009、固件1.4.12为项目记录，不与基线GAMEKB-K17合并。README称Claude Opus 5.5同一会话构建并撰写，作者操作硬件检查LED；usb-rea是不同项目，不凭名称当作morluto/rea。

Mac上没有usbmon或USBPcap，作者包装网页HID发送和接收方法记录时间与动作，再转为usbmon格式pcap给usb-rea；端点号和地址是合成的，报告字节、时序来自捕获，不是Linux真实总线抓包。usb-rea找对亮度和速度字段，却把另两字节拟合为查表和加30。作者指出它们其实是跳过自身的小端16位字和，报告在双向116帧上116/116一致。这是捕获集检查，不证明所有命令正确；人工修正不能隐去。

项目报告用hidapi而非Mac不能声明HID接口的pyusb，自制帧控制未在捕获中出现的亮度100与纯红；设置停留RAM，拔线恢复。补充串12:48:49及README第二部分将协议扩到OLED文字和六输入键位；屏幕写入与保存到flash是不同命令，工作室仅改RAM，退出恢复。状态流0x21尚未解码，不能声称压力传感器读数或全协议恢复；早先照片数字其实是按键次数。

同轮后续候选说明Claude CLI用JSON schema提问，三键选项、旋钮换页、OLED同步，Haiku预取可见分支，Claude Code沿会话构建和编辑单文件应用，已录会话可无API回放。README的Haiku 2.4秒、首构建90秒／0.23美元与后改13秒是作者单次示例，不是通用延迟保证。未运行工具、检查pcap或操作硬件，只读文档与作者串；结果仍是项目自报。

两候选封存分别1赞／122浏览与2赞／42浏览，均0转发；116/116和延迟数字来自项目文档，未复测。

## 来源

- [Francois Lesage的WebHID／usb-rea逆向PoC，2026-12-07 12:48:48北京时间](https://x.com/i/status/2129800268644823147)
- [补充作者串：16位校验和与RAM配置，2026-12-07 12:48:49北京时间](https://x.com/i/status/2129800272897777937)
- [同轮后续候选：3-Key Studio与Haiku预取、会话回放，2026-12-07 12:48:50北京时间](https://x.com/i/status/2129800276529861001)
- [补充固定README：O3C协议、人工纠错及工作室，提交2026-12-07T00:47:13Z，窗口前](https://github.com/storagebits/sayo-rea/blob/30f8197ca38bbfc483e6e5c8bd856c4ce0df0632/README.md)

[English](en/storagebits-three-key-macropad-usb-rea-checksum.md) | [返回目录](../README.zh-CN.md)
