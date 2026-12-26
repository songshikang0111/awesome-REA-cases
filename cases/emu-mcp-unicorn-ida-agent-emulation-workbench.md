# emu-mcp：把CPU仿真状态与IDA桥接给AI的工具项目介绍

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-21
阶段：相关项目

2026年12月21日20:49:46（北京时间），中文帖介绍emu-mcp：把CPU仿真会话接到Cursor、Claude、Windsurf和Codex，帮助Agent不只读反汇编，也回读寄存器、内存和执行轨迹。帖子称项目12月19日建仓、MIT、约35星、v0.2.0，基于Unicorn、Capstone、LIEF，支持x86、x64、ARM、ARM64与MIPS，以及Shellcode和PE/ELF/Mach-O输入。

介绍列Windows环境/API桩、IDA Pro9.x插件、本地HTTP桥、内存检查、Tenet.trace导出及IDB注释回写，并称有原生依赖与MCP握手自检。将这些作为工具接口主张记录，不提供脱壳、解密或规避保护的操作步骤，也不推断任意目标都能正确执行。

没有具名分析样本、模型任务记录、版本化源码或验证输出。未展开仓库短链接、安装依赖、执行仿真或连接IDA；版本、许可证和星数仍为介绍者转述，REA未提及，按related-project收录。

## 来源

- [emu-mcp多架构仿真与IDA桥介绍，2026-12-21 20:49:46北京时间](https://x.com/i/status/2134994736704635047)

[English](en/emu-mcp-unicorn-ida-agent-emulation-workbench.md) | [返回目录](../README.zh-CN.md)
