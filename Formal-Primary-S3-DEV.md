# 正式 primary_s3 DEV

当前状态：完整 DEV 和 CPU 报告已完成，独立重建通过。保留容器退出 0、无 OOM，chip2 于 2026-11-03 08:39:44 UTC 释放，diffchip_s2 已由队列自动接续。结果接受不等于完整成员、campaign 或候选 TEST 资格。

| 任务 | 正确/总数 | Accuracy |
| --- | --- | --- |
| decision-v7 DEV | 1035/1264 | 81.882911% |
| transfer-v4 DEV | 432/656 | 65.853659% |
| decision-v7 calibration | 902/1148 | 78.571429% |

完整冻结消费者在独立目录重建，报告与生产报告逐字节一致，SHA256 `2d90ca0288addfb6482d1c5e0bce1a412b3d2ef284cb936f9f382c1fa95cede6`。来源验证覆盖 32 个文件、148542 行；另独立检查 9516 条 Track K 决策的有限分数、first-max、gold 索引及唯一键，并重数 clean 与各 source 指标。B2 为 4 fail / 3 pass / 3 void；5 个小样本单元 n=15/18/12/4/3 单列，不新增事后门槛。

目的：补齐正式两个 primary 种子的 DEV、校准与 Track T 证据，评估学习效果及输入使用/稳定性，并支持后续资格裁决。允许无收益或控制失败；不读取训练候选 TEST。退化解与不变性假设继续由既定 K0、QO/PT、空输入和判别对照检验，总体准确率不替代决策级配对一致性。

协议：沿用原 primary_s3 handoff spec 和冻结训练角色/seed3/chip2，未合并 LoRA adapter；完整 11 个 K cell 与 Track T r3 来源，float32/rightpad、HF32 关闭、token budget 16384、shard 0/1。人口、阈值和评分公式不变，CPU 只发布 selection 范围；运行完成不授予科学资格。

执行：固定配置建包；27 份评分源码保持字节一致，guard/launcher/resource 工具复用已执行成功的 primary_s2 guarded v4 字节。新包仅迁移输出路径并绑定冻结 schedule 的 diffchip_s2 training release→primary_s3 DEV 边。守护器须在资源 claim 锁内复核真实成功终态、保留容器、所有权释放和 chip2 无冲突；观察超时不重放启动。

NPU 使用后台保留容器和 Ceph 持久日志、心跳、终态、恢复命令及逐项恢复；CPU 报告独立队列运行，事件/600 秒兜底。独立继承模型精确准入已通过：84 项包检查、24 项 guard 反例/集成检查、17 项测试；非 Astra/Fable。独立结果审查现已完成；严格成员来源认证与整场资格仍待完成。

精确配置 SHA256：`246dd67cec0b2e01b2cf89690e481c4f2fad0d9a3df83dc5a344a1a8bfc050ff`；execution：`187da5db9aaa5c2088727b0ec77b886fcc2e284682db235301ad30e61bf2c019`；CPU queue：`389086bd8a4a325ffd8ffc73a61aef1017012b8261b5f36ab015af5c4a80ecec`。

[实验总账](Current-Conclusions) · [研究状态与计划](Research-Status-and-Plan)

启动审查 SHA256：`291efc67d858773279b220bed4ac6568247f7dcbd91f9745523bb190e15b817a`；activation：`cffc58c8149c2389e0f3ffa58f1c447093eeae84c0299a48ff85b7c1e9d8db0b`。预登记 Wiki 提交 `53f97c8`，配置化 guard 建包源码提交 `5ad227b`。

更正（2026-11-03）：将原运行中状态更新为完整 DEV 结果已独立重建；统计协议、分母和原始证据保持不变。
