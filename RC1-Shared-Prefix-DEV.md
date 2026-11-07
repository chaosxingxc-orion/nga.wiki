# 共享前缀 DEV 效率实验

状态：**PASS_SCOPED_PUBLICATION_ONLY**（2026-11-07，Astra最终对抗审查）。175物理卡4单卡实验正常退出并释放；CPU自动消费者、独立数组复算和最终审查均通过。

| 配置 | 范围 |
| --- | --- |
| 模型 | Qwen3.5-9B Base + 未合并RC1 seed2的3116步adapter |
| 工程 | 固定engineering-base-rc1；FP32，HF32关闭 |
| 人口 | decision-v7 DEV行33–96：64题×clean/question_only/empty_input = 192条件，全部候选 |
| 资源 | 175物理卡4，每次1卡；chip=4不是四卡 |
| 比较 | 冻结rightpad vs shared-prefix；各自预热一次，三组交替测量 |
| 数值准则 | 完整有序分数最大绝对误差≤0.001 nat；全部翻转报告，reference margin>0.002的翻转失败 |
| 效率准则 | 数值通过、无续跑污染，三组raw wall均严格降低 |

| 测量对 | rightpad wall（秒） | shared-prefix wall（秒） | 加速比 | wall降低 |
| --- | ---: | ---: | ---: | ---: |
| 1 | 3868.433 | 1642.295 | 2.355505× | 57.55% |
| 2 | 3868.112 | 1651.084 | 2.342771× | 57.32% |
| 3 | 3867.843 | 1684.469 | 2.296179× | 56.45% |

四对（含预热）各192条件、11184个候选分数；最大绝对差异0.000146150589 nat，argmax翻转0，完全平局0。R0两路均70/192；存在1个≤0.001 nat的近平局但未翻转。各路径重复分数数组精确一致，Astra核验了原数组，重复最大差异不来自漏算。

Raw wall包含编码和分块提交，未扣除cache检查；按原runner定义，不含最后整份JSON写出。八次pass均无续跑，process级timing_valid通过。平均吞吐rightpad为0.0496364、shared-prefix为0.115726条件/秒/卡（均1卡）；两路峰值reserved均49,345,986,560字节。这不是训练加速或多卡扩展结果。

结论仅适用于这个9B seed2 DEV192配置，未授权完整TEST、其他模型/seed、生产默认评分器或训练路径替换。共同上游候选和cache正确性复用既有runner及输入验收，跨pass比较不能排除共同上游错误。未来评分器采用需对实际配置进行限定验证并保留rightpad回退；无需扩展为通用工程加固。

[完整预注册](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-SHARED-PREFIX-DEV.md) · [当前结论](Current-Conclusions) · [队列](Experiment-Queue-and-Dependencies)。原始数据和过程审查留存CephFS及本地任务档案，远程只维护结论。
