# MacNativeGames：NVN到Metal的苹果原生运行探索，Agent按skill构建自有游戏

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-11-29
阶段：相关项目

2026年11月29日16:30:08（北京时间），yibie（@yibie）在清单更新中介绍MacNativeGames：用自己的《王国之泪》《旷野之息》拷贝在Mac、iPhone、iPad运行，称仓库不含游戏内容或密钥。该帖也提到已有基线Open ReverseLab，后者只是重复介绍，不在本条另开记录或刷新成果。MacNativeGames是共用运行时与图形适配的项目，以一个相关项目记录，不把每个文档列表游戏都当新候选。

补读固定ce0e2661eacd52e6f1917dbfedcf4706df932f6f的README，提交于11月29日19:22:58北京时间，晚于候选，仍属补充项目文档而非新增候选。文档把技术目标定义为让Switch游戏ARM64代码直接在苹果芯片运行，将NVN图形重建在Metal，并由小型宿主回答系统服务。项目自报《王国之泪》1.4.3在iPhone14和iPad游玩，《旷野之息》1.6.0在iPhone14游玩、iPad到标题；iOS路径要求iOS／iPadOS26与iPhone14或更新。不是本合集的可玩性测试，not an emulator是项目定位，不是完整实现审计。

README明确建议Claude Code、Codex或其他助手读安装skill，使用玩家自有文件构建并排错；它证明AI可参与构建安装流程，不独立证明底层NVN逆向的具体作者、模型比例或每次提交均由AI完成。候选的8399星、12983文件与提交trailer数量仅为转述快照，不能当成功率或源码质量指标。

项目声明不分发游戏程序、美术、文字、音频、着色器或密钥，构建的应用含游戏内容仅限自用，合法性仍取决于地区。另需注意文档称启动器和游戏默认每天上报匿名安装ID、程序、平台及版本，可关闭；着色器贡献另须同意。这里未验证网络行为、全部游戏列表或性能。仅阅读文档，未提供、读取密钥或游戏文件，未执行构建；REA实际调用未确认，保留related-project。

候选封存1赞、252浏览、0转发、0回复；星数与文件数未重计。
AI安装辅助与AI逆向开发的归因分开；不把项目声明当独立硬件验证。

## 来源

- [yibie清单更新中的MacNativeGames介绍，2026-11-29 16:30:08北京时间](https://x.com/i/status/2126956867775787235)
- [补充固定README，提交2026-11-29 19:22:58北京时间，晚于候选；只读未运行](https://github.com/ly05010419/MacNativeGames/blob/ce0e2661eacd52e6f1917dbfedcf4706df932f6f/README.md)

[English](en/macnativegames-nvn-metal-apple-ai-install-study.md) | [返回目录](../README.zh-CN.md)
