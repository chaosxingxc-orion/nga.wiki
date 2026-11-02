# 数据集覆盖：当前结论与执行顺序

更新：2026-11-02 UTC。此页汇总覆盖结论；逐次审计和执行过程留在本地。详细接入表见[覆盖计划](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/24-dataset-coverage-expansion-v10-20261102.md)。

## 当前判断

现有实际评测范围偏窄，尚不足以证明 Jev 训练方案在业务目标下的广泛收益。D1 的 **38 个模型×数据集单元，36 个有结果、2 个 blocked/null** 保持不变；它不是 38 个独立数据集，也不是完整 NxM。

冻结基线包含 Kev 的 decision-v7、transfer-v4、hard-v1、documents-v1、devtools-v1；Nimble 的 aegis2、civil_comments、MASSIVE 英/德、PAWS、SummEval consistency/relevance；Typed Decisions、Open-Jev 原生测试，以及 JEVal 和 Open-Jev OOD 增量。语言、mask、温度、评分维度与同源版本不能直接相加为独立数据集数。

最近的 v9 元数据审计登记了 **12 个来源，12 个 needs_review，0 个 ready_for_inference**。该数字仅描述这批扩展来源，不代表已有 D1 任务不可运行。旧文档的“45–55 来源／150+ 面板”没有完成逐项去重核实，不作为当前覆盖数量或执行目标。

2026-11-02 具体面板核对：Jevals 0.1.0 Banking77 的上游是 `mteb/banking77`，固定 revision `18072d2685ea682290f7b8924d94c62acc19c0b2` 的 TEST，公开 suite 为 **300 个 item、77 个 nominal 选项、5 次重复**，1500 次请求不是 1500 个独立样本。当前 decision-v7 训练 manifest 已登记 1000 个 `kev-banking77` 问题，因此这个面板可以用于参考协议对齐，不能称为未见来源迁移；具体 item 重叠尚未验证。来源、schema、选项顺序算法和许可元数据已固定，原生 Decision Score/scorer、上游版本匹配、adapter 和 item 去重仍待完成。方法页请求返回代理提示页，未取得权威公式，面板仍为 `needs_review`。本轮未运行该面板推理，也未产生模型指标。

## 扩展优先级

下表是接入计划，不是已完成结果；原生指标必须从各来源 scorer 核实后冻结。

| 优先补齐的能力 | 具体候选 | 评测重点与边界 |
| --- | --- | --- |
| 跨来源 typed decision 与完整消息路由 | Praveenrajus/jev-bench、Hanno-Labs/decision-bench、akhilaaa3/decision-bench、DMB 的 Banking77/CLINC150/NLU++ | 原生 accuracy/F1；完整消息与二元问题分母分别列；查与现有 transfer/Nimble 重叠 |
| boolean、nominal、ordinal 的共同模型对比 | Jevals 的 Banking77/PubMedQA/HelpSteer2，Applied ML 中已公开的对应面板 | 分类、相关性、MAE、概率评分分表；不把类别标签机械转换成有序等级 |
| unknown、拒答、先验变化与校准 | CLINC150/OOS、TDM prevalence-shift、Jev OOD calibration | known/unknown、no-shift/shifted 分表；阈值只在 DEV/calibration 选择 |
| 数字、日期、例外规则与状态变化 | BEV numeric_temporal/counterfactual、DecisionPivot core、This-That complex | 难度分层；等价配对与应改变答案的判别配对同时具备 |
| 改写、候选顺序、层级和排序稳定性 | DecisionRobust text、System-One coherence、ORDER BY | paired flip、stable-correct/stable-wrong、排序指标；accuracy 不能替代一致性 |
| 多语言与定义理解 | Korean JEV、Eikos，后续自建中文规则/等级定义 | 按语言和来源分列；韩文或英葡西结果不能代替中文证据 |

`fstandhartinger/jevbench` public-231 与 `Praveenrajus/jev-bench` 分别登记，不能把两者视作同一来源。图像、视频、网页动作和闭环任务保留在独立矩阵；真实业务集成仍不在本阶段。

公共任务尚未充分承载中文专家定义的等级、证据 support/conflict/missing、规则版本变化、unknown/fallback 和升级要求。这些需要受控的自建任务验证；当前不能宣称已经取得真实业务收益。

## 怎样变成实际实验

1. 每个面板独立固定来源版本与文件 hash、原生 split、input/target、原生公式和分母、许可、训练重叠与 TEST 暴露记录，并实现 adapter/scorer。缺失字段写具体阻塞项。
2. 通过准入的面板独立进入任务队列。无需等所有 P0 完成后才准备 P1；同一数据的重复包装不占新的覆盖名额。
3. 固定模型与协议的公开参考 TEST 推理可以先行汇报。新训练候选则须先完成 DEV 选择和校准，再冻结最终 TEST 计划；两者不互相串行阻塞。使用公开测试反馈选择后续方案时，明确其暴露状态和泛化声明范围。
4. NPU 持续消费已就绪任务；CPU 同时推进来源核实、评分、独立审查和报告。监控保持约 600 秒或终态事件触发。
5. 每个 milestone 刷新本页与[参考指标入口](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)。新增数字必须来自实际报告；历史读数不变。三天以上过程文件按既定规则归档。

当前无需用户再次决定是否扩展，也无需重新设置算力预算。下一里程碑看的是新增面板实际通过准入、进入推理并产出可比结果，而不是清单中增加了多少名称。
