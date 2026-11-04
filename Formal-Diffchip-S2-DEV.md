# 正式 diffchip_s2 DEV

当前状态：完整 DEV 结果及恢复来源已独立验收，设备已释放。正式资格成员绑定及真实消费者验证已完成，当前共 7/9 成员；不授予候选 TEST 或训练收益结论。

| 实验／协议 | 模型／变体 | 当前结果 | 状态 |
| --- | --- | --- | --- |
| decision-v7 DEV | Qwen3.5-0.8B-Base，diffchip_s2 adapter | 1059/1264，83.781646% | 结果已验收 |
| transfer-v4 DEV | 同上 | 420/656，64.024390% | 结果已验收 |
| decision-v7 calibration | 同上 | 908/1148，79.094077% | 结果已验收 |
| DEV 决策级置换检查 | 同上 | decision 1/55 flip；transfer 6/34 flip | 分别排除 29、2 对同序样本；无 tied-pair drops |

该角色用于 seed2 异芯片重复性比较，不并入 primary 均值。置换检查是训练内分布的 sanity 检查，总体准确率不替代 paired flip。

协议：原冻结 DEV/calibration、11 个 K cell 与 Track T r3；FP32/rightpad、HF32 关闭、token budget 16384、shard 0/1。原模型、adapter、数据、指标、阈值和统计分母不变，不读取训练候选 TEST。

完整性：148542 条读出全部核验，其中 101124 条为原提交记录的精确导入、47418 条为新计算。冻结报告重建与生产报告完全一致；另独立重算 headline 与配对指标，核实保留容器、真实终态和资源释放。独立检查 892009 项，主会话复核 215 项证据指纹。导入记录不记作新 forward。

解释限制：openjev-synth 序数任务在 tau=0.95 下全部弃答，累计算子准确率为 0、C 分支率为 1；原始 argmax 仍为 372/1080（34.444444%），B2 为 void。Track T selection 共 1 个 B2 pass、5 fail、4 void，部分单元样本少于 30，不能据此宣称稳定泛化或完美一致性。

成员绑定：新配置保留六个已接受成员并绑定本次独立成员证据，真实恢复感知消费者通过；主会话复核 2494 项绑定。后续仍需 QO s2、PT s2、完整 campaign 和候选 TEST 验证。详细过程与原失败证据保留在本地／Ceph，页面状态原位更新。

[当前结论](Current-Conclusions) · [恢复状态](Runtime-Recovery)
