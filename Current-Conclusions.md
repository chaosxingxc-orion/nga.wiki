# Current Jev experiment conclusions

共享运行快照截至 **2026-11-01 13:44:47 UTC**，另含 **13:42:59 UTC 的正式 DEV 启动现场验证**；包含 seed2 训练后验收、QO 衔接修复和 PT v6 独立复审结论。本页汇总已保存证据，不是实时监控。

正式 K1 seed2 已于 **13:11:17 UTC 完成 3116/3116 步**，真实终止标记 exit=0，保留容器及镜像身份已核对。单芯片训练记录吞吐约 884.03 tokens/s（不含启动/checkpoint 开销），峰值预留显存 6.709 GiB。训练后独立审查六项全部通过，主会话核对 228 项证据及 14 份采集文件；372 个 F32 张量、10,822,656 个参数完成结构和有限值检查。第一次采集因资源释放标签不匹配失败；仅修正标签的新版本经独立审查后完成第二次采集，旧失败原样保留。

**正式 seed2 DEV 已启动。** 精确执行审查通过，主会话核对 86 项文件哈希，并现场确认芯片 1 空闲、无容器冲突、镜像匹配后启动。13:42:59 UTC 定向验证确认保留容器正在运行、仅映射芯片 1；日志、心跳、终止标记和恢复命令持久保存在 Ceph。评估绑定本次训练及实际 adapter，范围为 DEV/calibration/Track T；尚无本轮完成指标，也不读取 TEST。此前训练到评估存在交接空档，此次启动不证明全机持续满载。

13:44:47 的共享快照记录两路训练、五路推理，无新增失败或停滞；芯片 3 仍空闲。PT seed3 与 Instruct K0 的读出各达到 148,542/148,542，CPU 报告已成功结束，Instruct 预检也已 exit=0。七成员汇总已生成成功终态，主会话核对终态、队列/请求/成员绑定及三个输出文件哈希；**实际汇总的独立来源与数值验收仍待完成，尚未选定候选**。正式 seed3 仍等待芯片 4 完整 **4B → 9B 训练/评估 → 9B K0** 链释放。常规模型巡检保持 600 秒；完成事件的定向验证另行处理。

**QO 后继队列尚未准入。** v6 已实现受保护 CPU 运行环境与有界释放协调，独立复审仍发现两处实际衔接错误：后继生产者/消费者对 Python 隔离参数的要求不一致，且消费者固定了旧 DEV 执行文件路径。v7 修复已交付，包含生产者到消费者的正例、19 项负例和 14 项回归，正在独立复审；这些检查不代表生产数值准入。当前 DEV 使用自身冻结执行实现，不追溯改接新协调器。CPU 准入与评估异步；若未能在约定交接窗口完成，拒绝本次 QO 交接并及时释放资源，不无限占住空闲 NPU。

**PT observer 尚未部署。** v6 的启动字节码与额外继承文件描述符修复已通过限定独立复审，主会话核对 27 项直接证据。原始 CPU 运行环境采集的一次完整扫描有 81,039 条记录，计数和目录映射获验证；续跑探针发现已删除成员仍残留在数据库中的问题，v7 将修复当前成员与历史记录的区分。完整运行环境和消费者依赖仍未验证完毕，不签发生产 AUTH/SIGNAL。三个工作槽现分别负责 QO v7 独立复审及当前评估后接续方案、PT v7 完善和资格检查器 v3 修复，均不阻塞已启动的 DEV。

**2026-11-01 更正：**旧摘要 `low chips 7` 的 `7` 是芯片编号 7，曾误写为“7/8 芯片偏低”。原快照及全部实验指标不变；此更正不证明持续满载。

正式资格条款审计已完成，47 份输入/快照及 14 段原文已核对。资格检查器 v2 仍需修复合法 descriptor-relative 权重读取、评估配置与同一训练/种子绑定、R0 与已审查源码绑定三处问题。63 项检查包含缺陷复现，不能当成就绪通过。DEV 执行审查对本次精确配置已额外核对训练/种子绑定；资格检查器 v3 正修复通用路径，不能将一次精确配置通过当作通用缺陷已解决。

**完整重复训练的证据缺口。** 已登记的 seed2 异芯片完整重复训练和同芯片顺序重复训练，在本次核对的当前代证据中尚未得到证明；step3000 起始的 20 步恢复检查不能替代完整训练后的 DEV 准确率/翻转率底噪。两次重复均不进入候选的种子均值，也不参与打破平局。异芯片底噪用于已明确登记的替换比较，同芯片结果只报告，即便数值更大也不改作门槛。当前 seed2 位于芯片 1，历史分配为原始/同芯片/异芯片 2/2/3；启动重复训练前须明确本代物理芯片映射及预登记时序。此缺口不撤销现有训练许可，不新增 K1 对 K0 的正 CI 或 TEST 门槛；底噪宽泛条款对 K0 防回退的适用性仍需在资格审查中明确。R0 配置重评分仍是采用时的既有依赖，不能以 Base K0 预检替代。

## 科学结论与不变判定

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

D1 remains the current 38-cell reference scope; it is not expanded. Internal experiments will build a separate NxM product: N model sizes (first Qwen3.5-0.8B, then 2B, 4B and 9B) × M frozen tasks (Kev decision/transfer, Typed, JEVal and later gap datasets). Every cell uses the same harness, test lock, paired decision-level metrics and resource evidence; missing cells are `blocked`, never zero.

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

## Execution priorities and decisions

1. **保持当前队列。** 正式 K1 seed2 训练已完成，DEV 已运行；逐候选 K2、4B/9B 和工程控制继续；seed3 提前准备独立 service/admission，等芯片 4 完整链释放，不能借 seed2 票据或重启现有任务。
2. **完成正在运行的 K1 DEV。** 芯片 1 持续执行 DEV/calibration/Track T；在真实成功终态后异步重建报告、核对来源与资格，不将 DEV 读数称作 TEST 收益。
3. **在 K1 评估仍运行时完成 QO 准备。** v7 衔接修复须重新独立验收；K1 评估执行身份一冻结，即 materialize 精确 QO generation 并做一次真实完整数值 admission，不等评估完成。释放后消费绑定收据并保留实时来源/资源检查，不把完整数值校验重新放回释放后路径。芯片 1 顺序为 K1 train → K1 eval → QO train，CPU 分析异步。
4. **补齐 PT 部署条件。** 保留 runtime v6 的限定复审通过，修复采集续跑成员清单并完善 v7 真实部署环境，补齐完整 runtime/consumer closure 和实际部署验收；Instruct K0 报告/预检已成功结束；核验既有完整来源及完成身份后，再生成 PT 自身正式计划与完整 CPU 准入，不追溯补造历史进程认证。生产者离线技术 PASS 不等于 observer 部署。
5. **独立推进 K2 诊断。** 下一空闲工作槽优先审查 v4 修复，并核对其精确历史前驱与当前 Instruct 完成记录是否属于同一运行；真实完成见证及准入通过后，再考虑使用空闲芯片 3 执行保留张量方案；不阻塞当前 K1。逐候选 K2 的恢复消费者/正式 launcher 仍有仅支持 K1 的缺口，若 DEV 支持继续采用，须补齐对应恢复、破坏对照、重建和精确计划，不能移植 K1 资格。
6. **资格、选择、FINAL、同 TEST 依次完成。** 使用新正式 DEV 证据，完成 K-floor/K-align/K0 guard、原有控制与成对判定、跨芯片底噪适用性/实际证据及完整成员清单。较大尺寸各自完成协议，锁定选择后再按同 1200/656 TEST 人口报告收益、配对 90% CI 及校准/文献口径差异。无额外 DEV gate。
7. **业务与 RL 后置。** 保持原范围，不新增生产集成或修改指标。root 负责 canonical 记录、验收与发布；只在有意义的里程碑更新远程结论，重复过程保存在本地档案。

No new owner decision is required. Reference scope stays at 38 cells; compute has no budget cap; production integration and new scope remain excluded. Preregistered metrics, thresholds and negative conclusions are unchanged. Existing queues continue without restart. Root owns canonical records, acceptance and publication.

## Evidence and archive

- [Latest baseline](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md), [increment](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-INCREMENT-2026-10-31.json), [E39 accepted re-audit](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-DATED-REAUDIT-LATEST.json), [source locations](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-SOURCE-LOCATIONS.json).
- [Metric supplement](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/R3-REFERENCE-METRICS-SUPPLEMENT-2026-11-01.md) and [convention differences](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/R3-REFERENCE-METRICS-CONVENTIONS.md) remain prospective candidate-output definitions, not published candidate TEST results.
- Pre-publication pages are archived byte-for-byte at `.local/archive/2026-11-01/conclusions-consolidation-1221/`. Exact input bytes, hashes, review/root-decision identities, historical measurements and consolidation validation are local under `.local/preparations/current-report-wiki-consolidation-20261101-v1/` (`INPUTS.json`, `EVIDENCE-INDEX.md`, `HISTORICAL-MEASUREMENTS.md`, `validation/`). The older `conclusions-before-consolidation-0326` archive remains historical evidence.

Repeated timestamps, PIDs, repair/test counts and superseded progress tables are archived, not current authority. Old failed reviews remain failed. Root reconciled source changes and refreshed the saved runtime snapshot before publication. No current status is inferred from an old progress counter.
