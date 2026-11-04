# Typed Decisions：Qwen 固定基座公共 TEST

当前状态（2026-11-04 11:54 UTC）：四规格全部通过保存读数全量独立重建与指标验收，共8000次决策、每模型400states／2000questions。原生评分公式已逐条对齐，仍不宣称五问端点推理等价或训练收益。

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
| Qwen3.5-0.8B-Base | 38.4% | 0.639049439 | 0.319158819 | 0.208538028 | 已独立验收，768/2000 |
| Qwen3.5-2B-Base | 46.0% | 0.489223254 | 0.247655881 | 0.123971923 | 已独立验收，920/2000 |
| Qwen3.5-4B-Base | 55.7% | 0.404785680 | 0.194924770 | 0.070808215 | 已独立验收，1114/2000 |
| Qwen3.5-9B-Base | 58.5% | 0.308770753 | 0.157799407 | 0.037623090 | 已独立验收，1170/2000 |

完整代码与输入验收不授予NPU启动资格。后继依据真实执行终态、物理退出及锁内资源领取启动；推理释放后CPU评分异步。固定基座公共TEST不等待PT2训练候选。结果需保存读数全量重建与独立核验后更新本表。

预注册已于推理前提交并推送至远程 Wiki（bbfdfa6）；四模型均已实际执行，四规格结果已验收。前两规格与后两规格分别主复核8,075项证据哈希，400states／2000questions分母保持不变。2B总体四项指标优于0.8B，但score子类准确率34.0%→32.5%，规模收益不均匀。具名Astra审查尚未完成。

[当前结论](Current-Conclusions) · [队列与依赖](Experiment-Queue-and-Dependencies) · [参考指标](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)
