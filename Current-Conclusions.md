# 实验总账

更新时间：2026-11-03 UTC；NPU 资源快照：04:39正式DEV、04:43原生DEV启动。每项实验的当前状态原位维护，历史过程保留在 Git、本地 archive 和原始实验凭据中。

| 实验 | 完成量 | 结果 | 资源、效率与剩余 |
| --- | --- | --- | --- |
| 历史参考 TEST/OOD 矩阵 | 36/38 模型×数据集单元有结果 | Kev、Nimble、Typed Decisions、Open-Jev、JEVal；原生及不同统计口径分别列报 | 余 2 个 Open-Jev×JEVal 单元因数值准入失败 blocked/null；非 38 个独立数据集 |
| BEV 公共 TEST / 0.8B Base | 6518/6518，独立重建完成 | 2847 正确，accuracy 43.679043%，score MAE 1.157122 | 单卡；本地 typed 协议，本项推理剩余 0 |
| BEV 公共 TEST / 2B Base | 6518/6518，独立重建完成 | 3311 正确，accuracy 50.797791%，score MAE 1.352423 | 单卡；相对 0.8B 总准确率升、序数误差降级；本项推理剩余 0 |
| BEV 公共 TEST / 4B Base | 6518/6518，独立重建完成 | 3734 正确，accuracy 57.287512%，score MAE 1.217327 | 单卡；本项推理剩余 0 |
| BEV 公共 TEST / 9B Base | 6518/6518，独立重建完成 | 3980 正确，accuracy 61.061675%，相对 4B +3.774164 pp；score MAE 0.963289 | 单卡 runner 8043.291 秒，reserved 55.049 GiB；本项推理剩余 0；[结果与口径](BEV-9B-Public-TEST) |
| 历史 v15 / 0.8B LoRA DEV | 2 个种子完成 | decision 平均 +24.9604 pp；transfer +2.5152 pp，90% CI 跨 0 | 每种子单卡训练约 2.6 小时、完整评测约 5.7 小时；工程 DEV 收益，非正式 TEST 收益 |
| 正式 0.8B / 四角色训练 | 4/4 成功退出，训练来源独立核验完成 | primary_s2/s3、samechip_s2、diffchip_s2；尚无正式收益裁决 | 各用单卡；四角色 handoff 已 exit0，余三项 DEV 执行包已生成，不能将训练结束算作评测结束 |
| 正式四角色 DEV | 1/4 完成、2/4 运行中 | primary_s2 独立重建通过：decision 82.911392%、transfer 64.481707%；primary_s3 在 chip2、samechip_s2 在 chip1 运行；diffchip 守护器等 primary_s3 成功释放 | chip1：samechip_s2 运行；chip2：primary_s3→diffchip_s2；[primary_s3](Formal-Primary-S3-DEV)。约 5.7 小时/项，后者两项约 11.4 小时计算链；[详情](Formal-Primary-S2-DEV) |
| PT seed3 正式控制 | 训练、完整 DEV、CPU 报告完成 | 独立重建通过：decision 83.781646%、transfer 65.548780%；科学接受仍为 false | chip4 已释放；DEV 约 5 小时 40 分钟；[详情](PT3-DEV-Qualification) |
| PT3 / R0 B-4 对照 | NPU 运行中，独立 CPU 消费已启动 | 尚无 B-4 结果；原 R0 基线独立重建通过 | chip4，307962 条读出；独立于 first-K1 DEV 资格；[详情](PT3-R0-Control) |
| QO seed2 / PT seed2 正式控制 | 尚未完成 | QO 等待 chip3 旧 9B DEV 前驱，PT2 排在 QO 后 | 固定顺序继续；尚无完整 ETA，不能由 PT3 替代 |
| 9B 工程 DEV / seed2、seed3 | 2 项运行中 | 尚无本轮完整比较结论 | chip3、chip5；运行时长约 19/22 小时不能当剩余量，ETA 未定 |
| 当前K0身份控制 | v5人口/抽样检查通过；host可读性与CPU生命周期被独立拒绝，v6修复中 | 保留原c32/恢复矩阵与640条own/cross采样；尚无运行结论 | [前瞻定义](K0-Current-Identity-Control)；旧身份控制不得替代当前验收 |
| 正式 DEV 资格汇总 v8 | 精确配置组件独立3689项检查（含29项拒绝检查）通过；1069固定哈希，保留v7全部1031及v6全部607 | primary_s2与PT3两份已接受成员已绑定，原来源不变；readiness为82/139、WAIT，余57项文件缺失 | 当前K0和其余7成员、完整campaign仍待裁决；watcher未激活，指定Astra审查另行进行 |
| 评测 profile / chip6 | 两终态exit0、设备已释放；224/224块数值一致 | 1024问平均199.467496秒，5.133668问/秒/卡；1卡reserved7.810547GiB；含同步解析trace阶段1225.926520秒 | 6.145996倍是profiler总开销比；下轮分离采集与CPU离线解析；[结果与边界](DEV-Evaluation-Profile) |
| 原生完整公共面板 | 合成长DEV真实9份全词表操作数独立全等；v3修复独立259检查/12测试通过 | 46,320题公共固定基座TEST已在chip7运行；释放后自动CPU消费，无完整指标 | [配置与前瞻定义](Native-Full-Panel)；与训练候选资格分离 |
| 异步profile生命周期smoke | 采集与host退出0、chip6已释放；原CPU解析及修复续解析均退出1 | 已核实释放后启动无NPU解析容器；正确API已实测；失败定位到继承的host挂载组合，移除后直接CANN导出成功，完整解析和覆盖待验 | [预登记与状态](DEV-Profile-Async-Smoke)，原16分44秒解析占卡问题的功能验证 |
| AnyJev 原生读出 | DEV72三遍216项真实NPU完成，独立完整操作数复核通过，chip7已释放 | 248320维完整logits与typed输出全等；1卡reserved3.457031GiB；没有质量或吞吐结论 | [结果与边界](Native-DEV72-Equivalence)；default46320公开指标仍待完整生产合同 |
| 编码复用 / 长度分桶探针 | 两项探针已有结论 | 编码复用耗时减少 1.6253%，一轮更慢；分桶零容差失败，0/6 计时完成 | 未形成稳定生产提速；保留失败结果，下一步按分段实测优化 |
| 自动接续与异步消费 | 固定配置、独立 CPU 消费和一次真实 train→DEV 接续成功 | 前驱训练退出→DEV 容器开始约 56 秒，非严格释放→启动时延 | 尚未覆盖全部后继；先补配置化接续，常规事件/600 秒监控 |

当前仍处于 S1 工程基座锁定阶段。资源快照chip1/2 执行正式 samechip_s2/primary_s3 DEV，chip3 执行 9B seed2工程 DEV（seed3已结束），chip4 执行 PT3 R0 对照；加上 chip6 性能剖析，profile已释放chip6，原生DEV72于chip7成功完成并释放；正式DEV、9B及PT3 R0继续，异步profile采集已释放chip6、CPU解析及续解析失败待修复，chip7已接完整46320题公共基座面板，chip0已接K0当前身份控制，chip6仍待有信息量且已准入的后继；持续有效满载尚未实现。首要瓶颈是后继准备与接续不足，其次是完整评测耗时。单卡 LoRA 保持，暂不开展多卡训练。

BEV 四规模使用同一 3329 行/6518 问公共 TEST，保留 24 条重复请求，是一个任务的四个模型面板，与历史 38 单元单列。基座比较、历史 DEV 改善、训练来源核验均不等于正式训练后 TEST 收益。primary_s2 与 PT3 各有 B2 5 fail/1 pass/4 void：这是 selection 诊断，不是自动否决 first-K1 的额外门槛；完整控制与资格裁决仍缺。本轮继承模型独立核验不能冒称指定 Astra/Fable 审查。

下一步保持 samechip/primary_s3 DEV 运行并由守护器接续 diffchip，同时分析已核验 DEV 的 B2 失败项、推进 QO/PT 控制；完整资格通过后再开展训练候选同 TEST。11.4 小时是剩余 DEV 的条件计算链估计，不包含准备、控制、审查和最终 TEST，不是整体完成承诺。

[详细研究状态、四维结论、决策事项与计划](Research-Status-and-Plan) · [完整参考指标](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [数据覆盖](Dataset-Coverage) · [评测效率](Evaluation-Efficiency)

2026-11-03 06:29 UTC 当前状态更正：9B seed3早在05:44:32成功退出、05:44:59释放chip5；旧监控漏看终态导致误报running/stalled，已修正，原“七卡运行”撤回。chip5空闲，9B seed3数值报告独立重建中。chip6的2B长DEV也已真实完成，9份完整操作数独立通过，已接完整面板并在06:36核实running。CPU profiler v4完整解析及导出核验已成功，逐forward范围覆盖仍未证明。完整逐卡配置与依赖见[当前状态与计划](Research-Status-and-Plan)，本次未改变历史指标。

最新完成结论：9B seed3完整DEV报告独立重建通过，decision87.420886%、transfer81.097561%，相对固定9B K0为+8.069620/+7.164634pp；仅单seed3 DEV，待seed2与正式资格，详见[结果与边界](9B-Seed3-Engineering-DEV)。2B完整原生面板已在chip6运行。K0限定消费者工程组件通过独立审查，实际身份控制结果未接受。
