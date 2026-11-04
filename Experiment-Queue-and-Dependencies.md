# 实验队列与依赖

当前结论（2026-11-04 12:50 UTC）：近期原32格已验收31格，另PAWS四规格与BoolQ0.8B／2B已接受。SMS四规格及BoolQ4B／9B已通过具体审查并真实启动；PT2 DEV和skills9B继续各自流程。MNLI／ARC八项后继的准备队列、独立审查等待器及可信审查派发器均已部署，但不是八项已获启动批准。CPU分析/准备异步，监控脚本600秒；事件自动转发尚待完成。

| 工作 | 当前状态 | 依赖／下一步 |
| --- | --- | --- |
| PT seed2 DEV，0.8B Instruct＋LoRA | 175 chip3 正在运行；容器 a559581c351b，完整指标尚未生成 | 完整推理终态及物理释放后 CPU 评分 |
| PT2 CPU 报告与证据收集 | 报告队列、collector v2与独立审查通过的report replay v2已部署，等待推理 | 600 秒检查；按真实成功 attempt 收集，8 线程校验；独立结果审查与成员裁决另行进行 |
| 正式 DEV 资格 | 8/9 已绑定，缺 PT2 | 恢复训练证据接口适配、实际 PT2 结果、新代路径迁移、完整 campaign 裁决 |
| [BEV counterfactual](BEV-Counterfactual-Public-TEST) × 四规模固定基座 | 四规模推理/评分/释放完成，已全量独立验收 | 结果已核验，已接受12个BEV模型×协议单元，仍非跨来源全矩阵 |
| [BEV hard／skills](BEV-Hard-Skills-Public-TEST) × 四规模 | hard四规格、skills0.8B／2B／4B已验收；skills9B在chip4运行 | 完成剩余skills9B后独立复算；软标签概率评价仍缺 |
| [Typed Decisions](Typed-Decisions-Qwen-Public-TEST) × 四规模固定基座 | 四规格均已全量独立验收 | 保留accuracy／KL／Brier／ECE10，单问推理不同于发布者五问端点 |
| [HelpSteer2 verbosity／STS-B](Jev-Bench-Ordinal-Public-TEST) × 四规模 | 八格均已独立验收 | 本地ordinal口径；低分诊断的后续优化仅在DEV进行 |
| [PAWS／BoolQ](Jev-Bench-PAWS-BoolQ-Public-TEST) × 四规格 | 八格均已实际启动；PAWS四规格与BoolQ0.8B／2B结果已接受，BoolQ4B／9B当前运行 | 完成真实资源绑定及独立审查后接续；结果需含分类别和常数诊断 |
| [SMS／MNLI／ARC](Jev-Bench-SMS-MNLI-ARC-Public-TEST) × 四规格 | SMS四格实际运行；MNLI／ARC八格后继准备及审查服务已部署 | 等真实释放/绑定和独立PASS后可信派发；不等待无关CPU结果验收 |
| 最终训练候选同 TEST 评测 | 尚未启动 | 九成员裁决、真实最终选择、资格证据转换、精确计划及具名 Astra 审查 |

近期六面板／协议×四规格共24格：23格结果已验收、1格推理运行；非BEV八格均验收，合计31/32。此为近期子矩阵，不是全局跨来源NxM分母，历史参考36/38亦不能替代。详见[数据覆盖](Dataset-Coverage)。

## 调度规则

固定基座公开 TEST 与训练候选的最终 TEST 分成独立任务分支。前者在自己的数据、协议与执行合同完成后即可进入队列，不等待 PT2 或其他无关数据源。训练候选最终 TEST 继续遵守冻结的 DEV 选择和独立审查条件。

资源释放、成功产物、数值等价与科学决策分别设置依赖。CPU 准备、评分、报告和审查与 NPU 异步；只有使用某项结果的后继才等待它。已有单卡 LoRA保持现有方式；空闲卡优先执行不同模型／面板的独立推理。

启动必须通过现有资源适配器核对账本与真实设备状态；长任务使用固定名称的 detached 保留容器、Ceph 日志／心跳／终态和重启命令。启动观察不确定时不盲目重发。脚本读取日志、心跳和终态，事件触发并以约 600 秒轮巡兜底；智能体消费摘要。

## 当前工程边界

四次 counterfactual→hard 的实际容器交接间隔为 11.25／22.39／20.03／20.86 分钟，合计 74.53 卡分钟。它衡量本项目这四次交接，不代表全机长期空闲率。当前主要缺口是释放后才构包、审查和启动；现有 CPU 评分已在资源释放后异步消费。

执行、资源与 CPU 队列组件已用于真实实验；四个 Typed 后继的已审查计划自动派发器现已部署175。它等待实际资源绑定计划和独立PASS审查，持久化启动意图并防止重复发射，SIGUSR1唤醒、600秒兜底；不自行生成审查。完整DAG与静态工作前置仍未闭合。数据目录存在、源码存在、审查通过或任务已派发都不能代替可启动配置及实际启动证据。

实际改进：Typed静态输入与模型校验已前移，0.8B和2B通过已审查计划自动派发器真实启动。2B首次派发因审查引用本机文件在175不可见而拒绝；补齐两份逐字节只读证据并在175核验全部99项依赖后，于11:07:33启动。此故障说明审查接受须包含目标服务器可见性。

剩余瓶颈：释放后精确执行审查仍需人工衔接；原六张空卡已补上PAWS/BoolQ首发实验，但更深的ready后继仍不足。SMS四规格已启动，MNLI／ARC静态包已审但后继具体执行审批仍待真实资源绑定；planned／prepared不计入可消费深度。短任务完成后不能只靠补一个任务维持满载。CPU评分和结果接受不阻塞无关NPU后继。

[当前结论](Current-Conclusions) · [CPU 数值评分](CPU-Parallel-Numeric-Scoring) · [工程约束](https://github.com/chaosxingxc-orion/nga/blob/main/tools/EXPERIMENT-ENGINEERING.md)
