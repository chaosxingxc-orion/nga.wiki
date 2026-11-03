# 正式 diffchip_s2 DEV

当前状态：guard PID726816 已运行，状态 waiting_successful_evaluation；等待 primary_s3 成功释放，尚未启动 diffchip NPU。独立 CPU 消费者 PID4026459 已启动。目的与协议已事前登记，后续原位更新结果。

| 实验 | 完成量 | 结果 | 资源、效率与剩余 |
| --- | --- | --- | --- |
| Qwen3.5-0.8B-Base / diffchip_s2 | 正式训练、来源核验、DEV 执行包已完成 | 尚无本角色 DEV 指标 | 固定 chip2；精确准入已通过，guard 等待 primary_s3 DEV 成功终态与释放 |

目的：在原冻结角色下取得 seed2 的异芯片重复性证据。与正式 primary seed2 的决策和读出配对，区分训练随机性/芯片底噪与模型改变；允许不同或相同结果，不把重复角色并入 primary 均值。必要输入使用与判别对照沿用原规范，不用总体 accuracy 代替 paired flip。

协议：沿用该角色原始 handoff spec、模型与未合并 adapter、完整 11 K cell 和 Track T r3，float32/rightpad、HF32 关闭、token budget 16384、shard 0/1。数据、指标、阈值与统计分母不变，不读取训练候选 TEST；CPU selection 范围和 scientific_acceptance=false 保持。

执行：配置化固定脚本生成新代次；显式 evaluation predecessor 门禁绑定 primary_s3 DEV 的实际 execution、原 spec、derivation 与冻结 schedule。成功终态、保留容器身份/命令/设备、完整读出、claim/release/前驱代次均需核验；缺失或不确定不启动，在申请锁内重查设备归属。启动意图先持久化，避免重复启动；独立 CPU 消费者按事件/600 秒观察，NPU 后台保留、Ceph 心跳/终态及逐项恢复。

配置 SHA256：`79d309d5bdec154654501ea846b85e0202d699f66317c1d26adfd562b91ec151`；execution：`0fa74a91265776c92e5f2f09d966735b5f79add5091855ac909f2ca7ac015f8e`；CPU queue：`3e21c9d6a7b21872458760548c1a97f757e93c52a759f659d877b053b4433750`。精确工程准入已通过继承模型独立审查：197 项检查与22项测试；非 Astra/Fable，尚无科学或候选 TEST 资格。

[实验总账](Current-Conclusions) · [完整研究状态与计划](Research-Status-and-Plan)
