# PT3 seed3：完整 DEV 评测

## 2026-11-03 状态更正

PT3 DEV 已实际完成。chip4 容器于 2026-11-02 16:23:28 UTC 启动，22:03:33 UTC 结束，退出码为 0，并已写入释放证明。CPU selection 报告 SHA256 为 `4183aee8c5b2931b3244058594b190515cf5dbb148e155b0ef50bb1a8ae702b0`；报告范围仍是 development/selection-half，明确 `scientific_acceptance=false`。继承模型独立结果重建已完成，与原报告逐字节一致；decision DEV 为 1059/1264（83.781646%），transfer DEV 为 430/656（65.548780%）。当前PT3精确成员已独立接受并绑定正式资格v10；整场控制与训练后TEST资格尚未完成。

本次更正取代旧页的运行状态，原始启动记录保留于 CephFS。该结果不能代替正式 primary/samechip/diffchip 角色，也不能单独证明训练收益。

## 目的与冻结协议

2026-11-02 启动前登记已完成。

目的：在既有冻结协议下，为 Qwen3.5-0.8B Instruct 的 K1-PT seed3 训练控制获取完整 DEV 证据；用于后续正式资格核验，不读取训练候选 TEST。训练已完成3116步，真实 retained Docker exit0；这不代表学习收益已成立。

假设与判定：按现有预登记统计完整 Track K 与 Track T，检验控制表现和可重复性。保持既定指标、人口、阈值及统计口径；不以总体准确率替代成对一致性。正式资格及同 TEST 收益仍需完整控制、结果审查和既定准入。

设置：host175 chip4，单卡，Instruct0.8B 加 PT seed3 adapter；DEV/calibration 的11个 K cell 与 Track T r3（三个既定来源）；rightpad、float32、HF32关闭、token budget16384、shard0/1。CPU selection-only报告保留既定 tau fitting，并排除 report-half 指标。

执行包只迁移只读源码和输出目录，27个登记源码逐字节保持一致，原始规范不改写。独立继承模型审查完成（非 Astra）：完整规格在路径归一后相同，62个输入指纹通过；host175启动校验和CPU队列校验通过。

NPU 与 CPU 异步执行已完成：保留容器 `88eb2886323c7ab983de8eaf9c6b91ae4739fa5a80e4c81459f06cdd5653068f` 为 exit0，`AutoRemove=false`。CPU 按独立队列消费完整终态；日志、心跳、终态和恢复命令位于 CephFS。资源释放与报告生成均不替代独立结果接受。

身份：execution SHA256 `fe508d6cf65abd7594b490cf291e5b7840a558d071a006c353e8f52f3746d4ff`；CPU queue SHA256 `15f378439533419aeb6ce9d6653960a3479db520adfbd005a614433f9a2310a9`；derived spec SHA256 `5bb173343e0ad86a13c5c6d40bcb19d3bb6631cf8aae18ba9872719a24313690`。过程证据仅在本地/Ceph保留。

结果边界：实际独立核验覆盖每份 148,542 条来源读出，并另行复算 9,516 条 Track K 决策；不是指定 Astra/Fable 审查。B2 selection 10 个单元中 5 fail、1 pass、4 void，不能用主指标掩盖诊断失败，也不能把全部 B2 单元通过发明为 first-K1 新门槛。PT3/R0 B-4 独立评分已完成：20条B1均未通过、10条B4均不准入，详见 [PT3/R0对照](PT3-R0-Control)，完整科学裁决仍依赖全套成员。核验依据：本地 `completed-formal-dev-independent-current.md/json` 及其指向的 Ceph 持久重建产物。

2026-11-03成员验收：13条历史审查调用及对应返回、原报告成功写入和retained训练/评测容器、镜像及daemon稳定字段独立核对通过；修复控制参数消费后，完整member在原read_boundary内实际通过（74.777秒、457固定输入前后相同）。两条撤来源认证负例拒绝。新descriptor SHA `23ce8e42ec28d100bf624e9b27cf9ee8b215e2f8f2b20afba696de1ae602d63d`，旧null不改。本次是继承模型独立审查，不是新Astra审查或campaign批准。
