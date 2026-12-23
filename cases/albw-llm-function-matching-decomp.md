# 众神的三角力量2：AI反编译基础上的v0.6.2原生移植与旧匹配边界

分类：游戏与游戏保存 · 其他 AI 逆向
记录日期：2026-12-17
阶段：进行中

《塞尔达传说：众神的三角力量2》（A Link Between Worlds）是2013年3DS游戏。2026年10月22日15:42（北京时间），yibie介绍其LLM逐函数反编译。旧补查阅读7akeem0/albw-decomp-ai在ee841b32311d39154be05bc978a45170e918e0b3的README、docs/LESSONS.md与tools/fn.py；提交原日期10月15日08:10:28，属于窗口前补证，署名含Claude Opus 5.5，未说明REA。目标是恢复美版单函数C/C++供原编译器编译，而非已经完成PC移植。

固定README报告25986函数中16544附源码匹配（63.7%）：15662为项目定义honest（60.3%），882依赖weak声明、调度屏障、内联汇编或无用局部变量等hack（3.4%）。另127个旧匹配不附源码：92源码丢失、26第三方库不能再分发、6预编译中间件／SDK、3内部地址重复。方法还包括自制机器码转C、排列搜索和相似函数复用，不全归功LLM。检查器仅静态阅读：编译函数并解析ELF比较指令字，对若干重定位、字面量绝对地址、链接器内联、函数外分支接受差异。byte-exact／MATCH是该检查口径，不证明原始字节全等、调用目标或全程序运行等价；honest不是安全审计。

LESSONS中局部修复随机未匹配函数仅中型18/233、大型1/119、超大型0/30，250对样本未得可复用规则；难点被归于内联构造器、setter与临时字符串等共享头文件形态。测试未复跑，需合法自备code.bin和ARM Compiler 4.1 build 1049；旧固定仓库不附游戏／编译器且无许可文件。63.7%不是可玩完成度或完整源码恢复。

12月2日22:16:41介绍spacestate1的v0.2.26：基于AI辅助albw-decomp-ai，用SDL3/OpenGL重建图形、音频和输入，含宽屏、可变屏幕布局、控制映射、即时存档；新增RecompLauncher、ROM检查、Android第二屏及操作改进，修复Lorule洞穴灯光。大段剧情可玩与Steam Deck支持仍是转述；当时Windows／Android实验性，AYN Thor双屏未真机测试。

12月17日08:50:14的新候选介绍ALBW-native v0.6.2，明确归spacestate1与社区，承接7akeem0的albw-decomp-ai并致谢matthis反编译贡献，而不是无AI背景的另一移植。相对v0.2.26，介绍称重做暂停菜单、缩放文字、设置搜索与实时预览、手柄导航；新增单屏物品／地图操作和可调相机缩放。开发者测试中Pixel 6重负荷区域由30—48升到59—60fps，60Hz帧提交约减一帧输入延迟，均无本合集测量。还列双马达震动、RGB、快捷物品、存档缩略图、自动备份及单个损坏存档恢复；Windows不再实验性，支持含Henriko Magnifico 4K包的HD材质、完整阿拉伯语及英法德意西语、更新回滚、色觉滤镜与Steam Deck改进。

候选保留最高8倍分辨率、原生宽屏、双屏布局、RomFS mod和RecompLauncher；平台列Windows10／11、Linux x64／Steam Deck、支持32位ARM应用的Android，ARM Linux仅实验性源码构建。需合法自备解密欧版.3ds，不支持美日版。开发者报告Windows／Linux可玩至最终Boss，但两处Boss后过场崩溃仍在，高刷新插帧尚未启用；旧即时存档可能不兼容，更新前须普通游戏内存档。新移植代码GPL-2.0-or-later是本次介绍主张，不倒改旧固定反编译仓库许可。

本轮只据完整候选，不取得ROM、发布包、源码或测量日志，也未编译运行。欧版原生移植与旧美版函数匹配是不同构建路径；帧率、支持与可玩宣称不能倒证全游戏语义或旧匹配率。

旧候选日期：2026-10-22T15:42:53+08:00；补充代码原始日期：2026-10-15T08:10:28+08:00。
63.7%、60.3%及3.4%为旧README报告；MATCH包含链接/重定位相关豁免，未独立复算。
12月2日新候选封存72赞、1389浏览、5转发、0回复；v0.2.26与可玩性未独立核实。
12月17日候选封存72赞、1937浏览、10转发、0回复；Pixel 6帧率和约一帧延迟改进为转述开发者测试，不是跨设备或合集实测。

## 来源

- [候选：yibie介绍逐函数重建与hack统计](https://x.com/i/status/2113174237251084670)
- [补充：原始提交的项目README](https://github.com/7akeem0/albw-decomp-ai/blob/ee841b32311d39154be05bc978a45170e918e0b3/README.md)
- [补充：项目经验与失败数据](https://github.com/7akeem0/albw-decomp-ai/blob/ee841b32311d39154be05bc978a45170e918e0b3/docs/LESSONS.md)
- [补充：检查器及其差异豁免](https://github.com/7akeem0/albw-decomp-ai/blob/ee841b32311d39154be05bc978a45170e918e0b3/tools/fn.py)
- [补充：原始提交日期与Claude署名](https://github.com/7akeem0/albw-decomp-ai/commit/ee841b32311d39154be05bc978a45170e918e0b3)
- [新候选：spacestate1 v0.2.26原生移植与限制转述，2026-12-02 22:16:41北京时间](https://x.com/i/status/2128131240398098840)
- [ALBW-native v0.6.2完整介绍：性能、单屏、AI反编译基础及未解崩溃，2026-12-17 08:50:14北京时间](https://x.com/i/status/2133364110804840504)

[English](en/albw-llm-function-matching-decomp.md) | [返回目录](../README.zh-CN.md)
