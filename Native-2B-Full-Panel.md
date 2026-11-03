# 2B 固定基座完整原生公共面板

2026-11-03 前瞻登记，长DEV执行包已通过独立审查，完整公共面板尚待实际长DEV验收。S1工程基座的同任务模型规模扩展，关联defect 4和测量完整性；不证明业务泛化或训练收益。公开标签记忆是无约束退化最优，因此只作为固定开源基座参考，不作为学习有效性结论。

固定Qwen3.5-2B-Base，avbiswas/bev-decision default TEST全部24,386行/46,320问；choice18,808、yes_no17,572、score9,940，保留9重复请求及原序号。原生Transformers full-label、batch1、fp32、HF32关闭、max8192、无截断。与0.8B完整面板人口和报告公式相同，和既有6518问numeric_temporal六种驱动来源的TEST是不同面板。

启动顺序：独立审查2B合成长DEV执行包→在chip6运行4097/5296/8192三长度×reference/reference_repeat/adapter九forward→独立重建全248320词表fp32操作数、输入/掩码、标签log-softmax、argmax及margin，要求精确一致→冻结同一模型/runner/native/loader协议绑定的接受凭据→另行审查完整公共面板并启动。0.8B长DEV接受不能替代2B验证。

完整运行按原序号逐item持久化、缺项恢复、detached保留容器、Ceph终态与claim/release；成功释放NPU后自动CPU无gold推理结果与gold按ordinal/request hash严格join。主指标one_forward correct/46320，按类型correct/denominator为NGA自定义补充分层，adaptive NOT_EVALUATED。参考vLLM top20/H100/Tacit训练权重单列，上游确切发布revision lineage仍未知。固定基座公共TEST不授权训练候选TEST。

2B与0.8B tokenizer.json/tokenizer_config.json字节相同；仍逐题重渲染全部人口。实际2B长上下文显存、吞吐、数值等价尚未测量，不外推0.8B结果。当前loader实际根据模型配置加载；新固定脚本配置门只扩展两个明确Base成员和双本地镜像，禁止Instruct/adapter/任意路径。既有冻结0.8B运行文件保持不变。

长DEV执行准入：98项检查、9项拒绝检查及13测试通过，真实host预检成功。计划SHA `e635cfa3b0d309979e06ae58c2f26581e90d650abb23a89a391992e52ee70e76`；审查凭据 `b49e22da9ae80cf2f65d76b51bf741563a826e47a0d29b5e879079a5f5827817`。仅允许fresh attempt1，不授予完整面板或科学资格。

长DEV实际验收：保留容器edaeb3c99a73于06:24:33启动、06:25:13退出0并释放chip6。9份完整248320维fp32操作数及标签计算精确一致，单卡reserved9.162109375GiB。独立结果65项证据由父会话复核，接受凭据SHA `a131e2aa5b0273947ee570f03d0799a9bcc0697f57037f11b0336dffbc13dcf2`。完整面板正在另行精确审查，尚未启动。

完整面板执行准入：291项独立检查、13测试及20个生命周期单字段反例通过；真实host preflight/approval通过，原0.8B长DEV凭据确实被拒。完整46320人口和2B长DEV绑定已核验。允许fresh attempt1，凭据SHA `4868ec228aed4095d5d7620b5c63a88e569041c6efef96ec9aa0ff5314405d0b`。启动后仍需真实终态与全量结果重建；无模型指标或训练收益结论。

实际启动：2026-11-03 06:36:11 UTC按启动收据核实保留容器`269329e83e23f272cbaea6cc4d4a38352b1b05605992a96908c5a7d3059e03f9`为running，chip6、镜像、命令和不自动删除均符合计划。Docker StartedAt为06:34:17，host supervisor PID1636565。完整46320问结果尚未产生；释放后自动CPU评分。下一常规检查不早于06:46:11。
