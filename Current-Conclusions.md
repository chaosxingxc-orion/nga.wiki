# Jev 当前进度、待决策事项与下一阶段计划

## 当前执行优先级：三阶段与功能基线（2026-11-02 08:23 UTC）

本节是最新执行口径；下方带时间的增量保留为历史进展，旧的“待审查／尚无结果”等状态以更新记录为准。用户已明确：先完成功能、以测试锁定特性基线，再集中优化非功能特性。当前仍在第一阶段，尚未完成同 TEST 的新训练候选正式发布。

| 阶段 | 主要交付 | 进入下一阶段的条件 |
| --- | --- | --- |
| S1 工程基座 | 现有 Jev 任务 × 开源模型矩阵；数据/划分/评测口径；推理、已有学习方法、评分和报告的可执行链路；功能回归测试与固定版本 | 已选范围逐格有结果或明确阻塞；可比较 TEST 结果与本地 DEV 分列；关键功能端到端验收；完成针对实际瓶颈的非功能收敛 |
| S2 System1 业务任务 | 从 System1+System2 分工定义 System1 目标、缺失能力、新数据和评测；直接驱动基线与相关指标；稳定轨迹和采集契约 | 业务目标可测，数据与统计冻结；系统轨迹和反馈可稳定复用，并经过完整性/泄漏检查 |
| S3 系统级学习 | 在前一阶段稳定数据与轨迹上探索训练方法，含满足条件后的强化学习；同任务受控比较 | 按预注册报告收益、负结果与可用基线，不以训练 reward 替代任务效果 |

S1/S2/S3 是执行阶段，不替代旧研究计划的 G1/G2/G3 科学门槛，也不追改冻结实验。阶段二可提前整理已有业务假设，但新增业务数据集的大规模构建与实验排在 S1 验收之后；阶段三不提前启动系统学习。当前已有公共任务的 BEV 适配属于 S1。

**当前功能进度。** BEV 0.8B 的 6,516 问 TRAIN-derived DEV 推理和 CPU 评分已完成，完整结果正在独立核验；2B 同人口后继包准备完成，待精确准入和资源交接后启动。9B seed2 训练已完成并接续 DEV 推理与 CPU 消费。四角色身份绑定及后继队列工程补丁获独立限定审查：225 项测试及真实四角色传播检查通过，已提交 `5e27d9a`；实际启动器锁内检查、四计划与 DEV 最终接续尚未闭合，不能据此部署正式 wave。R0 CPU 兼容重建已获限定复核；新资格消费者仍在补齐实际 CLI 集成。

**下一步顺序。** 先完成已准备的 2B 推理接续与 0.8B 结果核验，继续消费正在执行的任务；CPU 并行补评分/资格/调度接口等必要功能，并用有明确输入输出的测试锁定。公开任务优先汇报已准入 TEST 指标，DEV 留作开发证据。待链路闭合后集中做非功能基线：稳定性、恢复、利用率、延迟与资源开销，再用测量决定优化，不无限扩大审查框架。

**始终保留的执行底线。** NPU 持续消费有价值且已就绪的任务，不等待结果写作；CPU 分析、后继准备和独立审查异步并行。资源冲突、错误统计、数据损坏和不可恢复运行是执行前必须解决的问题。机器终态信号优先、约 600 秒轮巡兜底；例行监控不唤醒模型，不用无效重复填满算力。当前没有新的算力预算限制。

**待用户决策。** 当前无需追加决策。进入 S2 时再根据现有基线与具体缺口提交 System1 职责边界、错误成本、unknown/升级策略和业务任务优先级选项。现在不要求提前选择训练配方或生产部署方案。

详细约束见主仓库 [三阶段执行契约](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/02-three-stage-execution-contract.md) 与 [可复用非功能要求](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/03-reusable-nonfunctional-requirements.md)。方法权威仍是各实验冻结预注册；最新结论在 Wiki，过程文件本地三天归档。

## BEV 0.8B 结果核验完成；2B 启动前登记（2026-11-02 08:26 UTC）

0.8B Base 的 6,516 问 TRAIN-derived DEV 已完成推理与 CPU 评分。独立审查重新执行完整验证，并从逐项 option 分数复算，结果与原报告完全一致，所有输出有效。报告 SHA `8efd6d8205940a0b979fcd453b025e01a85c86240546a26d66b663639fa22615`。

| 类型 | 正确 / 分母 | 模型准确率 | 固定首项 | DEV 多数位置 oracle |
| --- | --- | --- | --- | --- |
| 全部 | 2855 / 6516 | 43.815224% | 33.379374% | 37.446286% |
| choice | 1337 / 2976 | 44.926075% | 22.311828% | 24.731183% |
| noul | 1354 / 2851 | 47.492108% | 46.615223% | 53.384777% |
| score | 164 / 689 | 23.802612% | 26.415094% | 26.415094% |

score 索引 MAE 为 1.252540，归一化误差 0.388970（分母 689）；位置对照分别为 1.654572、0.507620。noul 低于多数位置 oracle，score 精确率低于首项对照，距离误差却更低，必须分别解释。oracle 使用 DEV 标签，仅为描述性退化对照；choice 的两条位置越界保留在分母内。此为本地 DEV 指标，不是发布者原生 TEST、训练收益或泛化证明。

**2B 启动前登记。** 目的：补齐相同公共任务与固定人口下的模型尺寸比较。假设：2B Base 能在相同推理和评分契约下完成全部 6,516 问；效果可正可负。使用相同请求、gold、提示、fp32/right-padding/batch8/4096 与本地类型评分，不从 0.8B 结果重选样本或改阈值。精确计划 `92189cdae8e1f4138f38dc6a72042ece06ca1f646395cb7102e990cc7673a42f`；预注册 `ca93cae46c4e8d657c4dc78d346d11a5afc68d29e80a012f8b8c1fa84bff14ee`；CPU 配置 `120b48a5e0b935da93ac9ae7051a2a2173c3ed49cfcf0afb05289947acf9cf73`。独立重新验哈希及 29 项测试通过，仅准入 chip6 attempt1 工程 DEV；无 TEST/gold 推理挂载。0.8B 释放已核验，启动时仍须即时资源检查。首批兼容性与显存需要本次实际运行验证。此处尚未启动；发布登记后可执行，CPU 独立异步等待终态评分。


更新：2026-11-02 06:10 UTC（北京时间 14:10）。06:10 增量见下节；后文旧读数保留采样时间。本文替代旧进度报告作为当前状态入口；旧版本归档备查，冻结指标和预注册仍分别承担数值与方法权威。运行读数使用各自标注的 watchdog 时间，不作实时监控或交付时间承诺；历史参考指标仍以 `experiments/REFERENCE-BASELINE-LATEST.md` 及冻结 JSON 为准。

07:14 UTC 补充诊断：host175 的结构化监督器终态显示 `needs_reconciliation/exit1`，原因为调用 resource adapter 释放 chip6 超过 30 秒；这是与推理容器 exit0 分开的监督器失败。输出文件同时存在跨用户读取权限问题。原失败收据保留，资源账本与真实容器核对、权限修复和追加交接记录交给专门子智能体，尚未宣布修复完成。

07:39 UTC 接续里程碑：BEV CPU评分消费者通过独立11项测试及实际13项依赖/6,516有序ID检查，已detached启动PID3774814，命令与no-bytecode环境核验通过，状态waiting_inference。配置`572e06afed729337a1d14ac4885d4661f52620a789a19da9e312600aa19ccc43`，独立审查`ef5c4ae1e520daac1ff01b00505b91f154e947a06191fa868120a53fe425c234`；600秒观察，等待完整输出、真实容器退出、host/runner终态和release后评分。尚无全量准确率；“DEV多数”明确为按类型的多数位置oracle，非训练基线。

## R0 独立复核通过与资格集成修复（2026-11-02 08:07 UTC）

独立审查核验全部225项绑定，并逐项比较完整TrackT对象的13,991个标量叶子（其中11,414个有限数值），差异为0，R0桥接获得限定数值兼容PASS_WITH_SCOPE。这支持在精确原生产/当前验证绑定下复用保存读出，暂不需要仅因共享代码差异重跑R0 NPU；仍不替代历史启动前资格或整个新wave接受。28条警告记录并非28个独立数据集，部分摘要缺变换/分母标识，正式分析须追溯完整行。

同次审查发现新资格消费者两项真实集成失败，尽管85项相关测试通过：实际formal计划没有其要求的顶层arm字段；私有临时目录未传入，R0缓存会被读取边界拒绝。正在新v2目录修复实际计划解析、私有scratch恢复及显式R0桥接准入，旧包保留。角色报告绑定的两处原漏洞已修复并进行整体复审；同卡多任务队列已有79项测试，但缺资源锁内precondition接口，当前会拒绝部署。没有把“代码已实现”称作完整正式队列可执行。


## R0 CPU 兼容重建完成（2026-11-02 07:54 UTC）

独立来源审查之后，新命名空间内的CPU桥接已从21份保存读出重建完整默认R0：primary、empty_input、question_only各102,654条，缺失/额外/重复均为零；225项原生产与当前验证代码/输入分别固定。任务108.57秒完成，EXIT=0，完整Track T及B-2状态、分母与保留报告完全一致，数值差异为0。结果哈希`144cb29620aa15916b5adb9ee1c2e4b18d8e3ba95822d2eb22e4140fd3f7680c`，重建TrackT哈希`fcc5739a323a0a4733c4aca412a424b43d13702a41f330be3c64ad67d12b8466`已由主会话核验。9项边界测试通过；28个极值/小样本/void单元单列供独立审查，不自动判通过。没有新增NPU推理或TEST读取。

新wave资格消费者亦已实现，76项测试通过，保留旧数值门槛并改为外部绑定四角色计划；真实新计划、来源桥接准入及最终资格尚未建立。角色补丁独立审查发现未绑定旁置计划和角色/种子错配两处漏洞，已暂缓提交并安排修复；不能因133项测试通过就忽略复现出的边界问题。多任务同卡顺序与训练前驱接续正在扩展，冻结运行包不变。


## 9B 训练完成、推理与 CPU 队列已接续（2026-11-02 07:51 UTC）

9B K1 seed2 的真实 TRAIN_EXIT 为 exit0（host07:40:31），chip3 guarded release 已完成（host07:40:54）。后继评估保留容器 `8b2d8a9367c3436472f5f489f359937591776ec4ba1a01aaaf5750b06e7a351e` 于host07:43:00启动，已现场核验 running及实际监督器PID3839520。此为工程DEV执行，不是科学资格通过。

自动绑定器按600秒周期生成了精确seed2报告队列与双种子比较队列。独立审查核验绑定器、真实生产计划及错误身份拒绝；主会话随后核验生成队列的精确哈希、生产身份、唯一已发现写入者与输出空白，启动seed2 CPU服务PID3780608和比较服务PID3780686，命令/no-bytecode环境均通过实态核验，分别waiting_inference、waiting_reports。没有复活旧迁移路径，也没有重复seed3消费者。生成队列的激活是主会话工程验收，不冒称额外Astra科学接受。

正式来源审查纠正一处易混结论：当前R0的B-2布尔类型为pass，nominal/ordinal为void；历史K2 condition-c零有效交集是另一件事，不能概括成R0完全缺失。28个共享源文件中23个相同，5个差异涉及来源验证、manifest换行处理、selection-only与TEST logger接口。现有v3资格消费者仍硬绑定旧v7，实际R0来源也被旧契约拒绝。正在构造新的显式CPU兼容重建与新wave资格消费者，保留原生产哈希和全部数值门槛；只有CPU证据不足时才安排必要NPU重评分。


## BEV 全量已启动与释放效率修复（2026-11-02 07:36 UTC）

在启动前 Wiki 登记 `01db0c1` 已推送、独立准入及现场空闲核验完成后，全量 6,516 问 DEV attempt1 已实际在 chip6 启动。监督器 host PID 3786317；保留容器 `bebdf066fb69e6d804643a8a2632c532d9bd9fae87547a384b68f7a32f590f7a` 已核验 running、单卡绑定与非自动删除。专用 watchdog 按600秒读取，关闭重复全机 NPU 采样。CPU消费者已有11项测试及真实6,516 gold/request ID验证，独立审查进行中，尚未启动评分服务或发布准确率。

资源 adapter 新版 `47a7f33` 已通过独立38项测试并推送：对481个保留容器，单次清单由482次Docker调用减至5次，保留完整状态检查、精确身份和资源事务保护。host175只读单次测量482容器清单约0.775秒；这不是生产release全过程加速比。当前冻结BEV包使用原adapter并把监督器释放上限改为300秒，未替换运行代码。

正式新代次已完成224项依赖字节核验约3.288GB，四训练／四DEV顺序已准备，但尚不可执行：启动器缺辅助重复显式角色绑定。正在实现前瞻角色契约，并独立核查R0/控制证据来源适用性。未改变原指标、门槛或TEST权限。


## BEV 全量 DEV 启动前登记（2026-11-02 07:32 UTC）

目的：在全部固定的 6,516 问 TRAIN-derived DEV 上获得 Qwen3.5-0.8B Base 直接驱动读出，覆盖 choice 2,976、noul 2,851、score 689。假设是全部无标签请求均能合法评分；指标采用预先固定的本地类型精确率与 ordinal index error，不能称发布者原生 TEST 指标。退化第一项／DEV多数标签参考单列，不由 smoke 输出选择人口或调阈值。

精确计划 `21bcd2a158bea9ad505fa9772e73c4f1f6b3e86e933cb96b618698d9e93216bc`、预注册 `e23977148d7c9f7d05bc401caa6f9a588130a79b5546db069da817ebc73e484f`，独立工程审查 `18e5193c562e784cfef3d92da6f946698034480a08a61bb745179151f75addc2`，仅允许 attempt 1、chip6。14 项测试通过；离线保留容器、无 gold/TEST 挂载、逐条可恢复、输出0644、释放上限300秒。此次纯推理可先启动，CPU评分独立验收后才发布指标；目前尚未启动，现场资源校验后执行。新优化的批量资源枚举不插入这个已经冻结的包。


## Astra 实际数值复核与正式发布缺口（2026-11-02 07:29 UTC）

通过子智能体工具明确请求 `gpt-6-astra` 的新审查已实际执行并交付。它独立复算 v15 的问题键、分母、两种子逐问题均值和 10,000 次 bootstrap：decision-v7 为 +24.9604 pp，90% CI [22.5475, 27.4921]；transfer-v4 为 +2.5152 pp，CI [−0.7622, 5.8689]，与已公布读数一致。6 项比较测试在指定分析环境通过。此次复核使用存储的 selection evidence，没有再次从原始 readout 评分，也不等于历史执行真实性完整审查。

审查依据实际预注册条款确认，需要前瞻审查的新正式代次：训练 wave §7 明确要求真实 Astra 对精确执行计划与资源 adapter 在启动前 PASS；旧 v15 的身份字符串不能代替该事件。SFT §14.10 还要求事先固定 seed2 同卡／异卡完整重复及 DEV 计划。当前两个重复实验是 seed2 在 chip1、seed3 在 chip2，登记为 loss/gradient/adapter 诊断，不能补齐 seed2 的同卡／异卡 DEV accuracy/flip 底噪，且不能倒签为事前安排。

下一正式方案按四项训练准备：seed2 主运行、seed3 主运行、seed2 同卡完整重复、seed2 异卡完整重复；重复不加入候选均值。先完成来源、控制与 R0 适用性核验，再对精确方案取得真实审查后排队。已有七成员工程重建、Base/QO/PT 消费、R0 重建和 qualification consumer 都保留，不盲目重复已有工作。首次 K1 基线不因“没有 incumbent”而自动受阻，也不能套用 K2 替换门槛。

正式候选冻结、calibration、同 TEST ticket 与对参考工作的匹配比较仍未完成。现有正式 TEST 增益门槛不变：至少一套 >=+1 pp、两套均 >=−1 pp，并报告配对 90% CI；不额外要求 CI 必须全正。更广的 2B/4B/9B 结果需要各自资格，不能用 0.8B 代表整个家族。无需用户重复决策，按既有要求推进工程修复和正式准备。


## BEV 工程验证与交接完成（2026-11-02 07:22 UTC）

BEV 64 问 TRAIN-derived DEV smoke 已完成全部合法读出：完整 ID、形状、有限数值和输入哈希检查通过，runner 与保留容器均 exit 0。修复仅调整 output 文件读取权限，未改变内容；主会话复核 80 份仍存在文件字节不变，资源释放 intent 在成功交接后正常转为 release 收据。原 host `needs_reconciliation/exit1` 保留，追加记录证明原 guarded release 重放成功、chip6 已释放，没有重跑 NPU。此为带事后交接修复的工程成功，不能称原监督链路无故障。

该 64 问运行 heartbeat 总耗时约 38.89 秒，即约 1.646 问/秒/卡，单卡 reserved 5.758 GiB。记录的 11,823 forwarded tokens/s/卡使用 scorer rightpad 时间为分母，不是端到端吞吐。样本固定且很小，不能外推完整 DEV 运行耗时，也没有发布准确率或 TEST 基线。

释放失败的具体原因是旧程序逐一检查 481 个保留容器，正常 guarded release 实际需要约 38.92 秒，超过监督器 30 秒超时。正在为新代次优化枚举与批量检查，保留目标容器身份、设备冲突和账本事务验证；冻结旧代码不变。BEV 全部 6,516 问 DEV 后继准备与 CPU 评分并行推进，尚未启动。新 Astra 会话已被要求实际审查 v15 数值和当前科学发布缺口，不能把任务发出等同于审查完成。


## CPU 接续里程碑（2026-11-02 07:10 UTC）

事件唤醒新增测试的转义缺陷已修复，并增加测试超时与子进程清理；主会话与独立工程审查分别复跑完整 48 项测试，均通过。补丁已同步主仓库 `df0179f`，运行队列保持冻结，新代次才可启用；尚未测量投产加速。重复实验 CPU 消费器已运行并等待两种子，准备与执行不再依赖主会话在线。

07:00:33 watchdog 快照：同种子重复训练 seed2 为 350/3,116 步、约 910 tokens/s/卡、reserved 6.7 GiB；seed3 为 330/3,116 步、约 858 tokens/s/卡、reserved 6.6 GiB，两者各用一张卡。该快照证明训练推进，不代表全机持续满载。BEV 权限及资源交接继续排查，不能据此宣布全实验闭合。常规监控保持 600 秒或明确事件。


## 重连与实际执行更新（2026-11-02 07:06 UTC）

子智能体已恢复实际工具执行，分工为 BEV 终态与后继准备、CPU 事件唤醒实现、独立工程复核；不把规则确认视作执行。SSH 核验两项完整同种子重复训练容器仍 running。BEV 64 问 smoke 容器在 host175 06:53:25 以 exit 0 退出，但本地读取 COMPLETE/EXIT 遭遇权限拒绝，RELEASE 尚未核验；正在排查权限及监督器接续，暂不宣布完整实验成功，也不盲目重跑。

完整重复训练的 CPU 消费器已取得独立工程 PASS_WITH_SCOPE，指定封装运行环境中 11 项测试通过；07:05 已 detached 启动，PID 3748582，实际命令和环境核验通过，两个种子均 waiting_training。它按 600 秒观察成功终态与真实资源释放，再比较全部 3,116 步的损失、梯度及最终 adapter/optimizer；与 NPU 执行异步，两个种子的 CPU 比较目前仍顺序处理。默认系统 Python 缺 torch，不能用它代替指定运行环境。结果仅刻画重复变异，不自动授予数值等价或科学接受。

CPU 事件唤醒已有 47 项原测试通过；新增端到端测试因生成子进程代码的换行转义错误而长等待，独立审查已要求修复，当前不部署。事件只触发正常校验，600 秒轮巡保留；尚无 CephFS 跨客户端生产加速测量。当前不需要用户再次授权重连或并行，后续以真实产物推进。


## 工程接续更新（2026-11-02 07:01 UTC）

网络抖动后的 CPU 子任务已恢复交付。终态文件事件唤醒已实现，早一版 47 项测试通过；新增端到端测试暴露长等待，正在修复测试并复审，尚未部署。新事件只触发完整队列重验，不绕过终态、哈希、依赖和并发限制；事件丢失或 CephFS 跨客户端不通知时，仍以 600 秒轮巡兜底。原运行队列保持冻结。

完整重复训练的 CPU 差异消费者已准备，11 项测试及原 seed2/3 的 3,116 步 checkpoint 兼容检查通过，尚待独立工程审查和启动。结果用于同种子重复变异诊断，不能自动当作数值等价通过或候选采用。

BEV 的 64 问 TRAIN-derived DEV 工程 smoke 已取得独立工程审查，允许精确计划 `2968f12d726d8d5954236953f8bc33bebfbdaf1fe989db82dd581d051ec6fd00` 的 attempt 1；计划使用 chip6，启动仍须核对资源与唯一执行。预注册目的：验证 Qwen3.5-0.8B 的真实 NPU/算子兼容性、逐条恢复和终态闭合；假设为固定的 64 个无标签请求能生成完整合法读出。记录兼容性、吞吐与显存，不据此发布准确率或 TEST 基线；重试须失败核对与重新审查。更正（07:06 UTC）：本段在启动后发布，不能作为远程启动前登记证据；启动前登记与审查位于冻结运行包及本地审查产物，实际状态见顶部增量。

以上是实际 Codex 子智能体工程审查与实现记录，不冒充仓库指定的 Fable/Astra 审查。历史指标保持原值；科学资格仍未通过。

## 最新执行增量（2026-11-02 06:44 UTC，主会话时钟）

两项 Qwen3.5-0.8B K1 完整同种子重复训练已实际启动，seed2→chip1、seed3→chip2。独立工程审查为 PASS_WITH_SCOPE，26 项资源/启动器测试通过；主会话重新核验真实空闲与精确计划后只各调用一次首次启动，随后核对 retained 容器 running、监督进程命令、单卡映射及 no-bytecode 环境。两容器 ID 前缀分别 `3af2016bb796`、`96f757da45f2`。运行中不等于已验证训练吞吐或持续满载。此次沿用原各自种子、模型、数据、代码和 3,116 步配方，只改变输出与资源位置，用于完整重复变异诊断，不加入候选均值、不替换原结果，也不修补原科学资格。CPU 差异消费者正在并行准备，尚未完成。

实际 Astra 重连会话正在继续审查；它尚未给出本次启动前裁决，后续只能称事后审查，不能倒签。工程独立审查和 Astra 科学验收分别标注。host175 与主会话采样时钟观察到约 90 秒偏差，不能把混合时钟直接当高精度调度时延；已公布时延需保留这一限制。

9B K0 CPU 消费服务 PID 3705617 已存活核验；另一个 CPU 准备等待器 PID 3720783 已启动并核验，按 600 秒等待真实 seed2 evaluation bindings 后生成消费者/比较队列，成功只代表准备完成，仍需审查后激活，不会自动启动 NPU。

BEV TRAIN-derived DEV 已完成：按规范化 state 分组，3,274 行、1,872 组、6,516 问题，与剩余 TRAIN 的相同 state 重叠为零。真实 Qwen3.5-0.8B tokenizer 的最长序列 2,463 tokens，在预定 4,096 限制内；不是语义近重复或未知来源无污染的证明。64 问题工程 smoke 的可恢复 runner 正在实现，尚未 NPU 启动、尚未准入 TEST。芯片6优先留给就绪后的有价值任务，不作已满载声明。

## 最新结果增量（2026-11-02 06:23 UTC）

v15 两份 CPU 报告与对 K0 的配对比较均已完成。比较任务 EXIT=0，输出 SHA256 为 `bcf037cf8b036d91955f46d080bbf535d873b96529c42321f4d519e002b091cb`；主会话核验文件哈希、问题分母与增益算术。本节是**工程 DEV 诊断、尚待独立结果审查**，不是 TEST 结果、科学验收或候选采用决定。历史代次读数保持原样。

| v15 / Qwen3.5-0.8B | 问题数 | K0 | K1 seed2 / seed3 | 两种子均值 | 相对 K0（pp） | 配对 90% CI（pp） |
| --- | --- | --- | --- | --- | --- | --- |
| decision-v7 DEV | 1,264 | 58.3861% | 82.6741% / 84.0190% | 83.3465% | +24.9604 | [22.5475, 27.4921] |
| transfer-v4 DEV | 656 | 60.5183% | 62.8049% / 63.2622% | 63.0335% | +2.5152 | [−0.7622, 5.8689] |

decision-v7 显示明确工程开发集收益；transfer-v4 区间包含零，尚不能确认稳定迁移提升。区间是在种子平均后对问题进行 bootstrap，不代表跨训练重复的不确定性，也不是配对一致性指标。与历史代次的均值差异未作正式配对检验，不能据此宣称新配方更优或更差。比较产物仍标记 exact-plan/运行资格、候选冻结与同 TEST 评估未完成，且未提供两种子 incumbent，因此不能决定 arm adoption。

06:18 资源账本已释放 chips 1/2/6；现场 `docker ps` 确认五个实验容器仍运行。后继储备不足已造成资源未被实验持续利用，不能继续宣称全八卡满载。现阶段优先准备有价值的可运行后继，不能以无效重复实验填卡。06:21 新 9B K0 CPU 服务 PID 3705617 已启动，精确命令与 no-bytecode 环境核验通过，等待推理终态。该激活仅经主会话工程核验；未获得独立 Astra 审查，不代表科学接受。seed2 自动绑定尚未部署。

CPU 并发能力已提交 `5f64fac`，41 项测试通过；冻结运行队列未修改，尚无投产加速证据。此前子智能体仅确认规则的回复不计为执行或审查；本轮重新分派了具体的 BEV DEV/tokenizer 准备、后继准备和独立工程复核，完成情况以产物为准。

## 0. 先前阶段记录：效率审计与终态（06:10 UTC）

05:59:52 分种子摘要显示 v15 两路评估已 done；CPU 摘要为 seed2 报告 done/exit0、seed3 reporting、比较 waiting_reports。尚未在本文发布新 v15 数值或科学验收。全局摘要提示 chips 1/2/6 可能已释放，现场交接核验与有用后继准备优先处理，不能继续沿用下文 02:15 时“八卡均有 claim”的快照作为现状。

工作量审计确认每种子完整评估为 148,542 条读出（1,920 个 clean DEV 问题的 77.37 倍），04:37 时主指标读出写齐后仍等待约 3.6 小时。主要瓶颈是完整评估与反馈耦合、后继储备不足及 9B CPU 迁移路径遗漏；详细量化、异步调度方案和改进状态见 [Experiment Efficiency](https://github.com/chaosxingxc-orion/nga/wiki/Experiment-Efficiency)。

实际 gpt-6-astra 审查现已完成并出具产物，43 项部署代码合成测试通过，支持诊断链路继续等待，科学验收仍 withheld。缺失事前审查不可补签；需继续核查完整来源/控制、重复底噪与同 TEST 资格。审查亦更正：上游 CPU 服务未设置所声称的 no-bytecode 环境变量（未发现冻结闭包 pyc）；selection-only 限制指标输出，验证仍访问存储的 report-half 人口。下文旧“无实质 Astra 审查”与“一概设置环境变量”的表述由此更正。

三个 CPU 子任务并行推进：全局收据进度摘要、9B 自动消费接续与后继准备、Astra 独立审查。NPU 队列与 CPU 分析异步，常规监控保持 600 秒或明确事件。新 9B K0 consumer 已准备，尚在独立激活审查；seed2 自动绑定服务正在实现。未将准备工作称为已部署。

## 1. 当前处于哪一步

**工程训练与推理已经在持续执行，自动报告和 DEV 比较链路已接通；当前尚不能发布新训练候选在同一 TEST 上超过参考基线的结论。** 剩余关键工作是完成两种子报告重建与比较、解决精确计划与来源审查问题、冻结候选，再执行最终同 TEST 评估。

目前有三条并行工作线：NPU 执行已准入实验；CPU 消费结果并核验基线；CPU 准备新增数据任务。数据扩展的短板已经确认：实际评测覆盖偏窄，而且登记来源转化为可运行任务的速度偏慢。不能靠增加目录、来源名称或协议变体来宣称覆盖扩大。

旧状态文件中的“9B 全量未启动”“逐候选 K2 是否暂停待决策”“D1 不扩展所以数据范围不再增加”等表述已不适用。K2 已结束训练并进入 DEV；9B 双种子训练在运行；冻结 D1 历史读数不限制未来增量矩阵。

## 2. 正在执行与已经完成的工作

| 工作 | 最新可核验状态 | 尚不能推导的结论 |
| --- | --- | --- |
| 参考模型 TEST/OOD 基线 | 固定 38 个模型×数据集单元，36 个有结果，2 个 Open-Jev×JEVal 为 blocked/null | 不是 38 个独立数据集，不是完整 NxM，也不是我们的训练收益 |
| 新一代 0.8B K1 v15 | 两个种子均完成 3,116 步训练；05:59:52 摘要显示两路评估 done | 训练 exit0 不代表科学验收；不能回填缺失的事前独立审查 |
| v15 当前评估分片 | 02:19:52 UTC，分别 12,160/12,392、12,032/12,392，约 11.9k / 11.8k tokens/s/卡，各单卡，reserved 6.4 GiB | 这是当前分片进度，不是整个评估完成 97%–98% |
| 9B K1 seed2 | 02:25:50 UTC 为 420/3,116 步；单卡约 462 tokens/s，reserved 31.5 GiB | 瞬时或窗口吞吐不能直接线性换算完成时间 |
| 9B K0 | 同一摘要记录当前 1,264/1,264 问题读出；整体状态仍 running | 分片读出齐全不等于全实验终态、资源释放或有效比较报告 |
| 其他在执行任务 | chip4 为 4B K0；chip5 为 9B K1 seed3；chip6/7 为 K2 两种子 DEV | 未在本次逐项重新核验全部完成量，不引用旧数字冒充最新进度 |
| v15 CPU 报告 | 最新摘要 seed2 done/exit0，seed3 reporting；服务实态复核中 | 尚未完成本轮数值审查 |
| v15 对 K0 自动比较 | 新服务 PID 3553764 已启动并核验存活，当前 waiting_reports，600 秒轮巡 | 还没有数值比较，不选择 FINAL，不授予 TEST 发布资格 |

02:15 时资源账本八卡均有 claim；05:59 摘要已提示可能释放，旧快照不能代表现状。02:15 现场快照的各卡 AICore 为 86%–98%；此前 02:05 快照为 89%–97%。这证明两次采样时负载较高，不足以证明整个时段持续满载。资源分配仍必须依据 claim、保留容器退出和 release 证据，不能凭一次低利用率抢占芯片。

自动比较队列经过独立工程审查，37 项测试通过，真实配置校验为 `CPU_QUEUE_VERIFIED`。它精确绑定两份候选报告和 K0：上游成功 CPU EXIT、队列哈希、报告哈希均满足后才开始比较；随后从保存读出重建证据。K0 用当前 consumer 重建与旧报告逐字节一致。这解决的是报告接续和协议兼容问题，不是数值收益证明。


### 已有工程收益：保留历史代次，不归入 v15

下表是已发布的历史工程 DEV 准确率；K0 为同骨干确定性基座，K1 为 seeds 2/3。单位 pp 为百分点。这些证据支持“学习能改善当前两个开发任务”的有限判断，尚不支持“新 v15 在业内同 TEST 上胜出”或广泛业务收益。

| 模型 | DEV 任务 / 问题数 | K0 | K1 | K1−K0 | 配对 90% CI（pp） |
| --- | --- | --- | --- | --- | --- |
| 0.8B | decision-v7 / 1,264 | 58.3861% | 两种子均值 82.9114% | +24.5253 pp | [22.1519, 26.9778] |
| 0.8B | transfer-v4 / 656 | 60.5183% | 两种子均值 64.1006% | +3.5823 pp | [0.2287, 7.0122] |
| 2B | decision-v7 / 1,264 | 64.0823% | seed2/3：85.6013% / 85.3639% | 均值 +21.4003 pp | [19.1456, 23.6570] |
| 2B | transfer-v4 / 656 | 63.1098% | seed2/3：69.2073% / 71.4939% | 均值 +7.2409 pp | [3.8872, 10.5183] |

共享 K2 的旧负结论保持：transfer-v4 相对 K1 下降 1.1433 pp，超过原 1 pp 界限，因此不采用。该结论不能套到目前评估中的逐候选 K2。

七成员工程 DEV/calibration 与 Track T selection-half 的实际重建已完成，并取得限定独立接受；不是“全部仍待复核”。Base/QO/PT 各自完整恢复消费者也已有 pass，覆盖保存张量、退出收据和字节身份。这些都不能独立证明历史 NPU 执行真实性，也不能替代当前 v15 的科学资格。R0 已有重建结论，但共享 K2 的条件 c 仍为 INCOMPLETE、0 个有效单元，不能写成通过。

依据：`seven-member-actual-independent-review.json`、`seven-member-actual-root-scoped-acceptance.json`、`full-resume-consumption-current.json`、`pt-full-resume-consumption-current.json`、`r0-completion-independent-review.json`。旧 Wiki 的对应数字原样保留。

## 3. 按四个研究维度看累积进展

### 模型收益机制

| 类别 | 当前研究位置 | 还需怎样验证 |
| --- | --- | --- |
| 参数不动，改变驱动形式 | 候选呈现、温度、readout/harness 等参考协议已有汇总 | 同骨干、同任务对比；与训练收益分开 |
| 改造结构 | 分支隔离、候选树、块因果等已有分析；工程实现不能由文献分数替代验证 | 兼容混合骨干、数值与效率对照 |
| 设计任务并训练 | K1 SFT/LoRA 已形成多尺寸工程链路，v15 两种子进入 DEV | 相同测试与控制组下的收益、迁移和退化检查 |
| 设计学习方法 | K2 已训练并评估；proper scoring、蒸馏、RL 保留后续路线 | 一次改变一个因素，排除数据和驱动差异的混杂 |

上述分类是本项目的分析框架，不是四类互斥模型；同一工作可以涉及多类。已有历史工程 DEV 结果继续保留原模型、代次和时间，不能并入新 v15 结果或升级为 TEST 收益。

### 任务、数据与参考指标

参考范围包括 Kev decision/transfer/hard/documents/devtools、Nimble 原生任务、Typed Decisions 公共任务、Open-Jev 原生 TEST、JEVal 与 OOD 增量。原生温度与 T=1、hard 与 expected accuracy、完整与有效分母、binary 与 multiclass Brier 等继续单列，不跨任务拼成一个总分。

新增来源审计目前登记 12 个来源，全部 needs_review，新增 ready_for_inference 为 0。此数字只描述本批扩展，不否定已有 D1 结果。扩展优先覆盖数字/时间规则、unknown/OOS、有序等级、扰动一致性和中文定义理解。

两个具体面板已取得准备进展：

- **Jevals Banking77：** 300 个独立 item、77 类、5 次重复，共 1,500 请求。当前训练已含 Banking77 来源，不能宣称未见来源；具体 item 重叠仍待核验。原生 Decision Score 公式未取得，协议、adapter 和重叠审计仍欠缺。
- **BEV numeric_temporal：** 元数据契约已固定。发布 TEST 为 3,329 行，问题分母尚未核实；TRAIN 已扫描 16,477 行，全部为 direct question object，共 32,848 问题，其中 choice 15,002、noul 14,369、score 3,477。这里读取的是 TRAIN，不是 TEST。适配器初稿的 10 项合成测试通过，真实模型 bridge、来源重叠、评分预注册和独立准入仍待完成。

BEV 是发布者混合数据的留出部分，不能称独立 benchmark。公开文件缺 pair ID 和细粒度来源/规则族映射，不能自动宣称配对一致性或规则族泛化。AnyJev 已找到的评分代码针对 default 配置，不能直接当 numeric_temporal 原生指标；如使用自定义公式，必须预注册并明确标为本地协议。

### 业务要求的承载与缺口

现有任务部分覆盖候选选择、类型、校准、拒答和等价变化。中文专家等级定义、证据 support/conflict/missing、规则版本变更、unknown/fallback、升级与可审计中间状态仍缺系统任务。真实生产业务继续暂缓；先构建冻结任务并报告基础模型直接驱动表现，之后验证训练收益。

### 自有实验路线

继续扩充 Qwen3.5 小于 10B 的同模型×同任务矩阵；工程基座、K1/K2、控制组与来源重建各自保留验收范围。公开参考 TEST 可以逐个已准入面板先行；新训练候选的最终 TEST 必须位于 DEV 选择、校准和候选冻结之后。RL 仍在可信基线与业务缺口任务之后，不以更高训练 reward 代替业务效果。

## 4. 工程问题与尚未满足的发布条件

1. **Astra 科学资格审查仍未通过。** 先前两次只有规范确认；后续实际 `gpt-6-astra` 已调用工具完成审查，支持诊断链路等待，科学验收 withheld（06:10 更正，见顶部）。不能把工程测试通过当作科学资格。
2. **新候选比较未产出。** CPU 服务已就位，但必须等待上游终态，不能用预期结果填表。
3. **运行证据与科学资格分开。** 保留容器、日志、heartbeat、EXIT、RELEASE、supervisor 和精确执行哈希均须闭合；缺失的事前审查不能倒签。若资格审查要求重跑，应建立新代次。
4. **效率与观测仍需改进。** 32 问题批次完成前无评分进度，容易把慢首批误判为挂死。下一代独立存活心跳已完成候选实现和 5 项 CPU 测试，但尚未部署；它只能证明线程存活，不能证明有效计算进展。任何加速须通过 loss/梯度等价验证。
5. **冻结目录曾被生成的 pyc 污染。** 导致一个 K2 后继被拒绝启动，已归档多余缓存并恢复。新 CPU 服务明确继承 `PYTHONDONTWRITEBYTECODE=1`，不修改运行中的 frozen closure。

现有正式 TEST 登记不在本轮改写：使用相同 clean 1200/656 问题人口，seed-mean K1 对确定性 K0，至少一套 ≥+1 pp、两套均 ≥−1 pp，并报告配对 90% CI。DEV 的替换判定不能擅自变成新的 TEST 门槛。已登记的完整重复训练底噪、控制组与来源适用性仍需按原范围核验，20 步恢复不能替代完整训练重复。

后继调度目前是有限的显式依赖队列，并非所有新任务都会自动完成准入。为避免下一次空卡，需要在当前实验运行期间准备可执行后继；新面板尚未 ready，不能把它们计作已就绪的 NPU 储备。QO/PT 后继和 K2 效率诊断的旧分支问题，本轮也未被宣布全部关闭。

## 5. 需要你决策什么

**目前没有必须等待你决定才能继续的事项。** 已授权的范围足以继续工程、推理、数据准入和独立审查。无需重问算力预算、是否扩展、是否继续已训练完成的 K2，或是否将推理计为实验。

| 决策类别 | 现在的处理 | 何时提交给你 |
| --- | --- | --- |
| 数据覆盖与参考范围 | 保留历史 D1，按缺失能力扩展增量矩阵 | 现阶段无需再次批准；发生目标取舍时给具体方案 |
| 下一代训练配方与模型尺寸 | 先补同任务直接驱动与训练对照 | 有结果、区间和成本证据后再比较候选方案 |
| 中文业务问题定义 | 先整理可被任务承载的假设与缺口 | 需要你的领域偏好、错误成本和验收定义时给具体题目 |
| 既定方法或 TEST 协议的实质变更 | 先查原预注册，不能因结果改阈值 | 确有科学范围改变时提交前瞻修订，不倒改已跑结果 |

在共同任务结果和业务缺口基线齐备后，再向你提交可比较的方案选择：下一代训练混合、优先业务能力、模型尺寸与效果/成本取舍。现在提前让你选配方，证据不足。技术故障、准入补齐和审查失效由执行方继续解决。

## 6. 下一阶段任务及完成标准

| 顺序 | NPU 工作 | CPU 并行工作 | 验收交付 |
| --- | --- | --- | --- |
| P0 持续执行 | 当前训练/推理及已准入后继持续消费队列 | 检查真实释放、后继准备、十分钟或终态事件监控 | 无重复占卡；每次交接有准确执行证据 |
| M1 新 v15 DEV 比较 | 完成两种子 DEV/calibration/Track T | 自动重建报告、与 K0 配对比较、核查负结果和可疑极值 | 两份真实报告和一份可追溯比较，明确仍是 DEV |
| M2 科学资格与修复 | 无关已就绪实验继续运行；需重跑时生成新计划 | 精确计划、来源、控制和数值审查；取得真正 Astra 发现与裁决 | 所有发布阻塞逐项关闭，或明确不合格和重跑原因 |
| M3 同 TEST 发布 | 冻结候选与基线按一次明确 TEST 计划执行 | 独立复算、逐问题配对、原生口径对齐 | 同一测试集上的增益或负结果，完整审查证据 |
| 并行数据扩展 | 任一面板完成准入即可进入推理队列 | BEV bridge、重叠审计和协议；其他缺失能力合同并行 | 首个新增面板真正产出参考 TEST 结果，而非仅增加名字 |
| 后续训练与 RL | 按新增证据确定下一代实验 | 比较同任务矩阵、业务缺口和学习方法 | 可用基线稳定后再决定训练混合与 RL |

每个 milestone 更新最新报告和 GitHub Wiki，保持历史数值不变。三天归档定时器本轮核实为 active/enabled，最近 service exit=0；它每日检查三天保留期，保护当前报告、冻结合同和执行输入，并不遍历搬走全部 CephFS 实验目录。过程记录留本地或 CephFS，三天以上按既有规则归档；最新报告与冻结实验合同继续分别承担状态权威和方法权威。


## 累计指标与已接受证据

以下保留已发布读数及验收边界，历史实施状态不替代上方当前快照。

## 科学结论与不变判定

**完整重复训练的证据缺口。** 已登记的 seed2 异芯片完整重复训练和同芯片顺序重复训练，在本次核对的当前代证据中尚未得到证明；step3000 起始的 20 步恢复检查不能替代完整训练后的 DEV 准确率/翻转率底噪。两次重复均不进入候选的种子均值，也不参与打破平局。异芯片底噪用于已明确登记的替换比较，同芯片结果只报告，即便数值更大也不改作门槛。原快照的 seed2 DEV 位于芯片 1；该分配不能替代训练物理芯片映射，历史登记为原始/同芯片/异芯片 2/2/3；启动重复训练前须明确本代物理芯片映射及预登记时序。此缺口不撤销现有训练许可，不新增 K1 对 K0 的正 CI 或 TEST 门槛；底噪宽泛条款对 K0 防回退的适用性仍需在资格审查中明确。R0 配置重评分仍是采用时的既有依赖，不能以 Base K0 预检替代。

目前有参考测试结果和工程 DEV 收益，**没有获准发布的正式候选同 TEST 训练收益**。参考范围固定为 38 个模型×数据集单位、36 个有结果；Open-Jev-2B/9B × JEVal 两格仍为 blocked/null，不补零。参考结果、工程 DEV、正式训练资格与最终 TEST 分别报告；准确率不代替 decision-level paired 一致性。

**K1 首个基线资格与 K2 替换判定分开。** K-floor 要求每个种子、每套任务均比常量和该模型测试时 question-only 对照高至少 5 pp，不消费 R0；0.8B K-align 为两种子均值 decision-v7 DEV ≥0.80、transfer-v4 DEV ≥0.60，同基座 K0 防回退要求两套均不得退化超过 1.0 pp。question-only/empty-input、原有控制组和成对判定保持不变；0.8B 的 K-align 不直接套用于 2B 或更大尺寸。

R0 的 T1 B-2 boolean：真实/空 input 翻转率 0.2875816993 / 0.4916815211，差值 0.2040998217，561 单元、3366 对，按登记规则 pass；primary 与 question-only 的原始布尔判定完全一致，常量对照警示仍成立，不能据此声称依赖业务 input。nominal、ordinal 为 void。K2 条件 c 中这两类被 R0 void 排除，boolean 又被共享 K2 seed2 的 B-2 void 排除，因此 **INCOMPLETE、0 个有效单元**；新 K1 不能补救旧 K2 的 void。

**共享 K2 不采用。** transfer-v4 相对 K1 下降 1.1432926829 pp，超过 1.0 pp 界限；合并 DEV 差值 -0.2864583333 pp，配对 90% 区间约 [-0.9895833333, 0.4166666667]，下界不大于零。继续已有逐候选 K2，不把共享 K2 的结果或代码就绪视为该分支正式资格。

正式 TEST 使用相同 clean **1200/656** 问题人口，比较 seed-mean K1 与确定性 K0：**至少一套 ≥+1 pp，两套均 ≥-1 pp，同时报告配对 90% CI**。不把 DEV 替换规则的 CI 下界新增为 TEST 门槛，不添加额外 DEV gate。正式 2B/4B/9B、完整控制组、候选锁定和 FINAL/精确 TEST 仍未完成。全部指标、阈值、负结论和预登记保持不变。

## 已接受的开发集结果

### 0.8B 工程比较

K0 为同骨干确定性基础模型，训练候选为 seeds2/3 等权均值；这是 DEV 准确率，不是 TEST、业务收益或一致性指标。

| 开发集 | n | K0 | K1 均值 | K1 − K0 | 共享 K2 均值 | 共享 K2 − K1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| decision-v7 | 1,264 | 58.3861% | 82.9114% | +24.5253 pp | 83.0696% | +0.1582 pp |
| transfer-v4 | 656 | 60.5183% | 64.1006% | +3.5823 pp | 62.9573% | −1.1433 pp |

K1−K0 配对 90% bootstrap 区间为 [22.1519, 26.9778]、[0.2287, 7.0122] pp；共享 K2−K1 为 [−0.5934, 0.9098]、[−2.5915, 0.2287] pp。两种训练的工程 K-floor 通过、K1 工程 K-align 通过，但共享 K2 没有建立优于 K1 的证据，且不能跳过 R0 条件或正式资格。

同一 transfer-v4 DEV 656 题的 QO seed2 为 289/656（44.0549%）；K1 seeds2/3 为 415/656、426/656（63.2622%、64.9390%），分别高 19.2073、20.8841 pp；共享 K2 为 421/656、405/656（64.1768%、61.7378%），分别高 20.1220、17.6829 pp。四个种子分别达到 §5.5 的 5 pp 必要界限，不合并成整臂通过。限定独立复核重算 3,280 条记录及五份 656 项向量，原始分数平局均为零；不扩展到完整报告、decision-v7、calibration、Track T、恢复或实际权重身份。

### 2B 工程 DEV

以下已发布表逐字保留，提升 **21.4003/7.2409 pp 仅属工程 DEV**：

| 开发集 | 问题数 | K0 | K1 seed2 | K1 seed3 | K1 两种子均值提升 | 配对 90% CI（百分点） |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| decision-v7 | 1,264 | 810/1,264（64.0823%） | 1,082/1,264（85.6013%） | 1,079/1,264（85.3639%） | +21.4003 pp | [19.1456, 23.6570] |
| transfer-v4 | 656 | 414/656（63.1098%） | 454/656（69.2073%） | 469/656（71.4939%） | +7.2409 pp | [3.8872, 10.5183] |

六个面板原始分数平局均为零；K0 是单一确定性基座。按登记对问题重采样 10,000 次，先逐问题平均两个训练种子；合并 n=1,920 的提升 16.5625 pp，90% CI [14.6615, 18.4635] pp，不替代分任务结果。独立复核覆盖 11,520 条 clean/question-only 读出及三个配对 bootstrap；用 15,576 条训练问题拟合常数基线后，K-floor 最小余量 25.1524 pp。该 PASS_WITH_SCOPE 不覆盖完整报告、Track T、训练恢复或实际权重身份，不授予整臂采用、正式候选锁定或 TEST 收益。

## Dimension 1 — how Jev-class gains are obtained

This is our literature grouping, not a claim that each paper established a causal mechanism. A work can belong to more than one group.

| Group | Examples | Change | What we can conclude |
| --- | --- | --- | --- |
| Frozen parameters, changed driving/readout | LLM-as-Jev, Mapika decider, AnyJev, Runoff, JevCascade, RSAJEV, parts of Releasing the Inner Jev | Candidate presentation, logit/probability normalization, temperature, rotation debiasing, menu restriction, multiple readouts or prototype memory | Readout and harness changes can produce gains; they are not model-training gains |
| Structural model changes | Block-causal readout, Prism-1, SanSi, LEV, NumericJev, NIOCIS, and proposed branch/recurrence variants | Branch isolation, position independence, recurrence depth, candidate trees or node conditioning | A structural gain needs a same-task, same-parameter direct-readout control; branch isolation on the Qwen3.5 hybrid backbone is still an engineering blocker |
| Task and training-data design | Kev, Tev1, Nimble, SecJev, Chinese Decision, DKnown-Jev, Open-Jev | Decision format, candidate sets, domain tasks, contrast pairs or scenario weighting, followed by SFT/LoRA | Data distribution can improve in-task performance; it does not establish general reasoning or business benefit |
| Learning-method design | Nimble one-fact contrast, PACT paired calibration, ordinal/proper-scoring terms, reasoning-to-readout distillation, RLCD, SHIFT-JEV KL plus temperature, scheduling RL | Supervision, loss, distillation or policy optimization | Compare each method with a same-data, same-backbone CE/LoRA baseline; isolated paper numbers do not establish the mechanism |

The most stable evidence is that frozen readout and post-processing can yield engineering gains, task data can improve in-domain accuracy, and evidence for changing the learning objective is less consistent. The survey also finds that untuned readout reaches roughly 76%–97% of tuned accuracy across the cited scale range. Our first training question is therefore whether task training improves and stabilizes readout on held-out task families.

## Dimension 2 — tasks, published metrics and reference results

The repository now also provides the stable [latest reference-baseline file](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md): all 58 original protocol panels plus the six accepted incremental units, upstream comparisons, JEVal full/valid denominators and Open-Jev OOD results. Its restoration on 2026-11-01 changes no measured values; the fixed scope remains 36 result-bearing units and two blocked Open-Jev×JEVal units.

The numbers below come from the frozen test matrix [frozen reference matrix](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-MATRIX-2026-10-31.json), SHA256 `03459facf6f86a919e10d9a0acef413b89c5a5d4ffd232352260722b05d0266e`. Percentages are accuracy; other values retain their native scale.

### Kev native test sets

| Dataset (n) | Kev-0.8B | Kev-4B | Kev-9B |
| --- | ---: | ---: | ---: |
| decision-v7 clean (1200) | 83.750% | 86.500% | 87.250% |
| transfer-v4 clean (656) | 69.665% | 83.841% | 85.213% |
| hard-v1 clean (1088) | 66.636% | 80.331% | 83.456% |
| documents-v1 clean (936) | 85.150% | 90.278% | 89.957% |
| devtools-v1 full (1073) | 63.653% | 75.582% | 79.124% |
| devtools-v1 release (1071) | 63.679% | 75.630% | 79.178% |

Published/alignment metrics are question-weighted hard accuracy, summed one-hot multiclass Brier, top-confidence ECE10 and NLL. Native temperatures are 2.3510958126, 2.4060500722 and 2.1936499594 for 0.8B, 4B and 9B. Raw T=1 is a separate protocol; its probability metrics are not pooled with native-temperature values.

### Nimble native test sets

Nimble has 1,884 test items across seven original subsets and uses native T=1. It has no single Kev-equivalent task definition, so no cross-subset total is reported.

| Subset (n) | Accuracy | Native additional metrics |
| --- | ---: | --- |
| MASSIVE en-US (350) | 86.857% | Brier 0.215612; ECE10 0.069903; NLL 0.566445 |
| MASSIVE de-DE (350) | 84.000% | Brier 0.256619; ECE10 0.081899; NLL 0.664881 |
| PAWS (250) | 82.800% | Brier 0.279648; binary Brier 0.139824; ECE10 0.100160 |
| Civil Comments (300) | 70.000% | Brier 0.413404; binary Brier 0.206702; ECE10 0.135851 |
| Aegis2 (250) | 81.600% | Brier 0.289384; binary Brier 0.144692; ECE10 0.098642 |
| SummEval relevance (240) | 48.750% | Brier 0.676895; score MAE 0.695520; ECE10 0.090175 |
| SummEval consistency (144) | 75.000% | Brier 0.419423; score MAE 0.567382; ECE10 0.171725 |

One-hot multiclass Brier, Noul binary Brier, expected-score MAE, JSD and TV remain separate because their targets and denominators differ.

### Typed Decisions common test

The common test contains 400 states and 2,000 questions. It compares readouts across models and is not a reproduction of each model's own test suite.

| Model | Serving accuracy | Serving KL | Serving Brier | Serving ECE10 | Raw T=1 accuracy |
| --- | ---: | ---: | ---: | ---: | ---: |
| Kev-0.8B | 45.950% | 0.349523 | 0.195493 | 0.045770 | 45.950% |
| Kev-4B | 66.450% | 0.223109 | 0.124565 | 0.089534 | 66.450% |
| Kev-9B | 68.050% | 0.213790 | 0.116321 | 0.064928 | 68.050% |
| Nimble-9B (T=1) | 65.100% | 0.706028 | 0.254995 | 0.172864 | 65.100% |
| Open-Jev-2B | 58.250% | 0.410911 | 0.193817 | 0.081003 | 58.250% |
| Open-Jev-9B | 67.800% | 0.369436 | 0.147618 | 0.058202 | 67.800% |

### Open-Jev original release-v2 test

The test has 10,532 rows: 10,046 one-hot hard rows and 486 soft rows. Hard accuracy uses only one-hot rows; expected accuracy, NLL, Brier, expected Brier and ECE15 use all rows.

| Model | Serving hard accuracy | Serving expected accuracy | Serving NLL | Serving Brier | Raw T=1 hard accuracy |
| --- | ---: | ---: | ---: | ---: | ---: |
| Open-Jev-2B | 94.635% | 91.877% | 0.195622 | 0.076288 | 94.635% |
| Open-Jev-9B | 97.511% | 94.687% | 0.130801 | 0.039047 | 97.511% |

### Why published statistics are listed separately

- Native temperature and raw T=1 are different readout protocols. Accuracy can match while probability metrics change.
- Hard accuracy uses one-hot targets; expected/soft accuracy uses a target distribution.
- Kev Brier, Nimble Noul binary Brier and score MAE, Typed `KL(q||p)`, and Open-Jev expected Brier are different formulas.
- JEVal keeps valid, overlength, unsupported, classification and score denominators separate. Open-Jev×JEVal remains `blocked/null` and is not zero-filled.
- A model's own test, Typed common test, JEVal and original Open-Jev test are different tasks. Comparisons require the same data and protocol.

## Dimension 3 — business requirements and coverage

These are capability requirements, not production claims. Existing public tasks carry only part of them.

| Requirement | Existing carrier | Gap |
| --- | --- | --- |
| Candidate membership and type correctness | Kev, Nimble, Typed, Open-Jev | Type-correct semantic errors need paired tests |
| Calibration and risk ranking | Typed, Kev, Nimble, Open-Jev, JEVal, Sys1Cal | Broad coverage, but ECE/KL/Brier formulas differ |
| Invariance under equivalent wording | Typed paraphrase/common tasks, ordering and adversarial tests | No unified business-equivalence class or primary metric |
| Fallback, abstain and unknown | JEVal, PFR, arithmetic refusal, Sys1Cal | Partial coverage; unknown is not a common structural output |
| Selective escalation and self-knowledge | JEVal and selective-prediction studies | No cross-domain test of error-source identification |
| Probability axioms and repeated judgments | Probability axiom battery and Probability Contracts | Small scale; no n-way decomposition protocol |
| Rules written by business staff | No qualifying public task; moderation rule/precedent studies are closest | Author identity, editable versions and definition quality are absent |
| Auditability | No public benchmark gives a model-level verdict | Needs task graph, evidence state, receipt and harness definitions |
| Cost/latency per correct result | Scattered latency, caching and cascade reports | No common cost-per-correct protocol |
| Chinese business rules and numeric/date decisions | Existing Chinese tasks and Kev date supplement only partially apply | No business-rule Chinese set or matched numeric-route comparison |

The main missing artifacts are business-authored rules, equivalence classes, unknown/fallback, auditable intermediate state, joint cost/correctness evaluation, and Chinese business/numeric tasks. These must become frozen datasets and metrics before training claims are made.

## Dimension 4 — our experiment route

### NxM direct-readout baseline

Dated clarification, 2026-11-02: D1's historical 38-cell reference snapshot remains immutable; it is not a cap on future dataset coverage. New admitted tasks and results extend a separate matrix, as detailed in [Dataset Coverage](Dataset-Coverage). Internal experiments will build an NxM product: N model sizes (first Qwen3.5-0.8B, then 2B, 4B and 9B) × M frozen tasks (Kev decision/transfer, Typed, JEVal and admitted additions). Comparable cells use the same task protocol, test lock and resource evidence; paired decision-level metrics additionally require valid pair definitions. Missing cells are `blocked`, never zero.

Start with Qwen3.5-0.8B K0 untuned readout, then K1 LoRA. Seeds 2 and 3 are registered before any result is read. K1 dev gates and test lock are in `R3 training preregistration (local archive)`. K2 option-restricted loss is the fixed challenger. K4/RL and real-business integration are not started early.

### Open learning/optimization methods and engineering base

Use same-backbone, same-data, same-test-lock CE/LoRA as the first baseline. Then add one factor at a time: one-fact contrast data, option-restricted loss, ordinal/proper-scoring terms, temperature/prior calibration, distillation and menu optimization. Record per-chip throughput, memory, recovery, paired test gain and calibration change. The frozen code snapshot, guarded claim/release adapter, retained detached containers and checkpoint support are in place. Bounded Base/QO/PT saved-tensor recovery checks have passed within their own scope. Formal K1 seed2 is training; genuine postrun validation and fresh DEV admission remain outstanding. The accepted fastref measurement uses 85 steps (5 warmup, 80 measured), not the failed short-window measurement; it establishes engineering speed only.

### Business-gap datasets

Turn the gaps into frozen tasks: business-authored rules, equivalent rewrites, unknown/fallback, evidence state and audit receipts, Chinese business rules, numeric/date intervals, and cost/escalation decisions. Each set needs train/dev/test, rule-family holdout, paired equivalence, typed candidates and explicit denominators. First report direct-readout test performance, then decide whether training is warranted. Real business samples and production integration remain out of scope.

### Reinforcement learning and usable baselines

RL is conditional. First establish SFT/LoRA, proper scoring, calibration and gap-dataset baselines. Start RL only when the reward depends on an auditable intermediate object or a scheduling decision:

1. readout-side RL against CE/proper-scoring to test whether a single-pass readout gains anything;
2. scheduling RL against a model-free deterministic controller, reporting cost, coverage and correctness together;
3. decomposition RL only after intermediate-state tasks pass, with a KL anchor, a gold holdout and reward-gaming checks.

Every RL result uses the same test split, decision-level paired protocol and cost definition as its baseline. A higher reward is not a business benefit claim.


## Accepted engineering milestones and remaining evidence

本页前半部分为当前进度与决策报告；2026-11-01 旧进度文档仅作历史查询。以下结论保留各自验收边界：

**训练准备与启动的历史证据。** 旧准备代次已有 Base K0 六项预检、各自恢复证据、CPU 验证及限定 train-only 工程审查记录；这些记录不能证明 v15 获得了事前精确计划 Astra 审查，当前仍不得倒签。v15 seed2/seed3 均已完成 3116 步，当前均在 DEV；训练产物检查不等于独立科学验收。登记仍是 Qwen3.5-0.8B-Base，seeds2/3，参考 kernel，2 epochs / 3116 steps，10 基础问题/step，micro_tokens=12000，max_len=4096，LoRA r16/alpha32/dropout0.05，AdamW weight decay0.01，OneCycle max_lr1e-4。使用新正式输出，不复用工程 adapter/checkpoint；训练启动没有授予 postrun、DEV 或 TEST 准入。

**开发报告来源与汇总。** 早先七份已完成 DEV 报告的源码重建一致；后续 K1 seeds2/3、Base K0、QO 四成员的完整来源重建（含 Track T）获限定验收，PT seed2 也单独获来源重建验收。早期局部验收本身不是完整七成员 campaign 验收。最新七成员队列全部完成来源重建与汇总交付，终态 exit=0；完整实际产物的独立复审已于 2026-11-01 完成并获限定接受（26 个直接引用复核）；仍没有候选选择。来源读取边界、CPU 控制器、汇总持久发布与成员等待器的修复已获各自限定验收，但不能用模拟检查或文件存在代替真实重建。4B 两种子的工程训练均已完成 3,116 步，DEV 推理/比较与后续 9B 链仍按既有依赖推进。

**Base/QO/PT 各自恢复。** 三条路线均具备有限独立保存张量复核及后续完整消费者通过记录，使用自身 step3000、20 步、三 replicas、10+10 恢复和破坏对照。各自六份最终 checkpoint、每份 372 LoRA tensors、120 条保存 loss 被重算；不是独立重放历史 NPU 训练。

- Base：三 replicas 权重相对 L2 均为 0、逐元素一致；loss 差为 7.450580596923829e-10、7.450580596923829e-10、0，恢复为 0。每份 10,822,656 元素；旧 step2200 因 checkpoint 清理而失败、旧缺 Torch 审查仍原样保留。
- QO：三 replicas loss 距离 5.960464477539063e-9、2.9802322387695314e-9、2.9802322387695314e-9；恢复 5.960464477539063e-9，四项权重距离均为 0。no-update 的 loss/权重距离 0.005976388417184353/0.0001083780642439297，zero-moments 为 0.00525704026222229/0.000664219872585305，均超过原门槛 2.489406967163086e-7/1e-7；源 744 个 moments 非零、破坏输入 744 个为零。
- PT：三 replicas 与恢复的 loss/权重距离均为 0、逐张量一致；破坏对照超过原门槛 2.4e-7/1e-7。不得以 Base/full 证据替代 QO/PT 自身身份，也不把保存产物重算写成整体正式科学资格。

**Prefix 与 scorer 恢复。** Prefix 的 12 条固定 DEV、24 案例、2,808 个分数独立重算一致；最大偏差 2.8610e−5 nats，小于 1e−3，远离平局的 argmax 无不一致。单芯片 full/original/warm rightpad 1.5964 questions/s、fast 8.3956 questions/s，reserved 4.9199/9.5684 GiB；执行顺序固定且峰值累计，不能推断普遍提速或内存节省。chunk=2 恢复覆盖 8 条 DEV、324 分数，复用 2 条补算 6 条，max_abs_nats=0，7,054 字节已提交前缀不变。chunk=32 覆盖 64 条、2,592 分数，复用/补算各 32 条，最终文件各 122,423 字节逐字节一致、113,231 字节前缀不变、最大偏差 0 nats；三个阶段退出码 0/137/0。合同一致性已限定通过，但实际 Docker 观测依赖 root，缺独立现场观测；只覆盖提交/fsync 后 SIGKILL，不覆盖任意写入中断、掉电或整体正式准入。旧 CHANGES_REQUIRED 不改写。

**参考指标接入。** Brier、ECE10、NLL 补充规范与口径说明已准备，算术和来源发布修复获限定验收，尚未部署成实际候选 TEST 结果。T=1、逐问题求和 Brier、固定边界 ECE10、原始分数 logsumexp NLL 不变。R3 的原始分数 argmax 与参考脚本的概率 argmax 在舍入近平局时可异，ECE 正确性口径随之不同，不能宣称无条件公式一致。补充结果单独保存 TEST-REFERENCE-METRICS.json；历史参考脚本及读数保持不变。

## 历史效率测量与 K2 诊断（保留证据边界）

**fastref v4 是工程速度观察。** 两臂各 85 步，排除前 5 步、测量 80 步，每臂 800 基础问题、216,304 tokens；ref/fast_ref 分别 194.0051/76.5861 秒，均超过 60 秒。各用 1 芯片、1 进程，每芯片 4.1236/10.4458 questions/s、1114.9398/2824.3251 tokens/s，吞吐比 2.5331636856×（原显示 2.5332×）；reserved 是第 80 步累计峰值 23.4883/18.0859 GiB。只计同步训练步，不含加载/存档；数值契约 dropout=0/overhead=4000，而吞吐 dropout=.05/overhead=2000。有限独立吞吐重算没有独立重算数值梯度或训练轨迹，不能作为模型质量、正式实现采用或 TEST 收益。旧 45 步版本未达到合格窗口，仍为失败。

**K2 benchmark 没有合格提速。** 原协议保持三对 warmup、十对测量、每臂至少 60 秒、loss/全部梯度 exact 相等，至少 1.05× 才保留速度候选；只延后 loss 标量传输，不跨问题改变 forward/backward/dropout 顺序，也不执行 optimizer。v5/v6 的 reference 重复性失败，candidate 与计时配对未执行。v6 记录 372 项梯度键/形状一致，但 5,634,089 个元素不同、最大绝对差 0.016635894775390625；loss/统计量及 RNG 指纹一致不足以证明算子确定性。

逐问题追踪中，第二题（索引 1）是首个观测梯度差异边界：3,301,485 元素、最大差 0.00634765625，不是已确定的首个差异算子。修复覆盖后的边界摘要显示 148 个参数 incoming/累加后梯度不同，最大差 0.006561279296875；q5 七组 index_add 中两组 sums 不同、最大差 9.5367431640625e-7。独立解释接受 q1 差异早于叶累加，但未保存原始张量以独立复算误差，q5 不能解释 q1。

后续完整 q1 探针的 50 项跨重复比较中 47 项一致，差异为所选分支 B cotangent、incoming B gradient 与累加后 B gradient；44 项 forward/recompute 比较中 40 项范围可比且全部一致。它不能归因为 dropout、checkpoint、矩阵乘法或累加方式。早期覆盖不全及运行期改写冻结文件的失败保持失败。保留张量 v4 已交付修复，但该版本的独立准备审查尚未完成、未激活，恰好 50 份 payload、总载荷上限 128 MiB；仍需 Instruct 自然完成见证、真实来源/容器链及独立准入。CPU float64 数学复算不等价于 NPU 舍入/归约。这些历史证据没有建立根因解决、生产采用或 K2 有效提速结论；本轮未对该诊断分支重新准入。

历史逐候选 K2 为 0.241/0.232 基础问题/s/chip（各 1 芯片），当时 14.5/14.4 GiB 是 HBM 使用量而非 reserved；不同候选展开不能直接比较 token/s。正式 K1 在 12:22:37 UTC 快照中的累计窗口每芯片 882.1123645694645 tokens/s、3.28476911006326 questions/s（1 芯片、2131 测量步、排除 5 warmup），reserved 未知，排除启动/checkpoint 开销。速度变化仍须满足登记 loss/gradient 数值条件，不能替代质量证据。

参考 E39 已接受重审覆盖七次保存运行、8,462 记录、11,495 问题、28 个旧 Kev 面板，最大矩阵差 1.11e−16；恢复此结论不补造原 absent_legacy_inline_audit 终态绑定。参考源路径修复不改变数值。上面的 Wiki 摘要表逐字保留；其显示舍入与 baseline 个别末位不同也未被静默统一，精确数值和协议以固定 JSON 及 baseline 为准。


## 阅读与归档

参考测试数值以 [REFERENCE-BASELINE-LATEST](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) 及其固定 JSON 为准；[Dataset Coverage](Dataset-Coverage) 维护扩展准入。旧版本可从 Wiki Git 历史查询；过程凭证留本地/CephFS。
