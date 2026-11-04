# Jev-bench ordinal 公共 TEST：Qwen 固定基座

状态更新（2026-11-04 11:46 UTC）：HelpSteer2四规格均已实际启动，0.8B／2B于11:32、4B／9B于11:43分别使用chip5／1／2／0；STS-B2B于11:43在chip6启动。其余三项STS-B由CPU准备队列等待各自真实前任释放后生成资源包；HelpSteer2 0.8B／2B保存结果已独立验收；其余结果待核验。固定Qwen3.5 Base 0.8B/2B/4B/9B，在已镜像Praveenrajus/jev-bench的HelpSteer2 verbosity、STS-B各1000个public TEST上进行直接驱动比较。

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
| HelpSteer2 verbosity | 已验收，accuracy16.7% | 已验收，accuracy15.5% | 已启动，结果待验收 | 已启动，结果待验收 |
| STS-B | 已于11:50:27在chip5启动 | 已启动，结果待验收 | 等真实资源包审查后接续 | 等真实资源包审查后接续 |

预注册原版于NPU启动前以Wiki提交d6fdd54发布；本次仅原位更新执行状态，冻结公式和人口不变。独立精确执行审查、原始来源身份和目标175可见性核验通过后，父智能体方可使用已有启动器；资源绑定不是占卡，不是结果接受。

## 已验收结果与限制（2026-11-04）

| HelpSteer2模型 | Accuracy | Argmax MAE | Expected-index MAE | Normalized RPS |
| --- | ---: | ---: | ---: | ---: |
| 0.8B Base | 16.7% | 1.091 | 0.552943309 | 0.149852795 |
| 2B Base | 15.5% | 1.119 | 0.710356389 | 0.150557378 |
| 常数grade2描述性对照 | 61.9% | 0.463 | — | — |

两模型明显低于常数对照，预测集中grade3。完整原始映射、保存读数算术与生命周期复核未发现差异，但不能因此将原因直接归于模型能力；CPU坏例诊断正在分析等级语义、驱动和读出偏置。常数来自当前TEST人口诊断，不是训练得到的留出成绩。冻结协议不改，后续优化需独立DEV设计与预注册；不声称训练收益。
