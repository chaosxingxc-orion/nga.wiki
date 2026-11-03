# 正式 primary_s3 DEV

当前状态：执行包已准备，待精确独立准入；尚未启动 NPU。目的、假设与冻结设置在启动前登记，后续在此原位更新结果。

| 实验 | 完成量 | 结果 | 资源、效率与剩余 |
| --- | --- | --- | --- |
| Qwen3.5-0.8B-Base / 正式 primary_s3 DEV | 训练及训练来源核验完成；DEV 待启动 | 尚无本角色 DEV 指标 | 固定 chip2，前驱 diffchip_s2 训练已结束；待精确准入及 claim 时复核 |

目的：补齐正式两个 primary 种子的 DEV、校准与 Track T 证据，评估学习效果及输入使用/稳定性，并支持后续资格裁决。允许无收益或控制失败；不读取训练候选 TEST。退化解与不变性假设继续由既定 K0、QO/PT、空输入和判别对照检验，总体准确率不替代决策级配对一致性。

协议：沿用原 primary_s3 handoff spec 和冻结训练角色/seed3/chip2，未合并 LoRA adapter；完整 11 个 K cell 与 Track T r3 来源，float32/rightpad、HF32 关闭、token budget 16384、shard 0/1。人口、阈值和评分公式不变，CPU 只发布 selection 范围；运行完成不授予科学资格。

执行：固定配置建包；27 份评分源码保持字节一致，guard/launcher/resource 工具复用已执行成功的 primary_s2 guarded v4 字节。新包仅迁移输出路径并绑定冻结 schedule 的 diffchip_s2 training release→primary_s3 DEV 边。守护器须在资源 claim 锁内复核真实成功终态、保留容器、所有权释放和 chip2 无冲突；观察超时不重放启动。

NPU 使用后台保留容器和 Ceph 持久日志、心跳、终态、恢复命令及逐项恢复；CPU 报告独立队列运行，事件/600 秒兜底。独立结果审查与完整资格仍需后续执行，不把准备状态写成完成。

精确配置 SHA256：`246dd67cec0b2e01b2cf89690e481c4f2fad0d9a3df83dc5a344a1a8bfc050ff`；execution：`187da5db9aaa5c2088727b0ec77b886fcc2e284682db235301ad30e61bf2c019`；CPU queue：`389086bd8a4a325ffd8ffc73a61aef1017012b8261b5f36ab015af5c4a80ecec`。

[实验总账](Current-Conclusions) · [研究状态与计划](Research-Status-and-Plan)
