# optics-agent-skills：Claude／Codex读Zemax镜头，以双引擎排查光学差异

分类：算法与功能重建 · 其他 AI 逆向
记录日期：2026-12-02
阶段：相关项目

2026年12月2日11:28:07（北京时间），HaruhI凉宫（@CommunismHaruh1）介绍光学Agent Skill：让Codex／Claude Code解析Zemax光学文件，计算光线追迹、像差、PSF/MTF，并进行波动光学逆向设计、波长标定及STEP导出。他强调Optiland与RayOptics读同一镜头独立计算，差异再排查，并提哈勃望远镜焦距验证。目标是已有光学模型的重建、互通和计算诊断，不是从实物直接恢复镜头结构。

补读laweit-lxy/optics-agent-skills固定提交3744248baf6a9fca9a1d5d4c1f55f90fdd728e65的README，原日期2026-11-23T12:42:32Z，窗口前。文档规定只读原.zmx、分离固定Python3.12引擎环境；Optiland0.6.3与固定RayOptics重算EFL及近轴F数，诊断逐面处方与玻璃目录、物距、瞄准、渐晕和瞳坐标。Cooke例中F2来自Hikari或Schott的折射率差约4.6e-6，修正后焦距为50.000394mm；Hubble例OpticStudio、RayOptics与Optiland均列57600.081mm。数字是项目文档报告，未重跑，不是本合集独立测量或哈勃实物检验。

README另列Chromatix/Prysm可微逆向设计、自合成灯谱的波长标定，以及CadQuery名义光机零件；合成标定不代表真实灯测过，零件未做公差、螺纹或碰撞检查，五种经典镜头的焦距/F数检查不证明视场照明或可制造性。核心MCP工具也不暴露全部脚本。双引擎可帮助发现导入差异，不等于所有结果正确或已完成需求到镜头的自动设计闭环。

作为具体AI分析与工程互通相关项目收录。帖子称2星只是当时传播快照；本合集未安装技能、运行引擎、读取用户镜头或制造零件，REA未提。

候选封存6赞、361浏览、0转发、4回复；2星为发帖者查看口径，双引擎对照未由本合集运行。

## 来源

- [HaruhI凉宫的光学Skill与双引擎介绍，2026-12-02 11:28:07北京时间](https://x.com/i/status/2127968022799483076)
- [补充固定optics-agent-skills README，2026-11-23T12:42:32Z提交，窗口前](https://github.com/laweit-lxy/optics-agent-skills/blob/3744248baf6a9fca9a1d5d4c1f55f90fdd728e65/README.md)

[English](en/optical-skills-codex-claude-dual-engine-lens-analysis.md) | [返回目录](../README.zh-CN.md)
