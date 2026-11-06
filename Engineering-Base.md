# 统一工程基座

更新：2026-11-06 00:52 UTC。**先完成工程功能、稳定性与实测效率验收；新增研究实验HOLD，已有运行保留。整套基座尚未发布。**

## 当前结论

| 维度 | 已确认 | 尚未完成 |
| --- | --- | --- |
| CPU评分正确性 | 46,320条保存结果复算与冻结参考逐字节一致 | 不能计为新推理或训练收益 |
| 评分效率 | 最新六轮基线中位104.064454秒、候选114.599600秒；比值1.1012367395074592，高于事前≤1.10门槛 | **性能未通过**；先诊断内存压力与文件处理，再验证针对性优化 |
| 推理结果存储 | 8向量Ceph微基准体积减少79.62%，原子发布和损坏拒绝已限定验收 | 未证明端到端提速 |
| CPU自动流水线 | 实际Docker合成事务、导出后中断恢复与去重已限定验收；真实微型训练产物直接流水线完成两阶段导出/评分 | 服务事务v13已打通真实服务进程→认证上游DAG观察→worker→导出/评分，恰好创建2个容器；重启去重创建0个，HOLD/非法血缘在创建前拒绝。完整46,320条安装诊断路径当前以 `parity mismatch` 失败，基座仍未发布；full4虽退出0但使用了full3实测摘要hash作为新期望值，不能视为冻结parity修复 |
| controller/admission | v19冻结快照通过收据独立计算、摘要字节、身份/路径和不完整标记检查 | Astra候选NO_GO：兼容模式接纳同加于两份摘要的未登记元数据；v20修复候选9项集成测试通过并冻结，Astra独立复审中。发布信任配置仍占位，未安装资格 |
| CPU 配置化启动器 | v3修复Docker/marker一致性和文件/目录fsync；Astra有界审查通过，真实175 Ceph最小CPU smoke完成，Docker exited/exit0与EXIT0一致，9009:9009、无设备/网络 | 仅小脚本生命周期证据，非scorer/性能/NPU/重启恢复/发布资格；畸形inspect数据仍可能抛异常，扩大使用前需处理 |
| 配置化调度 | 租约/HOLD、监督器恢复、便携资源包与日志生命周期已有限定验收；v17公共源码集成已补 native/trained 分支 | v17 原生桥接 6/6、训练集成依赖完整环境 5/5；源→导出预测和 contract 精确一致，输入变化与损坏身份拒绝；175 安装资格和真实 Docker/NPU 仍未资格化 |
| 四规格训练 | Qwen3.5 0.8B/2B/4B/9B拓扑、CPU训练入口、检查点恢复与PEFT发布已有限定验收 | 真实权重/NPU算子、完整数值和吞吐资格未获得 |
| 数值采集 | CPU梯度/Adam/调度器/检查点采集与准入通过独立审查；流式初版166项检查通过 | v7已由Astra确认CPU限定范围修复：166/166流式案例、10/10增量方法通过，重复解码与尾部校验问题关闭；reader Python预留32MiB且不覆盖原生分配/RSS。生产身份、输入/RNG、完整比较器和NPU传输未完成 |
| 诊断与监控 | 安装后CPU诊断镜像三记录评分及重复拒绝已限定验收，实际OpenBLAS线程数1；脚本读取日志/心跳/终态 | 诊断控制器v13已完成源码级闭环和8项故障注入测试；安装后故障矩阵、全量46,320路径和最终Astra资格仍待完成；事件触发为主、600秒轮询兜底 |

## 瓶颈与下一步

本轮效率分析已写入 `proposal/30-engineering-base-efficiency-bottleneck-plan-20261105.md`。当前主要可测热点是保存结果消费阶段（旧175剖析约87.615%），但其内部包含重叠计时，不能直接归因到单一 I/O 或 Python 操作。更大的端到端风险是准入准备、CPU交接等待和重复验证。读 ahead 和 `copy=False` 已拒绝；full-label cast 的统计合同/分析器已冻结，12项合成测试通过；合同独立审查与测量驱动开发并行进行，尚无 actual175 A/B 性能数据。事件驱动为主、600秒轮巡只作兜底，CPU分析和设备队列保持异步。

| 优先级 | 证据 | 行动与验收 |
| --- | --- | --- |
| P0 功能闭环 | v17 native/trained 公共源码分支和两类回归已通过；v18 候选 focused integration 3/3 通过；训练集成在依赖完整本地CPU环境 5/5 通过 | 安装诊断全量路径因 `parity mismatch` 未通过；仍需重建候选镜像、完成安装后故障矩阵、实际镜像闭包和真实设备资格；CPU fixture不解锁研究派发 |
| P0 可靠测量 | 诊断正向流程通过不等于失败可恢复 | 全程有界清理、失败证据保留、配置绑定、持久终态；完成后再开展性能测量 |
| P1 CPU交接 | 历史启动间隔82.02–586.70秒，不能全算作评分耗时；watchdog 一次摘要仍有34 stalled、27 unknown历史记录 | 事件触发CPU；资源释放不等待独立CPU分析，600秒轮询只作漏事件兜底。必须测试丢失、重复、延迟事件只产生一次派发/释放。目标交接p95≤5秒、就绪派发p95≤10秒，尚未实测达成 |
| P1 准备与评分 | 前置核验代理区间11.35分钟，六轮测量12.23分钟；至少260.73GB逻辑哈希读取 | 已将公共 CPU 流水线的工件 hash 改成 1MiB 流式读取；128MiB 本地微基准峰值 RSS 约146MiB→20MiB、哈希逐字节一致。仍需固定负载端到端测量；可信不可变身份下复用核验，不能删校验或把逻辑读取当真实磁盘流量 |
| P1 内存与I/O | 最新评分前四轮cgroup计费接近12GiB上限，后两轮压力消失，原因未分离 | 测memory.stat/回收、线程池和文件处理；单项干预、固定负载对照，保留原统计门槛 |
| P1 采集开销 | 分块存储初版完成，仍有双份检查点解码；Python微测不覆盖原生内存 | 消除重复暂存，验证实际内存和容量；正确性采集与关闭采集的吞吐测量分开 |
| P2 发布 | 当前无完整NPU发布版本；NPU利用率、吞吐和占用仍未被允许的资格证据证明 | CPU功能/故障/效率→有界NPU资格→独立发布审查→持久恢复边界迁移；G4真实设备资格完成前不得停止旧实验或恢复研究派发 |

Terra实现交付后，Astra独立复审与Sol效率分析使用两个Codex子进程并行，按依赖接续。没有当前全主机利用率证据，不将样本外时间称为空闲。现阶段不需要新增用户决策，也不以填卡为由提前恢复研究。

## 镜像与科学边界

| 镜像前缀 | 资格范围 |
| --- | --- |
| `27b2f9a84cbc` | CPU阶段镜像，合成推理/导出/评分已限定验收；最新性能对照的基线 |
| `8e0de8b6fca6` | 只读一次评分候选；数值一致通过，性能门槛失败 |
| `55e7084617b3` | 已安装观测依赖的CPU诊断镜像；安装后冒烟限定接受，完整控制器待验收 |
| `a2b20ba16023` | 新训练合并候选；CPU入口和环境导入检查不代表真实NPU资格 |

冻结评分汇总为`5809e7cded0944611d701e850639b1c9030d3e5693966a427f2af8c10c677368`。30,465/46,320是既有9B保存结果复现。27B旧镜像四卡短输入探针不转授新基座资格，2/4卡预算保留。历史科学结论不变。

[完整分析与计划](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/27-engineering-optimization-status.md) · [可复用工程契约](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/28-reusable-engineering-contract.md) · [结构化效率结论](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ENGINEERING-EFFICIENCY-SUMMARY.json) · [当前实验结论](Current-Conclusions)


## 最新审查状态

v21 controller/admission 已获 Astra 有限 PASS，可进入 installed CPU qualification，但尚未安装。v23 在真实 Docker inspect 顶层 `Path`/`Args` 和历史 evidence path 修复后通过有限 Astra 复审；历史摘要为 46,320 条、digest `5163259a0d14fad45545b6a3cd9ebab9102cc98594a185041f11bcdc710c02dc`，未执行全量重哈希。benchmark driver v1 被 Astra 拒绝运行资格，v2 正在被 v3 修复：资源/终态原始 witness、completion deadline、prediction digest、phase endpoint 和 v4 schema 必须真实绑定。暂无 actual175 full-panel timing，研究训练继续 HOLD。

## 当前发布边界

安装资格仍为 `NO_GO`。full3 是意外 parity 失败：controller exit 1、child exit 137、scorer exit 0。full4 使用 full3 实际摘要作为新预期值，只证明修改配置后执行成功。

| 当前工程项 | 结论 | 后续条件 |
| --- | --- | --- |
| v15 准入 | Astra 拒绝；发现输入树/源码信任/child 状态绑定缺口及无效 finalization 测试 | v17 最终16项通过、1项恢复跳过；限定候选审查GO，sentinel/生成器/直接摘要验证仍待补齐 |
| v16 控制器 | 显式 schema 兼容候选，默认保留冻结 parity；6/6 CPU 测试 | 与准入器配套接入、重建镜像、安装重验；尚未发布 |
| 读 ahead 候选 | 1,024 条、24 次本地配对试验，所有 worker 数均更慢；不采用 | 保留当前有序分块路径 |
| 当前评分热点 | loader 每条两个文件各读一次；主要 CPU 组件为 canonical JSON、数值校验、路径检查和类型转换 | 本地插桩 wall 扰动约42%，不作为175提速证据 |
| float32 冗余拷贝 | `copy=False` 因并发 alias 使决策改变而拒绝 | 未进入性能测量，生产代码未变 |

现有实验保留，新研究 HOLD；用户已授权在基座通过资格后按持久化边界迁移，无需重复请求许可。过程证据本地保留，当前结论在此原位维护。

[最新工程执行报告](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/30-engineering-base-efficiency-bottleneck-plan-20261105.md)

启动器v3固定镜像 `sha256:55e7084617b30b2e0439ebfe8457885ddb3eb1e60456fe5cc492253af2627720` 的实际smoke输出位于 `/mnt/cephfs/xingchao/experiments/jev/engineering-launcher-smoke-20261106-v3/output`。终态与实际容器退出一致；9项主会话核验通过。未停止旧实验，新增研究仍HOLD。

当前效率判断：优先处理Astra发现的接口/准入返工风险、前置核验/交接等待，以及评分阶段的文件和数值校验成本；返工总耗时未量化，暂不能给出总损失排名。优化顺序固定为接口和恢复正确性 → 阶段化 CPU 测量 → 单因素效率候选 → 安装资格 → 有界真实 NPU 资格；不以填充队列为由提前恢复研究。
