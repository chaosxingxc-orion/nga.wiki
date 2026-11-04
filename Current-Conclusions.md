# 当前实验结论

更新：2026-11-04 03:15 UTC。当前处于 **S1 工程基座锁定**：参考基线持续补齐，正式 DEV 资格为 **6/9**；训练候选在相同 TEST 上的收益尚未完成验证。9B 原生 TEST、diffchip 正式 DEV 恢复、QO 正式 DEV 已分别在 chip0、chip2、chip3 启动。

本页只维护最新结论与状态，后续更新原位替换。实验设置、证据和异常分析见详情链接，历史版本由 Git 保留。“已验收”指该行结果已独立复核，不代表整场科学验收。

## 参考模型 TEST / OOD

| 实验／协议 | 模型 | 当前结果 | 状态 |
| --- | --- | --- | --- |
| [历史参考矩阵](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) | Kev、Nimble、Typed Decisions、Open-Jev 等 | 38 个模型×数据集单元中 36 个有结果；不同统计口径分别列报 | 余 2 个 Open-Jev×JEVal 单元数值准入失败，指标为空 |
| **BEV 公共 TEST · 本地 typed-exact**，6518 问 | Qwen3.5-0.8B-Base | 2847/6518，43.679043%；score MAE 1.157122 | 已验收 |
| 同上 | Qwen3.5-2B-Base | 3311/6518，50.797791%；score MAE 1.352423 | 已验收 |
| 同上 | Qwen3.5-4B-Base | 3734/6518，57.287512%；score MAE 1.217327 | 已验收 |
| [同上](BEV-9B-Public-TEST) | Qwen3.5-9B-Base | 3980/6518，61.061675%；score MAE 0.963289 | 已验收 |
| **BEV 原生完整 TEST · full-label**，46320 问 | [Qwen3.5-0.8B-Base](Native-Full-Panel) | 24329/46320，52.523748% | 已验收 |
| 同上 | [Qwen3.5-2B-Base](Native-2B-Full-Panel) | 26782/46320，57.819516% | 已验收 |
| 同上 | [Qwen3.5-4B-Base](Native-4B-Full-Panel) | 30552/46320，65.958549% | 已验收 |
| 同上 | [Qwen3.5-9B-Base](Native-9B-Full-Panel-Recovery) | 完整指标待汇总；暂不报告部分准确率 | **续跑中 · chip0** |

这两组 BEV 使用不同样本范围与统计协议，不能跨表项相减推导收益。各组内结果用于固定基座规模比较；本地 typed-exact 总准确率随规模上升，但 score MAE 不单调。原生 4B 相对 2B 增加 8.139033 个百分点。上述结果均不等于训练收益；文献 vLLM/top20/Tacit 权重与口径仍单列。

## 训练与 DEV 对照

下表 decision / transfer 为各自 DEV 准确率。不同控制与评测协议不合并成一个总分。

| 实验 | 模型／变体 | 当前结论 | 状态 |
| --- | --- | --- | --- |
| 正式四角色训练 | 0.8B，primary s2/s3、samechip s2、diffchip s2 | 4/4 训练完成且来源已核验 | 训练完成；DEV 状态如下 |
| **正式 DEV** | [0.8B primary s2](Formal-Primary-S2-DEV) | decision 82.911392%；transfer 64.481707% | 已验收、成员已绑定 |
| 同上 | [0.8B primary s3](Formal-Primary-S3-DEV) | decision 81.882911%；transfer 65.853659% | 已验收、成员已绑定 |
| 同上 | [0.8B samechip s2](Formal-Samechip-S2-DEV) | decision 83.148734%；transfer 65.548780% | 已验收、成员已绑定 |
| 同上 | [0.8B diffchip s2](Formal-Diffchip-S2-DEV) | 完整指标待恢复评测后验收 | **恢复评测中 · chip2** |
| **正式控制 DEV** | [0.8B PT s3](PT3-DEV-Qualification) | decision 83.781646%；transfer 65.548780% | 已验收、成员已绑定 |
| 同上 | [0.8B QO s2](QO-Seed2-Release-Only-DEV) | 训练已完成；DEV 指标待汇总 | **评测中 · chip3** |
| 同上 | [0.8B PT s2](PT-Seed2-Training-Recovery) | 训练尚未完成；DEV 指标待评测 | 已自动排队，等待QO释放chip3；DEV 未完成 |
| [PT3 / R0 对照](PT3-R0-Control) | 0.8B Instruct，PT s3 与重评分 R0 | 20 条 B1 均未通过，10 条 B4 均不准入；仅单种子诊断 | 结果已验收；无训练收益结论 |
| [K0 身份控制](K0-Current-Identity-Control) | 0.8B Base / Instruct | 10 c32、10 own 通过，10 cross 失败 | 已验收；两个成员已绑定 |
| **工程 DEV** | 0.8B LoRA，历史 v15 两种子 | decision 平均 +24.9604 pp；transfer +2.5152 pp，90% CI 跨 0 | 已完成；不代表正式 TEST 收益 |
| [同上](9B-Two-Seed-Engineering-DEV) | 9B LoRA，seed2 | decision 87.420886%；transfer 82.926829% | 已验收；描述性 DEV |
| 同上 | 9B LoRA，seed3 | decision 87.420886%；transfer 81.097561% | 已验收；描述性 DEV |

正式资格当前绑定 primary s2/s3、samechip s2、PT s3、K0 Base/Instruct 共 **6/9** 成员。仍缺 diffchip s2、QO s2、PT s2，以及完整 campaign 裁决和最终候选 TEST。B2/B4 控制诊断不新增为 first-K1 的全局否决门槛。

## 工程验证与效率

| 实验／能力 | 模型／变体 | 当前结论 | 状态 |
| --- | --- | --- | --- |
| **原生 DEV72 参考等价** | [0.8B](Native-DEV72-Equivalence) / [2B](Native-2B-DEV72-Reference) / [4B](Native-4B-DEV72-Reference) | 每模型 216 次新 forward，reference/repeat/adapter 完整操作数精确一致 | 三模型已验收；9B 待执行 |
| **DEV72 分片验证** | [0.8B](Native-DEV72-Shard-Validation) / [2B](Native-2B-DEV72-Shards) | 每模型 72 次新计算，单卡分片与参考精确一致 | 已验收；尚无跨卡或加速结论 |
| 长上下文与配置复用 | [0.8B](Native-08B-Configuration-Reuse-DEV) / [9B](Native-9B-Long-DEV) | 三长度×三路径验证完成；配置复用路径有真实数值证据 | 已验收；不等于全基座迁移完成 |
| [评测 profiling](DEV-Evaluation-Profile) | 1024 问、单卡 | 5.133668 问/秒/卡（1 卡，reserved 7.810547 GiB）；同步 trace 解析有显著额外开销 | 已测量；开销比不作提速比 |
| [异步解析与具名 forward](DEV-Named-Forward-Profile) | CPU/NPU 分离 | 已验证释放后 CPU 消费与逐 forward 归属 | 已验收；端到端提速仍待同负载实测 |
| [原生同负载性能比较](Native-2B-Matched-Performance) | 2B Base，reference / adapter | 真实6516问输入与执行包已准备；尚无计时结果 | 独立审查中 |
| [编码复用／长度分桶](Evaluation-Efficiency) | 优化探针 | 编码复用收益不稳定；分桶未通过零容差 | 尚无可发布的稳定生产提速 |
| [失败恢复](Runtime-Recovery) | 9B / diffchip / PT2 | 三项失败均已真实释放，失败来源保留；9B、diffchip 已续跑 | PT2 恢复待完成；故障根因未证实 |
| [自动队列与接续](Experiment-Queue-and-Dependencies) | 配置化调度、CPU 异步消费 | 已有真实接续；完整 DAG 自动派发仍未部署 | 需增加可执行队列深度 |

## 下一步与决策

优先完成正在运行的 9B 完整 TEST、QO 和 diffchip DEV，推进 PT2 续训；CPU 同步消费结果、补齐正式成员，随后完成 campaign 和同 TEST 训练收益验证。监控由脚本按事件／600 秒执行。

当前无需新增业务决策。LoRA 保持单卡；新增多卡推理遵循已确认的空闲资源与队列条件。

[详细指标与协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [数据覆盖](Dataset-Coverage) · [端到端审查](System-Review) · [研究状态与计划](Research-Status-and-Plan)
