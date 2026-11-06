# 实验队列与依赖

更新：2026-11-06。运行状态来自 21:42:48 UTC 主机脚本摘要；这不是全卡利用率测量。

| 执行平面 | 当前工作 | 状态与依赖 |
| --- | --- | --- |
| NPU：训练 | Qwen3.5 Base 0.8B / 2B / 4B / 9B，各 seed2/3 | 8/8 已完成 3,116 steps；不重复训练填卡 |
| NPU：冻结 TEST | 四规格 × Base/seed2/seed3，共 12 个成员 | 10 个执行及释放链已核验；9B seed2/3 在卡6/7继续，question-only 各 1,200/1,200，后续组未全部完成 |
| NPU：效率诊断 | 9B seed2，共享前缀与 right-padding 固定 DEV 对照 | 卡4运行；shared-prefix warmup 64/192。尚无加速结论，不自动替换 TEST 实现 |
| NPU：27B独立重试 | Qwen3.8-27B FSDP2 集合兼容修复 | CPU准备及改动审查完成；重试于21:49:42退出0，四rank均有step1事件；实际数值、检查点及资源释放在CPU侧复核 |
| CPU：下一轮训练准备 | 0.8B 固定 seed2/3，学习率减半的 DEV 探索 | 依据已验收 DEV 的迁移概率退化提出；[科学协议已预注册](RC1-Half-LR-DEV)，配置入口及启动集成审查中，尚非 ready；复用现有 TRAIN/DEV，不使用当前 TEST 调参 |
| CPU：结果消费 | TEST 数值、参考对齐、共享前缀结果分析 | 与 NPU 异步；共享前缀自动消费者已部署，等待终态；完整 TEST 包尚未产生 |

## 执行约束

CPU 准备完成 → NPU ready 队列 → 实时资源申请 → 模型加载及训练/推理 → 释放资源 → 下一项 ready 任务。数据集准备、配置锁定和改动验收都在申请 NPU 之前完成。

NPU 输出另行触发 CPU 多线程计分、分析、基线比较及 wiki 发布。这些工作不阻塞无关的 NPU 后继任务。真正的数据依赖保留，例如推理需要训练检查点；需要共同分析或用户决策的节点必须注明问题及影响范围，不能阻塞整个队列。目前没有待用户决策的节点。

固定使用 engineering-base-rc1。相同镜像、数据集、模型及源码复用已有验收记录；不为每个任务重做全量哈希、环境检查或基线锁定。只有输入变化或具体异常时，才在 CPU 侧检查受影响部分。启动保留低成本配置身份及实时资源归属检查。

## 库存与监控

分开统计 planned、CPU-preparing、ready、running、terminal，以及 ready 工作预计卡时。27B重试已退出0，资源释放链待CPU复核；历史领卡回执不是当前占用。后继 ready 库存仍不足，不能宣称持续满载。CPU正在根据已验收DEV证据规划有科学用途的独立后继，不用重复评测充数。

监控由脚本读日志、心跳和终态，采用完成事件及约600秒轮询。分析进程只消费摘要与必要异常切片。过程证据留在本地/Ceph，远程结论原位更新。

[执行契约](https://github.com/chaosxingxc-orion/nga/blob/main/configs/experiments/RC1-CPU-NPU-EXECUTION.md) · [27B 首次更新](Qwen38-27B-First-Update) · [当前结论](Current-Conclusions)
