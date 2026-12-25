# Erkam的Rustify桌面版：从Git仓库迁移Rust，再以相同输入比结果

分类：应用与客户端 · 其他 AI 逆向
记录日期：2026-12-19
阶段：待验证

2026年12月18日19:55:07（北京时间），中文帖巡礼@erkamyaman_ng的工具，将Rustify称为Rust Anything桌面版：选择一个Git仓库，让编程Agent把函数、命令行应用或HTTP服务迁移Rust，再跑相同输入检查输出，目前只支持Apple Silicon Mac。具体用途是给行为约束的AI迁移提供桌面入口，不是承诺自动恢复闭源源码。帖子也回顾REA Games的输入、随机数与状态录制及GAME.md流程，以及rust-anything先记录再验证的做法；这些已有案例，不再新增。

这不是Runchao Han／SebastianElvis的同名Rustify二进制到Rust技能项目，来源归属和Git仓库输入方向不同，不借用后者REA证据。旧帖称所列工具都有MIT许可文件，但未取得桌面项目的具体仓库、发行版、源码、性能与验收记录。不能从相同输入比较推出所有行为等价，也不把已记录的rust-anything基准套在桌面版。作者身份字段为空，按二手介绍保留；未下载、安装、执行迁移或运行目标，REA主工具使用未确认。

12月19日12:34:00的新介绍点名erkamyaman/rustify，称12月17日建仓、MIT、119星、Apple Silicon桌面v0.3.0。它描述Assess用真实负载分析函数耗时及理论加速上限，终端rust-anything worth-it可免费初评，点击Score with Pro才需要单独Pro Key；这些是功能和收费边界转述，不是本合集使用过的服务。迁移CLI或HTTP服务前先录输入输出，Agent生成独立Rust二进制，再用同一批用例回放；编译失败或输出不同，会把错误反馈给AI最多重试两次，可选择忽略JSON键序、按值比较。

介绍明确回放等价只覆盖录制用例，源码留在本地work/rust-port，生产替换前仍要人工审查和边界测试。该路径是项目工作目录的转述，不是本合集私有研究位置。未核仓库、发行、许可或性能，未安装桌面软件、取得Pro Key或运行迁移，保持未验证。

封存快照2赞、22浏览、1转发、1回复；Apple Silicon与MIT为介绍者口径，未核发行。
12月19日候选7赞、238浏览、0转发、8回复；119星和版本为帖内数字，最多两次为反馈重试上限，非成功率。

## 来源

- [Erkam工具巡礼中的Rustify桌面版介绍，2026-12-18 19:55:07北京时间](https://x.com/i/status/2133893819561017800)
- [v0.3.0的Assess、回放重试与用例边界介绍，2026-12-19 12:34:00北京时间](https://x.com/i/status/2134145197772792226)

[English](en/erkam-rustify-desktop-rust-anything-ui.md) | [返回目录](../README.zh-CN.md)
