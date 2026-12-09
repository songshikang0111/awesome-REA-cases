# Game Release Guard：用AI Skill与本地MCP审计五引擎游戏的逆向暴露面

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-09
阶段：相关项目

2026年12月9日07:10:43（北京时间），日文候选介绍钵钵猪BoBopig的Game Release Guard（grg v0.8.2）与五引擎实测。补查确认公开项目huangzhuzhu75-bit/game-release-guard，并读取固定80398463b27e01c1f01057d9a1f31f3a9de42673的README，提交于2026年12月8日20:12:46 UTC；该文档自称v0.8.5，与候选标题的v0.8.2分开，不将新版功能倒填成旧版已测。

项目面向Unity 6、Unreal 5、Godot 4、Cocos Creator与GameMaker的发布前逆向暴露审计：用AI Skill指导Claude Code、Codex等按引擎检查符号、源码映射、包及密钥泄漏，再通过本地CLI／离线stdio MCP规划、加固与核验。固定文档列7至8MB原生工具及14个MCP工具，后者12个只读、2个写入需双重确认；cloud AI的数据处理仍须另审，Skill不是权限沙箱。这里收录具体AI辅助理解发布包暴露面及防御流程，不是AI成功逆向全部五引擎的成绩。

README报告Unity 6原构建2.83毫秒被拆、加固后挡住一键工具，global-metadata.dat增15.7KB／0.17%、GameAssembly.dll增65KB／0.21%；Cocos 3.8.8原构建398.67毫秒恢复895源码文件，去.map后阻止该自动恢复；Godot 4.7.2改177符号、加密14个PCK包并拦23／23篡改包。均是项目表格报告，本合集没有读完整逐项验收材料或复跑，不能外推所有解包器或人工逆向均失败。

文档明确GameMaker 2024.14.4.222只读扫真实.yyp、data.win的VM／YYC为合成检查，真实IDE编译需认证且没有本地自动加密器；UE5的Pak／IoStore配置、回滚及fail-closed为自动测试，真实引擎打包／加密仍NOT_VERIFIED。安全边界强调配置不等于构建产物、更不等于运行行为，RECORDED_PASS不是独立验收，无法保证客户端不可破解。默认本地不上传的叙述还有Steam DRM显式授权上传EXE的例外。未下载工具二进制、目标游戏或依赖，未操作引擎、密钥或Agent配置；只读固定文档，按related-project收录。

2026-12-09候选封存1赞、125浏览、0转发、1回复；候选v0.8.2与所读固定文档v0.8.5口径不同。
五引擎是覆盖目录，不是五引擎真实构建全部验证；项目时长、开销及23／23均未独立复跑。

## 来源

- [候选：BoBopig的grg v0.8.2与五引擎实测介绍，2026-12-09 07:10:43北京时间](https://x.com/i/status/2130439964546445511)
- [固定README：v0.8.5 AI Skill／MCP、实测表格与安全边界，提交2026-12-08 20:12:46 UTC](https://github.com/huangzhuzhu75-bit/game-release-guard/blob/80398463b27e01c1f01057d9a1f31f3a9de42673/README.md)

[English](en/game-release-guard-ai-five-engine-exposure-audit.md) | [返回目录](../README.zh-CN.md)
