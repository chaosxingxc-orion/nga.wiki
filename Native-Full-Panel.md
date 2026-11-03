# 原生 0.8B 完整 TEST 基线

2026-11-03 当前结论：**24,329 / 46,320 = 52.5237478411%**。NPU、释放、CPU 评分及全部记录的独立重建完成，允许发布固定基座描述性结果；不是训练收益，不授候选 TEST 或调参权限。

## 任务、人口和口径

| 项目 | 固定定义 |
| --- | --- |
| 数据 | avbiswas/bev-decision default public TEST，24,386源行、46,320问 |
| 模型 | 固定 Qwen3.5-0.8B-Base，无 LoRA |
| 读出 | Transformers full-label，fp32、batch1、HF32 off、max8192 |
| 重复与长度 | 九个语义重复请求保留；44个超过4096输入全部保留，最大5296 |
| 主指标 | first_index与gold精确相等的题数 / 全46,320问 |
| 类型细分 | NGA附加描述性统计；与主指标同一批记录 |
| Adaptive | NOT_EVALUATED |
| 比较边界 | 与numeric_temporal6518问本地协议、vLLM top20/H100/Tacit训练权重分别列报 |

| 类型 | 正确/问题数 | Accuracy |
| --- | ---: | ---: |
| 全部 | 24329/46320 | 52.523748% |
| choice | 9404/18808 | 50.000000% |
| yes_no | 12100/17572 | 68.859549% |
| score精确匹配 | 2825/9940 | 28.420523% |

## 独立核验及异常解释

原始parquet映射、全46,320条记录的序号/请求/合同/模型身份、committed hash、selected label logits的log-softmax/argmax/margin、CPU报告和生命周期均独立重建，最大数值差0。qid共699种且重复使用，不能用作记录唯一键。生产持久化选中标签logits，未保存全词表向量；全词表finite由固定推理代码检查，不能在本轮从完整向量再次离线复核。

Choice正好50%已专项检查：15,226个index0、3,582个非0预测；18,799种不同raw向量，九次重复与保留的语义重复相符。全部预测均可从raw最大值重建，没有全零fallback或tie。Yes/no预测No15,714/Yes1,858，而gold为No11,662/Yes5,910，解释结果时需保留这种类别偏置。

四个至少30样本的完美qid中，tool_selection779/779、progress_inventory61/61和progress_look_around60/60的gold均为常量，不能作为鉴别能力证据；offered_remedy40/40有多类别，仍仅是描述性子组。699个qid中622个不足30样本；501个子组命中0或1，其中497个不足30。低样本阈值仅用于审计标记，没有事后改门槛。

## 领域细分

以下18个领域来自源元数据，不是18个独立数据集；只作描述性审计，不用于TEST调参。

| Domain | 正确/问题数 | Accuracy |
| --- | ---: | ---: |
| Browser interaction | 72/286 | 25.174825% |
| Civic and safety operations | 124/261 | 47.509579% |
| Contract evidence | 106/320 | 33.125000% |
| Engagement and ranking | 40/82 | 48.780488% |
| Financial reporting and banking | 735/1740 | 42.241379% |
| Game-state decisions | 1129/2039 | 55.370280% |
| Reading comprehension | 829/1422 | 58.298172% |
| Response preference and quality | 1051/3176 | 33.091940% |
| Retail, product, and shopping | 3073/6601 | 46.553552% |
| Scientific and paper understanding | 297/508 | 58.464567% |
| Sensory quality rating | 23/260 | 8.846154% |
| Sentiment, emotion, and moderation | 7439/11526 | 64.541038% |
| Software engineering and code | 597/2039 | 29.279058% |
| Software security | 799/2240 | 35.669643% |
| Spam detection | 169/271 | 62.361624% |
| Spatial and logical reasoning | 3269/8384 | 38.990935% |
| Support and intent routing | 2604/2858 | 91.112666% |
| Tool and workflow decisions | 1973/2307 | 85.522323% |

## 资源和证据边界

单chip7，05:44:02 UTC启动、09:58:54退出、09:58:57释放，CPU评分在释放后执行。运行时reserved/peak为4.83203125GiB；末次心跳累计吞吐约3.035891问/秒/卡，不外推其他人口或训练速度。

完整面板计划SHA320fa112eeea600354559fd3f7b73a30e459002ea8621c47a6d47642e27fa188。独立结果收据SHA222bb7915b43f18088fa385c850b2f32b49dffc29680f170ebac9470de63a6ce。完整过程、逐条证据和异常诊断留本地/Ceph；[最新参考表](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)保留精确分母和协议区分。

更正说明（2026-11-03）：本页原“运行中/尚无准确率”状态由真实终态和独立全记录接受替代。准备期consumer身份问题已在v3修复，旧失败证据保留。历史DEV和6518问TEST数值不变；原生完整52.524%与本地43.679%人口不同，不能相减当提速或质量收益。
