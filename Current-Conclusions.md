# 当前实验结论

状态核验：运行摘要截至 2026-11-04 04:29 UTC；9B DEV72 启动于 04:30 UTC 核验。**S1 工程基座锁定｜正式 DEV 资格 7/9｜同 TEST 训练收益尚未验证。**

本页只维护最新结论与状态，后续更新原位替换。实验设置、证据和异常分析见详情链接，历史版本由 Git 保留。“已验收”指该行结果已独立复核，不代表整场科学验收。

## 参考模型 TEST / OOD

[历史参考矩阵](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)：38 个模型×数据集单元中 36 个有结果；余 2 个 Open-Jev×JEVal 单元数值准入失败，指标为空。不同统计口径单列。

| 实验／协议 | 模型 | 当前结果 | 状态 |
| --- | --- | --- | --- |
| **BEV 公共 TEST · 本地 typed-exact**，6518 问 | Qwen3.5-0.8B-Base | 2847/6518，43.679043%；score MAE 1.157122 | 已验收 |
| 同上 | Qwen3.5-2B-Base | 3311/6518，50.797791%；score MAE 1.352423 | 已验收 |
| 同上 | Qwen3.5-4B-Base | 3734/6518，57.287512%；score MAE 1.217327 | 已验收 |
| [同上](BEV-9B-Public-TEST) | Qwen3.5-9B-Base | 3980/6518，61.061675%；score MAE 0.963289 | 已验收 |
| **BEV 原生完整 TEST · full-label**，46320 问 | [Qwen3.5-0.8B-Base](Native-Full-Panel) | 24329/46320，52.523748% | 已验收 |
| 同上 | [Qwen3.5-2B-Base](Native-2B-Full-Panel) | 26782/46320，57.819516% | 已验收 |
| 同上 | [Qwen3.5-4B-Base](Native-4B-Full-Panel) | 30552/46320，65.958549% | 已验收 |
| 同上 | [Qwen3.5-9B-Base](Native-9B-Full-Panel-Recovery) | 46320 问推理完成；完整指标待验收 | **设备已释放，CPU 汇总中** |

这两组 BEV 使用不同样本范围与统计协议，不能跨表项相减推导收益。各组内结果用于固定基座规模比较；本地 typed-exact 总准确率随规模上升，但 score MAE 不单调。原生 4B 相对 2B 增加 8.139033 个百分点。上述结果均不等于训练收益；文献 vLLM/top20/Tacit 权重与口径仍单列。

## 训练与 DEV 对照

下表 decision / transfer 为各自 DEV 准确率。不同控制与评测协议不合并成一个总分。

| 实验 | 模型／变体 | 当前结论 | 状态 |
| --- | --- | --- | --- |
| **正式 DEV** | [0.8B primary s2](Formal-Primary-S2-DEV) | decision 82.911392%；transfer 64.481707% | 已验收、成员已绑定 |
| 同上 | [0.8B primary s3](Formal-Primary-S3-DEV) | decision 81.882911%；transfer 65.853659% | 已验收、成员已绑定 |
| 同上 | [0.8B samechip s2](Formal-Samechip-S2-DEV) | decision 83.148734%；transfer 65.548780% | 已验收、成员已绑定 |
| 同上 | [0.8B diffchip s2](Formal-Diffchip-S2-DEV) | decision 83.781646%；transfer 64.024390% | 已验收、成员已绑定 |
| **正式控制 DEV** | [0.8B PT s3](PT3-DEV-Qualification) | decision 83.781646%；transfer 65.548780% | 已验收、成员已绑定 |
| 同上 | [0.8B QO s2](QO-Seed2-Release-Only-DEV) | 训练已完成；DEV 指标待汇总 | **评测中 · chip3** |
| 同上 | [0.8B PT s2](PT-Seed2-Training-Recovery) | 训练尚未完成；DEV 指标待评测 | 已排队等待 QO 释放 chip3；CPU 接续服务已启动，DEV 未完成 |
| [PT3 / R0 对照](PT3-R0-Control) | 0.8B Instruct，PT s3 与重评分 R0 | 20 条 B1 均未通过，10 条 B4 均不准入；仅单种子诊断 | 结果已验收；无训练收益结论 |
| [K0 身份控制](K0-Current-Identity-Control) | 0.8B Base / Instruct（成对控制） | 10 c32、10 own 通过，10 cross 失败 | 已验收；两个成员已绑定 |
| **工程 DEV** | 0.8B LoRA，历史 v15 两种子 | decision 平均 +24.9604 pp；transfer +2.5152 pp，90% CI 跨 0 | 已完成；不代表正式 TEST 收益 |
| [同上](9B-Two-Seed-Engineering-DEV) | 9B LoRA，seed2 | decision 87.420886%；transfer 82.926829% | 已验收；描述性 DEV |
| 同上 | 9B LoRA，seed3 | decision 87.420886%；transfer 81.097561% | 已验收；描述性 DEV |

正式资格当前绑定 primary s2/s3、samechip s2、diffchip s2、PT s3、K0 Base/Instruct 共 **7/9** 成员。仍缺 QO s2、PT s2，以及完整 campaign 裁决和最终候选 TEST。B2/B4 控制诊断不新增为 first-K1 的全局否决门槛。

## 工程验证与效率

| 实验／能力 | 模型／变体 | 当前结论 | 状态 |
| --- | --- | --- | --- |
| **原生 DEV72 参考等价** | [0.8B](Native-DEV72-Equivalence) | 216 次新 forward；reference/repeat/adapter 完整操作数精确一致 | 已验收 |
| 同上 | [2B](Native-2B-DEV72-Reference) | 216 次新 forward；reference/repeat/adapter 完整操作数精确一致 | 已验收 |
| 同上 | [4B](Native-4B-DEV72-Reference) | 216 次新 forward；reference/repeat/adapter 完整操作数精确一致 | 已验收 |
| 同上 | [9B](Native-9B-DEV72-Reference) | 尚无已验收数值结果 | **运行中 · chip0** |
| **DEV72 分片验证** | [0.8B](Native-DEV72-Shard-Validation) | 72 次新计算；单卡分片与参考精确一致 | 已验收；无跨卡或加速结论 |
| 同上 | [2B](Native-2B-DEV72-Shards) | 72 次新计算；单卡分片与参考精确一致 | 已验收；无跨卡或加速结论 |
| **长上下文与配置复用** | [0.8B](Native-08B-Configuration-Reuse-DEV) | 三长度×三路径验证完成；配置复用有数值证据 | 已验收；不等于全基座迁移完成 |
| 同上 | [9B](Native-9B-Long-DEV) | 三长度×三路径精确一致；8192 长度可执行 | 已验收；不推算完整面板性能 |
| [原生同负载性能比较](Native-2B-Matched-Performance) | 2B Base，reference / adapter | 6516 问同负载比较；尚无已验收计时结果 | **运行中 · chip6** |

下列为系统能力或测量结果，单独维护状态。

| 能力／测量 | 当前结论 | 状态 |
| --- | --- | --- |
| [评测 profiling](DEV-Evaluation-Profile) | 1024 问、单卡；5.133668 问/秒/卡（1 卡，reserved 7.810547 GiB）；同步 trace 解析有显著额外开销 | 已测量；开销比不作提速比 |
| [异步解析与具名 forward](DEV-Named-Forward-Profile) | CPU/NPU 分离；已验证释放后 CPU 消费与逐 forward 归属 | 已验收；端到端提速仍待同负载实测 |
| [编码复用／长度分桶](Evaluation-Efficiency) | 优化探针；编码复用收益不稳定；分桶未通过零容差 | 尚无可发布的稳定生产提速 |
| [自动队列与接续](Experiment-Queue-and-Dependencies) | 配置化调度、CPU 异步消费；已有真实接续；完整 DAG 自动派发仍未部署 | 需增加可执行队列深度 |

当前无需新增业务决策；下一验收目标是补齐正式 DEV 资格并验证同 TEST 训练收益。执行计划见下方链接。

[详细指标与协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [数据覆盖](Dataset-Coverage) · [端到端审查](System-Review) · [研究状态与计划](Research-Status-and-Plan)
