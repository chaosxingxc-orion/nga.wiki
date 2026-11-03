# DEV 评测成本剖析

目的：查明完整评测比单卡 LoRA 训练更耗时的实际原因，为下一轮工程优化提供测量。状态：主会话对独立子智能体实现完成工程核验（191 项检查、18 项测试），chip6实测已成功结束并释放；诊断结果已核验，尚无生产提速结论。指定 Astra 子会话仅确认指南，未交付审查，本次不能称为 Astra/Fable 验收。

假设：编码打包、设备执行/同步和持久化对评测耗时的贡献不同；先测量才能确定优化顺序。1,024 问诊断面板不能直接外推全人口耗时占比。

| 项目 | 固定设置 |
| --- | --- |
| 模型 | Qwen3.5-0.8B-Base + 正式 primary_s2 adapter |
| 人口 | 已冻结 32 个原始 chunk，共 1,024 个 DEV 问题；不按分数筛选，不读 TEST |
| 数值 | float32、rightpad、HF32 off、token budget 16,384；原顺序和形状 |
| 资源 | 计划单卡 chip6；不迁移四角色和控制实验 |
| 阶段 | 冷参考、encode/score 拆分等价检查、warmup、三次墙钟重复、一次 trace，共 224 个 chunk 调用 |
| 正确性 | 对照冷参考，逐阶段核对编码操作数、raw 值、argmax 和 tie；任何不等价必须明确失败 |
| 生命周期 | 配置驱动；detached retained container；CephFS 日志、终态、逐 chunk 恢复、资源释放；事件等待与 600 秒兜底 |
| 精确计划 | HOST-PLAN SHA256 `e11709e6a2006a232c086d9ad582798820ce8c914511b27562fdccd40f80598b` |

计时限制：包装器包含操作数捕获/hash、显式完成同步、诊断 JSON/fsync 和 trace 导出开销。持久化不是生产 VerifiedStore；无法可靠区分的设备阶段应报告合并值或 unavailable。恢复运行保留正确性诊断，但不拼接成有效连续墙钟、不报告恢复后的加速比。吞吐、芯片数和 reserved memory 一并报告。

2026-11-03 终态复核：runtime 与 host EXIT 均为0，原 claim/release/container 链一致，chip6已释放。224/224个块的七阶段编码哈希、完整raw数组、argmax和tie均一致；最终报告逐trial/phase独立重建，主会话再次核验456个证据哈希。仅接受诊断范围。

| 实测项 | 数值 | 解释 |
| --- | --- | --- |
| 三次普通阶段平均完整墙钟 | 199.467496秒 / 1024问 | 单卡，含诊断写入和比较 |
| 问题吞吐 | 5.133668问/秒/卡，1卡 | 非全人口生产吞吐 |
| score累计吞吐 | 9876.389311 token/秒/卡，1卡 | 包含候选和padding的实际输入token，非生成token |
| reserved / peak | 7.810547 / 7.810547 GiB | 单卡 |
| 模型加载 | 11.533012秒 | 独立于各阶段计时 |
| trace完整阶段 | 1225.926520秒 | 含同步CPU解析和导出 |
| trace阶段 / 普通阶段 | 6.145996倍 | profiler总开销比，不是可实现推理提速 |

已确认的工程瓶颈是 **同步CPU trace解析在占用chip6的容器内进行**。有界日志表明04:09:55开始解析，04:20:50完成CANN部分，随后完成完整导出与终态。容器存活不代表这段时间NPU都在有效推理。

已静态核验实际安装的torch_npu源码：`tensorboard_trace_handler(..., analyse_flag=False)`可保留指定路径采集而不在callback同步解析；另有离线`analyse(...)`入口。不能简单移除callback，临时raw目录可能在析构时删除。下一轮候选采用Ceph持久路径采集→终态与释放→独立CPU解析，仍需生命周期及恢复验证。

默认profiler schedule停在RECORD也会发覆盖警告，随后仍执行stop/finalize/callback；警告本身不证明丢失。设备trace覆盖与算子归因继续单独核验。当前不把嵌套host span相加，不将诊断面板外推为完整生产评测成本，也不宣布生产提速。

设备CSV已由独立无NPU容器流式汇总：2632858条kernel、11337790条operator、2634578条task。trace Computing为163.976176秒，Stage为217.429043秒（75.416%，不是npu-smi利用率）；140次forward平均约18806个kernel。CPU encode span约1.24秒，padding占6.38%；该面板中应优先验证NPU兼容融合/调度，而非继续优先tokenization。设备与CPU耗时可能重叠，不能相加；fast-path回退日志只提供线索，收益须对照实验。

本实验仅诊断工程性能，不改变冻结协议、科学门槛或候选 TEST 资格。后续原位更新结果及下一步优化决定；过程证据留本地/CephFS。
