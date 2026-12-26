# ZOTAC SPECTRA Link接Linux：Gemini／Antigravity研究FireStorm，ARGB同步仍有真机边界

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-22
阶段：进行中

2026年12月22日03:36:01（北京时间），作者称用Gemini与Antigravity写zotac-spectra-link，让Linux启用ZOTAC RTX50系列的三针ARGB主板同步，过去开关只在Windows FireStorm中。补读2026年12月21日16:00:58北京时间提交9bb710e9d23aaee783b4f0f703c524ab3f2f5f3b1118be6388b441397d2548ae的README，属于窗口前项目文档。

文档称静态研究FireStorm_V5.0.0.017E.exe找出板载灯控MCU的内外部切换，Python标准库客户端加入PCI筛选、固件校验、多卡拒绝默认写入、先读后写和回读。外部同步后由主板驱动LED，避免持续写显卡内部自动保存模式所带来的闪存磨损。报告测试的是RTX5090 SOLID OC、MSI MPG X870E CARBON WIFI与相关Corsair／OpenLinkHub组合，不能推广为全部RTX50型号已测。三针5V不能误接四针12V。

休眠S3或D3cold后的状态保持未做硬件测试；附带OpenRGB补丁只通过patch dry-run，尚未编译或在OpenRGB内运行。脚本与模板MIT、上游补丁GPL-2.0-or-later为固定文档所列。已读文档未运行测试、接I2C或改服务，不独立认证电气安全与兼容性；REA未提及。

## 来源

- [Gemini／Antigravity研究ZOTAC同步开关的作者自述，2026-12-22 03:36:01北京时间](https://x.com/i/status/2135096974571659431)
- [补充窗口前固定README：FireStorm研究、硬件与补丁限制，2026-12-21 16:00:58北京时间](https://github.com/dcgibbons/zotac-spectra-link/blob/9bb710e9d23aaee783b4f0f703c524ab3f2f5f3b1118be6388b441397d2548ae/README.md)

[English](en/zotac-spectra-link-gemini-antigravity-linux.md) | [返回目录](../README.zh-CN.md)
