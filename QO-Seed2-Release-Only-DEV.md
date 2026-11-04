# QO seed2 正式 DEV 控制结果

结果与成员资格核验截至：2026-11-04 07:10 UTC。**工程完整性及独立成员审查通过；正式资格已绑定为 8/9，剩余 PT seed2。**

该实验检验移除业务 input 后的控制表现。Qwen3.5-0.8B-Base 加 QO seed2 LoRA，primary input mode 为 `drop`；这些数值用于诊断问题与候选本身的可预测性，不代表完整业务输入下的模型能力，也不构成训练收益。

| 分区 | 正确数／题数 | 准确率 | ties |
| --- | --- | --- | --- |
| decision-v7/calibration | 479/1148 | 41.724739% | 0 |
| decision-v7/dev | 507/1264 | 40.110759% | 0 |
| transfer-v4/dev | 291/656 | 44.359756% | 0 |

配对置换按原决策级协议：decision DEV 共 84 对，排除 29 对同序、无 tied pair，使用 55 对、21 次 flip（38.181818%）；transfer DEV 共 36 对，排除 2 对同序、无 tied pair，使用 34 对、3 次 flip（8.823529%）。仅作控制诊断。

Track T 保留 `void`、小样本和 `fail` 结论：`akhilaaa3-medium/ordinal` 的 B2 为 fail（n_units=3）；多个单元低于预注册最小样本数。部分零 operator 准确率来自拟合阈值下全部 abstain，不能解释为模型有效性或不变性成功。`kev-banking77` calibration 的 0/60 也保留为异常诊断。

设置沿用事前登记：DEV/calibration、Track K/T、rightpad FP32、HF32 off、token budget 16384、record-grade，单卡 chip3。数据拆分、指标及阈值保持冻结；未读取候选 TEST。QO 自身训练成功是数据依赖，前一 PT2 容器仅是物理资源前驱。NPU 释放后 CPU 消费完成。

独立复核覆盖 32 个 JSONL、148,542 条 readout、人口与元数据、模型身份、完整容器／释放链、指标重算及报告逐字节重建。`scientific_acceptance=false`、`adoption_candidate=false` 保持不变；成员证据消费及独立成员裁决已通过；完整 campaign 裁决仍须完成。新资格配置保留既有七个成员描述及其证据，QO 的成员通过不构成候选采纳或 TEST 启动结论。

执行身份：`15b9236dbe63479cacabb5f13d752210947e222ceba3d4684852d8dade5f9da6`。详细审查材料保存在本地 `qo-actual-dev-result-independent-20261104-v1`；页面维护最新结论，历史及更正原因见 Git。

[当前结论](Current-Conclusions) · [PT seed2](PT-Seed2-Training-Recovery)
