# 任务现状、NPU 实验设置与下一阶段计划

截至2026-11-03 06:29 UTC（洛杉矶11月2日22:29）。当前事实来自冻结配置、实验终态、实际容器与独立结果报告；各项观测时间不同，以下不是瞬时硬件利用率测量。

## 当前判断

我们仍在S1工程基座锁定阶段。已经有可比较的公开TEST参考结果、完成的正式训练以及部分DEV结果；尚未完成正式候选资格，因此还不能发布“本轮训练在相同TEST上取得改善”。当前NPU主要承担推理、DEV评测和数值控制，四项正式0.8B训练已经结束。

最需要改进的是完成信号、CPU验收与NPU后继之间的接续。9B seed3实际于05:44:32退出0，05:44:59释放chip5；先前监控遗漏终态而误报运行，06:21又误报停滞。06:25的独立诊断和父会话证据复核已确认，监控注册已修正，06:26摘要正确显示done。此前“七卡运行”的说法撤回。该遗漏使结果消费和空闲卡补位延迟约40分钟，是实际效率问题，而非模型计算变慢。

## 已完成与尚未完成

| 工作 | 当前成果 | 完成边界 |
| --- | --- | --- |
| 参考模型矩阵 | 固定38个模型×数据集单元中36个有结果 | 不是38个数据集；Open-Jev-2B/9B×JEVal两格仍为blocked/null；历史证据缺口保留 |
| 同协议公开BEV TEST | 0.8B/2B/4B/9B四尺寸均完成独立重建 | numeric_temporal、3329行/6518问；不是原生default完整面板 |
| 正式0.8B训练 | primary_s2、primary_s3、samechip_s2、diffchip_s2四项成功完成 | 训练完成不等于DEV资格通过 |
| 正式DEV成员 | primary_s2和PT seed3完整结果已独立接受并绑定v7 | 9成员中的2份已绑定；其他7份未闭合 |
| 资格配置 | v7组件独立2623项检查通过，1031固定依赖匹配、保留v6全部607项 | readiness82/139，57项文件缺失；文件存在也不等于结果有效；watcher未激活 |
| CPU/NPU异步profiling | NPU采集释放后，无设备CPU完整解析成功；原58文件不变，七阶段数值一致 | 188365框架算子与38329设备任务导出对齐；缺具名forward范围，逐forward覆盖仍未证明 |
| 9B seed3工程DEV | 实际退出0、报告已生成、chip5释放 | 完整数值重建已通过；decision/transfer单seed3 DEV增益+8.069620/+7.164634pp，正式TEST收益未发布 |
| 原生完整面板 | 0.8B全46320问正在执行，2B配置准备及长DEV工程审查完成 | 0.8B尚无完整指标；2B长DEV已真实完成并独立重建通过，完整面板经291项独立检查通过，06:36已实际运行 |

同一6518问公共TEST、同一本地typed-exact协议的当前结果：

| 固定基座 | 正确/总数 | Accuracy | score索引MAE |
| --- | --- | --- | --- |
| 0.8B | 2847/6518 | 43.679% | 1.157122 |
| 2B | 3311/6518 | 50.798% | 1.352423 |
| 4B | 3734/6518 | 57.288% | 1.217327 |
| 9B | 3980/6518 | 61.062% | 0.963289 |

这里总体准确率随尺寸上升，但有序误差不单调：2B的score表现比0.8B差。不能用总体准确率掩盖任务差异。上述是固定基座能力比较，不是训练收益。

正式DEV已验结果：primary_s2的decision为1048/1264=82.911392%，transfer为423/656=64.481707%；PT seed3分别为1059/1264=83.781646%、430/656=65.548780%。两者模型起点与控制含义不同，不能直接把分数差解释为某学习方法更优。两份B2各5 fail/1 pass/4 void是既有selection诊断，不新增“全部B2通过”门槛，也不修改已冻结标准。

## 175服务器逐卡设置

| 芯片 | 实验与模型 | 数据、读出和数值配置 | 最新状态与用途 |
| --- | --- | --- | --- |
| 0 | K0当前身份控制：0.8B Base与Instruct，无训练adapter；c32矩阵保留原adapter对照 | Base/Instruct×5套任务×64条=640样本，own/cross共1280次评估；另10个c32 cell，exact/rightpad及恢复偏移5/16；fp32、HF32 off、32问调用、token budget16384；1e-3 nats和两种tie规则不变 | 06:19实际容器running、control_scoring。验证当前基线来源与数值可比性，不是训练 |
| 1 | 0.8B Base + samechip_s2 LoRA | decision-v7、transfer-v4的clean/variants/question_only/empty_input及calibration；Track T含typed-decisions/openjev-synth/akhilaaa3；R3、rightpad、fp32、HF32 off、budget16384 | 06:21摘要运行。提供同seed同卡重复对照 |
| 2 | 0.8B Base + primary_s3 LoRA | 同chip1冻结DEV/calibration和R3数值协议 | 06:21摘要运行。完成并释放后，原队列自动接diffchip_s2，不更换冻结角色/芯片 |
| 3 | 9B Base + 工程seed2 LoRA | 相同任务族的工程DEV/calibration，k_score+t_score、R3、rightpad、fp32、HF32 off、budget16384 | 06:26摘要运行；当前12392分块8736已完成，不能当整场70%。后继QO seed2，再PT seed2 |
| 4 | 0.8B Instruct + PT seed3 adapter，R0 B-4对照 | Track T、R0配置、DEV/calibration；三种input模式共307962条读出；rightpad、fp32、HF32 off、budget16384 | 06:26当前30720分块100%，未见整场终态。用于B-4独立对照，不额外阻塞first-K1资格 |
| 5 | 原9B Base + 工程seed3 LoRA | R3、k_score+t_score、DEV/calibration、rightpad、fp32、HF32 off、budget16384 | 已完成并释放，当前空闲；CPU独立重建已完成；4B原生完整面板后继准备中 |
| 6 | 2B Base原生长上下文验证已完成 | 4097/5296/8192三长度×三路径=9forward，完整词表fp32、HF32 off；通过后才跑完整46320问 | 实际9份完整248320维操作数独立重建通过，容器退出0并释放；单卡reserved9.162GiB。完整面板已在chip6实际运行，长DEV验收不替代完整结果 |
| 7 | 0.8B Base原生完整公共TEST，无adapter | avbiswas/bev-decision default：24386行/46320问；choice18808、yes_no17572、score9940；保留9重复请求。Transformers全标签、batch1、fp32、HF32 off、max8192、不截断 | 06:17实际running，5700/46320，约3.074问/秒/卡，reserved3.824GiB；释放后自动CPU评分 |

因此当前可支持的表述是：7张卡有最新运行证据，chip5已空闲，chip6已接2B完整面板；不能称8卡满载，也没有本次硬件利用率百分比。数字会随终态变化，以实际容器、释放和终态为准。

所有长任务使用固定配置、后台保留容器、Ceph日志和终态、可恢复进度；CPU分析与NPU任务分开。常规约600秒检查，异常按事件诊断。原生完整TEST与本地6518问协议、文献vLLM top20/H100/Tacit训练权重口径分列，不混算。

## 当前效率瓶颈

1. 完成事件与监控注册不一致：已确认导致chip5空闲漏检；已修正该入口。下一步把真实终态与释放一起接入后继触发，并核对其他旧执行目录，避免再次出现同类漏检。
2. 后继准备不足：已有自动队列覆盖部分正式路径，但chip5尚无已审备用任务；chip6的2B长DEV已经通过，完整面板正在精确审查。满载应来自有价值的可运行队列，不靠无信息重复。
3. 评测成本高：完整DEV包含控制与多种输入，耗时远大于少量主指标读取；正式协议不能为提速随意删控制。新优化先在DEV验证数值与性能，再前瞻用于下一代。
4. CPU性能工具曾串行占NPU：旧1024问profile中CPU解析约1003.64秒继续占设备。release→CPU parse现已实际贯通，但32问新smoke与1024问旧负载不同，14.25秒解析不能据此宣传70倍提速。
5. 正式审查与来源接入仍长：使用独立子智能体和有界证据复用，减少重复全量审计。明确指定Astra的新审查仍只返回确认，未生成实际审查产物；不能用继承模型审查冒充。

## 需要你决策的内容

当前无须你重新批准模型范围、算力预算取消、单卡LoRA、CPU/NPU异步、配置化执行、十分钟监控、三天归档或已批准的参考覆盖范围。上述继续执行。

唯一潜在外部决策是正式审查通道：目前建议保留“真实指定Astra审查”的最终门禁，同时继续所有不依赖它的实验。如果该通道持续无法产出实际审查，最终需恢复可执行的Astra通道，或由你明确批准替代审查要求。我不会自行取消门禁；现在也不需要因此暂停实验。

不建议现在讨论多卡LoRA或根据已观察结果降低数值门槛。S2开始前再提交具体业务任务样例与直接驱动基线，请你确定System1/System2职责、误判/漏判/拒答成本和缺失业务任务的优先级。S3强化学习依赖S2稳定轨迹，尚未启动。

## 下一阶段按依赖推进

| 优先级 | 下一项工作 | 验收标准 |
| --- | --- | --- |
| P0 | 修正完成信号与chip5空闲识别，消费9B seed3报告 | 实际终态/释放/报告一致，独立重建指标；不重启已完成任务 |
| P0 | 2B长DEV实际验收已通过；完成精确审查并接完整2B公共面板 | 真实容器→9份完整操作数等价→独立接受→完整面板精确审查；0.8B验收不可代替2B |
| P0 | 保持chip1/2/3/4/7任务及原后继连续执行 | 成功终态触发CPU消费和设备释放，后继实际启动；无重复任务 |
| P1 | K0当前控制完成并接入限定身份与源码兼容 | 10own通过、10cross失败，c32/resume规则不变，严格报告重建一致；只绑定精确当前来源 |
| P1 | 收齐剩余正式成员、控制与独立裁决 | 9成员完整证据、既定数值门槛、实际指定审查通过后才授予候选TEST |
| P1 | 完成0.8B/2B原生公共面板结果 | 全46320问完整、原序号/重复保留、CPU独立重算，按协议分列并发布Wiki |
| P2 | 固化监控和profile经验 | JSON心跳区分活性/进度、终态根注册测试、后继延迟统计；下一次性能采集加入forward标记 |
| 后续 | 正式候选相同TEST收益，再进入S2 | 先冻结候选与TEST计划，完整评测和复核后发布；不以DEV收益代替TEST收益 |

时间预期：目前没有可信整批完成日期。正式单项DEV历史约5.7小时；chip2的primary_s3→diffchip_s2形成串行计算链，不能把当前分块进度外推全场。QO/PT2还依赖chip3前驱，可能决定更长关键路径。0.8B完整面板当前吞吐折算剩余约3.7小时仅在后续题目成本相同的假设下成立，题长和类型不同，因此只可作为粗略容量算术，不是完工承诺。2B只有合成长DEV的显存与数值验证，尚无完整面板吞吐，不给预测。每个实际milestone刷新当前结论与计划。

## 查阅入口

- [当前结论](https://github.com/chaosxingxc-orion/nga/wiki/Current-Conclusions)
- [研究状态与计划](https://github.com/chaosxingxc-orion/nga/wiki/Research-Status-and-Plan)
- [参考TEST完整表](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)
- [原生完整面板](https://github.com/chaosxingxc-orion/nga/wiki/Native-Full-Panel)
- [2B原生面板](https://github.com/chaosxingxc-orion/nga/wiki/Native-2B-Full-Panel)
- [异步profiler结论](https://github.com/chaosxingxc-orion/nga/wiki/DEV-Profile-Async-Smoke)

2026-11-03 06:39增量：9B seed3完整独立数值验收已完成，见[9B工程DEV结果](9B-Seed3-Engineering-DEV)。K0限定消费者组件独立1460项检查、99测试及17个额外拒绝案例通过，实际K0控制尚在运行，未授予成员资格。2B完整原生面板已在chip6实际运行，4B同人口面板正在CPU准备；历史指标不改。
