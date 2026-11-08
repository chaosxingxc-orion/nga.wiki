# H2：4B 候选竞争损失 DEV 探索

截至 **2026-11-08 22:33:41 UTC（175服务器北京时间11月9日06:33:41）** 的单次脚本摘要，H2两个seed仍在训练，无完整H2 DEV/TEST收益。DEV后台服务身份匹配，等待各自训练终态。旧producer因runtime_contract导入失败而exit1，native未启动，卡4已确认释放。导入修复候选因后置冻结改变0755权限被拒；仅两处权限已恢复并通过实施方最终验证，独立验收/新启动仍待完成。

## 目标与冻结配置

H2 探索将 K1 的 gold-token CE 改为 K2 候选集合内的 question CE，是否能改善真实候选与 NOTA 的成对判别，同时保留准确率、PAWS 与概率指标。K2 同时改变候选竞争和加权，因此结果不能单独归因于其中任何一项。复用同 seed 已验收的 4B K1 DEV 基线；两 seed、九组 DEV／校准面板、raw 与 R0 口径及合取标准均已预注册。DEV 数据复用使本实验属于探索；不以本轮 TEST 选方案。

| 正式训练 | 冻结设置及已知进度 |
| --- | --- |
| 模型与数据 | Qwen3.5-4B-Base，decision-v7 TRAIN 15,576 题；seed2 和 seed3 各自从 Base 开始，各占一张卡，非两卡数据并行 |
| 进度 | seed2物理卡2：1941/3116；seed3物理卡3：1973/3116。22:33:41 UTC快照，进程代际匹配，无终态/宿主失败标记；有界日志未见所筛选错误签名，不是全局健康保证 |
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
| 真实格式CPU消费者 | bf16真实格式TESTONLY fixture、native16及原数值函数获限定接受；实际静态命令被拒：依赖在验证前导入，且挂载整个实验树。当前接续任务同时修复这两处缺陷及新R3配置绑定；无真实张量比较、无实际数值准入。 |
| 后续诊断包 | 旧真实producer于175时间06:10:43 exit1，未做问题更新；runtime_contract导入失败，native未启动，06:10:47卡4释放。新导入修复保持数学不变；独立审查发现冻结后两处脚本模式0555不符0755，零启动。两处模式恢复后实施方最终verify exit0，独立接受待完成；旧拒绝证据保留。 |

上述结果不证明根因、训练等价、优化安全性或提速。相等的 loss 不能证明梯度相等；RNG／dropout 是待检验假说。门限保持不变，诊断通过执行不代表通过数值验收。

## 同TEST前瞻方案

[同TEST协议](H2-Same-TEST-Protocol)已独立审查并在结果出现前冻结，主仓预注册已发布。两个K2终点成员对自身Base和同seed K1进行完整比较；保留失败成员及所有控制，区间为24项未作多重调整的条件描述性区间。配置化接入在开发，尚无H2 TEST执行或收益。

## 历史证据索引

以上链接保留各次已接受诊断的全部精确指标、分母、比较范围和限制；这些独立运行的数值不能互相替换或合并为 H2 效果。早期准备和启动状态已由上述时点状态取代。有关原 DEV 接续准备的限定范围，见 [配置化源码审查](RC1-H2-DEV-Configured-Review.json)；其旧的未就绪状态不代表当前 CPU 等待服务。[当前结论](Current-Conclusions) · [研究状态与计划](Research-Status-and-Plan)
