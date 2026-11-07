# 当前任务状态、NPU设置与下一阶段计划

更新：2026-11-07。设备与H2进度依据175在 **03:45:44 UTC** 的脚本快照；H1控制器心跳核对到03:50 UTC。已验收指标保持原统计口径，状态原位替换，历史见Git与本地归档。

## 当前判断

仍处于第一阶段：锁定Jev类任务、模型、评测统计方法和工程基座。Qwen3.5四个尺寸的训练和冻结TEST自身Base比较已有完整结果，但跨全部参考模型与任务的笛卡尔积仍未完成。System1业务新数据集及第三阶段系统学习方法尚未进入执行。

175快照有5张卡存在NPU进程，卡4、6、7未观察到进程。H2正式训练是两个seed各单卡，共2张卡；卡5另跑H2效率诊断。没有H2单任务四卡训练，也没有满载证据。无进程只是候选资源，启动仍需控制器确认设备映射和lease归属。

空闲的主要原因是后继配置尚未成为可执行任务：micro-batch缺完整激活绑定，DDP缺真实Ascend执行链。不是等待用户决策。CPU准备与结果消费必须并行，不能提前领卡做装配，也不能让报告阻塞无关NPU。

## 完成与缺口

| 工作 | 进度 | 缺口 |
| --- | --- | --- |
| Qwen3.5 0.8B/2B/4B/9B，各seed2/3 | 8路训练均3116步、exit0；adapter及4个Base DEV已验收 | 不等于所有指标改善 |
| 本轮冻结同TEST | 四尺寸×Base/seed2/seed3共12成员；8个自身Base比较单元已验收 | 不是完整参考模型×任务笛卡尔积 |
| 历史参考覆盖 | Qwen四尺寸×28面板/协议112/112格；异构参考36/38格有结果 | 28面板不是28个独立数据集；两格Open-Jev×JEVal数值阻塞 |
| H1半学习率 | 0.8B两个seed训练完成；DEV在卡0/1运行 | 无本轮DEV收益结论 |
| H2候选竞争损失 | 4B seed2 145/3116，seed3 139/3116 | 完整训练、DEV与NOTA效果待完成 |
| 共享前缀效率 | 9B seed2 DEV192三组速度比2.296–2.356×，限定发布通过 | 不外推训练、其他模型、多卡或TEST |
| H2 scalar-sync | 两条seed2 baseline数值链各8步完成，candidate链启动 | 数值门和正式timing待完成 |
| H2 micro_tokens | 16k/24k CPU配置和8项测试完成；激活审查运行 | 无NPU激活；候选混合scalar-sync，不能单独归因 |
| H2 world2 DDP | Terra已交付CPU Gloo原型，报告4项测试通过；尚待结果验收 | 无Ascend两卡速度、数值、恢复验收 |
| Qwen3.8-27B | 四卡首次LoRA更新/检查点限定验收；5条DEV×3条件完成 | 非完整训练或公共TEST |

Kev documents/devtools和部分Instruct TEST仍有结果消费、科学准入或实际执行缺口，不能按计划数量算完成。

## 已验收TEST收益

本轮12成员使用decision-v7 TEST 1200题、transfer-v4 TEST 656题；两seed同题平均后做问题级配对统计。

| 模型 | decision相对自身Base | transfer相对自身Base |
| --- | ---: | ---: |
| 0.8B | +28.583333 pp | +4.801829 pp |
| 2B | +21.375000 pp | +10.518293 pp |
| 4B | +10.541667 pp | +4.573171 pp |
| 9B | +7.708333 pp | +6.097561 pp |

八个条件问题bootstrap的90%区间均大于零，只支持固定题集和两个seed的描述性收益。43项来源/控制比较达到或超过clean；0.8B及4B迁移ECE、4B seed3迁移NLL退化。准确率不是一致性指标。[完整结果](RC1-Full-Family-Same-TEST)。

## 175当前运行设置

| 物理卡 | 任务与设置 | 快照 |
| --- | --- | --- |
| 0 | H1 0.8B seed2 DEV；3116步、LR5e-5 adapter，单卡，FP32/rightpad，token budget16384 | 03:33:50 UTC启动，功能检查通过，无终态 |
| 1 | H1 0.8B seed3 DEV；同协议，独立adapter | 03:35:17 UTC启动，无终态 |
| 2 | H2 4B seed2；K2，global batch10，micro_tokens12000，max_len4096，LR1e-4，LoRA r16/alpha32/dropout0.05，checkpointing | 145/3116，1071.41 tokens/s/卡，reserved约31.08GiB |
| 3 | H2 4B seed3；同设置，独立单卡，不是DDP | 139/3116，1001.23 tokens/s/卡，reserved约31.28GiB |
| 5 | H2效率诊断；固定TRAIN派生工作负载，seed2/3各8 updates，global batch10，micro_tokens12000 | screen完成，seed2 baseline重复完成，candidate开始；尚无数值结论 |
| 4、6、7 | 本次无NPU进程 | 尚需控制器确认，不代表持续空闲 |

所有任务复用`engineering-base-rc1`及镜像`sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d`。单卡容器内部logical device均为0；reserved与npu-smi进程显存不是同一口径。

H2固定decision-v7 TRAIN、3116更新、AdamW、clip1、OneCycle、reference kernel和checkpointing；DEV为decision1264、transfer656、calibration1148及九组控制。所有合取标准按[原协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-CANDIDATE-LOSS-DEV.md)报告，不用TEST选择方案。

## 效率分解

1. **排队准备**：micro-batch和DDP仍未成为可执行激活，造成候选卡无任务。CPU准备不应等待无关结果；600秒仅是监控兜底。
2. **单步计算量**：H2早期样本中步耗时与candidate tokens拟合R²约0.999236，候选展开重复prompt计算；它解释采样差异，不是未来ETA。
3. **micro-batch**：固定8更新/seed时，12k→16k→24k chunk数为seed2 147→132→123、seed3 168→148→129，减少10%–23%；候选token总量不变，padding约0.1%–0.2%。global batch继续10。
4. **CPU和同步**：分词、索引、搬运、逐问题scalar同步的阶段占比还没有可靠实测。两步screen不能宣称scalar-sync成功。
5. **多卡**：先world1对world2，固定global batch和工作负载；先数值门再paired timing，再考虑world4。报告wall、每卡吞吐、显存、chip-hours和并行效率。两卡1.2×可能缩短wall，却增加卡时，不等于算力效率提升。

DDP新交付仍是CPU Gloo原型，不是实际4B/HCCL训练器；其按问题重设RNG的策略尚未证明等价于原串行dropout，旧单卡检查点迁移也未支持。因此尚不能切换正在运行的H2到两卡。

当前micro-batch候选混合scalar-sync。若要单独归因，需要同一scalar设置下12k/16k/24k对照；chunk变化导致数值超容差时属于训练行为变化，不能作为纯效率替换。

## 用户决策

**当前没有必须由用户决定才能继续的事项。** 空闲资源效率实验、CPU/NPU异步、脚本监控、固定基座和两卡优先验证都已有授权。

只有以下节点需要共同讨论：完整H1/H2 DEV是否支持原假设；是否要改变loss、数据或global batch；第一阶段覆盖完成后System1业务数据集和评测缺口如何定义。失败不自动改阈值、补seed或反复调参。

## 下一阶段任务图

| 优先级 | CPU工作 | NPU工作 | 完成标准 |
| --- | --- | --- | --- |
| P0 | 消费H1 adapter和终态；提前接H2 DEV后继 | 卡0/1继续DEV；卡2/3训练至3116后各自DEV | 向量、评分、基线比较、负面项齐全 |
| P0 | scalar张量比较与效率审查 | 卡5完成数值链；通过后paired timing | 参数、梯度、Adam状态门及实测收益 |
| P0 | 完成micro-batch host/lease/恢复边界 | 优先16k bounded diagnostic，24k独立后继 | 真实NPU回执、数值与timing；单因素与组合分开 |
| P1 | Terra完成world2 rank loop、归一化/RNG/恢复 | 空闲资源world1/world2对照；world4依赖world2实证 | Ascend数值、吞吐、显存、wall、卡时 |
| P1 | 补齐参考矩阵和Instruct TEST消费 | 可执行TEST任务与效率任务并行 | 人口、接口、计分口径及状态完整 |
| P1 | 27B复用四卡基础，补完整评测/训练配置 | 资源与配置就绪后进入后继 | 首步fixture不代替公共TEST/完整训练 |
| 持续 | CPU计分、bad case、审查、Wiki维护 | 不成为无关NPU前置 | 最新报告可回顾；过程证据三天归档 |

继续使用detached容器、持久化日志、heartbeat、terminal、relaunch和按项恢复；不重复扫描已接受权重/数据，不做无关加固。

### 时间预期

scalar数值剩余粗略1–2小时后再做CPU比较和可能的paired timing；H1 DEV目前缺题级完成量，不能给可信ETA；H2约4.5%进度，不能承诺当天完成；micro-batch/DDP仍由激活和数值门驱动，下一交付物是实际激活回执或具体阻塞。

旧`.local/watchdog-current/digest.md`生成于11月5日，不能代表本次状态。本报告依据本次175设备/heartbeat快照、H1激活回执和各任务RESULT/HANDOFF；例行监控维持约600秒，不高频读取原始日志。

[当前结论](Current-Conclusions) · [队列](Experiment-Queue-and-Dependencies) · [十二成员TEST](RC1-Full-Family-Same-TEST) · [共享前缀](RC1-Shared-Prefix-DEV) · [27B首次更新](Qwen38-27B-First-Update)
