# 实验队列与依赖

更新：2026-11-07。运行状态来自脚本化 600 秒摘要、实际终态和独立结果消费；这不是全卡利用率测量。

| 执行平面 | 当前工作 | 状态与依赖 |
| --- | --- | --- |
| NPU：训练 | Qwen3.5 Base 0.8B / 2B / 4B / 9B，各 seed2/3 | 8/8 已完成 3,116 steps；不重复训练填卡 |
| NPU：冻结 TEST | 四规格 × Base/seed2/seed3，共 12 个成员 | 12个infer均exit0，完整结果包已生成；12项完成/释放链及实际包访问绑定均独立通过；十二角色、八个自身Base单元的科学结果已限定验收并[发布](RC1-Full-Family-Same-TEST) |
| NPU：效率诊断 | 9B seed2，共享前缀与 right-padding 固定 DEV 对照 | 已完成；三组 paired raw wall 均下降，独立复算速度比2.296–2.356×，数值最大差异0.000146 nat；Astra限定发布验收通过。仅为 DEV192 scoped feasibility，不替换 TEST实现 |
| NPU：27B独立重试 | Qwen3.8-27B FSDP2 集合兼容修复 | CPU准备及改动审查完成；重试于21:49:42退出0，四rank均有step1事件；实际首步更新、检查点与资源释放已独立限定验收 |
| NPU：H1训练 | 0.8B 固定 seed2/3，学习率减半的 DEV 探索 | 两路均已完成3116步并exit0，卡0/1已释放；H1 DEV新的CPU装配任务复用通过的import-fix stage，待独立准备完成后再领卡 |
| NPU：H2训练 | [4B固定seed2/3，候选竞争损失](RC1-Candidate-Loss-DEV) | 02:56 UTC脚本摘要：卡2/3各单卡，111/3116、96/3116，无错误标志；尚无DEV收益结论 |
| CPU：结果消费 | 共享前缀结果／H1 DEV装配 | 共享前缀自动消费者exit0、Sol复算完成，Astra限定发布验收通过；H1使用完成的3116步检查点制作逐seed配置，未领卡 |

## 执行约束

CPU 准备完成 → NPU ready 队列 → 实时资源申请 → 模型加载及训练/推理 → 释放资源 → 下一项 ready 任务。数据集准备、配置锁定和改动验收都在申请 NPU 之前完成。

NPU 输出另行触发 CPU 多线程计分、分析、基线比较及 wiki 发布。这些工作不阻塞无关的 NPU 后继任务。真正的数据依赖保留，例如推理需要训练检查点；需要共同分析或用户决策的节点必须注明问题及影响范围，不能阻塞整个队列。目前没有待用户决策的节点。

固定使用 engineering-base-rc1。相同镜像、数据集、模型及源码复用已有验收记录；不为每个任务重做全量哈希、环境检查或基线锁定。只有输入变化或具体异常时，才在 CPU 侧检查受影响部分。启动保留低成本配置身份及实时资源归属检查。

## 库存与监控

分开统计 planned、CPU-preparing、ready、running、terminal。H1两路训练和共享前缀已终态退出；H2两路训练与卡5效率短测运行。H1 DEV新配置仍在CPU准备；历史导入缺陷已定点通过，旧等待容器保留、不重启。后继ready库存不足，尚未持续满载。

监控由脚本读日志、心跳和终态，采用完成事件及约600秒轮询。分析进程只消费摘要与必要异常切片。过程证据留在本地/Ceph，远程结论原位更新。

[执行契约](https://github.com/chaosxingxc-orion/nga/blob/main/configs/experiments/RC1-CPU-NPU-EXECUTION.md) · [27B 首次更新](Qwen38-27B-First-Update) · [当前结论](Current-Conclusions)


## 下一批任务图

| 分支 | CPU 前置准备 | NPU 工作 | CPU 后续工作 |
| --- | --- | --- | --- |
| H1 seed2 | 已有数据/镜像验收复用，完成该种子的训练配置验收 | 0.8B，3,116 steps，LR 5e-5，单卡 | 绑定实际检查点，准备自己的 DEV 推理命令 |
| H1 seed3 | 同上；不等待 seed2 结果 | 同上，独立单卡任务 | 同上；不等待 seed2 分析 |
| 两路 H1 DEV | 各自检查点和推理命令就绪后进入 ready | 两个独立 DEV 推理任务 | 释放卡后计分；两种子结果齐备后汇总比较 |
| 当前 TEST | 完整结果包已有，CPU重建及独立数值审查已完成 | 已完成，不重复跑 | 已限定验收并发布 |

H1两路训练均完成；各自DEV不再等待训练，只依赖自身CPU准备和当前资源核验。无关的评分或报告不阻塞NPU任务。

H2多卡效率评估仍未启动；先保留world-1单卡基线。当前空闲卡5已用于真实单卡效率短测，world-size 2 需独立通过真实NPU数值和paired timing门槛后才能进入，world-size 4继续后置。保持global batch10，不将每卡batch10放大为global batch40。

H2 scalar-sync真实NPU筛选已在卡5运行，数值资格和正式计时尚未完成。DDP有真实多进程Gloo CPU原型，Ascend rank集成、RNG兼容和数值验证仍待完成。micro_tokens 16k/24k、host准备和DDP各自独立，不以scalar-sync必须提速为前置。
