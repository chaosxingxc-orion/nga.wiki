# 4B 固定基座完整原生公共面板

2026-11-03 前瞻登记草稿，未启动，待独立执行审查。S1工程基座的同任务模型规模扩展，关联defect 4和测量完整性；不证明业务泛化或训练收益。公开标签记忆是无约束退化最优，因此只作为固定开源基座参考，不作为学习有效性结论。

固定Qwen3.5-4B-Base，avbiswas/bev-decision default TEST全部24,386行/46,320问；choice18,808、yes_no17,572、score9,940，保留9重复请求及原序号。原生Transformers full-label、batch1、fp32、HF32关闭、max8192、无截断。与0.8B完整面板人口和报告公式相同，和既有6518问numeric_temporal六种驱动来源的TEST是不同面板。

启动顺序：独立审查4B合成长DEV执行包→在chip5运行4097/5296/8192三长度×reference/reference_repeat/adapter九forward→独立重建全248320词表fp32操作数、输入/掩码、标签log-softmax、argmax及margin，要求精确一致→冻结同一模型/runner/native/loader协议绑定的接受凭据→另行审查完整公共面板并启动。0.8B长DEV接受不能替代4B验证。

完整运行按原序号逐item持久化、缺项恢复、detached保留容器、Ceph终态与claim/release；成功释放NPU后自动CPU无gold推理结果与gold按ordinal/request hash严格join。主指标one_forward correct/46320，按类型correct/denominator为NGA自定义补充分层，adaptive NOT_EVALUATED。参考vLLM top20/H100/Tacit训练权重单列，上游确切发布revision lineage仍未知。固定基座公共TEST不授权训练候选TEST。

4B与0.8B tokenizer.json/tokenizer_config.json字节相同；仍逐题重渲染全部人口。实际4B长上下文显存、吞吐、数值等价尚未测量，不外推0.8B结果。当前loader实际根据模型配置加载；新固定脚本配置门只扩展三个明确Base成员和双本地镜像，禁止Instruct/adapter/任意路径。既有冻结0.8B运行文件保持不变。

长DEV工程准入已通过独立102项检查、9项拒绝检查及13测试；真实host preflight成功。仅fresh attempt1，计划SHA `35226e28435455c85feadb1f8ad954b27eb603d7cedae7cae8bd6e75130c2b30`，凭据 `b2b4848984cfecf63aa23b4b32a7440f1a829d17ec13267882d8ba7dbf165e26`。实际4B长DEV数值验收后才另审完整面板，不复用2B结果。

长DEV真实验收（2026-11-03）：容器2297370807b4于06:50:15启动、06:51:16退出0，06:51:19原claim对应释放chip5。9份完整248320维fp32操作数、输入/掩码、标签算术及typed结果精确相同，单卡reserved/peak20.41796875GiB。独立67项证据已核对；接受凭据SHA `7ffda822bc7f41f914bb938b7e7fb21697a326896904b6dd8deceac28d91c126`。完整公共面板正在另行精确审查，尚未启动；无准确率或训练收益结论。

完整面板执行包独立324项检查、13测试及20生命周期反例通过；真实host preflight/approval成功，错误2B长DEV凭据被拒。允许chip5 fresh attempt1，精确凭据SHA `5d6bf1a7e1c4942fbd968c76446103de98cdd0c244fe768a55ca9fc880c84f2e`。完整人口和4B数值绑定保持；当前没有完整面板指标，终态后须CPU独立重建。

实际启动：07:07:24 UTC按启动收据核实容器`51834190157fbfbdc47d154532ba9a3daddd167ef4595cbab63d068d0deb8b3b`running，chip5、镜像、命令、保留容器均匹配。Docker StartedAt07:05:39，host supervisor PID1771635。后续监控交给脚本日志/心跳/终态摘要；成功释放后自动CPU评分。当前尚无完整质量指标。
