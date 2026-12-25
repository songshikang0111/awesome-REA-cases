# Freefall MCP接REA：后台点击自有App，再追处理函数的整合idea

分类：应用与客户端 · REA
记录日期：2026-12-19
阶段：待验证

2026年12月19日22:22:28（北京时间），候选在介绍Skydive替代项目Freefall时提出具体逆向整合：把Freefall的MCP与REA同时接给Codex，先在后台打开自己拥有的应用并触发一个功能，再让REA研究对应二进制处理逻辑。这里目标是将界面行为与实现证据串起来，不是另建一个Freefall替代品；与已有Freefall本体重建案例分开记录这一新的整合用途idea。

作者称Freefall可用Accessibility API在不抢鼠标时操作、带dry-run和双ESC停止、支持本地模型与离线语音，并宣称REA可映射每次点击的精确函数和file:line。没有指定受测App、版本、点击记录、MCP调用、符号或映射表；不能确认桥接已接通，也不能由反编译保证恢复原始文件及行号。候选的Windows／Linux预览、macOS功能和本地组件配置也未在本条核验。

32,300星、GitHub趋势第一、200美元订阅对零成本的对比都是帖中说法，不作复测或整体零成本保证；本地组件不自动证明所有请求均不外发。作者字段为空，短链未展开，没有执行安装命令、启动App或采集屏幕。只收录自有应用的观察与追踪idea，不提供凭据或访问他人设备，状态unverified。

候选封存64赞、4929浏览、6转发、15回复；32,300星与订阅价格为宣传口径，无实际App实验。

## 来源

- [Freefall MCP与REA后台功能追踪组合建议，2026-12-19 22:22:28北京时间](https://x.com/i/status/2134293289037619648)

[English](en/freefall-mcp-rea-owned-app-click-handler-tracing-idea.md) | [返回目录](../README.zh-CN.md)
