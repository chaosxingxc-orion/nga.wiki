# 实验队列与依赖

更新：2026-11-07。运行状态来自脚本化 600 秒摘要、实际终态和独立结果消费；这不是全卡利用率测量。

| 执行平面 | 当前工作 | 状态与依赖 |
| --- | --- | --- |
| NPU：训练 | Qwen3.5 Base 0.8B / 2B / 4B / 9B，各 seed2/3 | 8/8 已完成 3,116 steps；不重复训练填卡 |
| NPU：冻结 TEST | 四规格 × Base/seed2/seed3，共 12 个成员 | 12个infer均exit0，完整结果包已生成；12项完成/释放链及实际包访问绑定均独立通过；十二角色、八个自身Base单元的科学结果已限定验收并[发布](RC1-Full-Family-Same-TEST) |
| NPU：效率诊断 | 9B seed2，共享前缀与 right-padding 固定 DEV 对照 | 已完成；三组 paired raw wall 均下降，独立复算速度比2.296–2.356×，数值最大差异0.000146 nat；Astra限定发布验收通过。仅为 DEV192 scoped feasibility，不替换 TEST实现 |
| NPU：27B独立重试 | Qwen3.8-27B FSDP2 集合兼容修复 | CPU准备及改动审查完成；重试于21:49:42退出0，四rank均有step1事件；实际首步更新、检查点与资源释放已独立限定验收 |
| NPU：H1训练 | 0.8B 固定 seed2/3，学习率减半的 DEV 探索 | 两路训练均3116步exit0；H1两seed DEV推理及CPU评分均exit0，释放回执已核对；完整配对比较及Astra审查已完成；五项合取收益不通过，限定负结果已发布 |
| NPU：H2训练 | [4B固定seed2/3，候选竞争损失](RC1-Candidate-Loss-DEV) | 07:38:26 UTC观察心跳：卡2/3各单卡，331/3116、308/3116；尚无DEV收益结论 |
| CPU：结果消费 | 共享前缀结果／H1 DEV后继评分 | 共享前缀自动消费者exit0、Sol复算完成，Astra限定发布验收通过；H1固定五项合取比较及305项独立审查完成，负结果发布 |

## 执行约束

CPU 准备完成 → NPU ready 队列 → 实时资源申请 → 模型加载及训练/推理 → 释放资源 → 下一项 ready 任务。数据集准备、配置锁定和改动验收都在申请 NPU 之前完成。

NPU 输出另行触发 CPU 多线程计分、分析、基线比较及 wiki 发布。这些工作不阻塞无关的 NPU 后继任务。真正的数据依赖保留，例如推理需要训练检查点；需要共同分析或用户决策的节点必须注明问题及影响范围，不能阻塞整个队列。目前没有待用户决策的节点。

固定使用 engineering-base-rc1。相同镜像、数据集、模型及源码复用已有验收记录；不为每个任务重做全量哈希、环境检查或基线锁定。只有输入变化或具体异常时，才在 CPU 侧检查受影响部分。启动保留低成本配置身份及实时资源归属检查。

## 库存与监控

分开统计 planned、CPU-preparing、ready、running、terminal。H1 DEV和评分已terminal，H2两路训练继续，原卡5诊断及其CPU消费已终态exit0，两seed复核为baseline门失败；释放资源不等于已准备好后继。历史CLAIM/claim兼容核心已审查通过，可选item_retry扩展未通过；最小重复性诊断比较器已限定验收；旧host组合拒绝启动；后续C1自动CPU消费已通过实现者五类transport测试，C2生产配置正在闭合，最终组合审查仍待完成。H2生命周期fixture和结果采集器最终审查分别要求修复3项、14项问题；不得以部分组件验收宣称完整ready。Astra已拒绝scalar数值接受及当前world2资格：单卡baseline重复性先解决，micro16k去掉scalar组合因素，DDP等待可实施的随机状态协议。后继ready库存仍不足。

监控由脚本读日志、心跳和终态，采用完成事件及约600秒轮询。分析进程只消费摘要与必要异常切片。过程证据留在本地/Ceph，远程结论原位更新。

[执行契约](https://github.com/chaosxingxc-orion/nga/blob/main/configs/experiments/RC1-CPU-NPU-EXECUTION.md) · [27B 首次更新](Qwen38-27B-First-Update) · [当前结论](Current-Conclusions)


## 下一批任务图

| 分支 | CPU前置 | NPU工作 | CPU后续 |
| --- | --- | --- | --- |
| H1两seed | 已完成检查点绑定和启动 | 已完成并释放 | 两seed完整评分、比较和Astra审查完成；负结果已发布 |
| H2两seed | 提前接好各自DEV配置 | 卡2/3训练至3116后接自身DEV | 完整控制、配对NOTA与原合取标准 |
| H2 scalar-sync | 冻结工作负载已就绪 | 原数值链完成并释放；两seed报告基线超限，scalar/timing/speed均禁止采用 | 张量门、时间与显存分析 |
| micro_tokens16k/24k | host/lease及恢复边界完成后才ready | 优先16k真实diagnostic，24k独立后继 | 区分组合方案与micro-batch独立作用 |
| world2 DDP | 真实runner CPU已实现；精确状态RNG捕获不可直接复用多步轨迹 | world1/world2真实对照 | 数值、wall、每卡吞吐、卡时；world4后置 |
| 缺失参考单元 | 按当前人口、接口、评测协议准备 | ready后可独立排队 | CPU并行评分、结果验收 |

资源兼容核心和H1分析已完成，重复性修复与H2 DEV接续独立并行；数值资格的真实依赖必须保留。world2不等待scalar-sync必须提速，但必须有真实world1对照；world4依赖world2实证。保持global batch10，不把每卡batch10放大成global batch40。当前micro候选混有scalar-sync，只能先解释组合效果。

[详细状态与时间预期](Research-Status-and-Plan)。
