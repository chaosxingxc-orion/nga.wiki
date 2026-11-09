# 当前任务进度、NPU实验设置、决策与下一阶段计划

状态依据：H2及设备映射为175 UTC2026-11-09 07:15:14的单次脚本快照；其他任务使用各自终态和独立审查凭据，不将不同时间的证据合成实时满载率。速度仅用175同机时间计算。

## 当前判断

第一阶段尚未收口。H2 seed2/seed3分别2331/3116（74.81%）、2356/3116（75.61%），卡2/3各单卡继续训练。K1 hard四个seed3 TEST及CPU评分全部完成，4/8推理完成，4/8描述性结果验收（四个seed3）。9B描述性结果已独立验收。当前无整体性能门禁PASS。

seed2中0.8B、2B已完成DEV并独立数值PASS；4B已完成9次前向并独立数值PASS；9B attempt2迟绑定后，原队列于UTC07:20:15在模型启动前退出1，检查器模板兼容修复正在独立审查，后继执行任务已排队。旧卡5控制器于UTC07:12:54退出0，进程已消失；新seed2 TEST执行任务准备接收独立绑定，未计模型运行。约163MB历史DEV CLAIM的精确读取范围问题仍阻塞TEST绑定，正在有限修复，不重跑DEV。当前没有新增用户授权阻塞，但持续满载尚未实现。

## 1. 已完成的工作与结论边界

| 工作 | 进度 | 可以成立的结论／尚缺内容 |
| --- | --- | --- |
| 历史参考模型×数据集 | 36/38格有结果 | 两格Open-Jev×JEVal数值准入失败，不能计完成 |
| 四规格公共面板 | 112格历史验收，含20格大候选任务 | 保持各自统计口径；与其他清单有重叠，不能加成全项目进度 |
| Kev documents/devtools | Base 8/8、Instruct 8/8 | 既有checkpoint比较，Instruct不全面优胜；不是自身训练收益 |
| K1监督训练 | 0.8B/2B/4B/9B×两seed，共8次3116更新完成 | 四个Base与八个训练成员的同TEST比较已独立验收 |
| H1半学习率 | 双seed训练和DEV完成 | 未通过预设合取收益，保留负结果，不重复运行 |
| H2候选竞争损失 | 两seed训练74.81%／75.61% | 尚无完整H2 DEV/TEST收益 |
| Kev hard-v1 Base | 四规格推理、CPU评分和描述性验收完成 | 700记录、1088题、134判别对，不是BEV hard全量TEST |
| K1 hard-v1训练成员 | 7/8 DEV独立数值验收；4/8 TEST及CPU评分完成；4/8描述性结果验收 | 四个seed3均已审。seed2 TEST未完成；无整体性能门禁PASS |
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

首个K1 hard成员（0.8B seed3）的已审结果：正确355→396/1088，双侧正确4→24/134；NLL/Brier/ECE均退化，long_policy正确42→21/200。只接受探索性描述结果，不认定整体质量门禁通过、不计算双seed均值。[完整结果与限制](https://github.com/chaosxingxc-orion/nga/wiki/RC1-K1-Hard-Transfer-TEST)。

## 2. NPU当前运行设置

服务器为175（100.100.135.175），Ascend 910B3，64GiB/卡。

| 物理卡 | 最新证据 | 状态解释 |
| --- | --- | --- |
| 2 | H2 seed2，2331/3116，74.81%，剩785更新 | 心跳及进程身份匹配，无终态；训练继续 |
| 3 | H2 seed3，2356/3116，75.61%，剩760更新 | 心跳及进程身份匹配，无终态；训练继续 |
| 4 | seed2 DEV接续：0.8B、2B完成并数值PASS，4B数值PASS；9B启动前兼容问题待修复 | 不把绑定或活跃控制器当作模型正在计算 |
| 5 | 四个seed3 TEST完成并释放，旧队列真实退出0 | seed2 TEST执行任务准备中，受精确元数据范围阻塞 |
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
| 本次心跳瞬时吞吐 | seed2 212.68、seed3 985.83 tokens/s/chip；各1卡，不是平均吞吐 |
| 容器 | nga-h2-4b-k2-s2；nga-h2-4b-k2-s3 |
| 固定镜像 | sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d |
| 资源与产物 | /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-reviewed-training-fixes-3065900 |
| 启动配置 | host-s2.json、host-s3.json |

不因一次瞬时吞吐差异重启H2。现有LoRA保持单卡；27B的2/4卡授权保留。H2效率资格诊断已结束，基线自身比较超限，结论INCONCLUSIVE；不能据此采用优化或放宽阈值。

K1 hard固定设置：0.8B/2B/4B/9B×seed2/3，复用已有3116步适配器及四个Base结果，不重训。每成员DEV最多9次前向，总最多72次；长度4097/5296/8192，batch1，未合并适配器，FP32/HF32关闭，比较完整248320维向量，atol=rtol=0。各成员数值准入后执行1088题TEST，八成员合计8704题；700记录、134判别对、43对候选顺序变化。这个已知TEST上的实验是探索性的，不能当作全新确认集。

## 3. K1 hard结果与剩余阻塞

| 模型／seed | Base→K1正确数/1088 | 双侧正确/134 | 描述性验收 |
| --- | --- | --- | --- |
| 0.8B seed3 | 355→396 | 4→24 | 已通过；NLL/Brier/ECE退化 |
| 2B seed3 | 408→452 | 29→35 | 已通过；NLL/Brier/ECE退化 |
| 4B seed3 | 571→536 | 47→33 | 已通过；NLL/Brier/ECE退化，ordinal误差部分改善 |
| [9B seed3](RC1-K1-Hard-Transfer-9B-TEST) | 588→593 | 46→44 | 已通过；NLL/Brier/ECE退化，ordinal结果有升有降 |
| 四个seed2 | — | — | 尚无TEST结果，不纳入均值 |

4B审查61项检查通过，原评分器重放、独立保存logit公式、真实终态和释放均核对；接受的是负面的描述性结果，不是性能门禁PASS。[完整4B结果](RC1-K1-Hard-Transfer-4B-TEST)。所有134对为不同输入与不同gold判别对，一致性NOT_MEASURED；已知TEST探索性边界保留。

seed2 TEST主要阻塞是已完成DEV的CLAIM约163MB，超过普通2MB元数据读取上限且未列入已审精确范围。候选修复只加入实际文件的路径、raw hash与有限投影，不扩大普通读取上限、不重新运行模型。独立审查后才部署到绑定路径；首个成员就绪即可交给唯一卡5执行器。卡4继续现有DEV队列，原9B attempt1失败必须保留，attempt2的300秒资源凭据由正式验证器判断。

## 4. 效率瓶颈与调整原则

当前第一瓶颈是启动接续和可执行任务供给。DEV数值PASS不等于TEST可执行；历史CLAIM精确范围、共享资源锁及短时资源凭据消费必须衔接。只修已证实的接口问题，不展开新一轮全局加固；模型、数据及未改变组件继续复用。

第二是编排状态判断成本：历史元数据过大、共享路径误匹配、准备和审查环节相互等待，消耗的是墙钟时间和CPU/智能体工作，却未转化为NPU计算。应只修当前已证实的接口和识别错误，将可复用检查固化为脚本，成员准入后直接进入现有队列。数据、模型和未变化的工程组件不重复校验。

CPU数值评分不是已测批次的主要瓶颈：Ordinal四线程评分35.348秒；十二成员同TEST重算20.555秒。CPU分析和审查的时间另算。继续先释放NPU，再在175上并行脚本评分；一个成员分析时，其他成员继续推理。

队列接续曾有明确改善：Ordinal后六格的五次释放→后继启动间隔24.17–32.17秒，平均26.44秒；此前Kev hard间隔18.52–28.39分钟，而计算容器生命周期仅约6.6–9.6分钟。这个结果表明脚本接续有效，但不代表所有任务已经具备相同效率。

H2不能仅凭显存约31GiB便断言增batch或四卡更快。已有工作量分析支持慢窗口与重复候选token量相关，尚无完整步内成本分解。保持当前实验，后续优化以同负载有效吞吐和数值正确性为依据，不再次展开无限加固。

当前seed3队列已真实退出0。新seed2 TEST执行任务已启动准备，但未启动模型；CPU报告不再作为下一成员启动条件。完成通知候选已有有限跨主机测试，独立审查尚未结束，未部署；其合成延迟不能当作真实实验加速。600秒兜底和精确终态检查保留。

监控保持脚本读取日志、心跳和终态，事件驱动加600秒兜底。本次复用现有远程状态摘要并读取终态文件；不恢复智能体高频读日志。

## 5. 下一阶段任务图和验收点

| 优先级／资源 | 任务 | 下一项可验收产物 | 必要依赖 |
| --- | --- | --- | --- |
| P0 NPU卡2/3 | H2继续训练 | 各自3116步checkpoint、终态及释放 | 各自训练完成 |
| P0 CPU | 卡4剩余seed2 DEV接续 | 4B数值验收、9B迟绑定消费与真实完成 | 四seed3资格与绑定已完成，不重做 |
| P0 NPU计划卡4/5 | K1各成员DEV→TEST | 四个seed2各自数值合格后接1088题TEST；优先利用卡5 | 自身配置、数值资格和资源互斥 |
| P1 CPU | 消费K1产物 | 相对Base的准确率、成对判别、校准及bad case（hard的134对不是不变性一致性指标） | 对应产物到达；不阻塞其他NPU任务 |
| P1 各seed独立 | H2 DEV→同TEST | 每成员9组7064条件；双seed14128 | 自身checkpoint和资格；不等另一seed |
| P2 CPU/资源 | 27B正式配置、断点续跑及完成证据修复已独立接受并部署 | 在实际可用四卡窗口冻结启动绑定并执行正式任务 | 7064条件、51220候选前向；不占用正在运行的H2或其他项目 |
| P2 CPU | 两格Open-Jev参考缺口 | 可行替代路径或明确阻塞结论 | 新后端/内存证据，不重复已失败路线 |
| 下一研究阶段 CPU | System1覆盖矩阵 | 业务目标→缺陷行→任务/数据集→缺口→判别对 | 第一阶段证据；不需要真实业务上线 |

运行依赖保持最小化：

```text
H2 seed2训练 → 自身DEV → 自身TEST → CPU评分/分析
H2 seed3训练 → 自身DEV → 自身TEST → CPU评分/分析
K1各成员DEV → 自身独立数值验收 → 自身TEST → CPU评分/分析
并行CPU：27B正式配置、参考口径、业务覆盖、Wiki结论更新
```

同成员TEST必须依赖正确性资格；不同成员不依赖全局报告。已部署H2按seed事件桥接仍需真实完成事件验证。第一阶段结束后再补业务缺失任务和评测；第三阶段的系统级训练依赖稳定轨迹与系统采集，目前不能提前宣称强化学习基线已完成。

## 6. 时间预期

175同机06:49:36→07:15:14窗口约25.63分钟，seed2推进31步，seed3推进18步，分别72.56和42.13更新/小时；据此单窗口外推剩10.82和18.04小时。此前窗口估计seed2为21.50–29.00小时、seed3为13.83–15.72小时，表明负载不均，ETA不稳定。

| 工作 | 安排依据 | 限制 |
| --- | --- | --- |
| H2 seed2，剩785更新 | 训练粗略约11–29小时 | 多窗口外推，不是置信区间或承诺 |
| H2 seed3，剩760更新 | 训练粗略约14–18小时 | 与seed2并行，不相加 |
| H2后续DEV/TEST/分析 | 各seed独立接续 | 未获得可信端到端耗时 |
| K1剩余4个TEST | 小模型既有单成员生命周期约7–8分钟 | 启动阻塞尚未消除，不给全批伪精确ETA |
| 27B正式任务 | 等实际四卡窗口与启动资格 | 7064条件、51220候选前向，尚无全量实测时间 |

下一里程碑为seed2首个TEST启动、seed3结果全部发布后的seed2完整比较、剩余DEV接续。全阶段完成还需H2同TEST与参考/业务覆盖缺口处置，不能用训练结束时间代替。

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

同事可复用已验证路径参与；当前K1 hard四个seed3已完成真实推理和释放，但seed2接续尚未闭环。固定RC1的可运行路径与全组合release验收分开说明。

本次本地证据：`evidence/current-execution/STATUS-USER-REPORT-LATEST.json`；4B审查位于`tasks/science/k1-hard-q4b-s3-analysis-20261109-review/VERDICT.json`；seed2数值资格位于`tasks/science/k1-seed2-actual-dev-20261109-review/VERDICT.json`；运行状态与准备、绑定、数值验收、描述性验收分别计数。
