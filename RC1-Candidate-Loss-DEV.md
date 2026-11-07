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

原有H2训练继续。重复性诊断与H2结果采集修复并行；前者不以无关的H2采集器为前置。最小诊断已完成真实执行、卡5释放与CPU比较，结果复算和独立审查进行中。H2训练结束不等于自动接续已就绪。完整修复和真实配置接续仍待完成。[最终组件审查证据](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-H2-Readiness-Review.json)。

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

下一步：在原有12个K2问题反向边界记录候选分数、逐题损失及已知异常的layer9 gate-projection LoRA-B梯度，先定位首个差异，再判断是否需要局部原始／重计算mask证据。准备任务已按审查终态自动开始；新NPU诊断须完成自身预注册和运行前审查。原训练配置、门限和比较器保持不变，不接受scalar、timing、speed或科学收益声明。

[最终独立审查及精确数值](RC1-H2-Repeatability-Review.json)。真实证据根目录为175上的 `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-generated-prepare-fix-20261107-pending`；终态、卡5释放和CPU结果均已核实。

DEV接续仍未完整就绪。未修改materializer已完成两seed物化，显式合成配置模式已通过完整driver校验；生产wrapper能生成真实格式的评分报告。采集器兼容与基线绑定补丁已交付，但只完成组件测试。关键剩余项是用**同一份物化身份**生成wrapper输入，接通认证采集器和冻结数值消费者，并在最终packet/report保留强制合成标记；现有独立fixture身份不能拼接冒充端到端成功。组合Astra审查、反馈后的单命令集成及最终独立审查已按依赖排队。合成测试不代表H2真实DEV收益，实际DEV仍依赖完整训练checkpoint发布与资源释放。

H2专用监控每600秒更新 `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/_watchdog-h2/bounded-digest.md`，读取心跳、终态、容器状态及有界日志；通用watchdog尚不能正确识别H2心跳。最新摘要两路错误标志均为0，训练无终态。
