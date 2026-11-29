# Winamp Enhancer回到Mac：Codex用DLL探针重建DSP与菜单栏应用

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-11-29
阶段：待验证

2026年11月29日06:57:33至06:57:46（北京时间），Richard Dingwall（@dingwallr）介绍用Codex恢复Winamp的Enhancer DSP插件。Winamp是Windows音乐播放器；作者喜欢该插件对鼓打贝斯等音乐的处理，改用Mac及Spotify、Soundcloud后，多年尝试eqMac等方案仍不满意。据其所知Enhancer自2001年后未再发布，也没有其他平台版本；这是他的背景判断，未核发布史。两条本窗口候选分别提出原生Apple Silicon应用目标，并说明从旧软件归档找到x86 DLL、交Codex以Ghidra反编译为类C伪代码。

补查同一作者完整串进一步说明：伪代码不足以直接恢复，Codex追踪参数、算术、查表、缓冲区和DSP状态来推断名字、类型及意图，并写32位Windows宿主加载DLL，用受控音频逐样本测量输出变化。随后以JUCE这个C++音频框架重建界面，打包为Audio Unit，经CMake与Xcode编译为Apple Silicon原生产物。作者报告在Ableton快速试听，听到了熟悉的Enhancer声音，再做成以Core Audio process taps处理其他应用音频的独立菜单栏工具，支持登录启动与视频通话暂停。511样本前瞻、约11.6毫秒延迟是作者给自动增益处理的数值，不是本合集实测或整个音频链路的延迟。

作者称复现了包括旧帮助文字在内的细节，但没有公开逐样本差分结果、误差容限、测试集合、源码、构建记录或跨应用兼容矩阵。试听与截图说明是作者报告，不证明DSP逐位等价或所有应用都可用。末帖明确重建复用了原名和资产，因此当前形态不能发到GitHub；少量提示即可重做是其判断，不是量化工时或授权。补取串中的帖子只作补充来源，不新增候选。未提REA，保持unverified；本合集未获取DLL或资产、执行宿主、编译插件或试听。

主帖候选封存0赞、27浏览、0转发、2回复；DLL候选0赞、3浏览、0转发、1回复。补查变化的浏览数不覆盖快照。

## 来源

- [Richard Dingwall的Codex／Winamp重建主帖，2026-11-29 06:57:33北京时间](https://x.com/i/status/2126812770704269796)
- [本窗口后续候选：旧归档DLL与Ghidra反编译，2026-11-29 06:57:38北京时间](https://x.com/i/status/2126812790849683941)
- [补充作者串：32位宿主与逐样本音频探针，2026-11-29 06:57:39北京时间](https://x.com/i/status/2126812797988229262)
- [补充作者串：JUCE与Audio Unit，2026-11-29 06:57:41北京时间](https://x.com/i/status/2126812803914985942)
- [补充作者串：原生编译和Ableton试听报告，2026-11-29 06:57:42北京时间](https://x.com/i/status/2126812808704909370)
- [补充作者串：Core Audio process taps菜单栏工具，2026-11-29 06:57:44北京时间](https://x.com/i/status/2126812817781354992)
- [补充作者串：511样本／约11.6ms前瞻与通话暂停，2026-11-29 06:57:45北京时间](https://x.com/i/status/2126812819811086763)
- [补充作者串：复用原名和资产，当前不公开，2026-11-29 06:57:46北京时间](https://x.com/i/status/2126812824336752806)

[English](en/dingwall-enhancer-winamp-codex-apple-silicon-reconstruction.md) | [返回目录](../README.zh-CN.md)
