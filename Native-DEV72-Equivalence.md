# 原生读出 DEV72 数值等价诊断

目的：为S1参考协议对齐建立真实Ascend原生读出执行路径。固定0.8B Base下，比较原AnyJev TransformersEngine与本地适配器；不是Tacit权重复现或vLLM复现。

状态：启动前登记；执行包正在修复独立审查发现的命令顺序与恢复类型校验问题，尚未启动NPU。旧v3计划保留为拒绝证据，新精确计划及审查结论通过后原位绑定。

| 项目 | 事前约束 |
| --- | --- |
| 数据 | TRAIN-derived DEV，按原顺序每类前24问，共72问；不读TEST或gold |
| 模型 | 固定本地Qwen3.5-0.8B-Base；无adapter |
| 方法 | 原生Transformers full-label读出；reference、reference_repeat、adapter三遍 |
| 数值 | float32、HF32关闭、left padding、batch1、最大长度4096；不调整容差 |
| 验收 | 编码input/mask、完整vocabulary logits、restricted log-probabilities、typed index/margin全部精确相同；任一差异为负结果 |
| 资源 | 新任务拟chip7；启动前精确review与现场claim，保持正式角色/控制队列不变 |
| 生命周期 | 配置启动、detached保留容器、Ceph日志/heartbeat/终态、item恢复、600秒或事件监控 |
| 结论范围 | 仅原生DEV操作数等价性；不报告模型质量、生产吞吐或科学资格 |

这里检验接口/实现一致性，不提出不变性或学习收益目标。无约束最优可以是复制同一输出，因此需要独立reference计算、reference重复、实际输入/完整logit捕获、持久来源和篡改拒绝共同约束；即使全等也不说明模型任务表现好。实际模型质量与后续46,320问原生公开面板分开登记。

原CPU probe plan SHA `1ccedb5451ea0dd64154489f95a6522eecb50278410b900864b03527b6221098`；实际执行计划仍待新包复审，不使用旧元数据作为启动授权。过程文件仅本地维护。
