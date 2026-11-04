# 实验队列与依赖

当前结论（2026-11-04 16:18 UTC）：**完整笛卡尔积和全部评价未完成，可执行后继库存不足，持续满载未达标。** 175（100.100.135.175，8×Ascend910B3）15:16:07 UTC快照八卡无NPU进程、AICore为0%；此后MMLU四规格于15:25在卡0–3启动，现四份runtime EXIT0。该快照不是全天空闲率，启动数也不证明持续满载。

| 范围 | 当前状态 | 下一依赖 |
| --- | --- | --- |
| 近期Qwen四规格×22面板/协议 | 88格推理、评分和主验收完成 | 不代表全局NxM或全部统计口径 |
| 历史参考登记范围 | 36/38有结果，非完整笛卡尔积 | 两格数值准入阻塞，跨模型适用性待逐格闭合 |
| Jev-bench22×4局部88格 | 64格已验收（含两个软标签面板）；MeasuringHateSpeech4格实际启动；大候选集20格尚未推理 | 不是全项目分母，与近期72格重叠，不能相加 |
| FEVER evidence×4 | 独立复算及主8504指纹复核通过 | 已发布四格；保留非官方口径和0.8B反驳类召回负结果 |
| MMLU×4 | 全1000题/模型独立复算、主验收完成 | 已发布37.4%/52.7%/70.7%/74.9%，重复描述样本保留 |
| ChaosNLI/CivilComments/MeasuringHateSpeech×4 | 12份配置及18,396条映射完成；组件审核、前瞻发布完成；ChaosNLI/CivilComments八容器实际启动 | 八格已独立验收，MeasuringHateSpeech四项接续故障恢复后实际启动；待完整结果复算 |
| 大候选集五面板×4 | 20格尚未推理 | >26候选共用适配，GoEmotions同时需软目标 |
| 同TEST训练收益 | 九成员DEV资格通过；七成员campaign及first-K1选择完成 | 完整桥接、最终精确方案及实质对抗审查、同TEST执行与独立复算 |

CPU评分已异步；当前空卡主因是前端适配、构包、审查与实际启动供给跟不上短任务消费。准备完的任务不自动等于可运行库存。按预计卡时管理ready队列：若八卡补给周期为H小时，至少需8H卡时并留余量。此为目标，尚未证明达标。

配置化队列应区分planned/prepared/ready/running/inferred/scored/accepted/blocked；仅真正科学依赖等待结果，资源释放不应绑定无关分析。已审核后继按资源兼容性领取，事件触发加600秒脚本兜底。监控读日志、心跳与终态，智能体不轮询raw logs。不得靠截断类别、删除样本或重复已完成实验填卡。

[当前结论](Current-Conclusions) · [研究状态与计划](Research-Status-and-Plan) · [参考基线](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)
