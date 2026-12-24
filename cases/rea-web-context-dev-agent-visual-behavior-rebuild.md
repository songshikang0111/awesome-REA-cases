# REA-Web：先捕获公开网页，再让Agent对照画面与交互重建

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-18
阶段：相关项目

2026年12月17日22:29:14（北京时间），候选发布Atharvsinh-codez/REA-Web，称把URL交给支持skills的Agent，经Context.dev捕获页面，再重建响应式网页、微动效和交互。具体目标是从可见页面研究设计与行为，而不是恢复服务器源码；名称带REA不证明调用morluto/rea工具，按other-ai相关项目收录。

12月18日15:03:37的候选回复提醒安装前检查SKILL.md，称reverse-engineer-website的Gen与Socket为Pass、Snyk为Fail，而design-to-code的Snyk为Warn；还称Context.dev基础抓取可免key、每月1000免费积分。没有取得对应审计报告或计费页面，这些只是回复者当时的转述，不表示本合集安全审计或认可全部步骤免key。

补读固定c34aeaa319d54a38890b4b67e3852bce2b35d211的README，原提交2026年12月19日15:46:38北京时间，晚于候选窗口，仅用作后续项目说明，不反推所有功能在12月17日已存在。文档描述桌面／移动全页截图、文字与图片捕获，浏览器探测载入、滚动、悬停及标签页等状态，再用design-to-code写真实页面，逐块比较截图、每视口至少两轮修正，最后比较交互并给准备度判断。默认推荐Next.js，也可选其他栈。项目提供一张自称真实运行的对照图；本合集未查看图像或重跑。

文档要求支持skills的Agent、Node.js20+、浏览器与Context.dev API key；滚动捕获需付费计划。它与前述免key基础抓取说法的时间和范围不同，不能据此保证整套流程免费。单URL只对应一页，仅研究公开页面，不绕过登录、付费墙或机器人挑战。Canvas／WebGL／Lottie／视频和无ARIA控件存在探测盲点；推断应标注，商业字体采用获许可替代。不重建后端、真实表单服务、账号或支付，只能使用有权复用的品牌、文案与图片。探测器加载后阻止非GET和不提交表单是文档设计，不是本合集安全审计。未安装、提供凭据、捕获目标站或执行代码，通用网页还原效果未经独立验证。

初始帖快照71赞、3144浏览、4转发、22回复；12月18日新增回复0赞、11浏览、0转发、1回复；传播及审计标签转述都不是本合集的安全验证。

## 来源

- [REA-Web与Context.dev网页重建发布帖，2026-12-17 22:29:14北京时间](https://x.com/i/status/2133570219733901330)
- [补充固定README：原提交2026-12-19 15:46:38北京时间，晚于窗口，流程与限制](https://github.com/Atharvsinh-codez/REA-Web/blob/c34aeaa319d54a38890b4b67e3852bce2b35d211/README.md)
- [补充同一提交的日期记录，非窗口内候选或运行验证](https://github.com/Atharvsinh-codez/REA-Web/commit/c34aeaa319d54a38890b4b67e3852bce2b35d211)
- [安装前审计标签与基础抓取额度的回复转述，2026-12-18 15:03:37北京时间](https://x.com/i/status/2133820463252119661)

[English](en/rea-web-context-dev-agent-visual-behavior-rebuild.md) | [返回目录](../README.zh-CN.md)
