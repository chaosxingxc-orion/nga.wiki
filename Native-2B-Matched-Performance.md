# 2B 原生 DEV 同负载性能比较

当前状态（2026-11-04 06:40 UTC）：NPU 与 CPU 阶段均完成，完整操作数和数值一致性已独立验收；仅支持描述性性能比较，不构成稳定生产提速。

| 实验 | 模型 | 待验证问题 | 状态 |
| --- | --- | --- | --- |
| 6516问DEV，reference / adapter | Qwen3.5-2B-Base | 26,070 组操作数；19,548 次完整零容差比较通过。汇总墙钟 reference/adapter 比 1.023975 | 已独立验收；单卡 chip6 |

目的：测量原生读出适配层相对上游参考实现的开销，完善评测效率基线。对应defect12的测量完整性；复制历史logits或计时是退化实现，因此要求真实新forward、独立输出身份与完整操作数比较。此实验不测多卡加速或分片执行器，不评估训练收益。

事前协议（2026-11-04）：固定6516条TRAIN派生DEV输入，5,164,685个输入token，最长2481；choice2976、noul2851、score689。保留业务ID、候选顺序及0起始序数标签，noul映射为Yes/No。原生渲染属于新绑定协议，与既有typed评分及DEV72人口分列；不读gold或候选TEST。

单卡、FP32、HF32关闭、left padding、batch1。按reference/adapter/adapter/reference完成四轮全量新计算，每条路径另有三个固定长度分位warmup，共26070次forward。完整保存248320维FP32 logits、input、mask及预测，CPU核对19548组完整向量，容差为零。中断计时不与恢复片段拼接，不复用旧计时。

统计分别报告collect、持久化、整轮墙钟、每卡吞吐、卡数、reserved/allocated显存峰值，以及加载/warmup和真实claim→release占卡成本。原始logits约25.9GB；测量含操作数记录开销，不冒称无仪器开销的生产吞吐。两组配对比例仅作描述，不作显著性或稳定生产提速结论。

计划使用chip6，绑定已释放的原2B分片任务代次；实际锁内资源与优先级准入通过后才启动，不抢占正式chip0/2/3任务。NPU 释放后由独立 CPU 消费者完成操作数比较；结果已验收。

精确包：`native_matched_2b_preparation_20261104_v1/execution-v3`；计划SHA `803316fc122adb6bea468c03fbdae3cf5f95dbfc03da947867d14b268e1135bf`。作者 35 项测试、CPU/host 预检及独立启动审查已通过；独立结果审查通过 371,704 项检查。

[当前结论](Current-Conclusions) · [评测效率](Evaluation-Efficiency)


独立结果：1 卡，peak reserved 7.728516 GiB、peak allocated 7.406851 GiB；reference 两次 wall 2045.157120 s、1977.071553 s，adapter 两次 wall 2024.615244 s、1903.440105 s；汇总 wall ratio 1.023974541。compute 比例方向不一致（0.987247300、1.038421661），因此不能发布为生产提速。真实 claim→release 占卡 7,994.187305 s；driver duration 7,971.275612 s，二者不混用。

全部结果为无 gold 的 TRAIN 派生 DEV 输入；未读取 TEST。
