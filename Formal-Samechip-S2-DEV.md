# 正式 samechip_s2 DEV

当前状态：NPU 已在 chip1 于 2026-11-03 03:10:50 UTC 实际启动，保留容器 `2dd246590eb3db097e523f3fac61915c9517503e3d28cffdbd0844a360b9bf67`，AutoRemove=false。独立 CPU 消费者 PID4026457 已启动。目的与协议已事前登记，后续原位更新结果。

| 实验 | 完成量 | 结果 | 资源、效率与剩余 |
| --- | --- | --- | --- |
| Qwen3.5-0.8B-Base / samechip_s2 | 正式训练、来源核验、DEV 执行包已完成 | 尚无本角色 DEV 指标 | chip1 运行中；前驱成功释放与精确准入已核验，待完整推理及结果复核 |

目的：在原冻结角色下取得 seed2 的同芯片重复性证据。与正式 primary seed2 的决策和读出配对，区分训练随机性/芯片底噪与模型改变；允许不同或相同结果，不把重复角色并入 primary 均值。必要输入使用与判别对照沿用原规范，不用总体 accuracy 代替 paired flip。

协议：沿用该角色原始 handoff spec、模型与未合并 adapter、完整 11 K cell 和 Track T r3，float32/rightpad、HF32 关闭、token budget 16384、shard 0/1。数据、指标、阈值与统计分母不变，不读取训练候选 TEST；CPU selection 范围和 scientific_acceptance=false 保持。

执行：配置化固定脚本生成新代次；显式 evaluation predecessor 门禁绑定 primary_s2 DEV 的实际 execution、原 spec、derivation 与冻结 schedule。成功终态、保留容器身份/命令/设备、完整读出、claim/release/前驱代次均需核验；缺失或不确定不启动，在申请锁内重查设备归属。启动意图先持久化，避免重复启动；独立 CPU 消费者按事件/600 秒观察，NPU 后台保留、Ceph 心跳/终态及逐项恢复。

配置 SHA256：`faa3cc97d12aa29413f0c30c72032dff94f9e02fd8bcd4a5f4b0d44ee7e7ff48`；execution：`f4fdf6b5b3b5e8b34fdbd58d7fd5b0b8f807f5f26f40ded20a921fd5400f1dc3`；CPU queue：`c7b66ff2fb8f0ff3e2233c1302ae6844a0ca75e2c30f5a81694034d68e70a407`。精确工程准入已通过继承模型独立审查：197 项检查与22项测试；非 Astra/Fable，尚无科学或候选 TEST 资格。

[实验总账](Current-Conclusions) · [完整研究状态与计划](Research-Status-and-Plan)
