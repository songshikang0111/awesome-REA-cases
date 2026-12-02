# ReaCut：研究剪映本地行为，制作独立视频编辑器

分类：应用与客户端 · REA
记录日期：2026-12-02
阶段：进行中

@zoozoo_ai此前说正在用REA逆向剪映并邀请贡献，链接Xiangyu-CAS/rea-capcut。与已有Mehal的CapCut编辑器不是同一项目。10月15日补查仓库10月13日研究和验证文档：作者用REA6.4.0检查macOS剪映11.0.12922包、被动观察新建项目和自造素材时间线，区分组件/字符串存在与真实行为，首轮不透明草稿不能直接认定为已支持格式。独立实现使用自己的项目格式和FFmpeg导出，不把商业素材、原二进制或完整原生调用图作为已恢复成果。验证记录报告293项通过、1项缺libx265跳过，以及隔离环境下实际安装包导出中文、混音视频和插件协议测试；Codex侧栏可见获用户确认，但完整宿主流程、跨平台与首次CI失败尚有边界。v0.5.0仅本地ad-hoc签名的Apple Silicon预览包，未公证。本合集仅阅读项目记录，不把作者验收升级为独立复现或跨平台CI全绿。

10月16日16:32与16:41（北京时间），同一账号 @zoozoo_ai 的两条候选回复补充：编辑器本身是较小的问题，版权素材与 AI API 才是卡点，工作量仍大。这是作者对项目缺口的具体说明，不是新版本通过验收；两条回复指向同一个短链，不另开案例，也不推断已恢复商业素材授权或云端 AI 服务。

2026年12月2日19:30:37（北京时间），同一作者ZOOZOO（@zoozoo_ai）再次明确ReaCut是用REA构建的开源CapCut替代品，称Mac版可用ChatGPT登录，让Codex Agent剪片或加入可编辑字幕，TTS本地运行。补读固定提交6efefab2565b98c0ae122bc667257b3aa46e4896的完整README；提交原日期为12月1日17:42:58北京时间，早于候选窗口，仅作项目说明补证，不当新测试。

该README列Apple Silicon Mac v0.9.0和Windows x64 v0.9.1预览包，Windows安装器未签名，macOS可能弹安全提示；不能把旧0.5.0平台范围当当前所有版本范围。文档把Mac应用内ChatGPT登录/Codex对话编辑和ChatGPT桌面本地Codex聊天右侧栏区分：右侧栏要求ReaCut 0.9.1以上，下载Mac 0.9.0者需按指南构建新版。另列Whisper离线字幕须先下载配置模型，TTS使用macOS内置或系统设置下载的声音，不是所有AI操作离线。当前源码的音乐推荐/试听也不等于下载预览包已有。这里只静态读文，没有下载、构建、登录或导出验证；新功能仍为作者与项目说明，没有新测试数，不消除历史宿主、CI、素材权利与完整功能等价边界。

此前候选为进行中邀请；10月13日文档是追溯补证，不是本窗口新完成结果。
2026-10-16同账号两条回复确认素材及 AI API 缺口；不视为独立验收或已获得商业资源。
12月2日候选封存0赞、15浏览、0转发、1回复；12月1日固定README为较早说明，未复测功能或签名。

## 来源

- [本轮作者贡献邀请](https://x.com/i/status/2110633692834222460)
- [项目源码](https://github.com/Xiangyu-CAS/rea-capcut)
- [10月13日研究边界（补充来源）](https://github.com/Xiangyu-CAS/rea-capcut/blob/main/docs/research/REA_FINDINGS.md)
- [10月13日项目验证记录（补充来源）](https://github.com/Xiangyu-CAS/rea-capcut/blob/main/docs/VALIDATION.md)
- [10月16日作者回复：素材与 AI API 是卡点](https://x.com/i/status/2111012473893703892)
- [10月16日作者再次说明版权素材和 AI API 缺失](https://x.com/i/status/2111014760024314365)
- [ZOOZOO新增Mac登录、Codex编辑与本地TTS说明，2026-12-02 19:30:37北京时间](https://x.com/i/status/2128089448437227580)
- [补充固定README：提交2026-12-01 17:42:58北京时间，预览版本与侧栏限制，窗口前](https://github.com/Xiangyu-CAS/rea-capcut/blob/6efefab2565b98c0ae122bc667257b3aa46e4896/README.md)

[English](en/reacut-jianying-open-editor.md) | [返回目录](../README.zh-CN.md)
