# FPT的微软漏洞研究：李大歌转述DeepSeek／GLM分析Office与ASP.NET Core

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-12
阶段：待验证

2026年12月12日15:59:22（北京时间），李大歌（@lidageai）称越南FPT安全团队用DeepSeek与GLM发现微软三个漏洞，其中一个在Office且可远程执行代码，另外两个在ASP.NET Core（.NET的Web应用框架）。他说团队通过自家Token Factory运行两个模型，直接审源码、看二进制，微软已在12月8日补丁日修复，致谢写FPT Smart Cloud。按同一团队与平台的微软安全分析项目保留一案，完整列出两个产品及三项报告，不把三漏洞计为三个已核验成果。

补取确认署名与文字，没有CVE、受影响组件或产品版本、模型版本、源码／二进制分工、发现步骤、日志、PoC、FPT原始报告或微软公告。不能确认哪个模型发现哪项漏洞、是否需要用户交互、可达性、独立根因、补丁覆盖或致谢内容；ASP.NET Core两项未给类型，不能从Office继承RCE定性。12月8日是转述中的补丁日期，非本合集验证日期。未取得可读的补充原始公告，保留为具体安全分析项目的未验证转述；未取得或执行目标文件、利用或模型，REA未说明。

候选快照1赞、9浏览、0转发、0回复；Office一个RCE和ASP.NET Core两项均为转述，CVE与微软致谢未核。

## 来源

- [李大歌转述FPT的DeepSeek／GLM源码与二进制研究，2026-12-12 15:59:22北京时间](https://x.com/i/status/2131660163891536319)

[English](en/fpt-deepseek-glm-microsoft-source-binary-security-report.md) | [返回目录](../README.zh-CN.md)
