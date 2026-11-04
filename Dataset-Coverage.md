# 数据集覆盖：当前结论与执行顺序

## 2026-11-03 状态更正：BEV numeric_temporal 公共 TEST 已闭合

BEV `numeric_temporal` 公共 `test` 已完成四个固定基座规模的同口径推理与独立结果重建：Qwen3.5 0.8B、2B、4B、9B，均为 3,329 行、6,518 个问题，保留 24 个重复请求，使用本地 `bev-local-typed-exact-release-test-v1` 协议。9B 独立重建通过，结果为 3,980/6,518（61.061675%）；choice 1,838/3,002（61.225849%），noul 1,888/2,835（66.596120%），score 254/681（37.298091%），score index MAE 0.963289，归一化误差 0.309227。四个规模均为直接驱动固定基座比较，不是 LoRA 训练收益，也不是 AnyJev 原生协议复现。

这项完成不改变 D1 历史覆盖统计：仍是 38 个模型×数据集单元、36 个有结果、2 个 Open-Jev×JEVal 单元 blocked/null；BEV 是新增的同协议面板，不应被计作四个独立数据集。AnyJev default 的 46,320 问题人口、原生标签读出和 numeric_temporal 本地 typed 协议继续分列。9B 的独立审查为继承模型复核，不是显式 Astra/Fable 审查；训练候选 TEST 和科学接受仍关闭。

本次更正取代旧页中“BEV 尚未验证问题分母、未产生指标”的准入阶段状态，历史登记留在版本记录和本地档案。新增其他来源仍须逐项完成来源、重叠、原生公式、adapter/scorer 和独立准入，不能因 BEV 完成而宣称覆盖矩阵已完整。

更新：2026-11-03 UTC。此页汇总覆盖结论；逐次审计和执行过程留在本地。详细接入表见[覆盖计划](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/24-dataset-coverage-expansion-v10-20261102.md)。

## 当前判断

截至2026-11-04本轮复核，近期四规模×13面板共52格，47格已验收；ARC四格推理/评分完成待复核，skills9B运行。历史36/38是异构登记清单，不能当完整笛卡尔积；四个Qwen规模也不代表各参考模型已覆盖共同数据集。

仅Jev-bench的22个登记面板，还有15面板×4规格＝60格尚未完成这条实验支线。StrategyQA closed/grounded八静态包已构建，其中六包独立审查完成并于13:33–13:34 UTC真实启动，预注册先行发布；SST5、Yelp5、HelpSteer helpfulness十二格进入下一波CPU准备。ordinal准备包尚未运行，StrategyQA尚无已验收数值结果。

另外十面板存在具体功能/协议缺口：Banking77、CLINC150、MASSIVE、LEDGAR、GoEmotions的大候选集；部分任务的软标签；FEVER/Civil Comments的显式Noul定义；以及实际构建发现MMLU重复选项文本会被当前协议跳过的问题。MMLU保留1000条人口，未删掉问题行。适配器缺口按面板独立处理，不阻塞可运行任务。

模型轴仍需补六参考模型对共同任务的逐格适用性。历史六模型×16数据集键机械展开的96格只用于定位58个未登记关系，不是新增准入范围或有效完成率分母。来源、模型、协议缺口分别登记，不能把未评估关系直接标为不适用。

现有实际评测范围偏窄，尚不足以证明 Jev 训练方案在业务目标下的广泛收益。D1 的 **38 个模型×数据集单元，36 个有结果、2 个 blocked/null** 保持不变；它不是 38 个独立数据集，也不是完整 NxM。

冻结基线包含 Kev 的 decision-v7、transfer-v4、hard-v1、documents-v1、devtools-v1；Nimble 的 aegis2、civil_comments、MASSIVE 英/德、PAWS、SummEval consistency/relevance；Typed Decisions、Open-Jev 原生测试，以及 JEVal 和 Open-Jev OOD 增量。语言、mask、温度、评分维度与同源版本不能直接相加为独立数据集数。

先前的 v9 元数据审计登记了 **12 个来源，12 个 needs_review，0 个 ready_for_inference**。该数字仅描述当时这批扩展来源，不代表已有 D1 任务不可运行，也不覆盖后续已完成的 BEV 增量。旧文档的“45–55 来源／150+ 面板”没有完成逐项去重核实，不作为当前覆盖数量或执行目标。

2026-11-02 具体面板核对：Jevals 0.1.0 Banking77 的上游是 `mteb/banking77`，固定 revision `18072d2685ea682290f7b8924d94c62acc19c0b2` 的 TEST，公开 suite 为 **300 个 item、77 个 nominal 选项、5 次重复**，1500 次请求不是 1500 个独立样本。当前 decision-v7 训练 manifest 已登记 1000 个 `kev-banking77` 问题，因此这个面板可以用于参考协议对齐，不能称为未见来源迁移；具体 item 重叠尚未验证。来源、schema、选项顺序算法和许可元数据已固定，原生 Decision Score/scorer、上游版本匹配、adapter 和 item 去重仍待完成。方法页请求返回代理提示页，未取得权威公式，面板仍为 `needs_review`。本轮未运行该面板推理，也未产生模型指标。

## 扩展优先级

2026-11-02 执行修订：当前同时存在**实际评测覆盖窄**和**新增面板准入缓慢**两个问题。扩充名称清单不能解决后者。接下来的工作分为两条：补齐现有任务上相同模型的直接驱动对比；并行接入能够增加能力证据的新任务。Banking77 保留为原生协议对齐工作，因当前训练已含该来源，不优先用它证明未见来源泛化。下一批优先准备数字/时间规则、unknown/OOS、有序等级与扰动任务，中文专家定义缺口随后单独构建冻结数据。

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

## 本次落实到具体面板的进展

BEV `numeric_temporal` 的本地 typed adapter、scorer、公开 TEST 固定入口和独立结果重建已完成。固定 TRAIN 为 16,477 行、32,848 问题（choice 15,002 / noul 14,369 / score 3,477）；公共 TEST 为 3,329 行、6,518 问题（choice 3,002 / noul 2,835 / score 681）。TEST 人口与 24 个重复请求已从原始 Parquet 独立重建，四模型请求与 gold 字节一致。它仍是发布者训练混合的留出部分，不能在来源重叠未完全闭合时声称当前模型的未见来源泛化。

已核实的限制会直接影响实验设计：发布者的 28/172 计算类型与呈现组合留出不是规则族留出；公开 schema 缺少来源/规则族映射和可用 pair ID。`counterfactual_15k` 虽声称包含配对，公开 Parquet 也省略了 pair ID，不能直接报告决策级配对一致性。

AnyJev 原生 mapper 与 summarise 已在发布人口上重放：default 为 24,386 行、46,320 问；numeric_temporal 为 3,329 行、6,518 问，实际均无过滤，分别保留 9/24 个重复。原生标签 token logits 读出与本地候选分支评分不同，不能把本地成绩改名为原生复现。default 原生 NPU loader、生命周期、数值验证和四规模全人口推理均已完成并独立验收：0.8B/2B/4B/9B 各 46,320 问。counterfactual 四规格已完成全量独立验收；hard四规格已验收，skills仅9B尚未完成结果验收，不能由 default 完成外推；缺失 Jevals Decision Score 公式仅阻塞该综合分复算，不阻塞其他已定义协议。

9B CPU 报告 SHA256 为 `a8b0e3adc00714e58364c747f21c3a9c59405c1510a224014e1b635ffeb7f8a2`；详见[公共 TEST 9B](BEV-9B-Public-TEST)与[完整参考表](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)。四规模面板构成一个新增任务的模型对比，不表示其他能力缺口已经补齐。
## 接下来三个可验收里程碑

| 里程碑 | 实际交付 | 完成判据 |
| --- | --- | --- |
| M1：首个新增任务产生可比结果 | BEV numeric_temporal 本地协议下四规模公共 TEST 已完成；后续补原生协议与下一任务 | 本地协议部分已完成，不能升级为原生 AnyJev 复现。其他任务按各自准入独立推进 |
| M2：缺失能力逐项有承载任务 | 数字/规则、unknown/OOS、ordinal、扰动一致性、中文定义理解各有具体任务契约 | 每项列清楚已覆盖、可运行、待审或阻塞；一致性任务必须有合法配对及应改变答案的判别对照。契约数量不当作实验完成数量 |
| M3：形成共同任务矩阵，再讨论训练配方 | 对准入任务补齐选定模型的直接驱动结果，单列不兼容/blocked 单元和不同评分口径 | 同任务、同 split、同协议的模型对比可复核；据此确定下一代训练混合。新训练候选最终 TEST 仍遵循 DEV 选择与冻结流程 |

这是增量执行顺序与验收约束；已完成部分明确标记，其余不算结果，也不是新增算力预算。具体任务与 defect registry 的对应沿用[覆盖计划中的映射](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/24-dataset-coverage-expansion-v10-20261102.md)。

## 怎样变成实际实验

1. 每个面板独立固定来源版本与文件 hash、原生 split、input/target、许可、训练重叠与 TEST 暴露记录，并实现 adapter/scorer。固定原生公式和分母；原生公式不可得时明确标注未核实，另行预注册本地协议及分母，不宣称原生复现。缺失字段写具体阻塞项。
2. 通过准入的面板独立进入任务队列。无需等所有 P0 完成后才准备 P1；同一数据的重复包装不占新的覆盖名额。
3. 固定模型与协议的公开参考 TEST 推理可以先行汇报。新训练候选则须先完成 DEV 选择和校准，再冻结最终 TEST 计划；两者不互相串行阻塞。使用公开测试反馈选择后续方案时，明确其暴露状态和泛化声明范围。
4. NPU 持续消费已就绪任务；CPU 同时推进来源核实、评分、独立审查和报告。监控保持约 600 秒或终态事件触发。
5. 每个 milestone 刷新本页与[参考指标入口](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)。新增数字必须来自实际报告；历史读数不变。三天以上过程文件按既定规则归档。

当前无需用户再次决定是否扩展，也无需重新设置算力预算。下一里程碑看的是新增面板实际通过准入、进入推理并产出可比结果，而不是清单中增加了多少名称。
