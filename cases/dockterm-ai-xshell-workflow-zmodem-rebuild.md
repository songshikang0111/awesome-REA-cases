# dockterm：重做Xshell个人工作流，Agent从真实ZMODEM链路修字节与背压

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-15
阶段：进行中

2026年12月15日14:54:19（北京时间），nephen（@nephen5）文章称管理12台服务器只常用找机器、密码、固定命令、文件与本地终端，所以写dockterm重做Xshell日常工作流。人写需求验收，AI Agent写代码、打包与真机测试，未给模型，也未称反编译Xshell。自报12月7日首提交、8天37提交、核心约2000行、0.2.8。

作者测得ConPTY使4KB随机二进制剩1637字节，0x18变0x1b，故SSH改命名管道，本机终端保留ConPTY；连接时stty修远端0x0 pty。1.4GB rz曾涨到3846MB后崩溃，逐块等drain后稳77MB；旧逻辑遇裸**B插0x18破坏CRC。作者称实际SSH推1.4GB比sha256，从复现到修复不足半天，未取得原始数据复查。

补读4ad722c8c657fdbd0b89e5994bb8789e9aa5d6fe README，提交同日15:36:02北京时间、晚于候选，列Windows OpenSSH／Node／Electron、DPAPI、远端lrzsz，窗口调整须重连。二跳使用StrictHostKeyChecking=no，未保存跳板密码可错分提示；自动填充不等于安全审计。文章称绿色版129MB未核包，不保证全部SSH／ZMODEM或Xshell等价。只读文档，未安装、连接服务器或接触凭据。

候选快照0赞、28浏览、0转发、0回复；字节、内存和工时为作者测量。

## 来源

- [nephen文章入口，2026-12-15 14:54:19北京时间](https://x.com/i/status/2132730958667526473)
- [完整dockterm文章与传输测试自述](https://x.com/i/article/2132728879290941440)
- [补充固定README，提交2026-12-15 15:36:02北京时间，晚于候选](https://github.com/nephen/dockterm/blob/4ad722c8c657fdbd0b89e5994bb8789e9aa5d6fe/README.md)

[English](en/dockterm-ai-xshell-workflow-zmodem-rebuild.md) | [返回目录](../README.zh-CN.md)
