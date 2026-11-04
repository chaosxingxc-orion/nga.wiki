# 9B完整公共TEST恢复

前瞻恢复登记：原native_9b_panel_config_20261103_v6容器退出1，runtime EXIT缺失；2026-11-04 01:45:35 UTC已独立审查并通过原资源接口真实释放chip0，host终态注明retained-container-exit。失败历史不变。

恢复目标是原Qwen3.5-9B-Base、default公共TEST的46320问，原FP32/full-label/batch1/max8192/HF32 off协议、模型、输入顺序与contract不变。已提交30808条已逐条生产算术验证，复制到新run并记录逐文件来源，不重算；后续仅补15512条。没有训练收益或候选TEST授权。

新run native_9b_panel_resume_20261104_v1，chip0 fresh attempt1；计划SHA847343a8e8e843f5b60d855539dda1979583c9d775d479cebae3ea64ac52cc5d。资源规则锁内复核真实失败释放代次与优先级，完成后先释放NPU，再自动CPU评分全部46320问。独立最终结果重建后才发布质量指标。

截至2026-11-04 02:15 UTC，精确执行已独立审查通过，恢复容器已在chip0实际启动并核验。14项原测试、6项独立CPU消费测试及来源核查通过；完整质量指标仍待执行完成和独立结果重建。严格不改原冻结包、不补造缺失runtime终态、不直接重启旧attempt2。与6518问及文献vLLM/Tacit口径分列。
