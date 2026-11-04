# 9B完整公共TEST恢复

当前结论：Qwen3.5-9B-Base 在 BEV default public TEST、原生 full-label 协议下完成固定基座结果验收。

| 模型 | 正确数／题数 | 准确率 | Choice | Yes/no | Score exact | Adaptive |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Qwen3.5-9B-Base | 30465/46320 | 65.770725% | 12404/18808，65.950659% | 13756/17572，78.283633% | 4305/9940，43.309859% | NOT_EVALUATED |

独立重建与生产 CPU summary 逐字节一致；记录 30,808 条导入、15,512 条新计算，固定测试协议、输入顺序和模型身份保持不变。相对 4B 少 87 个正确决策（-0.187824 个百分点），这是固定基座模型规模比较，不是训练收益或显著性结论。

限制：完整词表 finite 性在推理阶段有记录，但保存结果只有 selected-label logits，独立审查不能从保存向量重放完整词表检查。vLLM top20/H100/Tacit 训练权重属于不同协议；本结果不授予候选选择、科学 campaign 或训练收益权限。

证据：独立验收收据及 summary 的路径／哈希见精确结果记录；精确结果记录见 [REFERENCE-BEV-NATIVE-INCREMENT-2026-11-03.json](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BEV-NATIVE-INCREMENT-2026-11-03.json)。历史恢复过程保留在本地/Ceph，不作为当前事实。
