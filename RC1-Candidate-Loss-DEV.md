# H2：4B 候选竞争损失 DEV 探索

当前状态更正（2026-11-08 00:35 UTC）：H2卡2/3仍运行1046/3116、1054/3116；后继factor诊断实际失败并释放，不是运行中。H2 DEV尚未arm，旧实现任务已结束；以[最新报告](Research-Status-and-Plan)和[任务图](Experiment-Queue-and-Dependencies)为当前状态。原首差异独立负工程结论与历史数值保持不变。

更新：2026-11-07 14:33 UTC。

正式训练14:22 UTC脚本读数：卡2 seed2为618/3116，卡3 seed3为603/3116，均无错误标志。新的首差异实际结果已由Astra限定接受为工程负结果：914/2977行超固定门限，第二问题layer9 gate_proj LoRA-B累计梯度首次出现保存差异；并未证明根因。该接受结论取代上文“实际结果待审”的旧状态，[精确审查](RC1-H2-First-Divergence-Actual-Review.json)。

后继factor准备被退回，未启动；原因是旧adapter摘要使CPU prepare失败、真实算子因素语义待核验、因子证据未闭合到消费路径和峰值内存估计不准确。该修复后来获得限定公共接口观测准入并实际执行，但producer在2026-11-07 14:52:24 UTC退出1，卡5已释放，CPU结果未生成；本轮有界失败诊断运行。真实DEV自动接续亦未就绪、未arm：后台运行、失败lane隔离、缓存报告认证、实际配置化全链和现有资源服务调用仍需完成；已有独立修复进程，不等待训练完毕才写代码。两分支不阻塞无关参考TEST任务。详见[当前报告](Research-Status-and-Plan)。

当前状态：2026-11-07 11:52:05 UTC（北京时间19:52）的175专用脚本摘要。两seed各单卡训练仍在运行，尚无完整训练或DEV效果结论。

| 模型／任务 | seed | 175物理卡 | 当前状态 |
| --- | --- | --- | --- |
| Qwen3.5-4B-Base，K2候选竞争损失 | 2 | 2（逻辑0） | 513/3116；1,151.20 tokens/s/卡；reserved约31.24GiB |
| Qwen3.5-4B-Base，K2候选竞争损失 | 3 | 3（逻辑0） | 491/3116；813.18 tokens/s/卡；reserved约31.28GiB |

固定LR 1e-4、batch10、maxlen4096、micro_tokens12000、3116步，两seed从自身Base开始；模型、数据及rc1镜像复用已验收凭据。单次心跳吞吐不能预测稳定吞吐或完整训练显存。没有自动重试或缩短序列／修改batch策略。

目标是检验候选竞争损失能否改善成对NOTA判断，同时保留准确率、PAWS及概率指标。复用已验收同seed的4B K1 DEV基线；两seed、九组DEV与校准数据、raw/R0口径和全部合取标准在[前瞻协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-CANDIDATE-LOSS-DEV.md)固定，不用本轮TEST选方案。DEV数据有复用，属于探索实验。

本轮运行修复仅包括：复用确切历史27B释放凭据的H2限定兼容，以及将底层trainer的TRAIN摘要读取改为复用已验收记录；源文件摘要与数值目标保持不变。CPU准备在领卡之前完成，后续DEV评分与结果分析不阻塞独立NPU工作。

两容器保留，Ceph日志、心跳和终态由脚本监控，600秒兜底。H1 DEV两seed推理及CPU评分已exit0且释放，H2效率诊断两seed的CPU消费已exit0。该数值诊断的两 seed 均出现重复基线超限：loss/gradient/moment/parameter 的 baseline 最大归一化差异分别为 seed2 `0.029147981/0.860240673/1.175716144/1.999027181`、seed3 `0.042721082/0.938794998/0.750546188/1.998944189`，均超过注册绝对上限 `0.001/0.001/0.001/0.0001`。candidate≤2N的次级规则不能覆盖基线或绝对上限失败；每 seed 只有一个 candidate repeat，也未满足两次要求。因此不接受 scalar、timing 或 speed claim。Astra限定审查通过，可发布为负工程结果；dropout/RNG仍是待诊断假说，不是根因结论。

**接续状态：尚未完整就绪。** 已完成的真实重复性诊断为负工程结论；新定位诊断和DEV集成是两条独立CPU工作线。

| 工作线 | 当前结论／状态 | 真正前置与下一步 |
| --- | --- | --- |
| H2正式训练 | 卡2/3各单卡运行；两路错误标志0 | 保持既有配置，完成3116步并发布checkpoint、释放资源 |
| 首个差异定位 | 两项功能缺口已关闭：Astra独立442项检查通过，21项包内源码摘要核对一致。PREPARATION_ACCEPTED | 已在175卡5实际启动：12:08:59 UTC；固定RC1容器与claim/binding对应，12:09脚本观察running，尚无终态或数值结果 |
| H2 DEV完整链路 | Astra已独立重放并限定接受同一身份双seed合成全链：15项集成、23项嵌套准备、12项定点观察、178项结构检查符合预期 | 生产包已筛出31文件，但真实自动接续首轮仅交付只读检查入口，源码未就绪；补齐各seed调度、lease绑定和最终collector的任务及后继审查已排队 |
| 真实H2 DEV | 尚未启动、无收益结论 | 必须有真实完整checkpoint发布、释放回执和已接通的DEV路径；合成测试不能替代 |

新诊断已按“CPU修复 → Astra审查 → 条件化实际启动 → 真实终态触发Sol分析 → Astra结果复核”排队。预运行审查失败不会领卡；终态等待由脚本执行，600秒兜底。该分支不依赖无关的DEV采集器，也不停止正式H2训练。

[当前结论](Current-Conclusions) · [队列与依赖](Experiment-Queue-and-Dependencies)

[scalar 两seed限定审查 JSON](RC1-H2-Scalar-Review.json)

重复性诊断当前状态（2026-11-07 UTC）：两个独立进程各一个 baseline 更新已执行；NPU 于11:06:23写终态，卡5于11:06:25释放，自动 CPU 消费退出0。执行采用固定RC1镜像、seed2/派生seed2000006、496项张量、bf16、dropout0.05和冻结比较器，不改动卡2/3的正式训练。

重复性诊断已由 Sol 独立复算及 Astra 对抗式复核，**仅接受负工程诊断结论**：`INCONCLUSIVE_BASELINE_CEILING_BREACH`。2,977项比较逐项一致，Astra的9,605项数值／来源检查及43项补充检查通过；证据完整不等于数值门限通过。

| 比较类别 | 最大归一化差异 | 固定上限 | 超限比较数 |
| --- | ---: | ---: | ---: |
| loss | 0 | 0.001 | 0/1 |
| gradients | 0.016593644603225124 | 0.001 | 357/992 |
| moments | 0.023601385058597317 | 0.001 | 316/992 |
| parameters | 1.9990351390379766 | 0.0001 | 229/992 |

比较数是张量／标量行数，不是独立运行次数或元素失败率。初始496个可训练张量完全一致，初始Adam状态为空；最早保存到的差异位于裁剪前LoRA-B梯度。最坏参数从零出发产生相反方向约±4e-6的首步更新，归一化比值接近2仍按原门限判失败。全部初始LoRA B为零，因此相同loss不能证明相同梯度；RNG和代表性dropout记录一致也不能定位根因。

下一步：在原有12个K2问题反向边界记录候选分数、逐题损失及已知异常的layer9 gate-projection LoRA-B梯度，先定位首个差异，再判断是否需要局部原始／重计算mask证据。首轮发现的微批原始／重计算关联及独立数据完整性缺陷已修复，Astra独立442项检查通过。准备已限定接受；实际定位诊断于12:13:14 UTC完成，producer exit0、卡5释放回执及自动CPU消费者exit0已核实。Sol复算及Astra审查已完成，限定接受数值超限的工程负结果；根因未证实。[实际执行证据](RC1-H2-First-Divergence-Execution.json)。原训练配置、门限和比较器保持不变，不接受scalar、timing、speed或科学收益声明。

[定位诊断准备的独立审查](RC1-H2-First-Divergence-Preparation-Review.json)：同一seed2、两独立进程各1更新、12问题／18chunk，保留全部损失、优化器、随机与数值门限设置；同步CPU采样可能扰动执行调度，不构成提速或NPU非干扰证明。

[最终独立审查及精确数值](RC1-H2-Repeatability-Review.json)。真实证据根目录为175上的 `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-generated-prepare-fix-20261107-pending`；终态、卡5释放和CPU结果均已核实。

DEV接续尚无真实H2结果。新的单命令合成重放已由实现者完成：同一份物化身份生成wrapper输入，实际infer/score wrapper、模拟生命周期、认证采集器及冻结数值消费者全链完成；跨seed基线替换、packet/report篡改、缺少合成标记摘要、publication缺失与矛盾均有拒绝检查。Astra独立重放退出0，耗时48.02秒，限定接受合成集成；9项生产兼容文件摘要另行核对一致。合成结果必须携带绑定最终packet/report的显式envelope，不得作为真实训练或资源凭据。真实DEV配置化准备首轮未完成：仅交付31文件包和只读检查入口，尚未实现独立seed状态流、lease绑定及最终collector生成，不能宣称已可自动接续。Astra已完成首轮生产源码审查并判定SOURCE_NOT_READY：缺少每seed真实调度，直接driver把PublicationPending误映射为exit1；未部署、未arm。后继Terra已交付单次推进接口，但自报未完成：仅5项mock检查，未跑配置化全链，也没有自动接续循环。Astra终审再次判未就绪；本轮已启动五项实际功能缺口修复，后继定点复核与条件部署排队。[生产源码审查](RC1-H2-DEV-Configured-Review.json)。要求每个seed独立完训、推理、释放和CPU计分，最终双seed比较才等待两边。真实DEV仍依赖完整3116 checkpoint发布与资源释放。

H2专用监控每600秒更新 `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/_watchdog-h2/bounded-digest.md`，读取心跳、终态、容器状态及有界日志；通用watchdog尚不能正确识别H2心跳。最新摘要两路错误标志均为0，训练无终态。

[DEV合成全链独立审查](RC1-H2-DEV-Integration-Review.json)。审查限定项已明确：固定评分器读取既有15,576条TRAIN用于既定precheck和常量对照，属于现有评测授权，不能宣称完全未读TRAIN，也不改评分定义；生产包排除legacy fixture_cli/run_phases及fake Docker；直接driver调度需要把PublicationPending映射为exit2，矛盾仍为exit1。以上不构成生产部署或真实H2结果验收。
