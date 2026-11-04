# 当前实验结论

运行状态核验截至：2026-11-04 04:37 UTC；9B 结果验收截至：04:46 UTC。**S1 工程基座锁定｜正式 DEV 资格 7/9｜同 TEST 训练收益尚未验证。**

按任务／协议 × 模型维护当前结论与状态，**原位替换，不追加流水账**。详情见链接，历史见 Git。“已验收”仅指该项结果独立复核通过。

## 参考模型 TEST / OOD

[历史参考矩阵](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)：38 个模型×数据集单元中 36 个有结果；余 2 个 Open-Jev×JEVal 单元数值准入失败，指标为空。不同统计口径单列。

| 任务／评测协议 | 模型（Qwen3.5 Base） | 正确数／题数 | 准确率 | score MAE | 当前状态 |
| --- | --- | --- | --- | --- | --- |
| **BEV 公共 TEST · typed-exact** | 0.8B | 2847/6518 | 43.679043% | 1.157122 | 已验收 |
| 同上 | 2B | 3311/6518 | 50.797791% | 1.352423 | 已验收 |
| 同上 | 4B | 3734/6518 | 57.287512% | 1.217327 | 已验收 |
| 同上 | [9B](BEV-9B-Public-TEST) | 3980/6518 | 61.061675% | 0.963289 | 已验收 |
| **BEV 原生完整 TEST · full-label** | [0.8B](Native-Full-Panel) | 24329/46320 | 52.523748% | — | 已验收 |
| 同上 | [2B](Native-2B-Full-Panel) | 26782/46320 | 57.819516% | — | 已验收 |
| 同上 | [4B](Native-4B-Full-Panel) | 30552/46320 | 65.958549% | — | 已验收 |
| 同上 | [9B](Native-9B-Full-Panel-Recovery) | 30465 / 46320 | 65.770725% | — | 已验收（固定基座 TEST；不代表训练收益） |

这两组 BEV 使用不同样本范围与统计协议，不能跨表项相减推导收益。各组内结果用于固定基座规模比较；本地 typed-exact 总准确率随规模上升，但 score MAE 不单调。原生 4B 相对 2B 增加 8.139033 个百分点；9B 相对 4B 减少 0.187824 个百分点，规模收益不单调。上述结果均不等于训练收益；文献 vLLM/top20/Tacit 权重与口径仍单列。

## 训练与 DEV 对照

下表 decision / transfer 为各自 DEV 准确率。不同控制与评测协议不合并成一个总分。

| 实验 | 模型／变体 | 当前结论 | 状态 |
| --- | --- | --- | --- |
| **正式 DEV** | [0.8B primary s2](Formal-Primary-S2-DEV) | decision 82.911392%；transfer 64.481707% | 已验收、成员已绑定 |
| 同上 | [0.8B primary s3](Formal-Primary-S3-DEV) | decision 81.882911%；transfer 65.853659% | 已验收、成员已绑定 |
| 同上 | [0.8B samechip s2](Formal-Samechip-S2-DEV) | decision 83.148734%；transfer 65.548780% | 已验收、成员已绑定 |
| 同上 | [0.8B diffchip s2](Formal-Diffchip-S2-DEV) | decision 83.781646%；transfer 64.024390% | 已验收、成员已绑定 |
| **正式控制 DEV** | [0.8B PT s3](PT3-DEV-Qualification) | decision 83.781646%；transfer 65.548780% | 已验收、成员已绑定 |
| 同上 | [0.8B QO s2](QO-Seed2-Release-Only-DEV) | 训练已完成；DEV 指标待汇总 | 评测中 |
| 同上 | [0.8B PT s2](PT-Seed2-Training-Recovery) | 训练尚未完成；DEV 指标待评测 | 排队中（依赖 QO 完成） |
| [PT3 / R0 对照](PT3-R0-Control) | 0.8B Instruct，PT s3 与重评分 R0 | 20 条 B1 均未通过，10 条 B4 均不准入；仅单种子诊断 | 结果已验收；无训练收益结论 |
| [K0 身份控制](K0-Current-Identity-Control) | 0.8B Base / Instruct（成对控制） | 10 c32、10 own 通过，10 cross 失败 | 已验收；两个成员已绑定 |
| **工程 DEV** | 0.8B LoRA，历史 v15 两种子 | decision 平均 +24.9604 pp；transfer +2.5152 pp，90% CI 跨 0 | 已完成；不代表正式 TEST 收益 |
| [同上](9B-Two-Seed-Engineering-DEV) | 9B LoRA，seed2 | decision 87.420886%；transfer 82.926829% | 已验收；描述性 DEV |
| 同上 | 9B LoRA，seed3 | decision 87.420886%；transfer 81.097561% | 已验收；描述性 DEV |

正式资格当前绑定 primary s2/s3、samechip s2、diffchip s2、PT s3、K0 Base/Instruct 共 **7/9** 成员。仍缺 QO s2、PT s2，以及完整 campaign 裁决和最终候选 TEST。B2/B4 控制诊断不新增为 first-K1 的全局否决门槛。

## 工程验证与效率

| 模型（Qwen3.5 Base） | 原生 DEV72 参考等价 | DEV72 分片 | 长上下文／配置复用 | 同负载性能比较 |
| --- | --- | --- | --- | --- |
| 0.8B | [精确一致 · 已验收](Native-DEV72-Equivalence) | [精确一致 · 已验收](Native-DEV72-Shard-Validation) | [配置复用已验收](Native-08B-Configuration-Reuse-DEV) | — |
| 2B | [精确一致 · 已验收](Native-2B-DEV72-Reference) | [精确一致 · 已验收](Native-2B-DEV72-Shards) | — | [6516 问 · 运行中](Native-2B-Matched-Performance) |
| 4B | [精确一致 · 已验收](Native-4B-DEV72-Reference) | — | — | — |
| 9B | [精确一致 · 已验收](Native-9B-DEV72-Reference) | — | [精确一致 · 已验收](Native-9B-Long-DEV) | — |

参考等价每模型 216 次新 forward，比较 reference/repeat/adapter 完整操作数；分片每模型 72 次新计算，仅验证单卡等价。长上下文为三长度×三路径，9B 支持 8192 长度；不代表全基座迁移或完整面板性能。2B 同负载比较尚无已验收计时。以上均不构成跨卡加速或训练收益；“—”表示本页暂无结论。

| 能力／测量 | 当前结论 | 状态 |
| --- | --- | --- |
| [评测 profiling](DEV-Evaluation-Profile) | 1024 问、单卡；5.133668 问/秒/卡（1 卡，reserved 7.810547 GiB）；同步 trace 解析有显著额外开销 | 已测量；开销比不作提速比 |
| [异步解析与具名 forward](DEV-Named-Forward-Profile) | CPU/NPU 分离；已验证释放后 CPU 消费与逐 forward 归属 | 已验收；端到端提速仍待同负载实测 |
| [编码复用／长度分桶](Evaluation-Efficiency) | 优化探针；编码复用收益不稳定；分桶未通过零容差 | 尚无可发布的稳定生产提速 |
| [自动队列与接续](Experiment-Queue-and-Dependencies) | 配置化调度、CPU 异步消费；已有真实接续；完整 DAG 自动派发仍未部署 | 需增加可执行队列深度 |

当前无需新增业务决策；下一验收目标是补齐正式 DEV 资格并验证同 TEST 训练收益。执行计划见下方链接。

[详细指标与协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [数据覆盖](Dataset-Coverage) · [端到端审查](System-Review) · [研究状态与计划](Research-Status-and-Plan)
