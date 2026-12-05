# nvdriver的REA重建：真机报告、升频风险与较旧未完成账本须分开

分类：硬件与设备互通 · REA
记录日期：2026-12-05
阶段：进行中

2026年11月28日05:29:12（北京时间），Eric Hartford（@QuixiAI）介绍QuixiAI/nvdriver：想使用V100，却发现不能使用NVIDIA的开放驱动，于是为掌握驱动行为而逆向，明确感谢morluto的REA。他称已经修好，并把旧硬件限制归因于厂商推动升级；后者是作者对商业动机的判断，不是已核实的厂商意图，也不能把所有不支持都等同故意降速。

补读同日07:59:02的固定提交6543601569a1af4a9da65b84ec458ba65635caeb，其README称以NVIDIA 580.178.04的nv-kernel.o_binary为参考，重建no_std Rust内核核心及少量Linux C适配，目标是保持未修改CUDA用户态与原厂伴随模块的行为、寄存器和ABI兼容。文档报告82个Unicorn二进制oracle、2096项控制及6288个多状态用例，并称8张Tesla V100-SXM2-32GB真机在可丢弃VFIO虚拟机中对照原厂驱动，CUDA、PyTorch／NCCL和llama.cpp等测试无差异。这里oracle指把原二进制的执行行为作为比较基准，不是独立审计。

另读同提交的四卡PyTorch报告，文件标记passed、device_count为4、设备名为Tesla V100-SXM2-32GB，列PyTorch 2.5.1+cu124、cuDNN 9.1.0、NCCL 2.21.5、collective摘要与clean_unload=true；这是项目提交的记录，未核其执行环境或重跑原厂对照。支持矩阵把Maxwell、Pascal及Turing至Blackwell列为离线HAL／Unicorn检查，非Volta与连接显示器的真机仍需测试，Tegra不支持；README对离线检查数亦保留不同段落口径，不能从其中任一总数推导覆盖所有路径。

11月30日14:35:44的候选详述性能、时钟与支持范围。补读固定提交ca94124c0ffd89b8a67ae90a6e7c1e80c4532305的README（提交时间11月30日04:38:17北京时间，早于候选，仅作补充资料），确认表格以原厂580.178.04为参考：单卡768MiB STREAM Triad为821.85到1041.72GB/s、标26.8%，512MiB D2D为819.01到1013.65GB/s、标23.8%，FP16 GEMM为97.69到107.17TFLOPS，llama.cpp pp512为31067到34884tok/s；双卡NVLink双向／单向为96.98／48.49GB/s，对照94.0／48.1。八卡裸机另报STREAM合计8334.1GB/s、DDP Transformer 497072tok/s及分层llama.cpp pp512／tg128为30169.8／492.28tok/s，不把八卡吞吐当单卡性能或推成所有应用提速。

新文档明确默认把V100 HBM2从877.5升到1107MHz，并有动态P0 boost；这些不是同频纯软件优化对照。首页另称26.2%，与表格26.8%口径不同，保留各自指向，不擅自统一。表格也列CUDA Graph 50算子回放80.20微秒对原厂76.17微秒，不能宣传所有工作负载都更快。新矩阵虽扩到Rubin，Maxwell／Pascal及Turing至Rubin仍明确待真机，只报告Volta的八卡硬件验证；新文档自称安全、回滚和热保护，不构成本合集安全审计。

11月30日21:14:10，Richie vs AI Agents（@RichieVsAI）指出项目clean-room自称与AGENTS.md要求的张力。本次补读同一固定提交ca94124的AGENTS.md，确实要求每位Agent及子Agent先完整反编译／反汇编原580.178.04函数及被调用者，恢复布局、位域、错误顺序与寄存器序列，然后忠实实现算法、做Unicorn和真机记录回放对照。文档自身仍称clean-room，但未在这些规则中建立读取原实现者与编写新实现者之间的人员或信息隔离。这里核实的是公开方法要求，不是每次执行都遵守的审计，也不直接裁定侵权或合法；clean-room标签不能代替法律或流程证明。AGENTS.md是早于本窗口的固定提交补充资料，候选是当晚的方法质疑。

保留进行中状态，不宣称所有GPU可用、全部功能等价或生产安全；未安装驱动、加载内核模块、下载目标二进制或执行仓库代码。新数据是项目文档报告，不是本合集实测，也不覆盖此前四卡报告的独立核验限制。

2026年12月1日08:31:13的新候选提醒T4的GSP启动占位及V100大包NVLink静默错误。补读issue3（11月30日15:22:30北京时间创建）确认作者检查ca94124时列固件版本门限、启动载荷与队列缺口，并明确尚无T4真机结果；测试表含待填项，不能写成测试失败日志或永久不支持Turing。issue19（12月1日04:39:36创建）则报告四张V100-SXM2-16GB、PR16版本的大约5至8MB以上AllReduce损坏。后续作者05:32:46更正最初的排序假说，归因于未清零VRAM，并另列peer原子权限问题；07:31:29报告PR29修复，默认配置64KB至64MB、四种NCCL协议零错误及12/12方向原子测试通过。PR29于09:05:13合入。候选的警告有历史报告依据，但不能继续写成已确认当前仍未修复，也不能把后续自报通过当独立复现或全路径安全。issue与PR为针对本窗口候选的补充溯源，不冒充新候选；本合集仅核文本、时间与合并状态。

2026年12月3日03:30:35候选链接Phoronix的nvdriver v0.2介绍。补读公开v0.2.0发布记录，实际发布于12月2日07:28:14北京时间，属于窗口前补充资料。发布说明称移除Maxwell至Blackwell启动拒绝占位，统一GSP-RM路由，补充Maxwell／Pascal固件提取，安装器自动设置模块、设备节点及启动配置，将RMAPI分配、DMA、映射和GPU槽生命周期从C迁到no_std Rust，并引入RTX4060 AD107社区测试的FWSEC、IOMMU与SEC2修复。移除占位与接入路由不证明所有架构已真机验证，安装流程也会改系统配置，本合集未执行。

发布说明的37d716a验证分层为958＋2项离线检查、18/18内核模块门禁，以及单张Tesla V100-SXM2-32GB的VFIO虚机CUDA库／UVM／Graphs等25.1秒通过、干净卸载。这些是项目提交的不同层次报告，不与旧918项无GPU测试、旧八卡对照或所有GPU支持合并成一套全覆盖证据。保留升频对照和clean-room方法争议，未独立重跑。

2026年12月5日12:43:55的新审阅帖进一步声称，同频小模型解码为原厂516.84对nvdriver 461.38 tok/s，即便升频也较原厂慢3.5%；提及两张卡高频错误、NaN／死锁及随后默认参数改0、LIST_POISON释放错误和第二次CUDA进程超时。它还援引issue61质疑Ada的14项离线启动测试只是Python逻辑和假固件互相验证，未执行Rust启动路径，称Tensor开关为不可达代码。这些是新帖的静态审阅与转述主张，未取得其固定版本、工单原文、修改提交或硬件日志，不能据此确认新版仍有这些缺陷、修复时间或全部离线测试无价值。

同帖把187KB规则资料、106KB HANDOFF.md、12.4KB AGENTS.md及一次52分钟停机归因长提示词管理失败，并自称将文档精简99.3%至1.25KB，以PreToolUse退出码2拦截危险命令，用CI核对默认频率与文档、设计盲法消融。未给补丁、钩子覆盖、绕过测试或消融结果，不能从设计和字节数推断已改善安全、Token花费或生产效率；所谓近五万Token也未核分词。帖子将clean-room方法直接判为侵权及把组织迁移解读为避责，均不作为本合集的法律或动机结论。保留项目进行中和既有时序证据，不加载驱动、运行钩子或复测。

12月5日12:43:55候选封存0赞、1237浏览、0转发、4回复；已读完整长文。新缺陷与钩子改造为帖子主张，未取得固定源码或验证日志。
12月4日14:56:08候选新增转述：一个现场V100在1107MHz挂起、原厂时钟正常；99个检查脚本及6415星/七天也为帖中口径。未给现场原帖、卡型修订、负载或日志，不独立确认挂起原因，不用它抹去既有成功报告或作为安装建议。封存1赞、78浏览、0转发、4回复。
补读固定5879d3b的parity ledger确认completion_proven:false，gsp、uvm、multi_gpu_peer、display_drm_peermem四项标unimplemented，cuda_execution另标原厂基线已验证而替代执行未实现，政策明确原厂CUDA不是Rust硬件证据。runtime_validated_families仅列GV100，但另一处明确区分original_live_initialization和rust_hardware_execution_proven:false。不能把字段列表当全驱动验证。文件路径最近修改提交4b6a77d为11月27日20:45:30 UTC，早于v0.2.0；这是仍留在较新树内的旧账本，与后续发行报告存在时序/范围张力，不足证明新版四子系统全部仍未实现，也不自动证明后续主张为真。未复跑或加载驱动。
12月3日v0.2报道候选封存0赞、10浏览、0转发、0回复；已读项目发行说明，未读Phoronix正文或运行安装器。
2026-11-28候选封存21赞、2403浏览、5转发、1回复；仓库验证数字为项目自报，不是本合集复现。
2026-11-30候选封存16赞、1108浏览、4转发、0回复；升频后的性能不当作同频对照，其他架构待真机。
11月30日21:14候选封存1赞、108浏览、0转发、2回复；AGENTS.md规则可读，不据此审定法律clean room或实际全部执行。
12月1日08:31候选封存5赞、736浏览、0转发、10回复；PR29合入与自报通过不等于独立实测。
2026年12月1日23:59:58（北京时间），Antoine Carossio（@iCarossio）称自己在没有GPU的云机运行测试，918项约40秒通过、包含编译。这是第三方自报的离线测试见闻，不是本合集执行，也不能验证驱动加载、CUDA/NCCL真机行为、八卡覆盖或当前NVLink修复。帖子未附固定提交、命令与完整日志；其37万行Rust、近700 HN分及1300余星均为当时转述快照，不据此刷新项目精确统计。仍保留V100硬件范围、升频而非同频收益与clean-room方法争议。原候选封存0赞、1浏览、0转发、0回复，补取确认署名而不覆盖快照。

## 来源

- [Eric Hartford的V100／REA研究自述，2026-11-28 05:29:12北京时间](https://x.com/i/status/2126428149378388330)
- [补充固定README：支持矩阵、验证与限制；提交2026-11-28 07:59:02北京时间](https://github.com/QuixiAI/nvdriver/blob/6543601569a1af4a9da65b84ec458ba65635caeb/README.md)
- [同提交的四卡PyTorch／NCCL项目报告，未独立重跑](https://github.com/QuixiAI/nvdriver/blob/6543601569a1af4a9da65b84ec458ba65635caeb/reports/final-7cd1-pytorch-nccl-4gpu-rust.json)
- [nvdriver性能、时钟和架构范围的二手介绍，2026-11-30 14:35:44北京时间](https://x.com/i/status/2127290465120907666)
- [补充固定README：性能表与待真机矩阵，提交2026-11-30 04:38:17北京时间，早于候选](https://github.com/QuixiAI/nvdriver/blob/ca94124c0ffd89b8a67ae90a6e7c1e80c4532305/README.md)
- [RichieVsAI对clean-room方法的质疑，2026-11-30 21:14:10北京时间](https://x.com/i/status/2127390735398051942)
- [补充固定AGENTS.md：逐函数反编译与忠实实现规则；同一2026-11-30 04:38:17提交，早于窗口](https://github.com/QuixiAI/nvdriver/blob/ca94124c0ffd89b8a67ae90a6e7c1e80c4532305/AGENTS.md)
- [新候选对T4启动与NVLink错误的提醒，2026-12-01 08:31:13北京时间](https://x.com/i/status/2127561120517071212)
- [补充issue3：ca94124的GSP静态缺口，2026-11-30创建，尚无真机结果](https://github.com/QuixiAI/nvdriver/issues/3)
- [补充issue19及作者后续更正与修复报告，2026-12-01北京时间](https://github.com/QuixiAI/nvdriver/issues/19)
- [补充PR29：修复与项目自报复测，2026-12-01 09:05:13北京时间合入](https://github.com/QuixiAI/nvdriver/pull/29)
- [Antoine Carossio自报无GPU云机918测试通过，2026-12-01 23:59:58北京时间](https://x.com/i/status/2127794846924472700)
- [nvdriver v0.2硬件与安装器报道入口，2026-12-03 03:30:35北京时间](https://x.com/i/status/2128210237656051980)
- [补充v0.2.0项目发布说明，2026-12-02 07:28:14北京时间，窗口前](https://github.com/QuixiAI/nvdriver/releases/tag/v0.2.0)
- [升频挂起与未完成账本的二手提醒，2026-12-04 14:56:08北京时间](https://x.com/i/status/2128745150335586544)
- [补充固定parity ledger，所在提交2026-12-04 06:35:25 UTC；文件最后修改为2026-11-27 20:45:30 UTC](https://github.com/QuixiAI/nvdriver/blob/5879d3b33b13a10df22b403927027ca7c19111af/reports/parity-ledger.json)
- [新审阅帖：同频解码、Ada离线检查与钩子改造主张，2026-12-05 12:43:55北京时间](https://x.com/i/status/2129074263126692146)

[English](en/quixiai-nvdriver-v100-rea-rust-driver-research.md) | [返回目录](../README.zh-CN.md)
