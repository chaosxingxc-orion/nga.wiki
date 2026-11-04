# Typed Decisions：Qwen 固定基座公共 TEST

当前状态（2026-11-04 11:16 UTC（常规任务摘要11:09，Typed9B实际启动11:14））：0.8B推理已完成待结果验收；2B于11:07:33 UTC在175 chip6真实启动；9B于11:14:24 UTC在chip0实际启动，4B等待skills4B释放后接续。尚无本页已验收模型指标。

## 目的、假设与边界

在相同公共 TEST 与冻结指标下补齐 Qwen3.5 Base 0.8B／2B／4B／9B 的直接驱动比较，检验模型规模变化是否对应 typed decision 与概率质量变化，不预设单调提升。对照历史参考模型的指标公式，但明确读出协议差异，不作为训练收益或严格端点复现。

任务关联 survey §2.2.4 defect17（专家定义的 level 读取）；本轮仅提供原始分布上的描述性基线，不能据此证明定义重排不变性、判别能力或跨规则泛化。无约束 TEST 最优可由查表得到，因此该面板不能单独证明 System1 能力；定义改变且答案应改变的判别配对须另行预注册，本轮不提出不变性结论。不使用 TEST 选择温度、阈值、提示或训练候选。

## 冻结人口与协议

LocalLLaMA/typed-decisions `all/test`，400 个 states、每个五问，共 2,000 决策；choice600／noul600／score800。所有原始样本、候选及定义顺序保留，无截断或排除，最大输入680tokens。source SHA256 `4f294f218ea1da27f3efef936359389c62ea4d3973a41457732990f1d31b647c`。

协议 `typed-qwen-single-question-full-label-v2`：每问一次 full-label forward，fp32、HF32关闭、batch1；保持候选定义与类型，noul 使用 Yes/No 到 true/false 的明确映射。200个没有criteria定义的noul问题保留发布形式，不根据gold编造定义。此协议不同于发布者一次提交五问的 endpoint；相同评分公式不代表相同推理协议。

Gold 保留原始浮点概率，不重新归一化，gold仅供CPU评分。原始状态、问题、候选与gold身份绑定；缺失、无效或非有限读数使严格完整结果失败，不用均匀回退补成成功。无新增科学通过阈值。

| 指标 | 冻结计算口径 |
| --- | --- |
| Accuracy | 预测与gold各自first-argmax是否一致，严格按原始gold key顺序处理平局，分母2,000 |
| KL(q‖p) | 发布者score_one公式，epsilon1e-9，原始gold质量不归一化 |
| Brier | 候选概率平方误差求和，再对问题取平均 |
| ECE10 | top-confidence与hard correctness；保留发布者分箱及逐bin累加顺序 |

Scorer SHA256 `6854ef67b8cff64ebc71e5b47d0f44e78f92124fc0d62f539095cab5625844f8`。按type和workflow分层属于本项目附加统计，不增加独立数据集数。CPU消费者4线程、chunk64，归并顺序固定；已验证串行／并行及原生运算顺序一致。

## 模型与结果

| 模型 | Accuracy | KL | Brier | ECE10 | 状态 |
| --- | --- | --- | --- | --- | --- |
| Qwen3.5-0.8B-Base | — | — | — | — | 推理完成，等待独立结果验收 |
| Qwen3.5-2B-Base | — | — | — | — | chip6运行中 |
| Qwen3.5-4B-Base | — | — | — | — | 完整输入已验收，等待资源绑定与启动审查 |
| Qwen3.5-9B-Base | — | — | — | — | chip0运行中 |

完整代码与输入验收不授予NPU启动资格。后继依据真实执行终态、物理退出及锁内资源领取启动；推理释放后CPU评分异步。固定基座公共TEST不等待PT2训练候选。结果需保存读数全量重建与独立核验后更新本表。

预注册已于推理前提交并推送至远程 Wiki（bbfdfa6）；首个模型推理完成、第二个模型运行中，尚无已验收指标。

[当前结论](Current-Conclusions) · [队列与依赖](Experiment-Queue-and-Dependencies) · [参考指标](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)
