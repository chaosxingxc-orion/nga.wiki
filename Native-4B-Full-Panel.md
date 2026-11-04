# 4B 固定基座完整原生公共 TEST

更新：2026-11-04。固定基座结果已独立重建并允许报告；不代表训练收益或整场科学验收。

| 指标 | 正确 / 总数 | 准确率 |
| --- | ---: | ---: |
| one_forward 总体 | 30552 / 46320 | 65.958549% |
| choice | 12391 / 18808 | 65.881540% |
| yes_no | 13992 / 17572 | 79.626679% |
| score 精确匹配 | 4169 / 9940 | 41.941650% |

与同一人口、同协议 2B 相比增加 3770 个正确决策、8.139033 个百分点。这是模型规模比较；adaptive 未评测，不报告本次 score MAE。类型分层是 NGA 自定义补充统计。

**设置与可比性。** Qwen3.5-4B-Base；avbiswas/bev-decision default 公共 TEST，24386 行、46320 问。Transformers full-label、FP32、HF32 off、batch1、max8192、无截断；保留九个语义重复及 44 条超过4096的输入。与原生0.8B/2B人口一致；与6518问 numeric_temporal、文献 vLLM top20/H100/Tacit 训练权重分列，上游发布运行的确切 revision lineage 仍未知。对应 defect 4 与测量完整性；公开标签记忆是退化最优，此结果不能证明学习有效性或业务泛化。

**证据与边界。** 全部记录、身份、顺序、已保存的 selected-label FP32 操作数、预测及CPU报告独立重建，185391项检查通过，最大算术误差0；主会话另行核对43个依赖指纹。生产未保存完整词表向量，其有限性属于推理时验证，不能宣称从产物独立重放完整词表。520个极端qid、622个低样本qid，合计625个不同qid被标记；lookaround/inventory完美组为常量gold，另有offered_remedy大样本完美组。分布审计保留，不能把完美组直接解释成鉴别能力。

**执行。** 单卡chip5，reserved/peak 20.544921875 GiB。前置独立执行审查时间11月3日07:01:17，实际启动07:05:39；12:32:26退出0，真实释放事件12:32:30.277019 UTC。runtime、host、CPU与独立重建终态均0。没有独立PREREG草稿文件，预运行绑定证据为当时的独立执行审查，不补写成运行前文件。

**证据指纹。** HOST-PLAN `1caf25e63794c7d641e9244952c05ae1645404aa217a4144bcf9426c2476eb01`；CPU summary `49d84a5a4979ba8fbc8594fac37118a1f6ed91cdda7da77a69de9e987c206405`；独立结果回执 `7516e0a745ea95ce4cbd3835273c01461f6efd78c8c94b1243488c479ce94096`。可查询路径与逐模型信息见[仓库结论记录](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BEV-NATIVE-INCREMENT-2026-11-03.json)。

更正（2026-11-04）：旧页面的待启动/运行状态已被实际终态及结果替代，历史保留在Git。原始回执中“ordinary / not Astra”身份描述不作为模型事实；默认子智能体继承主模型，部署身份未独立核实。本次仅接受固定基座公共TEST结果报告，不授权训练候选TEST。

[实验总账](Current-Conclusions) · [同协议2B](Native-2B-Full-Panel)
