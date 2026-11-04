# 2B 原生 DEV 同负载性能比较

当前状态：独立输入及执行审查通过，2026-11-04 03:30 UTC 已在 chip6 启动并核验实际保留容器；尚无已验收提速结果。设备释放后自动执行 CPU 完整操作数比对，结果仍须独立验收。

| 实验 | 模型 | 待验证问题 | 状态 |
| --- | --- | --- | --- |
| 6516问DEV，reference / adapter | Qwen3.5-2B-Base | 同输入、同数值条件下，两条收集路径的耗时及完整输出是否一致 | 运行中 · chip6 |

目的：测量原生读出适配层相对上游参考实现的开销，完善评测效率基线。对应defect12的测量完整性；复制历史logits或计时是退化实现，因此要求真实新forward、独立输出身份与完整操作数比较。此实验不测多卡加速或分片执行器，不评估训练收益。

事前协议（2026-11-04）：固定6516条TRAIN派生DEV输入，5,164,685个输入token，最长2481；choice2976、noul2851、score689。保留业务ID、候选顺序及0起始序数标签，noul映射为Yes/No。原生渲染属于新绑定协议，与既有typed评分及DEV72人口分列；不读gold或候选TEST。

单卡、FP32、HF32关闭、left padding、batch1。按reference/adapter/adapter/reference完成四轮全量新计算，每条路径另有三个固定长度分位warmup，共26070次forward。完整保存248320维FP32 logits、input、mask及预测，CPU核对19548组完整向量，容差为零。中断计时不与恢复片段拼接，不复用旧计时。

统计分别报告collect、持久化、整轮墙钟、每卡吞吐、卡数、reserved/allocated显存峰值，以及加载/warmup和真实claim→release占卡成本。原始logits约25.9GB；测量含操作数记录开销，不冒称无仪器开销的生产吞吐。两组配对比例仅作描述，不作显著性或稳定生产提速结论。

计划使用chip6，绑定已释放的原2B分片任务代次；实际锁内资源与优先级准入通过后才启动，不抢占正式chip0/2/3任务。NPU释放后由独立CPU消费者比较操作数，最终性能结论仍需独立结果验收。

精确包：`native_matched_2b_preparation_20261104_v1/execution-v3`；计划SHA `803316fc122adb6bea468c03fbdae3cf5f95dbfc03da947867d14b268e1135bf`。作者35项测试及CPU/host只读预检通过，独立准入尚未完成。

[当前结论](Current-Conclusions) · [评测效率](Evaluation-Efficiency)
