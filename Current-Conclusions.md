# 实验总账

更新时间：2026-11-03 09:00 UTC；完成事件来自脚本 08:56:28 UTC，三原生面板进度保留 08:36:41 UTC 读数。以下运行状态来自各自最后一次留存观测，非瞬时利用率测量；当前状态原位维护，历史过程保留在 Git、本地 archive 和原始凭据中。

| 实验 | 完成量 | 结果 | 资源、效率与剩余 |
| --- | --- | --- | --- |
| 历史参考 TEST/OOD 矩阵 | 36/38 模型×数据集单元有结果 | Kev、Nimble、Typed Decisions、Open-Jev、JEVal；原生及不同统计口径分别列报 | 余 2 个 Open-Jev×JEVal 单元因数值准入失败 blocked/null；非 38 个独立数据集 |
| BEV 公共 TEST / 0.8B Base | 6518/6518，独立重建完成 | 2847 正确，accuracy 43.679043%，score MAE 1.157122 | 单卡；本地 typed 协议，本项推理剩余 0 |
| BEV 公共 TEST / 2B Base | 6518/6518，独立重建完成 | 3311 正确，accuracy 50.797791%，score MAE 1.352423 | 单卡；相对 0.8B 总准确率升、序数误差降级；本项推理剩余 0 |
| BEV 公共 TEST / 4B Base | 6518/6518，独立重建完成 | 3734 正确，accuracy 57.287512%，score MAE 1.217327 | 单卡；本项推理剩余 0 |
| BEV 公共 TEST / 9B Base | 6518/6518，独立重建完成 | 3980 正确，accuracy 61.061675%，相对 4B +3.774164 pp；score MAE 0.963289 | 单卡 runner 8043.291 秒，reserved 55.049 GiB；本项推理剩余 0；[结果与口径](BEV-9B-Public-TEST) |
| 历史 v15 / 0.8B LoRA DEV | 2 个种子完成 | decision 平均 +24.9604 pp；transfer +2.5152 pp，90% CI 跨 0 | 每种子单卡训练约 2.6 小时、完整评测约 5.7 小时；工程 DEV 收益，非正式 TEST 收益 |
| 正式 0.8B / 四角色训练 | 4/4 成功退出，训练来源独立核验完成 | primary_s2/s3、samechip_s2、diffchip_s2；尚无正式收益裁决 | 各用单卡；四角色 handoff 已 exit0，余三项 DEV 两项已启动、一项等待前驱释放，不能将训练结束算作评测结束 |
| 正式四角色 DEV | 3/4 NPU 完成、1/4 运行中 | primary_s2 独立重建通过：decision 82.911392%、transfer 64.481707%；primary_s3 独立重建通过：decision 81.882911%、transfer 65.853659%；samechip_s2 独立重建及严格成员消费通过：decision 83.148734%、transfer 65.548780%；diffchip_s2 在 chip2 运行 | chip1：samechip_s2 已释放；chip2：diffchip_s2 已自动接续；[primary_s3](Formal-Primary-S3-DEV)。历史约 5.7 小时/项，diffchip 已开始，余时以当前进度为准；[详情](Formal-Primary-S2-DEV) |
| PT seed3 正式控制 | 训练、完整 DEV、CPU 报告完成 | 独立重建通过：decision 83.781646%、transfer 65.548780%；科学接受仍为 false | chip4 已释放；DEV 约 5 小时 40 分钟；[详情](PT3-DEV-Qualification) |
| PT3 / R0 B-4 对照 | NPU 运行中，独立 CPU 消费已启动 | 尚无 B-4 结果；原 R0 基线独立重建通过 | chip4，307962 条读出；独立于 first-K1 DEV 资格；[详情](PT3-R0-Control) |
| QO seed2 / PT seed2 正式控制 | 尚未完成 | QO 已在 chip3 自动接续运行，PT2 排在 QO 后 | 固定顺序继续；尚无完整 ETA，不能由 PT3 替代 |
| 9B 工程 DEV / seed2、seed3 | seed3 已完成并独立重建；seed2 已由队列接续 QO，独立结果消费待完成 | seed3 decision 87.420886%、transfer 81.097561%，相对固定 K0 +8.069620/+7.164634pp | 仅单 seed3 DEV，非跨种子或正式 TEST 收益；seed3 已释放 chip5，chip3 已接 QO；[结果](9B-Seed3-Engineering-DEV) |
| 当前 K0 身份控制 | v7 NPU 与 v2 无设备 CPU 恢复均完成；真实结果独立接受 | 640 样本、1280 own/cross 评估及 c32/恢复矩阵；10 c32、10 own 通过，10 cross 失败；两个 K0 完整成员已绑定 v9 | chip0 于 07:15:05 释放；原 CPU 退出 1 保留，恢复不重跑 NPU；[定义与结果](K0-Current-Identity-Control) |
| 正式 DEV 资格汇总 v9 | 1894 固定依赖全部核验，保留 v8 全部 1069 项；21 项拒绝探针通过 | primary_s2、PT3、K0 Base/Instruct 共 4/9 成员已绑定；WAIT 100/155，55 项路径缺失，仅为存在性统计 | primary_s3/samechip_s2 两份严格成员另已通过，待下一版配置绑定；仍待 diffchip_s2、QO/PT seed2；9B seed2 DEV 已独立重建；完整 campaign、实际 Astra 审查与 TEST 许可未闭合；watcher 未激活 |
| 评测 profile / chip6 | 两终态exit0、设备已释放；224/224块数值一致 | 1024问平均199.467496秒，5.133668问/秒/卡；1卡reserved7.810547GiB；含同步解析trace阶段1225.926520秒 | 6.145996倍是profiler总开销比；异步分离路径已完成，覆盖边界见下行；[结果与边界](DEV-Evaluation-Profile) |
| 原生完整公共面板 | 0.8B/2B/4B 三面板运行中；脚本进度分别 38100/28800/17800 问（09:11:13 脚本） | 每项 24386 行/46320 问，同人口、全标签 fp32/b1/max8192；暂无完整指标 | chip7/6/5，08:36:41 脚本摘要；释放后自动 CPU 消费及独立重建；[0.8B](Native-Full-Panel)、[2B](Native-2B-Full-Panel)、[4B](Native-4B-Full-Panel) |
| 配置化 9B 长 DEV | v4 已实际完成 9/9 forward，host/runtime 退出 0，已释放 | 4097/5296/8192 三长度 × 三路径，共 9 forwards；fp32、HF32 off、完整 248320 维 logits | chip0 已释放；单卡 reserved/peak 38.607421875 GiB；原始报告全等，独立 9 项操作数验收通过 |
| 异步profile生命周期smoke | NPU采集释放后，v4无设备CPU完整解析成功 | 原58文件不变，7×32数值一致；188365框架算子/38329设备任务导出匹配 | 逐forward具名范围覆盖仍未证明；32问解析14.25秒不能与旧1024问1003.64秒推算加速；[结果与边界](DEV-Profile-Async-Smoke) |
| AnyJev 原生读出 | DEV72三遍216项真实NPU完成，独立完整操作数复核通过，chip7已释放 | 248320维完整logits与typed输出全等；1卡reserved3.457031GiB；没有质量或吞吐结论 | [结果与边界](Native-DEV72-Equivalence)；default46320公开指标待三个完整面板终态与重建 |
| 编码复用 / 长度分桶探针 | 两项探针已有结论 | 编码复用耗时减少 1.6253%，一轮更慢；分桶零容差失败，0/6 计时完成 | 未形成稳定生产提速；保留失败结果，下一步按分段实测优化 |
| 自动接续与异步消费 | 固定配置、独立 CPU 消费和一次真实 train→DEV 接续成功 | 前驱训练退出→DEV 容器开始约 56 秒，非严格释放→启动时延 | 尚未覆盖全部后继；先补配置化接续，常规事件/600 秒监控 |

当前仍处于 S1 工程基座锁定阶段。08:56:28 脚本记录 6 项运行：chip2 diffchip_s2 DEV、chip3 QO seed2（9B seed2 已释放）、chip4 PT3 R0、chip5/6/7 为 4B/2B/0.8B 原生面板。samechip_s2 和 9B 长 DEV 已释放，chip0/1 后继准备需优先收敛。旧 9B seed2 的 release_unknown 已用旧格式 claim/release 精确哈希绑定修复，脚本识别 released_legacy_observed；chip3 仍归 QO。未测瞬时利用率，不能称持续满载。

常规监控由 v7 脚本约每 600 秒读取日志、心跳、进度、终态及释放记录，CPU 分析与 NPU 队列异步。K0 原始 cpu_failed 保留为失败历史；v2 恢复、独立结果验收、资格适配器与两个成员绑定均已完成，不能再将旧失败解释为当前等待恢复。普通独立审查不替代实际指定 Astra 审查。

BEV 四规模使用同一 3329 行/6518 问公共 TEST，保留 24 条重复请求，是一个任务的四个模型面板，与历史 38 单元单列。基座比较、历史 DEV 改善、训练来源核验均不等于正式训练后 TEST 收益。primary_s2 与 PT3 各有 B2 5 fail/1 pass/4 void：这是 selection 诊断，不是自动否决 first-K1 的额外门槛；完整控制与资格裁决仍缺。本轮继承模型独立核验不能冒称指定 Astra/Fable 审查。

下一步优先完成配置化完整面板补位；保持 diffchip DEV 和 QO/PT 队列，将已通过的 primary_s3/samechip 两成员绑定下一版资格配置；CPU 并行分析已核验 DEV 的 B2 失败项、推进 QO/PT 控制；完整资格通过后再开展训练候选同 TEST。旧 11.4 小时为两项 DEV 串行总计算量估计，已不代表当前剩余时间；完整控制、审查和最终 TEST 尚待完成。

[详细研究状态、四维结论、决策事项与计划](Research-Status-and-Plan) · [完整参考指标](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [数据覆盖](Dataset-Coverage) · [评测效率](Evaluation-Efficiency)

更正记录（2026-11-03）：9B seed3实际05:44:32退出0、05:44:59释放；旧监控遗漏父级终态而误报running/stalled，结果消费与后继准备延误约40分钟。撤回基于该误报的“七卡运行”。seed3结果现已独立接受，chip5已接4B完整面板；历史指标未改。


新任务多卡：脚本确认卡空闲且无就绪排队任务时可采用固定推理分片。CPU人口构造与合并组件已通过，执行器及真实跨卡数值等价仍待完成；不改在跑冻结配置，单卡LoRA不自动DDP。每项任务保留 Ceph 日志，脚本告警后才升级智能体分析。全局无就绪队列条件适用于机会式新多卡任务；已授权单卡后继按本卡前驱释放、所有权和优先级准入，不因其他卡排队而阻塞。

工程基座原则：所有实验变体通过版本化配置输入；核心流程依赖稳定接口，具体实现由注册适配器注入。已有能力新增实验不改核心脚本，新能力通过接口/适配器版本及契约测试引入。配置、注册、运行与资源接口已通过 v3 组件审查；v4 单次工程调度审查已通过，真实 NPU 验证仍待完成。旧入口及多卡执行链尚未全部迁移，不能宣称全基座已完成依赖倒置。已有能力新增第二个配置任务需证明执行器与适配器源码哈希不变；新增能力通过接口版本和功能契约测试，再持续优化吞吐、恢复与接续时延。

更正说明（2026-11-03）：K0 已完成恢复和独立结果接受，v9 已绑定两个 K0 成员；此前“资格接入待审”和 chip0 仍执行 K0 的当前状态已原位更新。原始 CPU 失败与全部已发布模型指标保持不变。

工程更正（2026-11-03）：9B 首次 host 启动在占卡前因宿主 Python 缺 NumPy 失败；显式选择现有依赖环境后宿主预检通过，已发起后台启动，实际容器验收仍待完成。监控 v6 只用配置新增此任务，原 13 项、代码和 600 秒周期不变，旧 v5 正常退出。primary_s3 已释放且 diffchip_s2 已自动接续，前者独立结果重建与设备任务异步进行。

成员更新（2026-11-03 09:14 UTC）：primary_s3 与 samechip_s2 严格 member() 消费均通过，未直接修改 v9；下一版资格配置需要重新固定这两份 descriptor 与所有哈希。

9B seed2 更新（2026-11-03）：独立 DEV 重建通过，decision 1105/1264=87.420886%，transfer 544/656=82.926829%，相对固定 K0 分别 +8.069620/+8.993902 pp；单 seed 结果，不授跨 seed 均值、campaign 或 TEST。
