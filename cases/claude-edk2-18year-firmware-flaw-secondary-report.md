# EDK II的18年旧漏洞：MAIC转述内部Claude的固件研究与补丁

分类：硬件与设备互通 · 其他 AI 逆向
记录日期：2026-12-01
阶段：待验证

2026年12月1日00:29:04（北京时间），MAIC（@malexc_ai）转述Anthropic Frontier Red Team的研究，称一个未公开身份的内部Claude模型在开源固件基础EDK II中发现自2008年4月存在的漏洞，涉及操作系统加载前的远程代码执行。此处收录的是AI辅助固件安全研究转述，不是闭源固件已经被完整反编译。

该帖列出CVE-2026-97631、9.5/10严重性、Google AI同期独立发现，并称Claude生成补丁、单元测试、回移修复和检测规则，修复10月15日合入但厂商部署可能数月。本窗口03:33:27的另一转述将位置描述为EDK II网络启动代码。以上先保留为帖子主张，再与官方材料区分核对。

补查CVE Program的CVE-2026-97631记录（2026年10月23日00:32:27北京时间发布）确认编号、CVSS4.0 9.5与NetworkPkg受影响至edk2-stable202608。TianoCore的10月22日22:34:29公告说明，机器在IPv4或IPv6 PXE网络启动期间，能送达其IP的未认证ICMP错误消息可使固定504字节字段的复制越界；已知固件构建的攻击者可能在DXE阶段执行代码。它不是任何启动方式、所有服务器都可攻击的证明。公告感谢Anthropic的Alex Matrosov与Google的Dan Holmes-Mitra，但未据此确认各自模型角色。官方PR #13302在10月15日08:09:15合入，描述加边界检查并修正偏移，报告单元测试修前失败、修后通过；这是项目测试报告，本合集未重跑。

官方公告、CVE与PR都是本窗口之前的补充背景，不是本轮新候选。未取得其所称Anthropic原文，18年历史、Claude生成全部补丁／回移／检测规则及模型自主程度仍仅为转述，合入也不等于厂商已部署。本合集只核对公开文本，没有获取或执行固件、复现漏洞或测试设备；AI研究归因保留未核验，REA未提。

主候选封存1赞、345浏览、0转发、0回复；官方登记支持CVE-2026-97631与CVSS4.0 9.5，固件漏洞与修复合入不等于Claude贡献全已核或厂商部署完成。

## 来源

- [MAIC转述Claude／EDK II漏洞，2026-12-01 00:29:04北京时间](https://x.com/i/status/2127439779700871592)
- [同窗口转述补充网络启动位置，2026-12-01 03:33:27北京时间；非一手技术验证](https://x.com/i/status/2127486182905057584)
- [补充CVE Program登记，发布2026-10-23北京时间；前窗口官方编号、严重性与范围](https://cveawg.mitre.org/api/cve/CVE-2026-97631)
- [补充TianoCore安全公告，2026-10-22北京时间；PXE前提与研究者署名](https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m)
- [补充官方修复PR #13302，2026-10-15 08:09:15北京时间合入；测试为项目自报](https://github.com/tianocore/edk2/pull/13302)

[English](en/claude-edk2-18year-firmware-flaw-secondary-report.md) | [返回目录](../README.zh-CN.md)
