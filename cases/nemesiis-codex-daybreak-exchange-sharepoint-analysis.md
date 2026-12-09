# NemesIIS：Codex分析Exchange与SharePoint二进制，区分认证前提并测试临时防护

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-09
阶段：分析测试

2026年12月9日06:37:22（北京时间）的候选转述Adam Kues用Codex与Daybreak发现NemesIIS，并由OpenAI分析Exchange、SharePoint二进制，定位共用.NET软件中的逻辑缺陷链。07:45:15的候选补CVE-2026-142748、12月2日联合报告与12月8日补丁的时间线，以及IIS与ASP.NET Framework范围。两帖是本窗口候选；补读的OpenAI与Searchlight作者文章均标2026年12月8日，不当作本窗口新候选或本合集新实验。

OpenAI原文说明：同一共用组件在两款产品里的用法不同，发现一款有风险不足以推断另一款。团队用Codex分析两边二进制，并在自己拥有的受控研究环境独立验证其发现；测试的Exchange服务器无需登录即可远程执行代码，测试的SharePoint则要求有添加或编辑站点内容权限的账号。这里的独立验证是团队内部对模型分析的实验，不是本合集或第三方复现，也不能不分版本／配置推到所有Exchange或SharePoint。团队称联合Searchlight报微软并通知CISA；微软准备补丁时，Codex还用于实验室设计、测试临时防护。

Searchlight原文将发现归于Adam Kues过去一个月在Daybreak协助下深入审查IIS，称在启用IIS与ASP.NET、默认网站不变的全新Windows上确认漏洞：纯逻辑问题、不依赖内存破坏、既有账号或定制应用，一个HTTP请求即可触发。公告称Windows Server 2012至2025上的相关IIS／ASP.NET Framework受影响，12月2日报告、编号CVE-2026-142748；详细技术文章暂缓公开。OpenAI则提醒微软更新显示范围超出Exchange／SharePoint，应按官方.NET Framework指导确认部署。候选中的ASP.NET Core不受影响及完整版本矩阵未在此另核，不由一句摘要替管理员判定安全。

两份原始说明支持具体的AI辅助二进制分析、跨产品影响判定与防护测试，但未公开足以复跑的载荷、逐版本环境或Codex操作记录。没有量化模型贡献、发现工时或全面防护成功率；12月2日至8日是披露协调时间，不是AI逆向耗时。本合集只读公开文章，不获取或执行利用代码、连接服务器、验证漏洞或测试补丁。保留analysis-test及作者归因，不写成全平台已独立证明可攻破或已全部修复。

两候选2026-12-09封存依次2赞／300浏览／0转发／2回复与0／23／0／0；不从传播量推断影响或模型正确率。
原始文章日期均2026-12-08；模型分析与受控实验由团队报告，本合集未复现或核完整补丁矩阵。

## 来源

- [候选：Codex／Daybreak、二进制分析与临时防护转述，2026-12-09 06:37:22北京时间](https://x.com/i/status/2130431569353662488)
- [候选补充：CVE、12月2日至8日时间线与受影响范围，2026-12-09 07:45:15北京时间](https://x.com/i/status/2130448652753645929)
- [OpenAI原始说明：跨产品二进制分析、受控验证与防护测试，2026-12-08](https://openai.com/index/vulnerability-response-with-ai/)
- [Searchlight／Adam Kues原始公告：NemesIIS发现、范围及披露边界，2026-12-08](https://www.slcyber.io/research/nemesiis)

[English](en/nemesiis-codex-daybreak-exchange-sharepoint-analysis.md) | [返回目录](../README.zh-CN.md)
