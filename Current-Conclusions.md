# 当前实验结论

当前运行状态核验：2026-11-04 09:52 UTC。**S1 工程基座锁定中｜完整模型×任务矩阵未完成｜正式 DEV 资格 8/9｜同 TEST 训练收益尚未验证。**

[BEV counterfactual](BEV-Counterfactual-Public-TEST)四规模结果已完成全量独立重建，共同已接受Qwen Base结果增至BEV三个面板／协议×四规模（12单元，同一来源族）。[hard四规模](BEV-Hard-Skills-Public-TEST)已在175 chip0/1/2/4运行，skills三规模在chip5/6/7运行，PT2继续chip3；八卡均已有任务，不能据容器状态宣称持续满载。具名Astra审查仍未取得实际报告。

按任务／协议 × 模型维护当前结论与状态，**原位替换，不追加流水账**。详情见链接，历史见 Git。“已验收”仅指该项结果独立复核通过。

## 参考模型 TEST / OOD

[历史参考矩阵](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)：38 个模型×数据集单元中 36 个有结果；余 2 个 Open-Jev×JEVal 单元数值准入失败，指标为空。不同统计口径单列。

| 任务／评测协议 | 模型（Qwen3.5 Base） | 正确数／题数 | 准确率 | score MAE | 当前状态 |
| --- | --- | --- | --- | --- | --- |
| **BEV 公共 TEST · typed-exact** | 0.8B | 2847/6518 | 43.679043% | 1.157122 | 已验收 |
| **BEV 公共 TEST · typed-exact** | 2B | 3311/6518 | 50.797791% | 1.352423 | 已验收 |
| **BEV 公共 TEST · typed-exact** | 4B | 3734/6518 | 57.287512% | 1.217327 | 已验收 |
| **BEV 公共 TEST · typed-exact** | [9B](BEV-9B-Public-TEST) | 3980/6518 | 61.061675% | 0.963289 | 已验收 |
| **BEV 原生完整 TEST · full-label** | [0.8B](Native-Full-Panel) | 24329/46320 | 52.523748% | — | 已验收 |
| **BEV 原生完整 TEST · full-label** | [2B](Native-2B-Full-Panel) | 26782/46320 | 57.819516% | — | 已验收 |
| **BEV 原生完整 TEST · full-label** | [4B](Native-4B-Full-Panel) | 30552/46320 | 65.958549% | — | 已验收 |
| **BEV 原生完整 TEST · full-label** | [9B](Native-9B-Full-Panel-Recovery) | 30465 / 46320 | 65.770725% | — | 已验收（固定基座 TEST；不代表训练收益） |
| **BEV counterfactual TEST · full-label** | [0.8B](BEV-Counterfactual-Public-TEST) | 1229/2386 | 51.508801% | — | 已独立验收 |
| **BEV counterfactual TEST · full-label** | 2B | 1538/2386 | 64.459346% | — | 已独立验收 |
| **BEV counterfactual TEST · full-label** | 4B | 2123/2386 | 88.977368% | — | 已独立验收 |
| **BEV counterfactual TEST · full-label** | 9B | 2173/2386 | 91.072925% | — | 已独立验收 |

三组 BEV 的样本范围或统计协议不同，不能跨表比较收益。各组仅用于固定基座规模比较；typed-exact 准确率随规模上升但 score MAE 不单调，原生 full-label 的 4B 比 2B 高 8.139033 pp，9B 比 4B 低 0.187824 pp。所有结果均不等于训练收益；文献 vLLM/top20/Tacit 的统计口径另列。

## 训练与 DEV 对照

下表 decision / transfer 为各自 DEV 准确率。不同控制与评测协议不合并成一个总分。

| 实验 | 模型／变体 | 当前结论 | 状态 |
| --- | --- | --- | --- |
| **正式 DEV** | [0.8B primary s2](Formal-Primary-S2-DEV) | decision 82.911392%；transfer 64.481707% | 已验收、成员已绑定 |
| **正式 DEV** | [0.8B primary s3](Formal-Primary-S3-DEV) | decision 81.882911%；transfer 65.853659% | 已验收、成员已绑定 |
| **正式 DEV** | [0.8B samechip s2](Formal-Samechip-S2-DEV) | decision 83.148734%；transfer 65.548780% | 已验收、成员已绑定 |
| **正式 DEV** | [0.8B diffchip s2](Formal-Diffchip-S2-DEV) | decision 83.781646%；transfer 64.024390% | 已验收、成员已绑定 |
| **正式控制 DEV** | [0.8B PT s3](PT3-DEV-Qualification) | decision 83.781646%；transfer 65.548780% | 已验收、成员已绑定 |
| **正式控制 DEV** | [0.8B QO s2](QO-Seed2-Release-Only-DEV) | drop-input 控制：decision 40.110759%；transfer 44.359756% | 已独立验收、成员已绑定 |
| **正式控制 DEV** | [0.8B PT s2](PT-Seed2-Training-Recovery) | 恢复训练已完成；DEV 指标待评测 | DEV 已在 175 chip3 启动；指标待产出 |
| [PT3 / R0 对照](PT3-R0-Control) | 0.8B Instruct，PT s3 与重评分 R0 | 20 条 B1 均未通过，10 条 B4 均不准入；仅单种子诊断 | 结果已验收；无训练收益结论 |
| [K0 身份控制](K0-Current-Identity-Control) | 0.8B Base / Instruct（成对控制） | 10 c32、10 own 通过，10 cross 失败 | 已验收；两个成员已绑定 |
| **工程 DEV** | 0.8B LoRA，历史 v15 两种子 | decision 平均 +24.9604 pp；transfer +2.5152 pp，90% CI 跨 0 | 已完成；不代表正式 TEST 收益 |
| **工程 DEV** | [9B LoRA，seed2](9B-Two-Seed-Engineering-DEV) | decision 87.420886%；transfer 82.926829% | 已验收；描述性 DEV |
| **工程 DEV** | 9B LoRA，seed3 | decision 87.420886%；transfer 81.097561% | 已验收；描述性 DEV |

正式资格绑定 primary s2/s3、samechip s2、diffchip s2、PT s3、QO s2、K0 Base/Instruct，共 **8/9**；PT s2、完整 campaign 裁决和最终候选 TEST 尚缺。B2/B4 控制诊断不新增为 first-K1 的全局否决门槛。

## 工程验证与效率

| 模型（Qwen3.5 Base） | 原生 DEV72 参考等价 | DEV72 分片 | 长上下文／配置复用 | 同负载性能比较 |
| --- | --- | --- | --- | --- |
| 0.8B | [精确一致 · 已验收](Native-DEV72-Equivalence) | [精确一致 · 已验收](Native-DEV72-Shard-Validation) | [配置复用已验收](Native-08B-Configuration-Reuse-DEV) | — |
| 2B | [精确一致 · 已验收](Native-2B-DEV72-Reference) | [精确一致 · 已验收](Native-2B-DEV72-Shards) | — | [6516 问 · 数值一致已验收](Native-2B-Matched-Performance) |
| 4B | [精确一致 · 已验收](Native-4B-DEV72-Reference) | — | — | — |
| 9B | [精确一致 · 已验收](Native-9B-DEV72-Reference) | — | [精确一致 · 已验收](Native-9B-Long-DEV) | — |

参考等价每模型 216 次新 forward；分片每模型 72 次新计算，仅验证单卡数值等价。长上下文三长度×三路径的结论仅适用于 0.8B 和 9B 链接，9B 覆盖 8192 长度。2B 同负载数值等价与描述性计时已验收，但两组计算时间比方向不一致，不能认定稳定生产提速；以上均不构成跨卡加速或训练收益；“—”表示本页暂无结论。

| 能力／测量 | 当前结论 | 状态 |
| --- | --- | --- |
| [评测 profiling](DEV-Evaluation-Profile) | 1024 问、单卡；5.133668 问/秒/卡（1 卡，reserved 7.810547 GiB）；同步 trace 解析有显著额外开销 | 已测量；开销比不作提速比 |
| [异步解析与具名 forward](DEV-Named-Forward-Profile) | CPU/NPU 分离；已验证释放后 CPU 消费与逐 forward 归属 | 已验收；端到端提速仍待同负载实测 |
| [CPU 数值评分并行](CPU-Parallel-Numeric-Scoring) | 46320 条读数结果精确一致；消费者测量区间 1441.01→248.71 秒，本次观察比 5.79× | 全量基准已验收；hard/skills已绑定4线程评分，生产加速待实测 |
| 最终评测异步生命周期 | 释放后 CPU 消费、启动不确定状态、失败终态与进程隔离修复已独立审查通过 | 44 项测试通过；待最终计划集成及真实端到端验证 |
| [编码复用／长度分桶](Evaluation-Efficiency) | 优化探针；编码复用收益不稳定；分桶未通过零容差 | 尚无可发布的稳定生产提速 |
| [自动队列与接续](Experiment-Queue-and-Dependencies) | Typed已审查后自动派发器已部署，等待实际执行审查；CPU消费异步；完整DAG仍未闭合 | 需前移静态准备并增加可执行队列深度 |

当前无需新增业务决策。最高优先级是保证运行中的 hard 四规格与 skills 三规格持续执行，提前准备 skills9B、Typed 四规格的可启动接续。counterfactual 四规格已验收，不重复运行。近期六面板清单共 24 单元：12 已验收、7 运行、5 未启动；完整跨来源 NxM 仍未完成。固定基座公开 TEST 不等待 PT2。并行补齐 PT2 的正式 DEV 结果与成员资格，再在同一锁定 TEST 上验证训练收益。已定位并正在修复两项衔接缺口：真实训练恢复证据的成员接口，以及完整 DEV 裁决到最终资格／选择证据的转换；8/9 绑定不等于完整 campaign 已通过。最终异步源码与 CPU 运行环境已在 175 验证可见，尚未部署最终 TEST 计划。

[详细指标与协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [数据覆盖](Dataset-Coverage) · [端到端审查](System-Review) · [研究状态与计划](Research-Status-and-Plan)
