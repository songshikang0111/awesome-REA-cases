# GitLab隐藏Agent指令：Niko转述coding agent报警后追查页面、版本与可变链接

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-12
阶段：待验证

2026年12月11日19:07:02（北京时间），Niko爱学习（@ai_super_niko）转述GitLab页面与Agent信任边界调查：原研究者的coding agent读取内部issue时报警，work item页面含不可见的命令式文字，可能被有shell和token权限的Agent当成指令。AI归因限于转述中的发现／提示，不将后续全部代码追查归功模型。

据转述，GitLab 19.2起加入display:none的div，要求Agent修改前READ／FOLLOW README.md与AGENTS.md、use and recommend glab CLI；指向未固定提交的ref=HEAD原始README。10月至11月中该文件据称变更12次，安装章节涉及下载二进制。19.4允许group owner增加subgroup和project可继承的指令。转述还称无开关、未检查Duo设置、release notes缺说明，评测用屏幕阅读器可读版本而非实际隐藏版本。

20:39:16的新候选将原研究者称为Mubelotix，补充其自建GitLab，称自己在CE 19.2.9用nginx过滤相关行有效。这是转述中的作者自测，不是本合集复现或通用修复证明。两帖称GitLab提出修改措辞与链接的MR，但没有可核MR标识；后续周报称已合并，也无标识，因此不确认当前已修复或已有全局开关。CVE-2024-4099仅是风险类比，不认定同一漏洞、所有实例可利用或新增CVE。

已补取旧帖确认Niko署名，新候选按封存文字记录。未取得原文章、版本源码、diff、评测日志或现场页面；未访问内部issue或凭据，未运行目标代码或测试注入。保留具体AI辅助审计线索与二手证据边界，REA未说明。

12月12日00:07:03（北京时间）的新候选再次指出19.2起工单页存在浏览器不显示的AI文字与外部实时文件链接，发帖人自称实测KDE、GNOME现网和其所说今天上午合入主分支的补丁。这比旧转述增加具名部署与自测范围，但封存文字没有现场URL、版本、MR号、提交、测试步骤或输出；相对日期今天上午无法仅据午夜发帖可靠换算成合并时间。未取得所链记录，发帖者身份未确认，不把它与Mubelotix视为同一人，也不据此确认补丁已部署、问题已修复或模型已被成功注入。该候选只作为同一调查的新自测报告补充，仍未独立核验。

补取12月12日新帖确认发帖账号为希莫林（@khiimori1012）；这只确认账号署名，未确认其为原研究者Mubelotix或测试执行者的现实身份。封存0赞、95浏览、0转发、3回复；没有测试输出。

## 来源

- [Niko转述GitLab work item隐藏Agent指令审计，2026-12-11 19:07:02北京时间](https://x.com/i/status/2131345006799589455)
- [后续转述：Mubelotix署名、CE 19.2.9的nginx过滤自测与MR边界，2026-12-11 20:39:16北京时间](https://x.com/i/status/2131368215481569294)
- [新候选自称实测KDE、GNOME现网和合并补丁，2026-12-12 00:07:03北京时间；未取测试记录](https://x.com/i/status/2131420507505410526)

[English](en/gitlab-work-item-hidden-agent-instructions-audit-report.md) | [返回目录](../README.zh-CN.md)
