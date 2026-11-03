# DEV 具名 forward 采集与覆盖验证

2026-11-03 预登记；当前结论：具名采集和无设备 CPU 解析均已实际完成，独立重建通过。真实 21 次 forward、trace 阶段 3 个范围、七阶段操作数与原参考逐字节一致，56 个原 raw 文件保持不变。

| 实际设备工作分区 | 任务数 | 设备 duration 总和（微秒） |
| --- | ---: | ---: |
| 归属三个模型 forward 范围 | 38310 | 4907109.88525 |
| 有关联但在 forward 外 | 18 | 6159.62325 |
| 未归属 PLACE_HOLDER_SQE | 1 | 0.02 |
| 全部 | 38329 | 4913269.5285 |

从 589744 个真实 trace events、38328 个 flow ID 独立重建；未归属项留在分母。duration 可并发，不能解释为墙钟。范围覆盖 transformer model.forward，LM head 等非该范围工作另列。单卡 chip1 reserved/peak 7.05078125 GiB；11:07:58.039075 UTC 释放，CPU 容器于 11:08:24.049762 UTC 启动，两 retained 容器退出 0。没有质量或提速主张。

结果收据 SHA256：52fb6f00cfd91827cf4345b6da845788af7fb80e5e2a5e3a5cc850b154c0a54b；主会话复核32个结果证据指纹。独立核验发现原 raw 目录权限阻止本地列举后，改为无设备只读容器核验56/56文件；原失败与更正保留，不能将权限不可见解释成文件丢失。

目的：在固定负载和原数值协议下，给真实模型 forward 加入明确身份，以 profiler 的关联/flow ID 将设备任务对应到具体 forward。该测量完整性工作支撑 survey defect 11/12，不宣称模型质量提升。

| 项目 | 事前定义 |
| --- | --- |
| 人口 | 原 K/decision-v7/dev/clean 首个完整32问chunk，保留原序号、token数组和批次形状 |
| 模型 | 固定0.8B Base及正式primary_s2 adapter |
| 数值 | fp32、HF32 off、rightpad、token budget16384、零容差 |
| 阶段 | cold_reference、split_gate、warmup、wall_0/1/2、trace |
| 预期调用 | 每阶段3次真实forward，共21次；trace阶段恰好3个具名范围 |
| 每阶段负载 | 32问、34612有效tokens、5200 padded tokens、448 head positions |
| 插桩 | 在真实模型forward入口/返回处标记plan、attempt、phase、cell、ordinal和批次归属；不增加设备同步或修改输入/运算 |
| 资源 | 优先chip1，绑定实际samechip_s2评测释放；不与chip7分片任务竞争旧前驱 |
| 异步 | 采集持久化并释放NPU，再启动无设备CPU容器复制解析raw；原raw保持只读 |

无约束最优是负载完全归属、输出不变且采集开销可测。退化方式包括省略昂贵工作、重复计数或只报告成功匹配的任务。判别对照要求从真实forward调用、持久操作数和profiler范围独立核对身份；故意缺失、重复、外来代次及歧义关联必须被拒绝。非forward设备工作单列，未归属部分保留在分母中。

数值接受要求全部七阶段的编码、raw scores、选择和ties与原保存结果精确一致。覆盖接受要求三个唯一forward范围及其批次身份一致，使用真实关联/flow ID；仅时间区间重叠、CSV存在或解析exit0均不构成覆盖证明。

报告采集和CPU解析墙钟、卡数、每卡吞吐与reserved/peak显存、总卡时及未归属/歧义工作。不将本次32问与历史1024问比较成提速倍数。本轮只验证插桩和覆盖；生产提速需另行相同负载对照。

依赖为实现与反例测试→精确执行审查→NPU采集→CPU覆盖验收。释放即允许无关NPU后继进入准入；只有依赖性能解释的优化需要等待覆盖接受。正式资格与候选TEST门禁保持不变。
