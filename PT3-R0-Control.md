# PT seed3：R0 配置下的 B-4 对照

当前状态：chip4 已于 2026-11-03 03:09:15 UTC 启动保留容器 `832fa5834e6d2f85535794a60978be5828fd0508e67f3c53164bfe952a19535f`，AutoRemove=false；独立 CPU 消费者 PID4026357 已启动。目的与设置已事前登记，后续原位维护结果。

| 实验 | 完成量 | 结果 | 资源、效率与剩余 |
| --- | --- | --- | --- |
| 正式 PT seed3 / R0 配置 | NPU 运行中 | 暂无 B-4 指标 | 单卡 chip4；307962 条模型读出，尚无可承诺 ETA |

目的：按原预注册 §6.3 与 §14.5(1)，比较正式 Instruct PT seed3 与已准入的同 checkpoint 未训练 R0 基线，检验 held-out accuracy 是否改善且 T1 argmax flip 增加不超过 2 个百分点。每个 source/type 必须先满足 B-1：operator accuracy 至少高于 constant 10 个百分点，否则 B-4 不具备判定资格。允许无收益或退步；不把不具资格改写为通过。输入使用和判别对照沿用原 R0 任务，属于既有缺陷检验，不声明真实业务收益。

冻结设置：同一正式 PT seed3 adapter，原 R0 group70 train-side 阈值拟合、完整 held-out 人口及原 first-max tie 规则；三个既定来源，primary/full、empty_input/blank、question_only/drop 各 102654 条读出。t_score / track_t_pt_r0，fp32/rightpad/HF32 关闭、token budget 16384、shard 0/1。不读取 Kev TEST，不复用或改名 R3 读出。两个 PT 种子的完整 B-4 对照需分别取得，本项不替代 PT2，也不是 first-K1 DEV 的新增全局门槛。

执行与分析异步：后台保留容器、Ceph 日志/心跳/终态、逐项恢复和 relaunch；独立 CPU 队列在完整终态后重建已准入 R0 基线并按同 held-out 分母比较。启动前已核验 chip4 真实释放与无冲突，当前该卡由本任务占用。

producer execution SHA256：`166f27d0890400361e12573f2426930e3c3fe9018c61bb26139650605018383e`；spec：`6de73addb35c27d57b3755a23411d88ba636187749ff511383a1d0121432a222`；CPU queue：`31903d05f57c7f8133eb240e819b8fbb89f0f391ebfd8a2b9062c1f17a9971fc`；consumer config：`36f50b97381865332e328461a6e8d9f691d289c415478010b4f221f442e5b588`。

工程修复：B-4 消费者改为从正式计划的规范 argv 读取目标，并校验 seed/model/manifest，拒绝缩写、重复与未知参数；31 项相关测试通过，精确独立审查已完成：95项CPU检查、13项host检查和31项测试通过，R0基线完整重建与原报告一致。该审查为继承模型，非Astra/Fable。旧失败准备代次保留在本地/Ceph。

[实验总账](Current-Conclusions) · [PT3 标准 DEV](PT3-DEV-Qualification) · [研究状态与计划](Research-Status-and-Plan)
