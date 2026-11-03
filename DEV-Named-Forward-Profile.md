# DEV 具名 forward 采集与覆盖验证

2026-11-03 预登记。状态：新插桩与异步解析能力准备中，尚未启动。已有异步采集证明释放后 CPU 解析可行，但缺少逐 forward 的设备工作归属。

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
