# Skydive客户端静态研究：文章转述Christian Sparks用Astra拆macOS二进制

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-15
阶段：分析测试

2026年12月15日15:07:48（北京时间），@ez4yzs分享综述，全文称Christian Sparks（@csparks1919）发布当天以Astra研究Skydive macOS客户端，其他发现来自Reddit和AY Automate。目标是解释实时控屏与截图循环差异，不是恢复模型权重。文中12月14日发布是窗口前背景，未另读Sparks原帖。

文章转述com.openai.sky.dive 26.1213.1002518中的ScreenCaptureKit、LiveKitWebRTC、私有realtime/sd与computer.commands／results／safety事件，称17动作、虚拟指针、notes.md及Touch ID钩子；承认Accessibility树默认上传未证，RemoteScreen可能内部／未发布。不能把多方发现独归Sparks或凭字符串断定实际流量。

17—26倍速度、安全探针召回率与额度倍数是对官方材料的转述，未另查System Card或计时，不当逆向复现成绩。同文Saad的Opensky另列且不同于StoicEnso OpenSky。只读文章，未获取客户端、访问私有端点或执行目标。

共享候选快照2赞、185浏览、0转发、0回复；analysis-test不代表独立复现。

## 来源

- [综述入口，2026-12-15 15:07:48北京时间](https://x.com/i/status/2132734352668885161)
- [全文：Sparks／Astra和多方静态分析转述](https://x.com/i/article/2132732943059820544)

[English](en/skydive-csparks-astra-client-static-analysis.md) | [返回目录](../README.zh-CN.md)
