# H2：4B 候选竞争损失 DEV 探索

截至 **175服务器北京时间2026年11月9日08:42:52**，H2两seed训练继续，无完整DEV/TEST收益。诊断NPU执行及卡4释放完成；真实元数据、66文件清单和诊断读取范围已接受。早期CPU启动的挂载检查上下文错误已修复并独立接受。真实CPU容器与事件均exit0（约40.43秒），独立复算2977行确认基线超限，结论INCONCLUSIVE，不能认定优化等价。同TEST静态预置及单seed独立绑定已限定接受；事件延迟源校验修复已独立接受，CPU事件服务已实际启动并验证进程身份；最终汇总凭据循环修复已独立接受，静态部署已独立接受，未声称真实TEST启动。

## 目标与冻结配置

H2 探索将 K1 的 gold-token CE 改为 K2 候选集合内的 question CE，是否能改善真实候选与 NOTA 的成对判别，同时保留准确率、PAWS 与概率指标。K2 同时改变候选竞争和加权，因此结果不能单独归因于其中任何一项。复用同 seed 已验收的 4B K1 DEV 基线；两 seed、九组 DEV／校准面板、raw 与 R0 口径及合取标准均已预注册。DEV 数据复用使本实验属于探索；不以本轮 TEST 选方案。

| 正式训练 | 冻结设置及已知进度 |
| --- | --- |
| 模型与数据 | Qwen3.5-4B-Base，decision-v7 TRAIN 15,576 题；seed2 和 seed3 各自从 Base 开始，各占一张卡，非两卡数据并行 |
| 进度 | seed2物理卡2：2040/3116；seed3物理卡3：2068/3116。00:42:52 UTC快照，进程代际匹配，无终态/宿主失败标记；有界日志未见所筛选错误签名，不是全局健康保证 |
| 训练 | 每 seed 3116 optimizer updates；global batch 10，micro_tokens 12000，max_length 4096；LoRA rank 16、alpha 32、dropout 0.05；bf16 基座、fp32 LoRA |
| 优化器与调度 | AdamW，weight decay 0.01，gradient clip 1.0；配置学习率 **1e-4 为 OneCycleLR 峰值**，不是全程固定学习率，实际学习率随进度变化 |

| DEV | 当前状态及边界 |
| --- | --- |
| 实际接续 | 已审查的服务已实际部署并在 CPU 等待；观察时两 seed 均因缺少真实训练终态而 Pending，未签发 lease、未领卡、未开始真实 DEV 推理。该观察是时点状态 |
| 后续条件 | 每个 seed 需各自完整训练发布及释放凭据、真实任务绑定的权限和即时资源检查，随后才能推理；释放后进行 CPU 评分，双 seed 结果齐备后比较。合成全链重放只证明限定的功能覆盖，不是真实 DEV 结果。见 [DEV 合成集成审查](RC1-H2-DEV-Integration-Review.json) |
| 结果 | 尚无完整 H2 DEV 效果或科学验收；不能推断训练收益。固定评分器对既有 TRAIN 控制数据的读取属于既定评测，未改变评分定义 |

## 工程诊断

| 已接受诊断 | 结论与精确结果 |
| --- | --- |
| 双 seed scalar | 两 seed 基线均超过注册绝对上限；每 seed 只有一个 candidate repeat，少于要求的两个。次级 candidate≤2N 不能覆盖失败；不接受 scalar 或 timing。[完整审查与每 seed 精确值](RC1-H2-Scalar-Review.json) |
| 基线重复性 | loss 相同，但 gradients、moments 和 parameters 超固定门限；两独立进程各一次更新的比较只能支持负工程结论。[精确数值与审查](RC1-H2-Repeatability-Review.json) |
| 首个保存差异 | 914/2977 比较行超限；所选 layer9 gate_proj LoRA-B 在第二个问题的累计梯度处首次保存到差异。这是所测边界的首个差异，非全局首个差异。[实际结果审查](RC1-H2-First-Divergence-Actual-Review.json) · [执行证据](RC1-H2-First-Divergence-Execution.json) |
| 公开因素诊断 | 目标问题的公开输入和先前累计梯度一致，传入 cotangent 及后续累计梯度不同；局部代数近似及其残差为描述性结果。另有前向分数差异，cotangent 差异来源未知。[结果与精确数值](RC1-H2-Public-Factor-Conclusions) · [独立审查](RC1-H2-Public-Factor-Review.json) |
| CPU生命周期 | 原CPU producer→binder/replay→completion→G已独立限定验收：172项比较零差异、16份重放张量。小型CPU float32模型、模拟Docker/资源，TESTONLY；不是NPU数值证明或正式payload准入。 |
| 真实格式CPU消费者 | bf16真实格式TESTONLY fixture、native16及原数值函数获限定接受；验证前导入、过宽挂载两项缺陷已修复，精确新PLAN获得源码/配置限定接受。旧watcher因162921409字节claim超过1MiB上限退出2；有限四凭据读取修复已独立接受，真实G元数据验证通过并生成66项清单请求。复用原终态/释放，不重跑NPU；66文件精确诊断读取范围已接受；原启动失败已保留；修复后真实CPU容器与事件exit0，实际结果独立审查确认INCONCLUSIVE_BASELINE_CEILING_BREACH。 |
| 新代际真实诊断 | 路由及真实绑定通过独立审查后仅启动一次；producer/native退出0，native终态complete、16次调用；卡4释放凭据已由脚本确认。执行链通过不等于数值或科学结论通过。 |


实际 R3 诊断的 CPU 数值审查已完成，结论 **INCONCLUSIVE_BASELINE_CEILING_BREACH**。两次 seed2、cursor0 的单步基线比较，无 candidate arm：

| 类别 | 比较行 | 超限行 | 最大归一化误差 | 固定上限 |
| --- | ---: | ---: | ---: | ---: |
| loss | 1 | 0 | 0 | 0.001 |
| gradients | 992 | 374 | 0.016504332109558494 | 0.001 |
| moments | 992 | 339 | 0.023541696964618223 | 0.001 |
| parameters | 992 | 234 | 1.9993420935204909 | 0.0001 |

归一化分母为max(1e-8,max(abs(a)),max(abs(b)))，分子为float64的max(abs(a-b))。全部2977行从实际保存张量独立复算；66文件是产物数量，不是独立样本数。参数最大误差约2来自真实异号小值，不是百分比。初始化参数相同。

采样原生重放的8项固定输入重复和4项对角捕获比较均精确相等。q1的g/u在两次基线中相同，传入dh不同（1829191元素不同，归一化差0.0058823529411764705）；切换dh时输出1745980元素不同，归一化差0.005182926829268293。这缩小到已采样目标路径的差异，不证明全局根因或普遍不变性。目标累计梯度的首个不同保存边界为1，误差0.00624774590330637；不是全局首个差异。已有TARGET-FACTORS分析已独立接受：原始/重计算输入及目标先前累计梯度相同；最早保存的局部反向差异在down_proj输出cotangent dz，488874/732160坐标不同，距离0.0057251908396946565。此为局部保存边界，不是上游或全局根因。**结束本条效率资格诊断，保留原H2实现；不采用优化、不新增NPU诊断、不放宽阈值。**

上述结果不证明根因、训练等价、优化安全性或提速。相等的 loss 不能证明梯度相等；RNG／dropout 是待检验假说。门限保持不变，诊断通过执行不代表通过数值验收。

## 同TEST前瞻方案

[同TEST协议](H2-Same-TEST-Protocol)已独立审查并在结果出现前冻结，主仓预注册已发布。两个K2终点成员对自身Base和同seed K1进行完整比较；保留失败成员及所有控制，区间为24项未作多重调整的条件描述性区间。实际冻结schema及事件回调接入修复已独立通过87项检查及9条真实元数据CLI；仅为源码/配置接受。175静态部署预置已独立接受；按seed事件的延迟源校验修复已独立通过36项检查，CPU服务已实际启动；控制器2499373及监督进程2499372身份匹配，两seed独立等待真实训练终态，文件事件+600秒兜底。配置绑定的额外双seed等待已修复并通过限定审查；最终汇总凭据循环修复已独立接受，静态部署已独立接受；真实成员产物、功能DEV、运行等价和实际服务绑定仍按各阶段完成；冻结范围/指标/成员不变，尚无H2 TEST执行或收益。

## 历史证据索引

以上链接保留各次已接受诊断的全部精确指标、分母、比较范围和限制；这些独立运行的数值不能互相替换或合并为 H2 效果。早期准备和启动状态已由上述时点状态取代。有关原 DEV 接续准备的限定范围，见 [配置化源码审查](RC1-H2-DEV-Configured-Review.json)；其旧的未就绪状态不代表当前 CPU 等待服务。[当前结论](Current-Conclusions) · [研究状态与计划](Research-Status-and-Plan)

The bounded saved-target analysis is independently accepted as a negative/localizing result. H2 numerical qualification remains **INCONCLUSIVE_BASELINE_CEILING_BREACH**, with no candidate arm. In two baseline processes at seed 2, cursor 0 (one completed update, 496 trainable tensors), the accepted 2,977 comparisons contain loss 0/1, gradient 374/992, moment 339/992 and parameter 234/992 ceiling breaches. Maximum normalized differences are respectively 0, 0.016504332109558494, 0.023541696964618223 and 1.9993420935204909. The frozen distance is float64 max(abs(a−b))/max(1e-8,max(abs(a)),max(abs(b))); ceilings remain 1e-3 for loss/gradients/moments and 1e-4 for parameters. Each non-loss category covers 64,929,792 paired scalar positions; these are dependent comparisons, not independent trials.

For layer9 gate_proj LoRA-B, question1/chunk0, measured original/recompute inputs and prior target accumulation agree across repeats. The earliest discrepant boundary in the saved local backward dependency chain is down_proj output cotangent dz: 488,874/732,160 unequal coordinates and distance 0.0057251908396946565. The target output cotangent dB differs in 1,745,980/2,635,776 coordinates, distance 0.005182926829268293. Cumulative boundary0 is exact; boundary1 differs in 116,479/147,456 coordinates, distance 0.00624774590330637. These observations localize the mismatch before target-gradient accumulation; they do not establish its upstream/global cause or exclude unobserved checkpoint differences.

Accepted isolated native replay evidence has 8/8 exact fixed-cell repeat pairs and 4/4 exact diagonal-to-capture pairs, across 16 tensors and two iterations per cell. At q1, changing only dh reproduces the saved dg contrast; fixed-dh swaps use identical g/u and therefore do not demonstrate invariance to changed operands. The descriptive public-product rounding surrogate matches 147,439/147,456 q1 target coordinates, leaving 17 residuals (maximum 1.52587890625e-05; residual L2/observed L2 0.004209713119144685). Q0 has nine identical per-repeat residuals (maximum 1.9073486328125e-06) that cancel across repeats. This surrogate is neither exact native replay nor a causal percentage.

**Stop this efficiency qualification route and retain original H2 unchanged.** No optimization adoption or new NPU diagnostic is approved. The scope is two saved questions/chunk0, one seed and one update; it supports no global determinism, training equivalence, speedup or H2 scientific-acceptance claim.
