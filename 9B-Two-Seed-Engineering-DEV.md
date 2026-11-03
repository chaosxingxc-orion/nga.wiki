# 9B 两种子工程 DEV 对比

**DESCRIPTIVE_TWO_SEED_DEV_COMPARISON**。该表汇总两个已独立重建的 DEV seed，不能替代正式资格、campaign 或 TEST。

| 任务 | seed2 | seed3 | seed2−seed3 | 固定 K0 | seed2 增益 | seed3 增益 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| decision-v7 | 87.420886% | 87.420886% | +0.000000 pp | 79.351266% | +8.069620 pp | +8.069620 pp |
| transfer-v4 | 82.926829% | 81.097561% | +1.829268 pp | 73.932927% | +8.993902 pp | +7.164634 pp |

两个 seed 的描述性平均：decision-v7 **87.420886%**，transfer-v4 **82.012195%**；相对固定 K0 分别为 **+8.069620 pp** 和 **+8.079268 pp**。seed 数量为 2，不计算跨 seed 置信区间，不将平均值写入正式资格。

两个结果均已独立核验生产报告、原始 first-max 和生命周期；seed2 使用历史 legacy release binding，seed3 保留历史缺 claim hash 的限制。该 9B 工程对照不新增为正式 0.8B 九成员资格的门禁；正式 campaign 与实际 Astra 审查仍按原计划独立推进。

跨 seed 对齐检查：training_variant 完全一致；有序 1920 题身份、数据文件、提示、dtype 和 readings 逐项一致。两个 seed 的均值仅描述性汇总，不算正式采用裁决。

相同总准确率复核：两个 seed 的 decision 均为 1105/1264，但 56 题预测不同，1264 题分数向量全部不同；相同 headline 并非相同读数文件。该检查不替代模型来源验收。

原始报告 SHA-256：seed2 `4d19e2765ab48110c8dd386a08c2015e3973f7aaa6341e49b284b2b8168ea486`；seed3 `0201b37f0180ffe6e306b0439b9d2084eb3b88b1450c138c7616d4b6f53404e9`。逐题区间与 seed3 细节见 [seed3](9B-Seed3-Engineering-DEV)。
