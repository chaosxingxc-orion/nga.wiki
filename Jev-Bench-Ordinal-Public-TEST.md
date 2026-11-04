# Jev-bench ordinal 公共 TEST：Qwen 固定基座

状态更新（2026-11-04）：HelpSteer2 verbosity与STS-B各四规格、共八项固定基座公共TEST结果均已完成独立全量保存读数复算与证据核验。固定Qwen3.5 Base 0.8B/2B/4B/9B，在已镜像Praveenrajus/jev-bench的两个面板各1000个public TEST上进行直接驱动比较。协议为下述本地ordinal统计，不是训练收益或Jevify端点等价。

## 目的、假设与边界

关联survey §2.2.4 defect17（定义驱动level读出与ordinal compression）。检验相同输入、等级定义与统计协议下不同模型规模的表现，不预设规模单调收益。原样保留ordinal类型与每个等级定义：verbosity为0 succinct至4 verbose共5级，STS-B为0完全不同至5等价共6级。无约束TEST查表可完美，常数中位数可利用分布，因此本轮仅报告固定人口描述性基线，并列总体gold中位数常数读出的accuracy/MAE对照；不将结果解释为定义泛化、不变性或系统级业务收益。定义变化且答案应变的判别配对须另行预注册，不在本轮宣称已覆盖。

## 数据与分母

来源：已下载Praveenrajus/jev-bench发布者test.jsonl，HelpSteer2 verbosity 1000行、STS-B 1000行。所有行和ordered criteria保留，无过滤/截断。派生Parquet仅将原始state/question/label/id转为已有工程schema，逐行映射可重建；不是BEV数据。HelpSteer2 test在本发布train/validation中无exact state/request重叠；STS-B有4行与train、2行与validation重叠和1个test重复，保留原分母并明确不能称source-disjoint。此检查不代表基础模型预训练无污染。

## 执行与冻结评价

直接驱动协议沿用已验收Transformers full-label，fp32、HF32关闭、batch1、每问题一次forward，候选标签token受限概率；最大长度8192且完整render检查，无截断。模型参数不改，无LoRA，不使用TEST选温度/阈值/提示。保持单卡独立任务并行，释放NPU后CPU四线程评分，生命周期/原始保存读数校验不变。

以下均为本项目明确冻结的本地统计，不能称Jevify端点或原生scorer等价：

| 指标 | 公式（等级索引y、受限概率p） |
| --- | --- |
| Accuracy | first-argmax(p)==y的比例，完整1000分母 |
| Argmax MAE | mean(abs(first-argmax(p)-y))，等级单位 |
| Expected MAE | mean(abs(sum(j*p_j)-y))；不是期望绝对误差sum(p_j*abs(j-y)) |
| Normalized RPS | mean(sum_{j=0..K-2}(sum_{i<=j}p_i - 1[y<=j])²/(K-1)) |

Gold是hard label，无soft target。本地consumer首先用已接受的compact selected-logit算法逐条重建，再计算附加ordinal统计。first-argmax严格按原始候选顺序处理平局；缺失/非有限/人口错误失败，不补均匀预测。按固定本地公式可与原生文献公式核实后逐项对齐；未完成Jevify源码级等价前，原生文献数值单列，禁止称原生复现。

## 模型结果

| 面板 | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | --- | --- | --- | --- |
| HelpSteer2 verbosity | 已验收，16.7% | 已验收，15.5% | 已验收，31.6% | 已验收，35.0% |
| STS-B | 已验收，23.6% | 已验收，21.6% | 已验收，42.4% | 已验收，43.8% |

预注册原版于NPU启动前以Wiki提交d6fdd54发布；本次仅原位更新执行状态，冻结公式和人口不变。独立精确执行审查、原始来源身份和目标175可见性核验通过后，父智能体方可使用已有启动器；资源绑定不是占卡，不是结果接受。

## 已验收结果与限制（2026-11-04）

| HelpSteer2模型 | Accuracy | Argmax MAE | Expected-index MAE | Normalized RPS |
| --- | ---: | ---: | ---: | ---: |
| 0.8B Base | 16.7% | 1.091 | 0.552943309 | 0.149852795 |
| 2B Base | 15.5% | 1.119 | 0.710356389 | 0.150557378 |
| 4B Base | 31.6% | 1.212 | 0.657099273 | 0.134284801 |
| 9B Base | 35.0% | 0.966 | 0.597090074 | 0.117272213 |
| 常数grade2描述性对照 | 61.9% | 0.463 | — | — |

四模型的accuracy和argmax MAE均弱于常数对照；0.8B／2B预测集中grade3。完整原始映射、保存读数算术与生命周期复核未发现差异，但不能因此将原因直接归于模型能力；CPU坏例诊断结论见下节。常数来自当前TEST人口诊断，不是训练得到的留出成绩。冻结协议不改，后续优化需独立DEV设计与预注册；不声称训练收益。

## 当前诊断结论与下一验证（2026-11-04）

0.8B／2B分别84.0%／77.6%的预测落在grade3；gold grade2占61.9%，该类recall仅1/619与0/619。完整2000条保存检查排除样本丢失、候选顺序或下标错位、selected-logit算术差异。多数错误并非高置信度；词数与软读数仍有关联，不能直接认定模型完全缺乏语义理解。源对话marker子组差异不能解释全局失败。

尚未区分Base/chat模板兼容性、数字标签/位置先验、相对长度语义和受限答案形式。下一阶段仅在发布validation上制作模板×标签编号的2×2诊断，冻结128条诊断样本并保留372条后续确认，加入应改变答案的语义判别对照；目前只是准备中，未启动、未选择驱动。任何后续优化都保留旧TEST结果及暴露状态，不将新协议改名为纯性能优化。

## STS-B 已验收结果

| 模型 | Accuracy | Argmax MAE | Expected-index MAE | Normalized RPS |
| --- | ---: | ---: | ---: | ---: |
| 0.8B | 23.6% | 1.616 | 1.378102318 | 0.210381312 |
| 2B | 21.6% | 1.620 | 1.049575596 | 0.170985528 |
| 4B | 42.4% | 0.782 | 0.667237347 | 0.094263911 |
| 9B | 43.8% | 0.678 | 0.715295479 | 0.093595116 |
| 常数grade3描述性对照 | 20.3% | 1.322 | — | — |

0.8B／2B准确率高于常数对照，但argmax MAE更差；4B／9B两项均优于该描述性对照。9B的accuracy、argmax MAE和RPS优于4B，而expected-index MAE更差，不能将规模收益概括为所有指标单调改善。常数来自TEST人口，不是学习得到的留出预测器。保留四条train、两条validation exact-state重叠和一个TEST重复。最后两格独立复算2000条保存记录，发布复核4082个远程与1个本地证据hash；[精确结果](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-STSB-COMPLETION-2026-11-04.json)。未宣称训练收益、原生端点等价或具名Astra审查。
