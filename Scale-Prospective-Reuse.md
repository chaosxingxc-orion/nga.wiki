# 2B／4B／9B 保留训练产物的前瞻评测

2026-11-05：C1 范围条款与固定成员清单已通过独立 Astra 审查（53项检查），主会话复跑41项结构与元数据检查。该决策允许推进独立 CPU 证据重建；实际模型资格仍未通过。

固定成员为每规格 K1 seed2、seed3 的 step3116 未合并 LoRA 及同规格未训练 K0，共九成员。历史训练仍是工程训练；缺失的预先审查、K0顺序、效率与访问限制均保留，不因本次条款转成正式训练。已有 DEV 结果早于本次范围决策，不能改称预登记结果。

后续检验固定适配器相对自身基座的收益，按题配对、同时报告两种子与区间。保留常量和同模型去输入对照、失败及void结果；不依据TEST换种子、模型或阈值。CPU长度核查最长7505tokens且无评测截断，不等于适配器数值等价已验收。

C2来源重建、C3适用范围、C4配对统计及C5实际资格消费仍在推进；当前不授权TEST启动。

[完整条款](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/SCALE-PROSPECTIVE-REUSE-PREREG-2026-11-05.md) · [固定成员](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/configs/scale-prospective-reuse-roster-2026-11-05.json) · [生效验收记录](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/configs/scale-prospective-reuse-acceptance-2026-11-05.json)
