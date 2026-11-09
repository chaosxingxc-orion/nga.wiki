# 当前任务进度、NPU实验设置、决策与下一阶段计划

状态依据：175服务器 UTC 2026-11-09 04:44:43（北京时间11月9日12:44:43）；CPU交付截止工作站UTC 05:01；K1最新已读运行摘要为175 UTC04:57:15。工作站约快81秒，训练速度只用175同机时间计算。历史已验收指标不改写；本报告原位更新，过程证据保留本地/Ceph。

## 当前判断

我们仍处于第一阶段：已有固定RC1、四规格监督训练和同TEST收益，但完整模型×任务矩阵、新任务自动接续和整体release验收尚未闭合。当前有效NPU实验为175卡2、3上的H2双seed训练；K1 hard此前五次启动失败；配置修复已部署且八成员DEV已实际绑定。随后4B seed3新容器在适配器状态检查处exit1，新增合格DEV和TEST仍为0/8。持续利用可用NPU的目标没有达到。

当前最急的是把已定位的启动阻塞收口，让既定任务真正计算。无需再扩大工程加固范围、增加版本或重新校验全部数据。当前无新增用户决策阻塞。

## 1. 已完成的工作与结论边界

| 工作 | 进度 | 可以成立的结论／尚缺内容 |
| --- | --- | --- |
| 历史参考模型×数据集 | 36/38格有结果 | 两格Open-Jev×JEVal数值准入失败，不能计完成 |
| 四规格公共面板 | 112格历史验收，含20格大候选任务 | 保持各自统计口径；与其他清单有重叠，不能加成全项目进度 |
| Kev documents/devtools | Base 8/8、Instruct 8/8 | 既有checkpoint比较，Instruct不全面优胜；不是自身训练收益 |
| K1监督训练 | 0.8B/2B/4B/9B×两seed，共8次3116更新完成 | 四个Base与八个训练成员的同TEST比较已独立验收 |
| H1半学习率 | 双seed训练和DEV完成 | 未通过预设合取收益，保留负结果，不重复运行 |
| H2候选竞争损失 | 两seed训练约71% | 尚无完整H2 DEV/TEST收益 |
| Kev hard-v1 Base | 四规格推理、CPU评分和描述性验收完成 | 700记录、1088题、134判别对，不是BEV hard全量TEST |
| K1 hard-v1训练成员 | 0/8合格DEV，0/8新增TEST | 已有适配器直接评测；当前被启动路径阻塞 |
| Ordinal驱动探索 | 8/8推理、评分和描述性验收完成 | 全部未达晋级条件，372条confirmation继续锁定 |
| Qwen3.8-27B | 四卡微型DEV、首次LoRA更新和checkpoint获限定验收 | 尚无正式公共TEST或完整训练收益；两卡路径尚未证明 |

K1两seed均值相对各自Base的TEST准确率变化，单位为百分点：

| 模型 | decision-v7 TEST（1200题） | transfer-v4 TEST（656题） |
| --- | ---: | ---: |
| 0.8B | +28.583333 | +4.801829 |
| 2B | +21.375000 | +10.518293 |
| 4B | +10.541667 | +4.573171 |
| 9B | +7.708333 | +6.097561 |

这支持“监督训练在既定任务上优于自身Base”，不支持“全面超过参考模型”或“System1业务能力已就绪”。4B/9B与本地Kev参考的八个准确率对照中，两高、一平、五低，NLL/Brier/ECE均更差。准确率收益不能替代成对决策一致性。

hard-v1四个Base正确数为355、408、571、588/1088，判别对双侧正确为4、29、47、46/134。4B到9B总体正确数增加，但判别对双侧正确下降。Ordinal八格MAE均未超过同人口常量grade2对照0.4453125，严格排序控制均0/8。这些负结果同样属于第一阶段交付。

参考口径继续分列：发布者温度与本地T=1、Kev原生pointer与本地full-label、devtools完整1073题与发布子集1071题、向量Brier与二分类标量Brier。已核明的devtools两个NLL来源仍保留：发布者report 0.799635046403376、本地Ascend复现0.7997322810889385；均683题正确，但数值差异根因未建立，不合并成舍入差。Kev-2B缺失参考不补造。

## 2. NPU当前运行设置

服务器为175（100.100.135.175），Ascend 910B3，64GiB/卡。

| 物理卡 | 最新证据 | 状态解释 |
| --- | --- | --- |
| 2 | H2 seed2，2221/3116，71.28%，剩895更新 | 心跳及进程身份匹配，无终态；训练继续 |
| 3 | H2 seed3，2235/3116，71.73%，剩881更新 | 心跳及进程身份匹配，无终态；训练继续 |
| 4、5 | K1五次失败均释放；本次未见映射这两卡的运行容器 | nga没有有效模型任务接续；没有采样全部宿主进程或AI Core利用率，不能将其表述为全机硬件空闲证明 |
| 0、1、6、7 | 另一项目TP4容器映射 | 不属于nga，不擅自回收 |

两路H2各单卡、各一个seed，不是两卡数据并行。脚本扫描指定日志尾部未发现预设错误签名；该结果不等于全局无故障。容器running或设备映射也不等于NPU满载。

| H2项 | 当前冻结配置 |
| --- | --- |
| 模型 | Qwen3.5-4B-Base，两个seed均从Base开始 |
| 训练目标 | K2候选集合内question CE；候选竞争与加权同时变化 |
| 数据 | decision-v7 TRAIN，15576题 |
| 训练长度 | 每seed 3116 optimizer updates |
| batch／序列 | global batch 10；micro_tokens 12000；max_length 4096 |
| LoRA | rank16，alpha32，dropout0.05 |
| 精度 | bf16基座、fp32 LoRA |
| 优化器 | AdamW，OneCycleLR峰值1e-4，weight_decay0.01，gradient clip1.0 |
| reserved显存 | seed2 31.265625GiB；seed3 31.306641GiB；各1卡 |
| 本次心跳瞬时吞吐 | seed2 474.50、seed3 1142.76 tokens/s/chip；各1卡，不是平均吞吐 |
| 容器 | nga-h2-4b-k2-s2；nga-h2-4b-k2-s3 |
| 固定镜像 | sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d |
| 资源与产物 | /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-reviewed-training-fixes-3065900 |
| 启动配置 | host-s2.json、host-s3.json |

不因一次瞬时吞吐差异重启H2。现有LoRA保持单卡；27B的2/4卡授权保留。H2效率资格诊断已结束，基线自身比较超限，结论INCONCLUSIVE；不能据此采用优化或放宽阈值。

K1 hard固定设置：0.8B/2B/4B/9B×seed2/3，复用已有3116步适配器及四个Base结果，不重训。每成员DEV最多9次前向，总最多72次；长度4097/5296/8192，batch1，未合并适配器，FP32/HF32关闭，比较完整248320维向量，atol=rtol=0。各成员数值准入后执行1088题TEST，八成员合计8704题；700记录、134判别对、43对候选顺序变化。这个已知TEST上的实验是探索性的，不能当作全新确认集。

## 3. K1当前阻塞与修复边界

挂载目录、output/out配置兼容、历史大CLAIM读取和CPU诊断容器误归属问题已完成限定修复。Astra已实际部署并绑定全部八个DEV成员，结论为ACCEPT_DEPLOYED_FINITE_RUNTIME_FIX_AND_ALL8_DEV_BINDINGS；这是启动资格，不是模型数值通过。

唯一执行器已在首个成员就绪时激活，没有等待全员报告。4B seed3宿主启动于175 UTC04:56:01成功返回；容器d630ad4326d1…于04:56:25启动、04:56:59退出1，OOMKilled=false。运行终态exit1、test_read=false，无有效DEV报告。监控脚本错误签名为“ValueError: adapter merged or disabled”。这次失败与此前五次分别保留，不重置或覆盖历史。

源码中的检查遍历所有model.modules()并将disable_adapters属性直接当作真值，可能误把Transformers同名方法判为禁用状态；这是待验证假设，不是已证实根因。限定修复任务和独立Astra审查已启动，使用固定镜像真实PEFT接口及小型内存模型复现，不读取真实模型权重或占NPU。修复必须保留对真实已合并、已禁用、无有效LoRA层及训练状态的拒绝，不可删除检查来强行通过。

已通知原执行器暂停受影响新启动，提取指定日志行范围、核对其他成员和真实释放；未停止已运行任务。最新摘要中资源释放状态因监控JSON大小上限显示unknown，不能据此认定未释放或擅自重用，需由已有资源验证器确认。9B seed2曾进入启动前观察，尚无本报告可引用的真实容器启动证据。

下游数值审查、TEST执行和分析任务已排好；数值审查应逐成员完成真实TEST配置绑定，首个合格成员可先进入TEST。已有绑定不能自动适用于下一次改变loader源码的修复，且当前没有TEST或模型数值PASS。

## 4. 效率瓶颈与调整原则

当前第一瓶颈是启动正确性和有效任务供给。此前五次启动没有进入模型前向，新4B seed3也没有有效DEV产物；卡4/5因此没有形成持续产出。排了八个任务，不能抵消它们都不可执行的事实。

第二是编排状态判断成本：历史元数据过大、共享路径误匹配、准备和审查环节相互等待，消耗的是墙钟时间和CPU/智能体工作，却未转化为NPU计算。应只修当前已证实的接口和识别错误，将可复用检查固化为脚本，成员准入后直接进入现有队列。数据、模型和未变化的工程组件不重复校验。

CPU数值评分不是已测批次的主要瓶颈：Ordinal四线程评分35.348秒；十二成员同TEST重算20.555秒。CPU分析和审查的时间另算。继续先释放NPU，再在175上并行脚本评分；一个成员分析时，其他成员继续推理。

队列接续曾有明确改善：Ordinal后六格的五次释放→后继启动间隔24.17–32.17秒，平均26.44秒；此前Kev hard间隔18.52–28.39分钟，而计算容器生命周期仅约6.6–9.6分钟。这个结果表明脚本接续有效，但不代表所有任务已经具备相同效率。

H2不能仅凭显存约31GiB便断言增batch或四卡更快。已有工作量分析支持慢窗口与重复候选token量相关，尚无完整步内成本分解。保持当前实验，后续优化以同负载有效吞吐和数值正确性为依据，不再次展开无限加固。

监控保持脚本读取日志、心跳和终态，事件驱动加600秒兜底。本次只取一次新远程状态摘要；不恢复智能体高频读日志。

## 5. 下一阶段任务图和验收点

| 优先级／资源 | 任务 | 下一项可验收产物 | 必要依赖 |
| --- | --- | --- | --- |
| P0 NPU卡2/3 | H2继续训练 | 各自3116步checkpoint、终态及释放 | 各自训练完成 |
| P0 CPU | 修复K1适配器状态检查的具体失败 | 独立接受、实际部署、逐成员可执行绑定 | 已有具体修复与证据；不重做全量检查 |
| P0 NPU计划卡4/5 | K1各成员DEV→TEST | 首个真实合格DEV，然后1088题TEST，再接下个成员 | 自身配置、数值资格和资源互斥 |
| P1 CPU | 消费K1产物 | 相对Base的准确率、成对决策、校准及bad case | 对应产物到达；不阻塞其他NPU任务 |
| P1 各seed独立 | H2 DEV→同TEST | 每成员9组7064条件；双seed14128 | 自身checkpoint和资格；不等另一seed |
| P2 CPU | 27B正式任务CPU准备已启动 | 完整decision1200/transfer656配置、启动命令及独立审查 | 已验证四卡小路径；尚未ready |
| P2 CPU | 两格Open-Jev参考缺口 | 可行替代路径或明确阻塞结论 | 新后端/内存证据，不重复已失败路线 |
| 下一研究阶段 CPU | System1覆盖矩阵 | 业务目标→缺陷行→任务/数据集→缺口→判别对 | 第一阶段证据；不需要真实业务上线 |

运行依赖保持最小化：

```text
H2 seed2训练 → 自身DEV → 自身TEST → CPU评分/分析
H2 seed3训练 → 自身DEV → 自身TEST → CPU评分/分析
K1修复绑定 → 各成员DEV → 各成员TEST → CPU评分/分析
并行CPU：27B正式配置、参考口径、业务覆盖、Wiki结论更新
```

同成员TEST必须依赖正确性资格；不同成员不依赖全局报告。已部署H2按seed事件桥接仍需真实完成事件验证。第一阶段结束后再补业务缺失任务和评测；第三阶段的系统级训练依赖稳定轨迹与系统采集，目前不能提前宣称强化学习基线已完成。

## 6. 时间预期

175同机04:06:31→04:44:43窗口为38.20分钟，seed2前进32更新、seed3前进31更新，分别50.27和48.70更新/小时。脚本外推如下：

| 工作 | 预期 | 适用限制 |
| --- | --- | --- |
| H2 seed2剩895更新 | 最近窗口17.80小时；规划约18–26小时 | 按此前较慢36更新/小时约24.86小时，保留波动余量 |
| H2 seed3剩881更新 | 最近窗口18.09小时；规划约18–24小时 | 与seed2并行，不相加 |
| H2 DEV/TEST/分析 | 不计入上述训练时间 | 暂无可信整体ETA |
| K1八成员DEV/TEST | 暂无可信完成时间 | 先完成首个有效成员，再按加载、前向、接续的实测分段外推 |
| 27B正式任务和参考缺口 | 暂无可靠日期 | 尚缺正式配置或可行性闭合 |

短窗口提速不能当成稳定加速结论。现阶段最明确的短期交付是K1首个有效DEV和TEST，不应承诺没有实测依据的全项目完工日期。

## 7. 需要用户决策的内容

当前没有需要新增授权才能继续的事项。固定RC1、双seed训练、既定K1 hard、CPU/NPU异步、脚本监控及27B技术分支均已有授权。

后续仅在材料齐备时提交以下研究决策：

| 决策 | 先提供的材料 | 当前建议 |
| --- | --- | --- |
| H2是否继续扩规模/追加训练 | 双seed完整同TEST、校准退化、实际成本 | 完成当前比较后决定 |
| System1优先补哪些能力 | 业务要求与已有任务覆盖矩阵、不可承载项、判别对 | 先确定缺口，再制作数据集 |
| 27B若遇跨项目资源冲突 | 已ready配置、2/4卡证据、具体时间窗口 | 有实际冲突再协调，当前不凭假设追加审批 |

## 8. 协作入口和证据

- [当前实验结论](https://github.com/chaosxingxc-orion/nga/wiki/Current-Conclusions)
- [当前状态与计划](https://github.com/chaosxingxc-orion/nga/wiki/Research-Status-and-Plan)
- [十二成员同TEST](https://github.com/chaosxingxc-orion/nga/wiki/RC1-Full-Family-Same-TEST)
- [参考结果矩阵](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)
- [K1 hard预注册](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-K1-EXISTING-HARD-TEST-2026-11-09.md)
- [经过验证的启动报告](https://github.com/chaosxingxc-orion/nga/blob/main/docs/EXPERIMENT-STARTUP-REPORT.md)
- [实验参与指南](https://github.com/chaosxingxc-orion/nga/blob/main/docs/EXPERIMENT-ONBOARDING.md)
- [27B技术方案](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/31-qwen38-27b-technical-plan.md)

同事可复用已验证路径参与实验；新增K1路径尚未端到端通过，不能宣布整个基座全面release就绪。报告继续区分驱动/结构/任务训练/学习方法、任务与统计口径、业务覆盖、自身实验阶段四个维度。没有证据的结构或强化学习收益留空。

本地证据基于`.local/releases/engineering-base-rc1/`：

- `evidence/current-execution/STATUS-USER-20261109T0446Z.json`：175新状态摘要；采样实际为host UTC04:44:43。
- `evidence/current-execution/STATUS-USER-CALCULATIONS-20261109.json`：脚本计算的进度和时间外推。
- `tasks/execution/k1-hard-config-out-fix-20261109/VERDICT.json`及`ACTUAL-CONTAINER-VERIFICATION.json`：配置修复交付，明确非数值PASS。
- `tasks/science/k1-hard-claim-metadata-fix-20261109-review/VERDICT.json`：读取修复已部署、绑定仍阻塞。
- 同目录`CORRECTION-REQUEST.json`及`DIAGNOSTIC-ROLE-ACCEPTANCE.json`：任务误匹配根因与限定诊断身份分类。

本次未停止或改变H2，未重跑已完成结果，未重新检查三天归档定时器。计划和等待链不冒充实际执行结果。
