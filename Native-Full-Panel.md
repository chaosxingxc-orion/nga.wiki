# 原生完整面板与长上下文验证

2026-11-03 前瞻登记。状态：长 DEV v2 已真实完成并独立重建通过；完整公共面板 v3 修复通过独立复审，已在chip7运行。

目的为 S1 工程基座：锁定固定 Qwen3.5-0.8B-Base 在完整公开参考人口上的直接驱动表现，关联 defect 4 与测量完整性。无约束最优可以记忆公开标签，因此本实验不证明业务泛化或训练收益，也不新增不变性假设。

| 项目 | 冻结定义 |
| --- | --- |
| 公共面板 | avbiswas/bev-decision default TEST，24,386 行、46,320 问 |
| 类型 | choice 18,808；yes_no 17,572；score 9,940 |
| 重复与长度 | 保留全部 9 个语义重复请求的原序号；44 个输入超过 4096，最长 5296；不得截断或按结果筛选 |
| 模型与读出 | 固定 0.8B Base、无训练 adapter；原生 Transformers full-label，batch1、fp32、HF32 关闭、上限 8192 |
| 首先验证 | 合成长 DEV：4097/5296/8192 token，各 reference/reference-repeat/adapter，共 9 次 forward；独立重建全词表 operands 并检查严格等价 |
| 完整评测 | 长 DEV 通过后另审完整执行包；推理只接收无 gold 输入，CPU 按原序号和请求哈希 join |
| 报告 | one_forward correct/46,320；按类型统计单列；adaptive 未评测 |
| 生命周期 | 固定脚本与配置、单芯片 detached retained 容器、Ceph 终态与恢复、原 claim 对应释放、CPU 独立消费 |

准备阶段已逐题重建 46,320 条输入及 token/request 身份，9 项功能测试通过；合成模型测试仅验证接口，不能代替真实 NPU 长上下文验收。

长 DEV v2 计划 SHA：`e02622855d73e05ab270777c0aeeb9f06b09ff0562360927256531b98e7a209e`。完整公共面板 v2 计划 SHA：`026cd728d55135a670eb6b4ee468043cbc805a6a1de569c703c291015fdcc8cb`。v1 保留历史，不启动。

发布的 vLLM top20/H100/Tacit 训练权重口径保持单列，上游发布运行的确切 revision lineage 仍缺。本公共固定基座评测不授予训练候选 TEST 权限；既有 DEV72 等价通过也不等于本次长上下文或完整面板已通过。

## 2026-11-03 验收结论

长DEV fresh attempt1于05:23:43 UTC启动，05:24:18容器退出0；runtime/host终态均为整数0，原claim绑定的release已核对，chip7释放。独立重建全部9份操作数，每份输入/掩码为int64、完整248320维logits为finite float32；三路径完整数组和逐标签值、float64 restricted log-softmax、索引、margin精确相同。单卡reserved/peak4.724609375GiB。未计算任务准确率或生产提速。

完整面板的人口、重复和gold-free join独立通过；其CPU consumer仍可接受bool类型attempt/退出码、错误scientific scope和失败release，故未获执行授权。修复需保留原统计口径并加入独立反例，同时配置终态驱动CPU消费，不让释放设备等待CPU。此处通过的是长上下文数值验证，不能替代完整面板准入。

2026-11-03 v3执行结论：严格生命周期修复通过259项独立检查及12项测试，原组合与20项单字段扰动均拒绝。完整46320人口、数值runner及contract不变；CPU释放后接续已纳入精确审查。计划SHA `320fa112eeea600354559fd3f7b73a30e459002ea8621c47a6d47642e27fa188`，凭据SHA `f9acbb890635211457e9e9ac080f91e213cd0b4e240b4b27adacc1253d465a12`。真实保留容器`eb10ddf34633`已观察到running，chip7、镜像和命令匹配。终态后自动独立CPU消费；当前没有准确率或训练收益结论。
