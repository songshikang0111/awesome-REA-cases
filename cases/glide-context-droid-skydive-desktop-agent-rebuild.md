# Glide：Context研究Skydive、Factory Droid实现跨平台桌面Agent的早期自述

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-16
阶段：进行中

2026年12月16日22:02:47（北京时间），TheCoderBTW称研究OpenAI Skydive的架构、流循环与安全模型后，正在做开源Glide，希望打破Mac与单模型限制。作者明确把研究归给@getcontextdev，把实现归给@factory的Droid workstreams；xreach核对署名和完整原帖，不是另一位开发者的Freefall分支。

其设计包括Windows／Linux／macOS、CPU本地模型或OpenAI／Claude／Gemini API、推理前挡敏感屏幕、持续观屏、可打断语音与文字、Rust监督器接管点击、移动鼠标或Stop立即撤销、可审计划与磁盘结果验证、SDK／MCP及MIT许可。作者自报Windows和Linux早期预发布，Rust核心、本地CPU规划、DOCX／XLSX／PDF工作流、SDK、MCP和早期语音通过404测试；这些未读测试日志。

作者明确没有Mac，无法测权限、Accessibility输入或与Skydive对照，macOS只称仓库有ScreenCaptureKit代码。Live room voice和通用App控制仍未完成；本地模式不需要Key不能覆盖所有API配置。未读仓库、安装、测试文档生成、观屏隐私或接管安全，不认定已完全恢复Skydive或跨平台稳定可用，REA未说明。

候选4赞、315浏览、0转发、2回复；xreach补读确认作者，未以稍晚321浏览替换封存快照。

## 来源

- [TheCoderBTW的Glide设计、404测试主张与Mac阻碍，2026-12-16 22:02:47北京时间](https://x.com/i/status/2133201175403209078)

[English](en/glide-context-droid-skydive-desktop-agent-rebuild.md) | [返回目录](../README.zh-CN.md)
