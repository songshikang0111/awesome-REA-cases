# Recreate-AAA：观察游戏录像，以Agent从零重建Three.js片段

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-02
阶段：进行中

2026年12月2日04:33:58（北京时间），Weijia Zhang（@CharlieDreemur）澄清Recreate-AAA是非商业研究，仅公开Agent workflow/skill；游戏与视频权利属于原权利人。作者明确说没有反编译，不用原游戏文件、源码或提取资产，Agent只观察视频帧从零写Three.js。目标是从录制片段推断画面、规则与交互并制作浏览器重建，不是恢复原作源码。

补读项目README，并定位4025b9271a1d8eff1724170c29ed463fdd9826d0提交，原日期2026-12-01T21:34:33Z，即北京时间12月2日05:34:33。该文档是补充来源，不增加候选。流程先抽帧、可选查wiki写行为契约，再由自己的Claude Code、Codex等编码Agent构建，回放原始输入并对照录像，按差异清单迭代。没有输入记录时可从画面推断，预告片等电影化素材可用空轨迹；所以“相同输入”不是所有展示都持有原始控制器数据。可选Tripo模型和Gaussian splats，不是从原游戏提取资产。

README展示Elden Ring、GTA VI、NieR等片段，并自报Celeste第一章2小时21分钟、Cyberpunk相同输入6分钟。它们是同一流程的项目展示，不在这里拆成多个完整游戏移植，也不把宣传的“Same input. Same game.”当等价证明。尚未取得独立视觉误差、所有状态覆盖或原作全流程验证。提交消息自报916测试通过、Windows上两个测试在改动前后均失败；未重跑，单元测试不是游戏行为完整性证据。

本合集只读原帖、文档与提交信息，没有安装依赖、运行其代码、下载游戏素材或游玩演示。保留进行中，REA未提；工作流Apache-2.0许可不授权原游戏IP。

候选封存4赞、865浏览、0转发、0回复；公开流程与项目演示不代表原游戏权利或完整等价。

## 来源

- [Weijia Zhang的Recreate-AAA无反编译与版权说明，2026-12-02 04:33:58北京时间](https://x.com/i/status/2127863798908555746)
- [补充固定提交README，提交原日期2026-12-01T21:34:33Z](https://github.com/Recreate-AAA/Recreate-AAA/blob/4025b9271a1d8eff1724170c29ed463fdd9826d0/README.md)
- [补充提交说明中的测试自报，2026-12-02 05:34:33北京时间](https://github.com/Recreate-AAA/Recreate-AAA/commit/4025b9271a1d8eff1724170c29ed463fdd9826d0)

[English](en/recreate-aaa-video-frames-threejs-agent-research.md) | [返回目录](../README.zh-CN.md)
