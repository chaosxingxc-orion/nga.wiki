# 实验队列与依赖

当前结论（2026-11-04 14:55 UTC）：**完整笛卡尔积和全部评价未完成；可执行后继供给不足，持续满载未达标。** 175（100.100.135.175，8×Ascend910B3）14:30:57 UTC快照八卡均无NPU进程、AICore为0%。这不是全天空闲率。

| 范围 | 当前结论 | 剩余 |
| --- | --- | --- |
| 近期Qwen四规格×18面板 | 72格推理/评分及主验收完成 | 全局矩阵及部分评价口径仍缺 |
| 历史参考登记范围 | 36/38有结果，非完整笛卡尔积 | 2个Open-Jev×JEVal数值准入阻塞；跨模型适用性仍有缺项 |
| 已盘点Jev-bench22面板 | 12×4推理完成 | 10×4＝40格未完成，非全项目剩余分母 |
| MMLU四规格 | 4000条映射独立检查通过，保留重复描述候选 | 四模型72次非TEST forward实际完成，数值复核通过；正式TEST接续准备中 |
| FEVER evidence | 独立4000映射/数值复用与exact审查通过，卡4/5/6/7真实启动 | 推理后异步CPU评分与独立结果验收 |
| 大候选集与软标签 | 已识别共同功能缺口 | Banking77/CLINC150/MASSIVE/LEDGAR/GoEmotions及其余软标签面板 |
| 同TEST训练收益 | 尚未验证；9/9成员证据已接入 | 已确定firstK1诊断误作全局否决的实现缺陷，版本化修复/代码审查中；未获最终准入 |

## 空闲原因与纠正

上一波StrategyQA8项及ordinal12项已消费，缺少可立即执行的后继；已完成节点不能算队列储备。1000题短面板纯推理通常数分钟，CPU前端的适配、构包和逐次启动准备跟不上。固定卡/前驱绑定也限制灵活派发。已有事件接续能执行准备好的任务，但无法凭空产生合格输入。CPU评分已经异步，本次空卡主因不在评分占用设备。

先补MMLU/FEVER及共同适配器功能，再以配置批量铺开。独立基座推理不等待训练资格或无关CPU结果验收。队列目标是一波可执行任务加一波静态准备，按预计卡时衡量；脚本区分prepared、ready、running、inferred、scored、accepted、blocked，并统计release→ready与ready→start。目标尚未达标，不声称已实现全局DAG或持续满载。

合成probe设置：Qwen3.5 Base 0.8/2/4/9B，拟用卡0/1/2/3；每模型六条人工控制×reference/repeat/adapter共18次forward，fp32、HF32关闭、batch1、最大8192，保存全词表向量。72次forward已实际完成且CPU数值复核PASS，reference/repeat/adapter全词表差值均0。模型答对数为3/6、5/6、4/6、4/6，不代表行为全部正确。用途是验证位置身份与数值实现，非TEST指标、非训练收益。

监控由脚本读日志、心跳和终态，事件触发加600秒兜底。已有授权足够，无需新增用户决策。缺失适配不能靠截断类别、删除样本或重复已完成实验绕过。

[当前结论](Current-Conclusions) · [数据覆盖](Dataset-Coverage) · [参考基线](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)
