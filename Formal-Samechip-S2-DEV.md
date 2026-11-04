# 正式 samechip_s2 DEV

当前状态：完整 DEV 与独立结果重建已完成，samechip_s2 成员已绑定正式资格 v10；chip1 已释放。完整 campaign 和训练后 TEST 收益尚未完成。

| 实验 | 模型／变体 | 当前结果 | 状态 |
| --- | --- | --- | --- |
| 正式 DEV | Qwen3.5-0.8B-Base，samechip_s2 | decision 83.148734%（n=1264）；transfer 65.548780%（n=656） | 已独立验收、成员已绑定 |

依据：selection 报告 SHA256 `91fcd8f3b91cd0be142091c5f7eed6b7bcae22434f4805baa81bf18b72885c33`；独立完整成员消费通过，758项库存前后核验及撤来源认证反例通过。当前数值为 DEV selection 范围，不代表同 TEST 训练收益。

目的：在原冻结角色下取得 seed2 的同芯片重复性证据。与正式 primary seed2 的决策和读出配对，区分训练随机性/芯片底噪与模型改变；允许不同或相同结果，不把重复角色并入 primary 均值。必要输入使用与判别对照沿用原规范，不用总体 accuracy 代替 paired flip。

协议：沿用该角色原始 handoff spec、模型与未合并 adapter、完整 11 K cell 和 Track T r3，float32/rightpad、HF32 关闭、token budget 16384、shard 0/1。数据、指标、阈值与统计分母不变，不读取训练候选 TEST；CPU selection 范围和 scientific_acceptance=false 保持。

执行：配置化固定脚本生成新代次；显式 evaluation predecessor 门禁绑定 primary_s2 DEV 的实际 execution、原 spec、derivation 与冻结 schedule。成功终态、保留容器身份/命令/设备、完整读出、claim/release/前驱代次均需核验；缺失或不确定不启动，在申请锁内重查设备归属。启动意图先持久化，避免重复启动；独立 CPU 消费者按事件/600 秒观察，NPU 后台保留、Ceph 心跳/终态及逐项恢复。

配置 SHA256：`faa3cc97d12aa29413f0c30c72032dff94f9e02fd8bcd4a5f4b0d44ee7e7ff48`；execution：`f4fdf6b5b3b5e8b34fdbd58d7fd5b0b8f807f5f26f40ded20a921fd5400f1dc3`；CPU queue：`c7b66ff2fb8f0ff3e2233c1302ae6844a0ca75e2c30f5a81694034d68e70a407`。精确工程准入已通过继承模型独立审查：197 项检查与22项测试；审查模型身份不能由子智能体调用方式推断；整场科学或候选 TEST 资格仍未完成。

[实验总账](Current-Conclusions) · [完整研究状态与计划](Research-Status-and-Plan)
