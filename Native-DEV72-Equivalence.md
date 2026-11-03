# 原生读出 DEV72 数值等价诊断

目的：为S1参考协议对齐建立真实Ascend原生读出执行路径。固定0.8B Base下，比较原AnyJev TransformersEngine与本地适配器；不是Tacit权重复现或vLLM复现。

状态：**实际NPU诊断完成并独立复核通过**。runtime/host均exit0，原claim/release/container同代，chip7已释放。v4修复经独立16测试/28检查、父会话复核后启动；旧v3拒绝证据保留。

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

原CPU probe plan SHA `1ccedb5451ea0dd64154489f95a6522eecb50278410b900864b03527b6221098`；执行v4计划SHA `ce880345ce078d1868bdec01b56ed75c3caee296dcbb2b14e845f57886d83466`，独立review SHA `986ec4b50bafc1310acdc039a3e38dceb891c5343a8f75d35adf054df56c5ab5`；仅DEV72 attempt1准入，真实继承模型审查，非Astra/Fable。过程文件仅本地维护。

## 实际结果（2026-11-03）

三遍共216次保存操作数全部验证：72问按24/24/24分布；int64输入与mask、248320维float32完整vocabulary logits逐元素全等，独立从label logits重算restricted log-softmax、排序、typed index/margin均与输出一致。主会话独立于子智能体实现完成复核，不是指定Astra。

单卡reserved/peak为3.45703125GiB；未恢复混算。生命周期成功、原生数值等价的结论成立，但没有gold join、accuracy、吞吐或科学收益结论。下一步补齐完整原生公开面板的上下文、生产持久化与CPU评分合同；44条超过4096token的输入不得截断或剔除。

本地证据：`native-dev-result-independent-current.md/json`，保存了完整计划、操作数与终态哈希。原生Transformers全label读出仍与发布vLLM top20口径分列。
