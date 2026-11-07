# H2：4B 候选竞争损失 DEV 探索

当前状态：2026-11-07 10:52:03 UTC的175专用脚本摘要。两seed各单卡训练仍在运行，尚无完整训练或DEV效果结论。

| 模型／任务 | seed | 175物理卡 | 当前状态 |
| --- | --- | --- | --- |
| Qwen3.5-4B-Base，K2候选竞争损失 | 2 | 2（逻辑0） | 468/3116；310.63 tokens/s/卡；reserved约31.24GiB |
| Qwen3.5-4B-Base，K2候选竞争损失 | 3 | 3（逻辑0） | 450/3116；299.16 tokens/s/卡；reserved约31.28GiB |

固定LR 1e-4、batch10、maxlen4096、micro_tokens12000、3116步，两seed从自身Base开始；模型、数据及rc1镜像复用已验收凭据。单次心跳吞吐不能预测稳定吞吐或完整训练显存。没有自动重试或缩短序列／修改batch策略。

目标是检验候选竞争损失能否改善成对NOTA判断，同时保留准确率、PAWS及概率指标。复用已验收同seed的4B K1 DEV基线；两seed、九组DEV与校准数据、raw/R0口径和全部合取标准在[前瞻协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-CANDIDATE-LOSS-DEV.md)固定，不用本轮TEST选方案。DEV数据有复用，属于探索实验。

本轮运行修复仅包括：复用确切历史27B释放凭据的H2限定兼容，以及将底层trainer的TRAIN摘要读取改为复用已验收记录；源文件摘要与数值目标保持不变。CPU准备在领卡之前完成，后续DEV评分与结果分析不阻塞独立NPU工作。

两容器保留，Ceph日志、心跳和终态由脚本监控，600秒兜底。H1 DEV两seed推理及CPU评分已exit0且释放，H2效率诊断两seed的CPU消费已exit0。该数值诊断的两 seed 均出现重复基线超限：loss/gradient/moment/parameter 的 baseline 最大归一化差异分别为 seed2 `0.029147981/0.860240673/1.175716144/1.999027181`、seed3 `0.042721082/0.938794998/0.750546188/1.998944189`，均超过注册绝对上限 `0.001/0.001/0.001/0.0001`。candidate≤2N的次级规则不能覆盖基线或绝对上限失败；每 seed 只有一个 candidate repeat，也未满足两次要求。因此不接受 scalar、timing 或 speed claim。Astra限定审查通过，可发布为负工程结果；dropout/RNG仍是待诊断假说，不是根因结论。

**接续状态：尚未完整就绪。** 以下均取自进程退出后的最终审查，不使用中间草案：

| 组件 | 最终状态 | 剩余工作 |
| --- | --- | --- |
| H2推理／CPU评分驱动 | 限定组件审查通过 | 不代表完整启动或数值结果通过 |
| 重复性诊断CPU比较器 | 限定组件审查通过，47项审查条件通过 | 与host的PROCESS记录、真实配置及释放交接组合验证 |
| H2生命周期测试 | CHANGES_REQUIRED | 21项矩阵发现owner漏校验；builder修复获限定接受，direct driver补丁21/21及8/8重放为实现者证据；完整materialization未验收 |
| H2真实结果采集器 | CHANGES_REQUIRED | 命令映射、结构化scorer和路径别名获限定确认；revision/handoff修复后typed admission组合及完整两seed CLI链路仍缺 |

原有H2训练继续。重复性诊断与H2结果采集修复并行；前者不以无关的H2采集器为前置。最小诊断尚未新增NPU启动，必须先完成自身配置、host与比较器组合及最终审查。H2训练结束不等于自动接续已就绪。完整修复和真实配置接续仍待完成。[最终组件审查证据](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-H2-Readiness-Review.json)。

[当前结论](Current-Conclusions) · [队列与依赖](Experiment-Queue-and-Dependencies)

[scalar 两seed限定审查 JSON](RC1-H2-Scalar-Review.json)

重复性诊断已实际启动：175时间2026-11-07 11:02 UTC，物理卡5，保留容器 `nga-h2-4b-k2-s2-repeatability`，ID `60f373efa42a905ac9d095b9ace95af45630e6378fcb6510f4b58a3523611444`。固定RC1镜像摘要及真实claim（卡5、lease config `95fa65a9ba0998dfc621cb4064f1f87740cecda144ee3e4315c71f1650ace93a`）已核实，真实生成prepare返回SOURCE_CONFIG_PREPARED。仅执行两个独立进程各一个baseline更新，seed2/派生seed2000006、496项张量、bf16、dropout0.05、batch10、micro_tokens12000、maxlen4096及冻结比较器不变。

该任务不改动H2两路训练。NPU终态与释放后自动进入CPU比较，Sol独立数值分析和Astra工程结果审查已按终态排队，脚本每600秒检查。当前没有真实比较结果；exit0也可能对应基线阈值超限，不能据启动宣称提速或科学收益。真实证据目录为175上的 `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-generated-prepare-fix-20261107-pending`，以其中terminal、release和consumer/result为准，不能混用synthetic目录。

DEV集成Astra最终结论为ACCEPT_SYNTHETIC_WRAPPED_COLLECTOR_NUMERICAL_REPLAY_ONLY，整体仍CHANGES_REQUIRED。已复核两seed18组store、94项证据引用、冻结population/baseline及完整报告（overall false）；缺口是完整materialize()、显式配置准入、生产INFERENCE-READY/RUN_IDENTITY/precheck/report及baseline绑定兼容性、可重放输出目录与贯穿全链的合成来源标记。合成报告内synthetic_fixture=false不可作为真实结果证据。 后续实现已交付：未修改materializer CLI对两seed完成verify/publication/custody/base revision和命令生成，缺失／矛盾发布分别返回2／1；生产固定wrapper对两seed完成infer/score，生成INFERENCE-READY、RUN_IDENTITY、五项precheck和报告。两者仍是独立合成路径，完整phase validate和collector未闭合，生产报告无baseline_id导致的兼容及身份选择问题仍需解决；移除字段检查的候选补丁明确不可部署。已核对评分源码摘要和两份producer envelope，尚无独立组合验收。显式合成准入正在修复；默认生产路径继续拒绝合成配置。完整物化及生产评分报告两项独立修复已并行启动；没有新H2收益或TEST结论。

H2专用监控每600秒更新 `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/_watchdog-h2/bounded-digest.md`，读取心跳、终态、容器状态及有界日志；通用watchdog尚不能正确识别H2心跳。最新摘要两路错误标志均为0，训练无终态。
