# 共享前缀 DEV 效率实验

状态：**PASS_SCOPED_PUBLICATION_ONLY**。175主机物理卡4上的实际NPU实验已exit0并释放。固定engineering-base-rc1、Qwen3.5-9B Base + 未合并seed2 adapter、DEV192（64题×3条件）。独立数组审查与Astra最终对抗审查均通过：最大数值差异0.000146 nat、无argmax翻转；三组paired raw wall均下降，shared-prefix速度比2.296–2.356×，wall降低56.45–57.55%。

Astra审查限制：该结论只适用于上述精确配置和DEV192。不能直接迁移到其他模型、seed、TEST人口或训练路径。未来采用shared-prefix scorer前，需按同配置完成一次窄范围复验（预热+三组paired顺序、同数值阈值和每组严格降wall），并保留rightpad作为回退；不需要先做大范围工程加固。
