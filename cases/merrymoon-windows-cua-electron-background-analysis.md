# 汽水音乐后台控制碰壁：merrymoon拆解五种Windows AI CUA

分类：应用与客户端 · 未确认使用 REA
记录日期：2026-12-22
阶段：分析测试

2026年12月22日10:49:34（北京时间），merrymoon（@MerrymoonYong）报告前一日用后台Computer Use Agent（CUA，桌面操作智能体）操作Windows汽水音乐遇到UIA无障碍控件树为空，只能前台抢鼠标，于是研究trycua、DeepSeek dsh、Orca、Mira和Codex的源码与二进制并试用。五种工具在此属于同一后台互通比较，不拆成五个独立逆向成果。

补读同分钟作者串：其把空树归因Electron／Chromium懒加载无障碍，将后台点击丢弃和中文程序模糊启动列为其他问题；称trycua/cua-driver以虚拟触控和焦点保护在未遮挡窗口可不移动物理鼠标，dsh用Windows原生图形栈，Orca处理无焦点启动，Mira偏网页，Codex在Windows偏前台。以上均为作者比较，不是本合集全平台实测或永久排名。

作者还给出启用Electron无障碍及用Windows SMTC控制播放的替代方向，并称Win+L安全桌面隔离后五家都无法继续，建议隔离的虚拟桌面或正常API。锁屏限制不能写成已经被绕过，后台也不等于任何窗口遮挡状态都可用。串内未给版本、完整样本、计时或原始输出，本合集未执行音乐软件、播放媒体、运行Agent或复测API。作为与AI桌面工具有关的逆向／互通分析保留；没有确认AI本身代做源码和二进制分析，故rea为unknown。

候选快照1赞、226浏览、0转发、2回复；作者串是补充来源，不计作新候选。

## 来源

- [merrymoon的汽水音乐问题与五种CUA比较，2026-12-22 10:49:34北京时间](https://x.com/i/status/2135206080196362484)
- [补充作者串：Electron问题，2026-12-22 10:49:35北京时间](https://x.com/i/status/2135206084252225616)
- [补充作者串：trycua虚拟触控边界，2026-12-22 10:49:35北京时间](https://x.com/i/status/2135206086269702468)
- [补充作者串：其他CUA结构比较，2026-12-22 10:49:36北京时间](https://x.com/i/status/2135206088136077332)
- [补充作者串：SMTC替代与锁屏限制，2026-12-22 10:49:36北京时间](https://x.com/i/status/2135206089771880895)

[English](en/merrymoon-windows-cua-electron-background-analysis.md) | [返回目录](../README.zh-CN.md)
