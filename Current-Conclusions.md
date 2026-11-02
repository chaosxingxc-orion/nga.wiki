# Current Jev experiment conclusions

> 2026-11-02 01:51 UTC 恢复确认：K2 seed3 DEV 后继已生成新容器启动收据（ID `3b90d466762deb8dedd0e53a7ea00a1cc06f8c72bc8780ff9aa3565fd90465ae`），supervisor 命令核验存活，容器心跳 running。chip7 已恢复任务接续；下方“尚待容器确认”由此更新替代。仍无新完成指标或科学验收。

> 2026-11-02 01:51 UTC 排程修复与归因：K2 seed3 训练于 01:38 UTC 正常 exit0 并释放 chip7，DEV 后继因 `unbound code dependency` 拒绝启动。根因是本轮主会话兼容检查导入 frozen Python 时生成了未登记 `.pyc`，不是模型失败。缓存已原样归档、源码未改；原执行 verifier 再次通过。确认旧 supervisor 不存活、容器不存在且没有 claim 后，同一未启动 attempt1 已重新启动 supervisor（PID 2066000），尚待容器启动确认。后续 frozen-source 检查使用禁写 bytecode 模式。另 9B K0 的有界诊断发现权重已加载、评分进程活跃，单次 chip0 AICore 91%；32 问题一批完成前不发评分心跳，当前证据不足以区分首批耗时与编译，保持运行并按十分钟窗口复查，不宣称已完成有效样本或持续满载。

> 2026-11-02 01:47 UTC CPU 自动接续已部署：v15 seed2/seed3 报告队列经过独立 Codex 工程审查及 CephFS 迁移复核，均为 PASS_WITH_SCOPE。精确队列 SHA `7337707e838f1206e4cf129fc1d10f6343933730e765cdff19cf64a8ff1b78fe`，服务 PID 3547183 实际存活，两个 job 当前 waiting_inference；600 秒轮巡，满足完整评分/退出/释放/supervisor/保留容器门槛后顺序重建 DEV/calibration/Track T selection-half 报告。该审查不是 Astra 科学验收。K0 使用当前 selection consumer 从保存读出重新重建已 exit0，与原报告逐字节相同（SHA `530fb970bb633ee4a4c74efd944ba20a2dc59ef0dcf5245f6b286cc66c2acac7`）；24 个代码文件一致，3 个差异文件的合成边界回归通过。比较 CPU 环境补齐 NumPy 2.2.6，6 项配对比较测试通过；比较命令已准备但尚未执行。没有新增候选 TEST 指标或正式收益结论。

> 2026-11-02 01:38 UTC 工程里程碑：原来空闲的 chip0/chip3 已分别启动 Qwen3.5-9B-Base K0 DEV 与 K1 seed2 训练，实际 Docker 状态均为 running，claim/启动收据已核对。seed2 的独立训练后 DEV 等待器已运行；旧 K0 和训练启动等待器已核验身份后退役，seed3 训练及其评估队列继续运行。迁移保留原模型、数据、代码字节和科学协议，只改变运行位置与资源绑定；尚无新指标或持续满载结论。另修复了 v15 CPU 准备引用旧 producer closure 的错误：实际挂载为 `selection_cpu_closure_20261031_v2`；新 verifier 对 declared closure 与实际只读 code mounts 交叉检查，31 项测试通过，主仓库 `d3deb1f`。v15 CPU 队列仍未部署，独立审查无产物；K0/v15 有三份代码文件差异，需要明确兼容范围后再比较。所有 TEST 与科学发布门槛仍保持。

> 2026-11-02 9B 工程排程更新：K0 已通过 guarded claim 在 chip0 启动，保留容器 `nga-r3-eng-eval-k0-9b-chip0-20261102-a1` 的实际状态为 running，启动收据绑定容器 ID `02bfb02930ea4f3fd27bcb3750dbdb78993b0f7d92c10eaad21fb228ce809b58`。同时预登记 9B K1 seed2 的 chip3 迁移：目的为完成同模型第二个训练种子，假设与原工程训练计划一致，DEV 结果可能无提升；训练代码、模型、数据、seed2、两轮与 3116 步保持不变，仅路径/芯片/容器身份改变。原计划字节依赖已核对，执行 verifier 进行中；训练结束后由独立新队列接续 DEV/calibration/Track T。新目录 `r3_runs/engineering_k1_9b_seed2_chip3_20261102_v1`，不读 TEST、不授予科学验收。启动前退役旧训练 successor，已运行的 seed3 及其 DEV 队列保持运行。

> 2026-11-02 9B K0 工程 DEV 预登记：为解除 chip4 排程阻塞，将尚未执行的 Qwen3.5-9B-Base K0 迁移到 chip0 与新输出目录 `r3_runs/k0_9b_chip0_20261102_v1`。目的为补齐同骨干未训练控制组；预期得到可比较的 DEV/calibration/Track T 读出，不预判收益。模型、数据、frozen scorer、fp32/rightpad/no-HF32/token budget 16384 保持原协议；只改变输出位置、容器和芯片绑定。启动前核验并停止旧 K0 等待器以防重复。此项属于已授权工程执行，不代表独立 Astra 验收，不读 TEST，scientific acceptance=false。当前为已绑定待启动，完成后仍需 CPU 重建和独立科学审查。

> 2026-11-02 01:29 UTC CPU 接续修复：新 Track KT 报告队列可启用完整终态门槛，核对 plan/execution hash、EXIT/RELEASE、评分完成标记、SUPERVISOR_DONE 及保留 Docker 容器身份/命令/退出状态。SSH 超时保持观察不确定，不触发重启；评分错误与零退出码冲突、OOM、容器被替换均阻止报告。默认 CPU 轮巡为 600 秒。30 项测试通过，v15 双 seed 准备配置通过 verifier；修复已推送主仓库 `021a1bc`。准备尚未部署：独立 producer/consumer 审查没有交付产物，同骨干 K0 比较尚未绑定。本次工程修复不产生新的 DEV/TEST 指标，也不授予科学验收。

> 2026-11-02 01:22 UTC 工程接续更新：v15 seed2/seed3 的 DEV 容器在本轮实际 Docker 检查中均为 running，尚无完成标记。逐 seed watchdog 已启动并验证两条独立运行身份，周期为 600 秒，替代会把子任务合并的专用父目录监控；评分终态仍不等于退出、资源释放和容器闭合。双 seed CPU 报告队列准备已通过配置 verifier，但完整终态门槛与独立来源审查尚未闭合，未部署。此次请求的 Astra 子智能体只返回规范确认，没有提供审查产物，因此不算完成独立审查，TEST 和科学发布资格仍未通过。此前事前审查缺失不能由事后审查回填。

> 2026-11-02 数据集覆盖更新：实际评测范围仍不足以支撑广泛业务能力结论。D1 的 38 个模型×数据集单元（36 有结果、2 blocked/null）不等于 38 个独立数据集。最近 v9 扩展来源审计为 12 个 needs_review、0 个 ready_for_inference；旧扩展文稿中的估计总数不作为当前覆盖计数。具体缺口、任务优先级和逐面板接入顺序以 [Dataset Coverage](Dataset-Coverage) 为当前入口。以下带时间的运行快照不是实时状态。

> 2026-11-01 七成员工程报告更新：独立 CPU 重建完成，七个成员的报告与来源绑定一致，campaign、evidence、source-snapshots 三份输出逐字节一致；主会话复核审查中的 26 个显式文件引用，无哈希差异。范围仅限工程 DEV/calibration 和 Track T 选择半区，未选择候选、未授予正式资格、未产生 TEST 收益。冻结指标实现被复用，并非第二套独立数学实现。Open-Jev 合成 ordinal 的零 floor accuracy 与非零 argmax accuracy、高 C 分支率并存；小样本单元和极值警示保留。
>
> 同期工程状态：QO v8 直接接续实现已交付，CPU fixture 通过，但生产数值准入和独立执行审查仍未完成。K2 v4 准备审查的一份 precision-probes 引用在报告内存在旧新哈希不一致，暂不接受为当前完整固定证据；已取得原历史容器 exit=0 的现场完整观察，实际链独立审查进行中，尚未签发见证或启动诊断。下文旧快照中的“七成员复审待做”由此更新替代，其余旧运行计数仍是带时间的快照。


> 2026-11-01 范围复查更新：用户提出数据集覆盖偏少。现有 38 单元仍是已报告的历史基线；未来扩展正在复查，尚无新增实验或指标。当前正式训练主要使用 decision-v7，两个主要 DEV 套件不足以证明广泛能力。本地另有 BEV、Typed Decisions、Open-Jev v1.1、DecisionPivot、DecisionRobust 等候选，按训练、开发与独立测试分别接入。见 [具体扩展建议](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/10-dataset-coverage-expansion-2026-11-01.md)。 执行顺序已补充：先核查来源与划分，扩展既定模型×公开任务的可比测试矩阵并汇报原生指标，再讨论下一代训练混合；数据准备与现有 NPU 任务并行。新增任务尚未接入或启动。

本页是任务的最新结论报告，替代旧进度报告作为当前状态入口；旧版本保留备查。运行状态采用 **2026-11-01 13:54:55 UTC** 的共享快照，工程交付采用下列已保存报告；不是实时监控。这里不提供一个混合所有阶段的“总完成百分比”，因为训练步数、推理读出、审查和最终测试的工作量不可直接相加。

**当前已经有参考 TEST 基线和明确的工程 DEV 收益；正式 0.8B K1 的第一个种子已经训练完成、验收通过并开始 DEV 评估，但正式候选在同一 TEST 上的收益仍未证明。** 因而现在应继续完成评估、控制组和资格验证，尚不能发布“我们的正式训练方案已经超过基线”的最终结论。

**当前不需要你作新的必要决策。** 你已确定的参考范围、无算力预算上限、暂不做真实业务、持续 NPU 满载、CPU 分析异步、十分钟巡检及三名子智能体上限继续有效。下面明确哪些是执行方应解决的问题，哪些未来才需要你决定。

## 目标与术语

当前目标是在 175 服务器上，使用已有镜像和本地数据，形成 Qwen3.5 系列小于 10B 的可复现训练与优化方案，按参考工作的任务和统计口径汇报基线，并在同一测试集上验证训练收益。推理实验属于实验主体；公开参考 TEST 已先行汇报，候选训练的 DEV 选择必须在最终 TEST 前完成。业务缺口数据和 RL 仍是后续路线，生产业务接入不在本阶段。

历史研究提案中的 27B/35B 模型及业务作者验证属于长期愿景，不是本轮小于 10B 任务的验收范围；旧提案中的 to do/blocked 标签也不能替代本报告的当前证据。参考矩阵是已约定的 38 个单元，基础部分为 30 个单元、58 个协议面板，增量补充 JEVal 与 OOD；不同温度或 mask 不算新增模型×数据集单元，36/38 不是所有模型和任务的穷尽笛卡尔积。

| 术语 | 本报告中的意思 | 阅读时的边界 |
| --- | --- | --- |
| K0 | 同一骨干的未做本轮训练基线 | Base K0 与 Instruct K0 分开，不互相替代 |
| K1 | 当前主要 SFT/LoRA 训练路线 | 工程试验与新正式训练使用不同产物和资格证据 |
| K2 | 与 K1 对比的另一训练实现；存在共享与逐候选分支 | 共享 K2 的负结论不等于逐候选 K2 已被验证 |
| QO | question-only 对照路线 | 用来检验提升是否依赖 input；训练对照与测试时删去 input 的对照分别核算 |
| PT | 以 Instruct 模型为基础的训练对照路线 | 需要自身模型、恢复和来源证据 |
| DEV / calibration | 开发集选择与校准 | 可用于选择；不能称作最终 TEST 收益 |
| TEST | 最终冻结测试人口 | 选择锁定后按既定门槛评价，不用测试结果反向挑选方案 |
| 读出条数 | 已保存的推理记录数量，包括变体与控制项 | 不是准确率，也不是剩余时间的线性比例 |
| 准入 / 独立验收 | 核对精确计划、来源、数值及运行证据是否满足原合同 | 源码测试通过、产物存在或进程退出都不能单独代替整项验收 |

## 当前任务进度

| 工作线 | 已完成或当前运行状态 | 尚未完成的关键事项 |
| --- | --- | --- |
| 参考模型 TEST/OOD 基线 | 固定 38 个模型×数据集单元中 36 个有结果；口径、温度和分母分别列出 | Open-Jev-2B/9B × JEVal 两格 blocked/null；不补零、不扩展范围 |
| 0.8B、2B 工程训练比较 | 已有独立复核范围内的 DEV 收益，完整读数见后文 | 不能替代新正式候选的资格与 TEST 结果 |
| 正式 0.8B K1 seed2 | 3116/3116 步训练完成，exit=0；产物验收通过；芯片 1 正在 DEV/calibration/Track T 推理 | 当前 1,264/148,542 条读出；完成后还需报告重建、控制组与资格核查 |
| 正式 0.8B K1 seed3 | 已有准备，尚未启动 | 等芯片 4 完整 4B→9B 训练/评估→9B K0 链释放，并完成自身启动准入 |
| 逐候选 K2 | 两个种子仍在训练，分别 2,283/3,116、2,140/3,116 步 | 训练后 DEV、恢复消费者和正式资格仍待完成；不存在已采用的提速结论 |
| 4B 工程路线 | 两种子训练均完成 3,116 步；DEV 读出分别 58,354/148,542、41,164/148,542 | 推理、CPU 报告、比较及 4B K0 后继任务仍待完成 |
| 9B 工程路线 | 队列已安排，训练等待前驱释放，评估等待训练 | 当前不能说 9B 已开始训练；模型规模验证仍未完成 |
| QO、PT、Instruct 工程对照 | 已完成所需当前读出；Instruct 报告与预检成功结束；PT 两种子 CPU 报告完成 | 正式 QO/PT 计划的完整准入与部署仍未完成 |
| 七成员工程汇总 | K1 两种子、Base K0、Instruct K0、QO seed2、PT 两种子的汇总已 exit=0；终态与绑定输出哈希已核对 | 完整实际来源和数值独立验收待做；未选定候选 |
| 正式 2B/4B/9B 与最终 TEST | 未完成 | 完成各自协议、控制、选择和 FINAL，随后按相同 TEST 发布结论 |

正式 seed2 于 **13:11:17 UTC** 完成训练。该次单芯片训练吞吐约 884.03 tokens/s，峰值预留显存 6.709 GiB；吞吐不含启动/checkpoint 开销。训练后六项独立核查通过，主会话核对 228 项证据与 14 份采集文件；372 个 F32 张量、10,822,656 个参数完成结构和有限值检查。首轮采集因资源释放标签不一致失败，修复后新版本采集通过，旧失败保留。DEV 的精确执行审查与 86 项文件哈希核验随后完成，现场确认容器、镜像和芯片归属，日志、心跳、终止标记及恢复命令均持久保存。

### NPU 满载与实验效率

快照中有 **两路训练、五路推理**，没有新增失败或停滞；芯片 3 仍空闲。正式 seed2 从训练结束到 DEV 启动也出现了交接空档。因此，“持续 NPU 满载”目前没有达成。看门狗对芯片 0/1 最近一轮分别记录 91.5%/90.2% 的平均 AICore 读数，但历史窗口不足，不能把局部采样或容器驻留数当成全机持续利用率。

**2026-11-01 更正保留：**历史摘要 `low chips 7` 的 `7` 是芯片编号 7，不是“7/8 芯片偏低”。原始快照与全部指标不变。

关键瓶颈是后继任务在前驱完成时尚未具备可采用的精确执行配置，以及 CPU 准入与资源释放之间的衔接不完整。下一步应提前准备后继计划、在 NPU 实验运行时并行完成 CPU 验证，完成事件到来后只处理必要的交接。不能为了占满设备而运行无法纳入最终证据的重复实验，也不能把仍在运行的任务重启来掩盖空档。

模型参与的常规监控保持 **600 秒**共享间隔；脚本队列独立持续执行。只有明确完成、失败、停滞或资源空闲事件才做相关任务的定向核查。结果分析、基线锁定和报告发布不阻塞已具备准入条件的 NPU 工作。没有可靠的端到端时长证据时，不根据读出比例编造完工时间。

### 当前工程瓶颈与修复状态

| 项目 | 当前证据支持的结论 | 下一步与影响 |
| --- | --- | --- |
| QO 自动接续 | v7 的两处原衔接修复获限定独立通过；仍有生产者/消费者解释器身份混用与反复全量哈希的问题 | 新 v8 直接接续方案已获主会话设计决定；实现与实际部署未完成，不能宣称已自动接上 QO |
| PT 采集与运行环境 | v7 已交付：11 项清单存储检查、9 项真实子进程遍历检查、5 项生命周期场景通过；候选环境约 322 MB、7,803 文件 | 交付等待独立复审；完整历史运行环境、消费者依赖及生产授权仍缺失。已完成的旧进程不能被追溯补造认证 |
| 正式资格检查器 | v3 三处修复已交付，47 项检查通过；针对实际训练/种子/权重来源加强绑定 | 独立复审未完成；现有 R0 与新消费者有五个共享模块不同，需要针对性兼容判定，尚未决定是否必须重跑 |
| K2 效率诊断 | 前轮未建立合格提速；保留张量 v4 修复已交付 | 该版本独立准备审查、精确历史前驱完成见证与实际准入仍待完成；满足条件后才使用空闲芯片 3 |
| 完整重复训练底噪 | 已登记同芯片/异芯片完整重复的当前代证据尚未证明 | 需先明确物理芯片映射与时序；20 步恢复实验不能替代完整重复，不新增科学门槛 |

QO 新接续的执行逻辑是：**CPU 完整数值准入成功**与**当前 DEV 真正成功完成且资源可用**分别成立后才启动。两者可以并行推进。如果 CPU 晚于 DEV，当前 DEV 正常释放资源，不占着空闲 NPU 等待；不修改或重跑当前评估，也不声称“必定在释放前完成准入”。完整源码/模型/运行时核查仍须保留；如果不能证明轻量检查安全，就在申请芯片之前执行并测量全量检查。

子任务按最多三名并行执行，主会话保留调度、验收与发布。此前部分子任务 follow-up 只返回旧交付，没有执行新任务；这不是新进展，本报告不把它算作 v8 实现或 K2 新审查完成。主会话已重新明确分派，后续以新文件、测试和终态验收为准。

## 需要你决策的内容

**现在没有阻塞下一步工作的新增用户决策。** 以下安排已有授权或属于工程执行责任，不应让你反复确认。

| 事项 | 当前执行决定 | 何时才需要你决策 |
| --- | --- | --- |
| 参考模型/数据集范围 | 固定 38 个单元，不再扩展；两格 blocked/null 如实保留 | 你主动扩大研究范围，或现范围无法承载目标且提出具体替代方案时 |
| 算力与调度 | 暂无预算上限；以持续有效实验与 CPU/NPU 异步为原则 | 需要新的外部资源、预算约束或改变既有实验优先级时 |
| 业务阶段 | 先证明公开任务下 Jev 训练收益；暂不接真实业务 | 开始业务缺口数据集或生产验证前，需要明确业务目标与验收定义时 |
| 指标、阈值与 TEST | 保持已预注册协议；统计口径不同的结果单列 | 真正需要改问题定义、数据切分或指标时，提供具体前瞻修订，不事后迁就结果 |
| 子智能体与监控 | 最多三个子任务；主会话只收摘要；常规十分钟检查 | 你希望更改并发上限或沟通方式时 |
| 报告与档案 | 每个有意义里程碑更新最新报告和 GitHub Wiki；过程本地归档 | 你希望改变协作发布位置或保留策略时 |

R0 共享源码兼容性、完整重复实验的当前芯片映射、后继脚本缺陷等，先由执行方基于原协议解决并独立核验。只有确认需要改变已授权范围或科学定义，才会提交具体、可审阅的决策题；不把技术排障本身转成你的审批负担。

## 科学结论与不变判定

**完整重复训练的证据缺口。** 已登记的 seed2 异芯片完整重复训练和同芯片顺序重复训练，在本次核对的当前代证据中尚未得到证明；step3000 起始的 20 步恢复检查不能替代完整训练后的 DEV 准确率/翻转率底噪。两次重复均不进入候选的种子均值，也不参与打破平局。异芯片底噪用于已明确登记的替换比较，同芯片结果只报告，即便数值更大也不改作门槛。当前 seed2 位于芯片 1，历史分配为原始/同芯片/异芯片 2/2/3；启动重复训练前须明确本代物理芯片映射及预登记时序。此缺口不撤销现有训练许可，不新增 K1 对 K0 的正 CI 或 TEST 门槛；底噪宽泛条款对 K0 防回退的适用性仍需在资格审查中明确。R0 配置重评分仍是采用时的既有依赖，不能以 Base K0 预检替代。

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

详见[当前中文进度报告](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/09-status-decisions-next-plan-2026-11-01.md)。以下结论保留各自验收边界：

**正式训练准备与启动。** Base K0 六项预检、各自恢复证据、精确 K1 计划的完整 CPU 验证及 train-only 独立审查已完成；当前正式 K1 seed2 已完成 3116 步并通过训练后验收。登记仍是 Qwen3.5-0.8B-Base，seeds2/3，参考 kernel，2 epochs / 3116 steps，10 基础问题/step，micro_tokens=12000，max_len=4096，LoRA r16/alpha32/dropout0.05，AdamW weight decay0.01，OneCycle max_lr1e-4。使用新正式输出，不复用工程 adapter/checkpoint；训练启动没有授予 postrun、DEV 或 TEST 准入。

**开发报告来源与汇总。** 早先七份已完成 DEV 报告的源码重建一致；后续 K1 seeds2/3、Base K0、QO 四成员的完整来源重建（含 Track T）获限定验收，PT seed2 也单独获来源重建验收。这些不是新的完整七成员 campaign 验收。最新七成员队列全部完成来源重建与汇总交付，终态 exit=0；完整实际产物的独立复审仍待进行，没有候选选择。来源读取边界、CPU 控制器、汇总持久发布与成员等待器的修复已获各自限定验收，但不能用模拟检查或文件存在代替真实重建。4B 两种子的工程训练均已完成 3,116 步，DEV 推理/比较与后续 9B 链仍按既有依赖推进。

**Base/QO/PT 各自恢复。** 三条路线均具备有限独立保存张量复核及后续完整消费者通过记录，使用自身 step3000、20 步、三 replicas、10+10 恢复和破坏对照。各自六份最终 checkpoint、每份 372 LoRA tensors、120 条保存 loss 被重算；不是独立重放历史 NPU 训练。

- Base：三 replicas 权重相对 L2 均为 0、逐元素一致；loss 差为 7.450580596923829e-10、7.450580596923829e-10、0，恢复为 0。每份 10,822,656 元素；旧 step2200 因 checkpoint 清理而失败、旧缺 Torch 审查仍原样保留。
- QO：三 replicas loss 距离 5.960464477539063e-9、2.9802322387695314e-9、2.9802322387695314e-9；恢复 5.960464477539063e-9，四项权重距离均为 0。no-update 的 loss/权重距离 0.005976388417184353/0.0001083780642439297，zero-moments 为 0.00525704026222229/0.000664219872585305，均超过原门槛 2.489406967163086e-7/1e-7；源 744 个 moments 非零、破坏输入 744 个为零。
- PT：三 replicas 与恢复的 loss/权重距离均为 0、逐张量一致；破坏对照超过原门槛 2.4e-7/1e-7。不得以 Base/full 证据替代 QO/PT 自身身份，也不把保存产物重算写成整体正式科学资格。

**Prefix 与 scorer 恢复。** Prefix 的 12 条固定 DEV、24 案例、2,808 个分数独立重算一致；最大偏差 2.8610e−5 nats，小于 1e−3，远离平局的 argmax 无不一致。单芯片 full/original/warm rightpad 1.5964 questions/s、fast 8.3956 questions/s，reserved 4.9199/9.5684 GiB；执行顺序固定且峰值累计，不能推断普遍提速或内存节省。chunk=2 恢复覆盖 8 条 DEV、324 分数，复用 2 条补算 6 条，max_abs_nats=0，7,054 字节已提交前缀不变。chunk=32 覆盖 64 条、2,592 分数，复用/补算各 32 条，最终文件各 122,423 字节逐字节一致、113,231 字节前缀不变、最大偏差 0 nats；三个阶段退出码 0/137/0。合同一致性已限定通过，但实际 Docker 观测依赖 root，缺独立现场观测；只覆盖提交/fsync 后 SIGKILL，不覆盖任意写入中断、掉电或整体正式准入。旧 CHANGES_REQUIRED 不改写。

**参考指标接入。** Brier、ECE10、NLL 补充规范与口径说明已准备，算术和来源发布修复获限定验收，尚未部署成实际候选 TEST 结果。T=1、逐问题求和 Brier、固定边界 ECE10、原始分数 logsumexp NLL 不变。R3 的原始分数 argmax 与参考脚本的概率 argmax 在舍入近平局时可异，ECE 正确性口径随之不同，不能宣称无条件公式一致。补充结果单独保存 TEST-REFERENCE-METRICS.json；历史参考脚本及读数保持不变。

## 效率测量与 K2 诊断

**fastref v4 是工程速度观察。** 两臂各 85 步，排除前 5 步、测量 80 步，每臂 800 基础问题、216,304 tokens；ref/fast_ref 分别 194.0051/76.5861 秒，均超过 60 秒。各用 1 芯片、1 进程，每芯片 4.1236/10.4458 questions/s、1114.9398/2824.3251 tokens/s，吞吐比 2.5331636856×（原显示 2.5332×）；reserved 是第 80 步累计峰值 23.4883/18.0859 GiB。只计同步训练步，不含加载/存档；数值契约 dropout=0/overhead=4000，而吞吐 dropout=.05/overhead=2000。有限独立吞吐重算没有独立重算数值梯度或训练轨迹，不能作为模型质量、正式实现采用或 TEST 收益。旧 45 步版本未达到合格窗口，仍为失败。

**K2 benchmark 没有合格提速。** 原协议保持三对 warmup、十对测量、每臂至少 60 秒、loss/全部梯度 exact 相等，至少 1.05× 才保留速度候选；只延后 loss 标量传输，不跨问题改变 forward/backward/dropout 顺序，也不执行 optimizer。v5/v6 的 reference 重复性失败，candidate 与计时配对未执行。v6 记录 372 项梯度键/形状一致，但 5,634,089 个元素不同、最大绝对差 0.016635894775390625；loss/统计量及 RNG 指纹一致不足以证明算子确定性。

逐问题追踪中，第二题（索引 1）是首个观测梯度差异边界：3,301,485 元素、最大差 0.00634765625，不是已确定的首个差异算子。修复覆盖后的边界摘要显示 148 个参数 incoming/累加后梯度不同，最大差 0.006561279296875；q5 七组 index_add 中两组 sums 不同、最大差 9.5367431640625e-7。独立解释接受 q1 差异早于叶累加，但未保存原始张量以独立复算误差，q5 不能解释 q1。

后续完整 q1 探针的 50 项跨重复比较中 47 项一致，差异为所选分支 B cotangent、incoming B gradient 与累加后 B gradient；44 项 forward/recompute 比较中 40 项范围可比且全部一致。它不能归因为 dropout、checkpoint、矩阵乘法或累加方式。早期覆盖不全及运行期改写冻结文件的失败保持失败。保留张量 v4 已交付修复，但该版本的独立准备审查尚未完成、未激活，恰好 50 份 payload、总载荷上限 128 MiB；仍需 Instruct 自然完成见证、真实来源/容器链及独立准入。CPU float64 数学复算不等价于 NPU 舍入/归约。当前没有根因解决、生产采用或 K2 有效提速结论。

历史逐候选 K2 为 0.241/0.232 基础问题/s/chip（各 1 芯片），当时 14.5/14.4 GiB 是 HBM 使用量而非 reserved；不同候选展开不能直接比较 token/s。正式 K1 在 12:22:37 UTC 快照中的累计窗口每芯片 882.1123645694645 tokens/s、3.28476911006326 questions/s（1 芯片、2131 测量步、排除 5 warmup），reserved 未知，排除启动/checkpoint 开销。速度变化仍须满足登记 loss/gradient 数值条件，不能替代质量证据。

参考 E39 已接受重审覆盖七次保存运行、8,462 记录、11,495 问题、28 个旧 Kev 面板，最大矩阵差 1.11e−16；恢复此结论不补造原 absent_legacy_inline_audit 终态绑定。参考源路径修复不改变数值。上面的 Wiki 摘要表逐字保留；其显示舍入与 baseline 个别末位不同也未被静默统一，精确数值和协议以固定 JSON 及 baseline 为准。

## 下一阶段任务计划与里程碑

计划按依赖推进，CPU 工作与 NPU 队列并行。优先目标是让正在运行的实验自然完成，并把已完成产物尽快转成可采用的结论；单项工程修复不得无边界扩大审查范围。

| 阶段 | NPU 工作 | 并行 CPU 工作 | 本阶段交付与完成判据 |
| --- | --- | --- | --- |
| M1：完成当前评估并审查已有汇总 | 正式 seed2 DEV、4B DEV、逐候选 K2、PT-R0 持续运行 | 独立审查七成员实际汇总；复审资格检查器 v3 与 PT v7；核对 R0 五模块差异 | 每项有真实成功终态、精确来源与数量核对、独立审查结论；失败或限制保留，不直接选赢家 |
| M2：补齐后继自动接续 | 当前 DEV 完成后按已准入队列接续；芯片 3 仅运行具备证据的待办实验 | 实现、独立复审 QO v8；完成具体计划与完整 CPU 数值准入；K2 v4 审查及前驱核对 | 实际子进程链可运行，异步前后序均有验证；不重跑当前 DEV、不预留空闲 NPU；启动后核对容器和芯片 |
| M3：完成正式种子、控制与规模验证 | 完整 4B/9B 链推进；正式 seed3 在登记前驱释放后启动；按各自计划推进 QO/PT 和正式较大尺寸 | 预先完成下一任务精确准入，按登记补齐恢复、控制、重复训练底噪与 R0 证据 | 每个候选的成员、种子、数据人口、训练/评估产物和自身控制齐备；不借用其他路线的资格 |
| M4：锁定候选与 FINAL | 执行必要且已预注册的补充实验 | 原有 K-floor/K-align/K0 guard、控制组、成对判定及资格条款审查，输出锁定清单 | 所有适用原门槛与来源证据可独立重算；选择仅用允许的 DEV/selection 数据，未通过则保留负结论 |
| M5：同 TEST 验证与发布 | 对锁定候选和对应基线评估相同 clean TEST 1200/656 问题 | 独立复核准确率、成对 90% CI、校准及参考口径差异，更新最新基线和 Wiki | 至少一套提升 ≥+1 pp、两套均 ≥−1 pp，并报告配对 90% CI；未达到则明确未建立收益，不调整门槛 |
| 后续：业务缺口与 RL | 仅在前序基座和定义准备完成后执行 | 冻结业务任务、held-out 规则、判别对和成本定义；先建立直接驱动及开源学习方法对照 | 形成业务目标下可复现基线后再比较 RL；奖励提高不能直接当业务收益 |

M1 的 CPU 审查与 M2 的工程实现可以同时推进；M3 的不同模型队列按各自前驱接续，无须等待一份总报告。M4、M5 则有明确的科学先后关系：**完整证据与资格 → DEV 选择锁定 → FINAL → 相同 TEST → 独立核验与发布**。QO/PT、重复训练和较大尺寸任务不能因为 0.8B 单个 seed 已完成就视为全部满足。

每个里程碑完成后更新本页和实际 GitHub Wiki。最新报告累积保留以前有效结论和不变读数，旧过程文档转本地 archive 供查询；现有归档机制按三天保留周期处理其已配置范围，不移动运行时依赖或冻结证据。持续满载、实验效率和结果可信度均需可观测证据，不以更多巡检或更多过程文稿代替。

## Evidence and archive

- 本次状态整理的旧页面归档：`.local/archive/2026-11-01/status-report-before-1400/`；输入与逐项核验：`.local/preparations/status-report-root-20261101-1400/INPUTS.json`、`.local/preparations/status-report-20261101-1400/EVIDENCE.json`。过程证据只在本地维护；后列较早索引对应各自历史阶段。
- [Latest baseline](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md), [increment](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-INCREMENT-2026-10-31.json), [E39 accepted re-audit](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-DATED-REAUDIT-LATEST.json), [source locations](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-SOURCE-LOCATIONS.json).
- [Metric supplement](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/R3-REFERENCE-METRICS-SUPPLEMENT-2026-11-01.md) and [convention differences](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/R3-REFERENCE-METRICS-CONVENTIONS.md) remain prospective candidate-output definitions, not published candidate TEST results.
- Pre-publication pages are archived byte-for-byte at `.local/archive/2026-11-01/conclusions-consolidation-1221/`. Exact input bytes, hashes, review/root-decision identities, historical measurements and consolidation validation are local under `.local/preparations/current-report-wiki-consolidation-20261101-v1/` (`INPUTS.json`, `EVIDENCE-INDEX.md`, `HISTORICAL-MEASUREMENTS.md`, `validation/`). The older `conclusions-before-consolidation-0326` archive remains historical evidence.

Repeated timestamps, PIDs, repair/test counts and superseded progress tables are archived, not current authority. Old failed reviews remain failed. Root reconciled source changes and refreshed the saved runtime snapshot before publication. No current status is inferred from an old progress counter.

2026-11-01 新增覆盖准备：[第一批公开评估登记草案](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/12-public-eval-preregistration-2026-11-01.md) 已发布；P5–P8 精确配置、公式、分母与来源哈希仍待核查，尚未冻结或启动。新增范围先完成参考测试指标汇报，再讨论训练混合。

2026-11-01 覆盖接入状态：第一批公开评估契约已在本地生成 14 个候选单元（Kev hard/documents/devtools、Typed Decisions、BEV、Open-Jev v1.1、DecisionPivot core、DecisionRobust text），14/14 为 `needs_review`。尚未读取候选 TEST、启动新增推理或冻结训练混合；先完成 split/mask/公式/来源及暴露核查。

2026-11-01 CPU/K2 更新：正式 seed2 DEV 的 CPU handoff 已准备并通过 queue/schema/负向 pin 测试，等待真实 DEV 终态；K2 v4 的 32 份非 TEST 前驱文件通过有界链核验，但 precision-probes pin 漂移和缺少外部认证仍阻断 witness/activation/科学准入。

2026-11-01 正式 DEV 终态：seed2 最近快照为 148,542/148,542 读出，但容器仍 running，ENGINEERING_EVAL_EXIT/RELEASE/完成标记尚未出现；CPU handoff 继续等待，读出数不替代释放终态。
