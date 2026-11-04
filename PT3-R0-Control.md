# PT3 / R0 对照结论

更新：2026-11-04。状态：运行、CPU消费与独立结果验收完成。

结论：允许报告本次单种子诊断结果；10条B-4均为 **not admissible**。这是原预注册的准入判定，不是执行失败，也不是训练收益通过。正式候选TEST与整场科学验收仍未授权。

复核范围：完整重建PT3和R0两边各307962条读出（三角色各102654），重新核验源人口、顺序、模型/训练身份、执行闭包、阈值拟合、全部指标与报告。重建报告与原CPU报告精确一致。另用独立标量softmax与累计质量决策公式、逐unit两两配对计数核验两边全部614924条读出；最大概率差0、top ties0；T1/T2准确数和T1 flip分母及分子均一致。共1848165项断言通过，数量不代表额外科学门槛。

PT seed3已完成3116步，使用同一Qwen3.5-0.8B Instruct基座；R0比较按预注册§6.3/§14.5采用完整group70训练侧拟合tau、全部heldout侧与旧R0 first-max tie规则。未使用R3的r3tau/selection halves替换此口径。结果来自已重评分R0，不是旧不合格分数。

20条B-1（每source/type的T1/T2 floor）均未达到constant+10pp，四个source级B1均false，因此十条B4都不准入。不能从某些正accuracy_gain挑选成训练收益；也不能把这个控制诊断新增为first-K1全局否决条件。双seed要求保留。

| Source / type | PT3 T1 correct/n | R0 T1 correct/n | PT3 flip pairs | R0 flip pairs | B4 |
| --- | ---: | ---: | ---: | ---: | --- |
| akhilaaa3-hard/boolean | 6/63 | 2/63 | 81/378 | 133/378 | not admissible |
| akhilaaa3-hard/nominal | 3/27 | 1/27 | 91/162 | 116/162 | not admissible |
| akhilaaa3-hard/ordinal | 0/30 | 1/30 | 106/180 | 112/180 | not admissible |
| akhilaaa3-medium/boolean | 18/31 | 1/31 | 47/186 | 60/186 | not admissible |
| akhilaaa3-medium/nominal | 7/22 | 4/22 | 55/132 | 58/132 | not admissible |
| akhilaaa3-medium/ordinal | 1/19 | 6/19 | 51/114 | 65/114 | not admissible |
| openjev-synth/ordinal | 1/2296 | 0/2296 | 9908/13776 | 9321/13776 | not admissible |
| typed-decisions/boolean | 250/561 | 275/561 | 563/3366 | 968/3366 | not admissible |
| typed-decisions/nominal | 149/558 | 113/558 | 1109/3348 | 1788/3348 | not admissible |
| typed-decisions/ordinal | 124/746 | 46/746 | 2232/4476 | 2384/4476 | not admissible |

异常检查：akhilaaa3-hard ordinal的0/30在T1和T2都被原始概率与独立决策重算确认；非缺行或非有限数。三个小样本B4单元保留below_min_n标志，不扩大结论。openjev-synth的1/2296相对0/2296只是标签/定义冲突任务中的描述性读数，不能称命名不变性收益。

生命周期：真实保留容器832fa5834e6d…，chip4，2026-11-03 03:09:15启动、13:13:26退出0；13:13:35.726065 UTC原claim对应释放。runtime、attempt/global host、supervisor_done、CPU与本次独立审查均退出0。实际Docker镜像、命令、设备数、启动/结束时间与原凭据一致。CPU启动意图为13:21:14 UTC，在物理释放之后；这证明释放后CPU处理，不证明接续无延迟。

性能（生产perf记录）：1卡，307962条新读出，scoring_seconds35920.341，8.573470870读出/秒/卡，11705.784647含padding token/秒/卡；reserved/peak6.111328125GiB。该计时是评分累计时间，不是完整wall time，更不是同负载加速比。

限制：独立标量审计从已保存label scores与概率重算，未重跑NPU或独立还原模型完整词表；阈值拟合用冻结原实现完整重放。此处是seed3的R0配置诊断，不能替代正式DEV成员、两seed arm-level结论或最终相同TEST评估。原PT_R0_REPORT的publication_authorized=false保留；新的接受权限仅由本审查回执说明。

审查者为独立子智能体（继承父模型配置，实际部署模型名称未独立证实）；没有非Astra身份断言。本次不写实验原产物、不启动NPU、不改资源、不读候选TEST。

结果接受回执SHA256 `b1097c46bb0e7dac4cb11ff95b0e0d577b2153010f88610c8f1933f0da48c68c`；原报告SHA256 `57aac62644a87b22939aafa68c4cb820eba9a1af18add60924312706b52c5826`。主会话另行核对52个证据指纹，全部一致。

更正（2026-11-04）：本页替代“运行中/待存储恢复/待独立验收”状态，旧过程保留在Git；统计口径与阈值未更改。

[实验总账](Current-Conclusions) · [系统审查](System-Review)
