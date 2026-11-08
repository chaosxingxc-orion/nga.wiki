# H2：冻结的同TEST评测方案

**状态：2026年11月9日06:10北京时间，在H2 DEV/TEST结果出现前冻结。** 独立Astra审查接受范围、指标和统计口径，主会话已记录不可变冻结。该状态不等于测试已获执行准入、推理已启动或训练收益已成立。

规范性全文与冻结凭据已经发布主仓，提交503114b：
- [完整同TEST预注册](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-H2-SAME-TEST.md)
- [冻结时间、成员与来源](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-H2-SAME-TEST-FREEZE.json)

| 维度 | 冻结内容 |
| --- | --- |
| 新成员 | Qwen3.5-4B-Base K2，seed2与seed3，终点均3116 optimizer updates；无论DEV结果好坏均保留成员 |
| 主要对照 | 每seed相对自身4B Base、相对同seed既有K1；复用已验收的三组历史对照，保留其原始身份 |
| TEST人口 | decision-v7 clean1200、variants240；transfer-v4 clean656、variants108；不改split、过滤或重生成变体 |
| 校准 | decision calibration1148；仅在校准集拟合operator；禁止用Base/K1拟合值替代H2 |
| 完整测量 | 每adapter九组逻辑面板、7064 question-conditions；两adapter14128。真实同H2校准可验证复用时，新推理可减至每adapter5916，逻辑人口不变 |
| 指标 | raw与R0准确率、成对正确/翻转、NOTA两侧及false-NOTA、NLL、候选求和Brier、ECE10、固定控制和校准operator；准确率不冒充一致性 |
| 比较 | 两对照×两任务×raw/R0×seed2/seed3/固定双seed均值，共24个effect，全部保留 |
| 区间 | 继承精确历史10000次question bootstrap、固定随机种子20261030；先在问题内平均固定seed，再重采样 |
| 区间解释 | 90% marginal conditional question-bootstrap descriptive interval；固定seed/artifacts；24项比较未经多重性调整。不作同时覆盖、随机seed总体或挑选显著单元的结论 |
| 参考文献对齐 | continuation T=1、原生Kev pointer及其温度、发布者聚合指标分别列出；无对应逐题证据，不作成对参考优胜声明 |
| 执行顺序 | 静态配置提前准备；训练/发布与功能DEV证据齐备后独立准入；每adapter一次模型加载、逐项恢复；NPU释放后CPU评分，CPU与后续推理异步 |

当前状态：同TEST配置化接入已启动开发，独立审查已排队。旧评测实现写死了十二成员，不能把新H2成员伪装成K1。训练终态、真实发布/DEV凭据、最终执行配置及访问准入仍未到齐，尚无H2 TEST读数。

既有H2 DEV合取标准不变。描述性TEST结果不能抹去DEV失败；不得选择最好seed、修改checkpoint、根据TEST调参或自动宣布H2可替换K1。

[H2训练与DEV](RC1-Candidate-Loss-DEV) · [研究状态与计划](Research-Status-and-Plan) · [当前结论](Current-Conclusions)
