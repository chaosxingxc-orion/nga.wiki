# 实验总账

更新时间：2026-11-03 11:38 UTC。各项状态注明各自证据时点，不代表瞬时硬件利用率；历史过程留在Git、本地archive及原始凭据。

| 实验 | 完成量 | 结果 | 资源、效率与剩余 |
| --- | --- | --- | --- |
| 历史参考 TEST/OOD 矩阵 | 36/38 模型×数据集单元有结果 | Kev、Nimble、Typed Decisions、Open-Jev、JEVal；原生及不同统计口径分别列报 | 余 2 个 Open-Jev×JEVal 单元因数值准入失败 blocked/null；非 38 个独立数据集 |
| BEV 公共 TEST / 0.8B Base | 6518/6518，独立重建完成 | 2847 正确，accuracy 43.679043%，score MAE 1.157122 | 单卡；本地 typed 协议，本项推理剩余 0 |
| BEV 公共 TEST / 2B Base | 6518/6518，独立重建完成 | 3311 正确，accuracy 50.797791%，score MAE 1.352423 | 单卡；相对 0.8B 总准确率升、序数误差降级；本项推理剩余 0 |
| BEV 公共 TEST / 4B Base | 6518/6518，独立重建完成 | 3734 正确，accuracy 57.287512%，score MAE 1.217327 | 单卡；本项推理剩余 0 |
| BEV 公共 TEST / 9B Base | 6518/6518，独立重建完成 | 3980 正确，accuracy 61.061675%，相对 4B +3.774164 pp；score MAE 0.963289 | 单卡 runner 8043.291 秒，reserved 55.049 GiB；本项推理剩余 0；[结果与口径](BEV-9B-Public-TEST) |
| 历史 v15 / 0.8B LoRA DEV | 2 个种子完成 | decision 平均 +24.9604 pp；transfer +2.5152 pp，90% CI 跨 0 | 每种子单卡训练约 2.6 小时、完整评测约 5.7 小时；工程 DEV 收益，非正式 TEST 收益 |
| 正式 0.8B / 四角色训练 | 4/4 成功退出，训练来源独立核验完成 | primary_s2/s3、samechip_s2、diffchip_s2；尚无正式收益裁决 | 各用单卡；四角色 handoff 已 exit0，三项 DEV 已完成、diffchip_s2 运行中，不能将训练结束算作评测结束 |
| 正式四角色 DEV | 3/4 NPU 完成、1/4 运行中 | primary_s2 独立重建通过：decision 82.911392%、transfer 64.481707%；primary_s3 独立重建通过：decision 81.882911%、transfer 65.853659%；samechip_s2 独立重建及严格成员消费通过：decision 83.148734%、transfer 65.548780%；diffchip_s2 在 chip2 运行 | chip1：samechip_s2 已释放；chip2：diffchip_s2 已自动接续；[primary_s3](Formal-Primary-S3-DEV)。历史约 5.7 小时/项，diffchip 已开始，余时以当前进度为准；[详情](Formal-Primary-S2-DEV) |
| PT seed3 正式控制 | 训练、完整 DEV、CPU 报告完成 | 独立重建通过：decision 83.781646%、transfer 65.548780%；科学接受仍为 false | chip4 已释放；DEV 约 5 小时 40 分钟；[详情](PT3-DEV-Qualification) |
| PT3 / R0 B-4 对照 | NPU 运行中，独立 CPU 消费已启动 | 尚无 B-4 结果；原 R0 基线独立重建通过 | chip4，307962 条读出；独立于 first-K1 DEV 资格；[详情](PT3-R0-Control) |
| QO seed2 / PT seed2 正式控制 | 尚未完成 | QO已完成释放，PT2于11:20:52在chip3自动接续 | 固定顺序继续；尚无完整 ETA，不能由 PT3 替代 |
| 9B 工程 DEV / seed2、seed3 | 两种子均完成并独立重建 | decision 均 87.420886%；transfer 分别 82.926829% / 81.097561%；描述性均值相对 K0 +8.069620 / +8.079268 pp | 两种子描述性 DEV，非正式 TEST 收益；decision 有 56 题预测不同；[对比与边界](9B-Two-Seed-Engineering-DEV) |
| 当前 K0 身份控制 | v7 NPU 与 v2 无设备 CPU 恢复均完成；真实结果独立接受 | 640 样本、1280 own/cross 评估及 c32/恢复矩阵；10 c32、10 own 通过，10 cross 失败；两个 K0 完整成员已绑定 v9 | chip0 于 07:15:05 释放；原 CPU 退出 1 保留，恢复不重跑 NPU；[定义与结果](K0-Current-Identity-Control) |
| 正式 DEV 资格汇总 v10 | 2210 固定依赖全部核验，保留 v9 全部 1894 项；20 项拒绝探针通过 | primary_s2/s3、samechip_s2、PT3、K0 Base/Instruct 共 6/9 成员已绑定；WAIT 123/163、40 项缺失，仅为存在性统计 | 仍待 diffchip_s2、QO/PT seed2、完整 campaign 与实际 Astra 审查；候选 TEST 尚未授权，watcher 未激活 |
| 评测 profile / chip6 | 两终态exit0、设备已释放；224/224块数值一致 | 1024问平均199.467496秒，5.133668问/秒/卡；1卡reserved7.810547GiB；含同步解析trace阶段1225.926520秒 | 6.145996倍是profiler总开销比；异步分离路径已完成，覆盖边界见下行；[结果与边界](DEV-Evaluation-Profile) |
| 原生完整公共面板 | 0.8B 已独立接受24329/46320=52.523748%；2B已独立接受26782/46320=57.819516%，4B32700/46320、9B5200/46320（10:56:22脚本） | 每项 24386 行/46320 问，全标签 fp32/b1/max8192；0.8B已通过，其余待独立复核 | 9B chip0、2B chip6、4B chip5；0.8B chip7 已释放；[9B 配置面板](Native-9B-Full-Panel) |
| 配置化 9B 长 DEV | v4 已实际完成 9/9 forward，host/runtime 退出 0，已释放 | 4097/5296/8192 三长度 × 三路径，共 9 forwards；fp32、HF32 off、完整 248320 维 logits | chip0 已释放；单卡 reserved/peak 38.607421875 GiB；原始报告全等，独立 9 项操作数验收通过 |
| 0.8B 配置复用长 DEV | 实际 9/9 forward 完成，独立 347 项检查通过 | 完整 logits、输入、mask 和独立概率重建零误差；执行源码与 9B 相同 | chip7 10:34:48 释放；1 卡 reserved/peak 4.724609375 GiB；[范围与结果](Native-08B-Configuration-Reuse-DEV) |
| 异步profile生命周期smoke | NPU采集释放后，v4无设备CPU完整解析成功 | 原58文件不变，7×32数值一致；188365框架算子/38329设备任务导出匹配 | 该旧smoke不证明逐forward覆盖；新具名采集已单列验证；32问解析14.25秒不能与旧1024问1003.64秒推算加速；[结果与边界](DEV-Profile-Async-Smoke) |
| 0.8B DEV72真实分片 | 72新计算、0复用，1662项独立检查通过 | 全词表logits/input/mask/读出精确全等，稀疏源序号与顺序不变 | chip7于11:04:52 UTC释放后CPU验收；两个36问顺序分片，非多卡或加速；[结论](Native-DEV72-Shard-Validation) |
| 具名forward DEV32 | 21forward、3trace范围、7阶段操作数全等 | 38329设备任务：38310归属forward、18外部、1未归属；原56文件不变 | chip1于11:07:58释放，CPU于11:08:24启动；1卡reserved7.05078125GiB；[结论](DEV-Named-Forward-Profile) |
| 2B DEV72模型参考 | 72×三路径，v2审查通过且chip6实际启动 | 216新forward/144组全词表比较精确全等，3264项独立检查通过 | chip6实际面板release是前驱，不等待TEST CPU质量接受；[预登记](Native-2B-DEV72-Reference) |
| AnyJev 原生读出 | DEV72三遍216项真实NPU完成，独立完整操作数复核通过，chip7已释放 | 248320维完整logits与typed输出全等；1卡reserved3.457031GiB；没有质量或吞吐结论 | [结果与边界](Native-DEV72-Equivalence)；default46320公开指标按四个模型分别等待终态与独立重建 |
| 编码复用 / 长度分桶探针 | 两项探针已有结论 | 编码复用耗时减少 1.6253%，一轮更慢；分桶零容差失败，0/6 计时完成 | 未形成稳定生产提速；保留失败结果，下一步按分段实测优化 |
| 自动接续与异步消费 | 固定配置、独立 CPU 消费和一次真实 train→DEV 接续成功 | 前驱训练退出→DEV 容器开始约 56 秒，非严格释放→启动时延 | 尚未覆盖全部后继；先补配置化接续，常规事件/600 秒监控 |

当前仍处于S1工程基座锁定。正式diffchip_s2、QO/PT控制及4B/9B完整面板保持既有队列。0.8B完整面板、配置复用、DEV72分片均完成且独立接受；具名profile亦完成。2B完整面板已独立重建，26782/46320=57.819516%；2B DEV72参考v2独立通过，11:32:18在chip6实际启动，4B/9B模型特定tokenization仍有前置缺口。没有当前瞬时利用率测量。

常规监控由 v13 脚本约每 600 秒读取日志、心跳、进度、终态及释放记录，CPU 分析与 NPU 队列异步。K0 原始 cpu_failed 保留为失败历史；v2 恢复、独立结果验收、资格适配器与两个成员绑定均已完成，不能再将旧失败解释为当前等待恢复。普通独立审查不替代实际指定 Astra 审查。

BEV 四规模使用同一 3329 行/6518 问公共 TEST，保留 24 条重复请求，是一个任务的四个模型面板，与历史 38 单元单列。基座比较、历史 DEV 改善、训练来源核验均不等于正式训练后 TEST 收益。primary_s2 与 PT3 各有 B2 5 fail/1 pass/4 void：这是 selection 诊断，不是自动否决 first-K1 的额外门槛；完整控制与资格裁决仍缺。本轮继承模型独立核验不能冒称指定 Astra/Fable 审查。

下一步优先验收已启动2B DEV72参考，并把模型特定分片接入后继，并行准备4B/9B模型特定输入及分片、同负载性能分支。CPU消费公开面板与正式DEV成员；v10保持6/9成员，仍缺diffchip_s2、QO/PT seed2、campaign与真实指定Astra审查。正式候选TEST尚未授权。旧11.4小时不是当前剩余时间。

[详细研究状态、四维结论、决策事项与计划](Research-Status-and-Plan) · [完整参考指标](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [数据覆盖](Dataset-Coverage) · [评测效率](Evaluation-Efficiency)

更正记录（2026-11-03）：9B seed3实际05:44:32退出0、05:44:59释放；旧监控遗漏父级终态而误报running/stalled，结果消费与后继准备延误约40分钟。撤回基于该误报的“七卡运行”。seed3结果现已独立接受，chip5已接4B完整面板；历史指标未改。


新任务多卡：脚本确认卡空闲且无就绪排队任务时可采用固定推理分片。CPU人口构造与合并组件已通过，执行器及真实跨卡数值等价仍待完成；不改在跑冻结配置，单卡LoRA不自动DDP。每项任务保留 Ceph 日志，脚本告警后才升级智能体分析。全局无就绪队列条件适用于机会式新多卡任务；已授权单卡后继按本卡前驱释放、所有权和优先级准入，不因其他卡排队而阻塞。

工程基座原则：所有实验变体通过版本化配置输入；核心流程依赖稳定接口，具体实现由注册适配器注入。已有能力新增实验不改核心脚本，新能力通过接口/适配器版本及契约测试引入。配置、注册、运行与资源接口已通过 v3 组件审查；v4 单次工程调度审查与实际长 DEV 数值/生命周期验证均已通过，完整面板 v6 已独立通过并在 chip0 实际启动。旧入口及多卡执行链尚未全部迁移，不能宣称全基座已完成依赖倒置。第二个模型的实际配置复用已经通过：执行器与适配器源码哈希不变；新增能力通过接口版本和功能契约测试，再持续优化吞吐、恢复与接续时延。

更正说明（2026-11-03）：K0 已完成恢复和独立结果接受，v9 已绑定两个 K0 成员；此前“资格接入待审”和 chip0 仍执行 K0 的当前状态已原位更新。原始 CPU 失败与全部已发布模型指标保持不变。

更正说明（2026-11-03）：9B 长 DEV 首次宿主依赖预检失败，修复显式环境后已实际完成并独立验收；撤回旧版“实际容器仍待核验”的当前状态。历史该次监控v10/17项；当前v13/19项、代码与 600 秒周期固定。primary_s3 / samechip_s2 严格成员及增量 v10 已接受，v10 绑定 6/9；历史 v9 保持 4/9 不改。所有既有指标不变。

队列结论：v3历史规划46节点/52边、45来源指纹通过；候补4/3/2/3/2/4/3/3、ready全部0是当时快照。随后分片与profile已完成；v4已按真实依赖扩为74节点/110边，冻结26候补，2B启动后尚有25项。新增探索适配器69回归/39独立检查通过，全图生产派发未部署；优先增加真实可执行深度。[队列与依赖图](Experiment-Queue-and-Dependencies)。

完整原生0.8B TEST结果（2026-11-03）：24329/46320=52.523748%；choice50.000000%、yes_no68.859549%、score精确匹配28.420523%，为NGA附加类型统计。全记录及selected label logits重建通过；choice不是恒定fallback。三个大样本完美qid的gold为常量，不能作为鉴别能力证据；622/699个qid样本不足30。与6518问协议和文献vLLM/Tacit口径单列，无训练收益主张。[完整结果](Native-Full-Panel)。
