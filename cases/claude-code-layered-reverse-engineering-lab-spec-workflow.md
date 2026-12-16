# Claude Code逆向实验室idea：分层工具接入，先写SPEC再验证重试

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-16
阶段：相关项目

2026年12月16日05:29:03（北京时间），一条英文课程宣传帖提出以Opus 5.5、Claude Code和免费开源逆向工具组成研究实验室。它把Ghidra、radare2、rizin、ImHex、ILSpy、dnSpyEx归入静态层；GhidraMCP、ida-pro-mcp、binja MCP、x64dbg MCP作为AI桥接；capa与binwalk用于分诊；另列x64dbg、pwndbg、Frida、angr，以及mitmproxy、Wireshark、jadx和Apktool。用途是让编程Agent串联不同分析阶段，而非让单个模型替代所有工具。

帖子提出从二进制分诊、反编译到SPEC.md，再验证并重试的流程，并声称可以让任意CTF二进制解释自己。这里只保留具体分层与验证循环的idea，不采纳任意目标都有效的宣传。作者称20个仓库，但未给逐项固定版本、桥接配置、CTF样本、SPEC内容、实际调用或验收日志；点名工具不证明已互通，也不证明每个工具支持同一模型。作者署名及所引课程内容未核，本合集未安装组件、连接MCP或运行二进制，REA未提及。

## 来源

- [Claude Code分层逆向实验室与SPEC工作流建议，2026-12-16 05:29:03北京时间](https://x.com/i/status/2132951093437149544)

[English](en/claude-code-layered-reverse-engineering-lab-spec-workflow.md) | [返回目录](../README.zh-CN.md)
