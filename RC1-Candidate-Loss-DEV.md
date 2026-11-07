# H2：4B 候选竞争损失 DEV 探索

当前状态：2026-11-07 04:40:12 UTC的175心跳快照。两seed各单卡训练，尚无完整训练或DEV效果结论。

| 模型／任务 | seed | 175物理卡 | 当前状态 |
| --- | --- | --- | --- |
| Qwen3.5-4B-Base，K2候选竞争损失 | 2 | 2（逻辑0） | 188/3116；390.47 tokens/s/卡；reserved约31.08GiB |
| Qwen3.5-4B-Base，K2候选竞争损失 | 3 | 3（逻辑0） | 174/3116；959.55 tokens/s/卡；reserved约31.28GiB |

固定LR 1e-4、batch10、maxlen4096、micro_tokens12000、3116步，两seed从自身Base开始；模型、数据及rc1镜像复用已验收凭据。初始心跳不能预测稳定吞吐或完整训练显存。没有自动重试或缩短序列／修改batch策略。

目标是检验候选竞争损失能否改善成对NOTA判断，同时保留准确率、PAWS及概率指标。复用已验收同seed的4B K1 DEV基线；两seed、九组DEV与校准数据、raw/R0口径和全部合取标准在[前瞻协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-CANDIDATE-LOSS-DEV.md)固定，不用本轮TEST选方案。DEV数据有复用，属于探索实验。

本轮运行修复仅包括：复用确切历史27B释放凭据的H2限定兼容，以及将底层trainer的TRAIN摘要读取改为复用已验收记录；源文件摘要与数值目标保持不变。CPU准备在领卡之前完成，后续DEV评分与结果分析不阻塞独立NPU工作。

两容器保留，Ceph日志、心跳和终态由脚本监控，600秒兜底。H1 DEV两seed推理及CPU评分已exit0且释放，H2效率诊断在卡5；共享前缀已完成并释放卡4。现有任务占用不等于算子满载；没有完成、质量收益或门禁通过声明。

[当前结论](Current-Conclusions) · [队列与依赖](Experiment-Queue-and-Dependencies)
