# 当前任务状态、NPU设置与下一阶段计划

更新：2026-11-07。H2进度依据175 **11:52:05 UTC（北京时间19:52）** 的心跳；H1推理、评分终态及释放凭据已核对。数值优化决策依据Astra本轮独立审查。状态原位更新，既有验收读数不变。

## 当前判断

仍处于第一阶段：锁定Jev类任务、模型、评测统计方法和工程基座。Qwen3.5四个尺寸的训练和冻结TEST自身Base比较已有完整结果，但跨全部参考模型与任务的笛卡尔积仍未完成。System1业务新数据集及第三阶段系统学习方法尚未进入执行。

H1两个seed已完成DEV推理、CPU评分、配对分析及Astra审查，退出码均0，卡0/1已产生释放凭据；五项合取收益标准未通过，保留为限定范围负DEV结果。H2正式训练仍是卡2/3两个seed各单卡，卡5数值诊断及其CPU消费者已终态exit0，两seed独立复核和Astra审查完成；这不是持续满载或H2多卡训练的证据。设备交接以实时lease与保留容器状态为准。

当前优先修复有实证的功能缺口，不反复加固工程。最小重复性诊断已在175真实执行、释放卡5并自动完成CPU比较，Sol和Astra独立复算确认基线门限超限；最早保存差异位于裁剪前LoRA-B梯度，原因未定。下一步是同一TRAIN派生工作负载的逐问题定位，不能直接越过失败的基线门采用scalar优化或报告提速。

逐问题定位的首轮Astra发现两项功能缺陷：原始／重计算微批身份顺序丢失，以及双方空数据或错误shape可能被判为一致。定点修复已获Astra限定准备接受，独立442项检查通过，21项包内源码摘要一致；实际175卡5定位诊断已完成，producer与自动CPU均exit0且卡5释放；Sol逐问题数值定位运行，Astra最终结果审查随后触发。H2 DEV双seed完整链已在显式合成fixture中贯通：同一materializer身份 → 实际wrapper infer/score → 生命周期 → 认证collector → 冻结consumer，Astra独立重放通过，限定接受合成集成；固定TRAIN对照读取属于既有授权，生产包排除旧fixture和fakeDocker，直接driver Pending码需修正。这不是实际H2 DEV结果或生产就绪。

这两条工作线独立推进。定位诊断通过复核后自动进入真实资源检查、条件启动和终态触发数值分析；DEV分支提前准备真实配置化接续，让每个seed完成3116步、发布checkpoint并释放后单独推理及CPU评分，最终比较等待两seed。当前无需新增用户授权。

## 完成与缺口

| 工作 | 进度 | 缺口 |
| --- | --- | --- |
| Qwen3.5 0.8B/2B/4B/9B，各seed2/3 | 8路训练均3116步、exit0；adapter及4个Base DEV已验收 | 不等于所有指标改善 |
| 本轮冻结同TEST | 四尺寸×Base/seed2/seed3共12成员；8个自身Base比较单元已验收 | 不是完整参考模型×任务笛卡尔积 |
| 历史参考覆盖 | Qwen四尺寸×28面板/协议112/112格；异构参考36/38格有结果 | 28面板不是28个独立数据集；两格Open-Jev×JEVal数值阻塞 |
| H1半学习率 | 0.8B两个seed训练、DEV推理和CPU评分完成并释放 | Astra限定负结果发布通过；不支持预注册整体收益 |
| H2候选竞争损失 | 4B seed2 513/3116，seed3 491/3116 | 完整训练、DEV与NOTA效果待完成 |
| 共享前缀效率 | 9B seed2 DEV192三组速度比2.296–2.356×，限定发布通过 | 不外推训练、其他模型、多卡或TEST |
| H2 scalar-sync | seed2两次baseline与一次candidate比较完成 | baseline超全部上限，Astra判不可判定；seed3消费、独立复核及Astra审查已完成；仍缺每seed第二次candidate，且baseline门失败 |
| H2 micro_tokens | 16k按整条attempt恢复已准备；领卡接口缺陷已定位 | 改为隔离micro-token候选；baseline重复性及资源兼容修复后再执行 |
| H2 world2 DDP | 真实4B/K2绑定runner已做11项CPU检查 | 不具NPU资格；精确状态RNG捕获和端到端计时需重新设计 |
| Qwen3.8-27B | 四卡首次LoRA更新/检查点限定验收；5条DEV×3条件完成 | 非完整训练或公共TEST |

Kev documents/devtools剩余六格已恢复独立CPU复算，后继Astra审查已排队；消费既有NPU输出，不阻塞H2。部分Instruct TEST仍有科学准入或实际执行缺口，不能按计划数量算完成。

## 已验收TEST收益

本轮12成员使用decision-v7 TEST 1200题、transfer-v4 TEST 656题；两seed同题平均后做问题级配对统计。

| 模型 | decision相对自身Base | transfer相对自身Base |
| --- | ---: | ---: |
| 0.8B | +28.583333 pp | +4.801829 pp |
| 2B | +21.375000 pp | +10.518293 pp |
| 4B | +10.541667 pp | +4.573171 pp |
| 9B | +7.708333 pp | +6.097561 pp |

八个条件问题bootstrap的90%区间均大于零，只支持固定题集和两个seed的描述性收益。43项来源/控制比较达到或超过clean；0.8B及4B迁移ECE、4B seed3迁移NLL退化。准确率不是一致性指标。[完整结果](RC1-Full-Family-Same-TEST)。

参考对齐也已补充：4B/9B历史Kev同来源TEST的限定聚合对照已独立接受，continuation、native/T=1及发布者口径单列。八个seed/任务单元相对native Kev准确率两升一平五降，NLL/Brier/ECE均更差；不能把自身Base收益转述成优于参考工作。没有Kev-2B或参考配对显著性结论。[参考对照与限制](RC1-Family-Reference-Alignment)。

## 175当前运行设置

| 物理卡 | 任务与设置 | 快照 |
| --- | --- | --- |
| 0（历史分配） | H1 0.8B seed2 DEV；3116步、LR5e-5，FP32/rightpad，token budget16384 | 推理04:15:42、CPU评分04:15:56退出0；释放已核对 |
| 1（历史分配） | H1 0.8B seed3 DEV；同协议，独立adapter | 推理04:17:31、CPU评分04:17:44退出0；释放已核对 |
| 2 | H2 4B seed2；K2，global batch10，micro_tokens12000，max_len4096，LR1e-4，LoRA r16/alpha32/dropout0.05，checkpointing | 513/3116，1,151.20 tokens/s/卡，reserved约31.24GiB |
| 3 | H2 4B seed3；同设置，独立单卡，不是DDP | 491/3116，813.18 tokens/s/卡，reserved约31.28GiB |
| 5（最近完成的诊断） | seed2两个独立进程各1 update，固定TRAIN派生12问题／18chunk | producer及CPU均exit0，11:06 UTC已释放；梯度、moment、参数仍超原门限，负工程结果独立接受；新定位诊断亦已完成并释放，逐问题独立分析运行 |
| 0、1、6、7（后继占用） | 05:01 UTC只读检查发现其他项目容器映射这些设备 | 保留他方任务；不能根据NGA旧ledger宣称空闲 |
| 4、5 | 卡4兼容核验通过；卡5旧诊断已完成且有释放凭据 | 后继启动仍须当时的锁内live conflict及真实前驱检查 |

所有任务复用`engineering-base-rc1`及镜像`sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d`。单卡容器内部logical device均为0；reserved与npu-smi进程显存不是同一口径。

H2固定decision-v7 TRAIN、3116更新、AdamW、clip1、OneCycle、reference kernel和checkpointing；DEV为decision1264、transfer656、calibration1148及九组控制。所有合取标准按[原协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-CANDIDATE-LOSS-DEV.md)报告，不用TEST选择方案。

## 效率分解

1. **排队准备**：micro-batch和DDP仍未成为可执行激活，造成候选卡无任务。CPU准备不应等待无关结果；600秒仅是监控兜底。
2. **单步计算量**：H2早期样本中步耗时与candidate tokens拟合R²约0.999236，候选展开重复prompt计算；它解释采样差异，不是未来ETA。
3. **micro-batch**：固定8更新/seed时，12k→16k→24k chunk数为seed2 147→132→123、seed3 168→148→129，减少10%–23%；候选token总量不变，padding约0.1%–0.2%。global batch继续10。
4. **CPU和同步**：分词、索引、搬运、逐问题scalar同步的阶段占比还没有可靠实测。两步screen不能宣称scalar-sync成功。
5. **多卡**：先world1对world2，固定global batch和工作负载；先数值门再paired timing，再考虑world4。报告wall、每卡吞吐、显存、chip-hours和并行效率。两卡1.2×可能缩短wall，却增加卡时，不等于算力效率提升。

Astra确认：seed2重复baseline的loss/gradient/Adam moment/parameter最大归一化差异分别为0.0291479809、0.8602406732、1.1757161444、1.9990271810，超过冻结上限0.001/0.001/0.001/0.0001。candidate小于2×已异常的baseline噪声不等于通过，门限保持原样。16项CPU比较器测试也不证明NPU数值等价。根因尚在分析，不能提前指认为dropout或硬件问题。

world2真实绑定runner的11项CPU测试不证明HCCL/NPU可用。逐问题串行RNG捕获绑定训练和优化器状态；分布式求和稍有数值差异就可能使下一步捕获失配，反复串行捕获又会抵消提速。当前计时还未覆盖必须的捕获/指纹/检查点开销。因此先单卡可重复性，再隔离micro_tokens16k；DDP的随机状态与计时协议解决后再投入两卡，不能迁移现有H2检查点。

H1已验证的执行交接：推理退出至CPU评分启动分别10.070133/7.946902秒；评分容器生命周期3.541374/4.284165秒。它们不包含完整配对结果消费、独立审查或发布，不能作为所有CPU分析成本。

## 当前工程接续边界

H2训练保持原配置、卡2/3，未重启。上述吞吐是心跳窗口值，不是全程平均或提速结论；脚本同时检查了容器状态、心跳、终态和有限日志，未发现错误标记。

| 接续组件 | 已完成的具体证据 | 剩余工作 |
| --- | --- | --- |
| 实际诊断与释放后CPU接续 | 175实际固定镜像producer及自动CPU消费者完成，卡5释放；2,977项数值独立复算 | 原门限超限，仅限定负工程结论 |
| 首差异定位修复 | 微批身份／重计算关联与独立完整性校验已实现，53项实现者CPU检查及442项Astra独立检查通过；21项包内源码摘要一致 | 175实际执行、卡5释放和自动CPU比较均完成；Sol逐问题定位运行，实际数值与根因结论待独立验收 |
| DEV双seed完整组合 | Astra独立合成全链重放通过，生产兼容9项文件摘要核对一致 | 真实配置化准备正在执行；不可当作真实H2结果 |
| 真实DEV配置化接续 | 首轮交付31文件生产子集和只读检查入口；实际自动接续未实现，未部署 | 补齐各seed调度／lease绑定／collector，独立审查后才条件部署；缺3116 publication保持Pending且不占卡 |

上述测试均不替代真实NPU执行、H2 DEV/TEST结果或整套release。已完成源码与证据固定保存，后继通过脚本按依赖启动；CPU消费和独立分析不作为无关NPU任务前置。训练完成仍不代表自动接续已就绪。真实配置化后继只交付单次推进接口和5项mock检查，自动循环与完整CLI重放仍缺失；已明确补齐这两项功能，独立复核后才允许部署。

## 用户决策

**当前没有必须由用户决定才能继续的事项。** 空闲资源效率实验、CPU/NPU异步、脚本监控、固定基座和两卡优先验证都已有授权。

只有以下节点需要共同讨论：完整H1/H2 DEV是否支持原假设；是否要改变loss、数据或global batch；第一阶段覆盖完成后System1业务数据集和评测缺口如何定义。失败不自动改阈值、补seed或反复调参。

## 下一阶段任务图

| 优先级 | CPU工作 | NPU工作 | 完成标准 |
| --- | --- | --- | --- |
| P0 | 发布已审查H1负结果；提前接H2 DEV后继 | H1已释放；卡2/3训练至3116后各自DEV | 向量、评分、基线比较、负面项齐全 |
| P0 | 单卡重复baseline根因分析及受影响诊断准备 | 原卡5数值链已完成；新诊断修复后定位重复性，禁止越过失败门转timing | 参数、梯度、Adam状态门及实测收益 |
| P0 | 复用已接受CLAIM/claim兼容核心；准备隔离micro16k | baseline可解释后启动隔离16k；不混入未接受scalar改动 | 真实NPU回执、数值与timing；单因素与组合分开 |
| P1 | 重新明确world2随机状态和端到端成本协议 | 空闲资源world1/world2对照；world4依赖world2实证 | Ascend数值、吞吐、显存、wall、卡时 |
| P1 | 补齐参考矩阵和Instruct TEST消费 | 可执行TEST任务与效率任务并行 | 人口、接口、计分口径及状态完整 |
| P1 | 27B复用四卡基础，补完整评测/训练配置 | 资源与配置就绪后进入后继 | 首步fixture不代替公共TEST/完整训练 |
| 持续 | CPU计分、bad case、审查、Wiki维护 | 不成为无关NPU前置 | 最新报告可回顾；过程证据三天归档 |

继续使用detached容器、持久化日志、heartbeat、terminal、relaunch和按项恢复；不重复扫描已接受权重/数据，不做无关加固。

### 时间预期

H1完整五项合取比较及Astra审查已完成，结论为限定负结果。H2心跳约16.5%/15.8%，样本工作量不均，暂不给可信整轮ETA。scalar基线超限后，旧“1–2小时后进入计时”的估计已失效；micro和DDP依赖具体功能修复与数值资格，不以等待时间替代证据。

旧`.local/watchdog-current/digest.md`生成于11月5日，不能代表本次状态。本报告依据175心跳、H1两阶段终态/释放回执及Astra效率审查；例行监控维持约600秒，不高频读取原始日志。

[当前结论](Current-Conclusions) · [队列](Experiment-Queue-and-Dependencies) · [十二成员TEST](RC1-Full-Family-Same-TEST) · [共享前缀](RC1-Shared-Prefix-DEV) · [27B首次更新](Qwen38-27B-First-Update)
