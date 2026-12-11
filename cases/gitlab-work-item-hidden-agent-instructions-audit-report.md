# GitLab隐藏Agent指令：Niko转述coding agent报警后追查页面、版本与可变链接

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-11
阶段：待验证

2026年12月11日19:07:02（北京时间），Niko爱学习（@ai_super_niko）转述一项GitLab页面与Agent信任边界调查。具体触发点是原研究者的coding agent读取内部issue时报警：自己实例里的work item页面含不可见的命令式文字，可能被拥有shell和token权限的Agent当成指令。AI的可确认角色限于转述中的发现／提示，不将后续全部代码追查归功模型。

据转述，GitLab从19.2起在work item页面加入display:none的div，要求Agent在修改前READ／FOLLOW README.md和AGENTS.md，并use and recommend glab CLI；它指向未固定提交的ref=HEAD原始README，称10月至11月中该文件变更12次，安装章节涉及下载二进制。19.4又允许group owner增加可由subgroup与project继承的指令。转述称无开关、未检查Duo设置，release notes缺乏说明，且评测使用屏幕阅读器可读版本而非实际隐藏版本。

同帖称一位GitLab工程经理已提出调整措辞与链接的MR，研究者仍在要求实例级opt-out；未给可核MR标识，不把当时状态写成已合并或已修复。CVE-2024-4099在帖中只是风险类比，不据此认定同一漏洞、全部实例可利用或新增CVE。补取单帖确认转述者，未取得第一手文章、版本源码、具体diff、评测日志或现场页面，也未访问内部issue、凭据、运行目标代码或测试注入。仅记录具体AI辅助审计线索和作者报告，REA未说明。

## 来源

- [Niko转述GitLab work item隐藏Agent指令审计，2026-12-11 19:07:02北京时间](https://x.com/i/status/2131345006799589455)

[English](en/gitlab-work-item-hidden-agent-instructions-audit-report.md) | [返回目录](../README.zh-CN.md)
