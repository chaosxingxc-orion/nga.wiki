# H2公共接口因素诊断：已接受的负工程结论

2026-11-08。导入路径修复后，两独立baseline进程各1更新和自动CPU消费完成，真实卡5释放；Sol独立复算与Astra对抗式复核完成。**接受有限描述性与负面工程发现；原数值门限未通过，不采用优化。**

| 类别 | 冻结归一化最大距离 | 原门限 | 结果 |
| --- | ---: | ---: | --- |
| loss | 0 | 0.001 | 门限内 |
| gradients | 0.02146762883831491 | 0.001 | 超限 |
| Adam moments | 0.026232716989883827 | 0.001 | 超限 |
| parameters | 1.9995000048885379 | 0.0001 | 超限 |

距离为max(abs(a-b))/max(1e-8,max(abs(a)),max(abs(b)))，不是逐坐标相对误差。参数最大绝对差仅7.99799363448983e-06，但其分母为3.999996806669515e-06，所以归一化距离接近2；不因此放宽门限。loss完全相等不能证明梯度或更新一致。

目标layer9 gate_proj LoRA-B在问题1/chunk0的公开输入、原始/重计算输入和此前累计梯度一致，但反向传入的公开cotangent及之后累计梯度不同。CPU float64公开因素乘积加bf16舍入、float32累加的描述性近似，匹配147443/147456个跨repeat梯度差坐标，仍有13个残差；残差L2/观测差L2为0.003090971843162393。问题0另有9个两repeat相同、相减后抵消的单次残差。

这些证据把下一问题收窄到目标cotangent差异的来源，但没有证明原生算子保存操作数、内核/归约/舍入或dropout根因。问题5仍有6个不同前向分数，因此不能说全部前向完全相同，或根因只发生在反向。不得把描述性拟合率解释为因果解释比例。

固定范围：Qwen3.5-4B-Base，seed2/派生seed2000006，cursor0，两独立进程各1更新，12展开问题/18chunk，496个可训练张量，bf16、dropout0.05，固定RC1。目标因素仅覆盖一个模块、问题0/1的chunk0；没有候选优化臂，没有TEST数据或训练收益结论。23项实际源摘要匹配；原分析中的24项为计数笔误，本页采用审查纠正值。

实际producer于04:48:46至04:53:15 UTC运行，CPU在释放后04:53:25至04:53:39执行。2,977项比较独立复算一致；CPU exit0只代表比较执行完成。新诊断不改变卡2/3正式H2配置，也不阻塞独立公共TEST。

独立审查允许发布的原文如下，完整边界见[审查JSON](RC1-H2-Public-Factor-Review.json)：

> The repaired public-interface diagnostic completed two independent baseline processes at seed 2 (derived seed 2000006), cursor 0, one update each. The retained producer terminal, physical-chip-5 release and subsequent CPU consumer are bound to the accepted repair. Under the unchanged normalized max-distance metric, loss distance is 0, gradient distance 0.02146762883831491, Adam-moment distance 0.026232716989883827 and parameter distance 1.9995000048885379. The corresponding ceilings remain 0.001, 0.001, 0.001 and 0.0001, so the numerical disposition is INCONCLUSIVE_BASELINE_CEILING_BREACH. At layer-9 mlp.gate_proj LoRA-B, question 1 chunk 0 has equal measured original/recompute public inputs and equal prior accumulated gradients across repeats, but unequal public output cotangents and subsequent accumulated gradients. The descriptive CPU float64 public product with bf16 rounding and float32 accumulation matches the cross-repeat gradient difference on 147443 of 147456 coordinates; 13 remain unequal, with residual L2 / observed-difference L2 = 0.003090971843162393. Question 0 has nine identical per-repeat surrogate residuals that cancel across repeats. These observations support a limited local algebraic account and a negative baseline-repeatability finding. They do not identify the cotangent discrepancy's origin, native saved operands or kernel cause, and do not establish training equivalence, optimization safety, speedup or release promotion.

[当前结论](Current-Conclusions) · [H2实验](RC1-Candidate-Loss-DEV) · [最新计划](Research-Status-and-Plan)。
