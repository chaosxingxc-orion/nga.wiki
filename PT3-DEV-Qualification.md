# PT3 seed3：完整 DEV 评测

更新：2026-11-02。启动前登记已完成；16:23 UTC 已按固定脚本实际启动，尚未报告评测结果。

目的：在既有冻结协议下，为 Qwen3.5-0.8B Instruct 的 K1-PT seed3 训练控制获取完整 DEV 证据；用于后续正式资格核验，不读取训练候选 TEST。训练已完成3116步，真实 retained Docker exit0；这不代表学习收益已成立。

假设与判定：按现有预登记统计完整 Track K 与 Track T，检验控制表现和可重复性。保持既定指标、人口、阈值及统计口径；不以总体准确率替代成对一致性。正式资格及同 TEST 收益仍需完整控制、结果审查和既定准入。

设置：host175 chip4，单卡，Instruct0.8B 加 PT seed3 adapter；DEV/calibration 的11个 K cell 与 Track T r3（三个既定来源）；rightpad、float32、HF32关闭、token budget16384、shard0/1。CPU selection-only报告保留既定 tau fitting，并排除 report-half 指标。

执行包只迁移只读源码和输出目录，27个登记源码逐字节保持一致，原始规范不改写。独立继承模型审查完成（非 Astra）：完整规格在路径归一后相同，62个输入指纹通过；host175启动校验和CPU队列校验通过。

NPU与CPU异步：固定脚本已启动 retained detached Docker，NPU supervisor PID `2079321`，容器 ID `88eb2886323c7ab983de8eaf9c6b91ae4739fa5a80e4c81459f06cdd5653068f`，chip4，容器仍在运行且 `AutoRemove=false`；CPU watcher PID `3976048`。日志、心跳、终态与恢复命令位于Ceph。CPU消费者按事件触发和600秒兜底等待完整终态，结果分析不占用NPU。当前仅说明工程执行已启动，不代表评测完成或科学资格成立。

身份：execution SHA256 `fe508d6cf65abd7594b490cf291e5b7840a558d071a006c353e8f52f3746d4ff`；CPU queue SHA256 `15f378439533419aeb6ce9d6653960a3479db520adfbd005a614433f9a2310a9`；derived spec SHA256 `5bb173343e0ad86a13c5c6d40bcb19d3bb6631cf8aae18ba9872719a24313690`。过程证据仅在本地/Ceph保留。
