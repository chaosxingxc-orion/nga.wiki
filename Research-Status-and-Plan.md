# 当前研究状态与下一阶段计划

更新：2026-11-08 00:35 UTC（北京时间08:35）。容器快照00:30 UTC；训练进度来自00:22 UTC的600秒脚本摘要；本次另核对两路任务配置摘要未变。

## 当前判断

H2两路正式训练仍运行，约完成34%；0.8B/2B/4B/9B Instruct RC1数值资格全部实际执行并由自动CPU评分通过，0.8B额外完成Sol独立复算和Astra限定验收。公共TEST启动包未实现完，因此Instruct公共TEST没有启动；factor诊断实际失败并释放，不能沿用启动交付中的RUNNING。

当前卡2/3运行NGA H2，另一项目占0/1/6/7，卡4/5没有运行中的NPU容器。当前仍未做到可用NPU持续执行。上一批相关Codex执行/分析进程均已结束，有限依赖链走到未就绪节点后没有修复或可运行后继，不能说CPU准备整夜持续进行。本轮重新启动实际TEST端点实现、其余规格数值独立复算和factor失败诊断，均核对真实进程；不宣称新NPU已启动。

## 自上次报告以来

| 分支 | 本次核实结果 | 下一步 |
| --- | --- | --- |
| 0.8B Instruct RC1资格 | 物理4/逻辑0修复生效；实际producer与CPU exit0，独立数值审查接受 | 复用该资格，完成真正可执行的documents/devtools端点，不重跑资格 |
| 2B/4B/9B Instruct RC1资格 | 三者producer和CPU均exit0，真实释放；每模型3个合成输入、9份保存操作数通过自动精确比较 | 本轮已启动Sol独立复算，后接Astra逐模型接受；不是TEST成绩 |
| Instruct公共TEST | 0.8B准备只交付数字资格检查器，未交付两个实际端点，审查为SOURCE_NOT_READY；执行器未启动TEST | 本轮Terra实现两个端点；一格先ready即可执行，不等待整矩阵 |
| H2 factor诊断 | 11月7日14:52:24 UTC producer exit1，真实释放卡5；CPU结果不存在 | 本轮Sol按脚本摘要和有界错误片段诊断原因；未证实前不重跑、不推断根因 |
| H2 DEV接续 | 未arm。后台arm、实际配置化全链和资源调用仍不完整，缓存认证还有driver摘要不一致；旧worker已结束 | 继续完成必要功能；当前不作为无关参考TEST的前置条件 |
| 公共Base参考结果 | 上轮六格已审结发布，Base四规格×两数据集8/8格完整 | 已同步GitHub，不能把Instruct资格当成新增TEST结果 |

RC1数值资格验证的是固定合成长度4097/5296/8192上三种计算路径的一致性；不同输入向量确实不同，但不能据此证明语义能力、训练收益或所有chat端点可用。0.8B资格在11月7日15:09 UTC独立接受；2B/4B/9B当时仅自动评分完成，后续独立审查本轮才补上。

## 175运行设置与资源

| 物理卡 | 实际任务 | 当前状态 |
| --- | --- | --- |
| 0/1/6/7 | saea-omni-npu175-tp4-image-7e60208-v1，另一项目 | 占用4卡；不计入NGA满载，不抢占 |
| 2 | nga-h2-4b-k2-s2 | 1046/3116，33.57%，errors=0，无终态 |
| 3 | nga-h2-4b-k2-s3 | 1054/3116，33.83%，errors=0，无终态 |
| 4 | 当前无运行NPU容器 | 最近账本释放为11月7日14:56:20 UTC（9B资格） |
| 5 | 当前无运行NPU容器 | 最近账本释放为11月7日14:56:36 UTC（4B资格） |

距最近记录释放约9.5小时，且当前无运行容器；这些是离散证据，不能精确证明整个时段持续空闲多久。实际调度始终核对现有lease和Docker，不能相信账本对另一项目所占卡的旧free字段。

H2共同设置：Qwen3.5-4B-Base；H2 K2候选竞争损失；decision-v7训练集15,576题；seed2/3各单卡独立运行；每路3116个optimizer updates；global batch10、micro_tokens12000、max_length4096；LoRA rank16/alpha32/dropout0.05；bf16基座计算、fp32 LoRA；AdamW配置LR1e-4/weight_decay0.01、OneCycleLR总3116/pct_start0.1、clip1.0。配置LR不是每步恒定LR。两路reserved memory约31.24/31.30 GiB，每个瞬时tokens/s不能代替整轮吞吐或硬件利用率。

固定镜像：sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d。175 stage：/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-reviewed-training-fixes-3065900。输出q4b-s2、q4b-s3；模型/mnt/cephfs/xingchao/models/jev/Qwen__Qwen3.5-4B-Base；数据/mnt/cephfs/xingchao/experiments/jev/KEV/decision-v7/train.jsonl。host-s2/s3配置引用的小任务摘要本轮一致，没有改现役设置。

## 进度与时间预期

昨晚14:22 UTC至今日00:22 UTC约10小时，seed2由618到1046（增加428），seed3由603到1054（增加451）。实际平均42.79/45.09步每小时；按此速度还需约48.4/45.7小时才能完成训练，大致是北京时间11月10日早晨附近，之后才有DEV推理和评分。数据长度与竞争会改变速度，这只是线性外推，不是完成承诺。

公共TEST端点、独立复算和失败修复没有可验证的整体完工时间。按“端点实际validate成功→实际NPU running→真实终态释放→CPU分数→独立接受”逐项报告，避免未经证实的分钟级承诺。

## 主要瓶颈与调整

1. 任务数量不等于ready队列长度。三规格资格已实际完成，但执行者明确没有交付持续运行的共享NPU队列；此前只是逐个调用现有监督器。不能把这个结果称为自动续填队列完成。
2. 长链实现任务反复提前结束，交付物自报INCOMPLETE，旧报告却仍沿用running。之后的审查发现的是实际缺失功能，不只是一般加固。验收必须以可调用端点和真实执行为准，不能以worker exit0为完成。
3. 自动消费缺口：0.8B数值链有独立终态消费，其他三规格没有后继独立审查；factor启动结果也没有及时被最终失败覆盖。本轮已补数值消费和失败诊断，不重跑已完成NPU工作。
4. 优先级回到可产出TEST的功能：已接受的0.8B数字资格直接复用，完成现有两个TEST启动入口。factor和DEV后续功能独立推进，不阻塞这两格。新release、一般安全加固、额外框架和不必要全量校验不进入前置。

## 下一阶段任务图

| 优先级 | CPU工作及实际状态 | NPU工作 | 异步后续 |
| --- | --- | --- | --- |
| P0 | 0.8B documents/devtools实际端点实现进程已启动；定点复核与条件启动排队 | 一格准备好即可在真实空闲4/5执行；两格ready且两卡空闲可并行 | 释放后冻结计分、bad case、独立接受；下一NPU任务不等CPU分析 |
| P0 | 2B/4B/9B保存数值独立复算进程已启动，Astra逐模型审查排队 | 不重复已完成资格；之后准备各自缺失TEST端点 | 保留各自人口、模型和RC1资格范围 |
| P1 | factor失败的有界诊断进程已启动 | 只有明确具体修复并完成必要检查后再考虑重试 | 不接受现有kernel根因或提速声明 |
| P1 | H2 DEV实际接续仍待完成，旧实现与审查均结束 | 卡2/3继续现役训练；各自完训后才能DEV | 单seed独立评分，最终双seed比较才等待双方 |
| 后续 | microbatch/shared-prefix/DDP等只针对已定位瓶颈 | 隔离效率对照，不修改现役H2 | 数值正确性、wall、每卡吞吐与card-hours一并比较 |

现有依赖规则：CPU准备好 → ready → 实时claim → NPU执行 → 终态release → 下一ready。CPU计分/分析/文档另行异步。H2数值诊断不阻塞无关Instruct公共TEST；准备和资格按模型独立，不以全矩阵完成作前置。

## 需要用户决策

当前没有用户决策阻塞。修复实际端点、消费既有资格结果、处理失败和完成H2接续均在已有授权内。默认不抢占其他项目四卡、不改现役H2，也不扩大当前小于10B主线。若后续有具体证据支持中断H2、改变训练设计或协调跨项目资源，再提供明确收益、代价和选项。

## 已完成工作与实验结论


| 工作 | 可复核的完成状态 | 当前解释与边界 |
| --- | --- | --- |
| 四规格基础训练 | 0.8B/2B/4B/9B × seed2/3，共8次3116步训练完成 | 不为填卡重复已完成训练 |
| 十二成员同TEST | 每规格Base、seed2、seed3，共12成员；8个模型规格×任务自身Base比较单元已限定接受 | [完整同TEST结果](RC1-Full-Family-Same-TEST)，固定两seed描述性结果，不能概括成普适收益 |
| 参考工作对齐 | 4B/9B本地Kev参考映射已接受 | [参考对齐](RC1-Family-Reference-Alignment)：8个seed/任务对照中准确率2高1平5低，NLL/Brier/ECE均较差；接口与温度不等价 |
| Kev公共TEST基座矩阵 | 四规格Base × documents/devtools，8/8格已接受相应描述性范围；新六格本轮发布 | [矩阵、负面结果和口径](Kev-Documents-Devtools-Public-TEST)；Instruct八格另计，未完成；这不是全局所有模型×数据集已完成 |
| H1半学习率 | 两seed训练、DEV推理、CPU评分和独立审查完成 | [H1结果](RC1-Half-LR-DEV)：五项合取收益未通过，作为负DEV结果保留 |
| 共享前缀评测效率 | 固定9B seed2 DEV192三组对照已完成并限定接受 | [效率实验](RC1-Shared-Prefix-DEV)：速度比2.296–2.356×；仅该DEV工作负载，不代表已全面部署到所有评测 |
| H2重复性定位 | producer与自动CPU均exit0、卡5释放；独立审查接受工程负结果 | [H2诊断](RC1-Candidate-Loss-DEV)：914/2977比较行超固定门限，首次保存差异在第二问题梯度；根因未证实，不接受scalar优化/提速结论 |
| 协作接入文档 | 镜像身份、配置validate、既有CPU smoke及命令语法验证完成 | [入门](Experiment-Onboarding)与[启动报告](https://github.com/chaosxingxc-orion/nga/blob/main/docs/EXPERIMENT-STARTUP-REPORT.md)已发布；RC1仍released=false，已有路径可协作，任意新任务未完全自助 |
| 27B分支 | 另有四卡首次更新的限定证据 | [27B首次更新](Qwen38-27B-First-Update)；当前无27B NGA运行，不扩大当前小于10B主线范围 |

十二成员报告中，相对各自Base的固定两seed平均准确率差（百分点）：

| 模型 | decision-v7 TEST | transfer-v4 TEST |
| --- | ---: | ---: |
| 0.8B | +28.583333 | +4.801829 |
| 2B | +21.375000 | +10.518293 |
| 4B | +10.541667 | +4.573171 |
| 9B | +7.708333 | +6.097561 |

保留校准退化等负面发现；这些数值来自已发布的固定训练方案，不是当前尚未完成H2的收益，也不是超过所有参考模型的证据。

新接受的Base公共TEST矩阵：

| 公共TEST / 指标 | 0.8B | 2B | 4B | 9B |
| --- | ---: | ---: | ---: | ---: |
| documents正确数/936 | 606 | 694 | 751 | 775 |
| documents准确率 | 64.743590% | 74.145299% | 80.235043% | 82.799145% |
| devtools正确数/1073 | 467 | 539 | 555 | 606 |
| devtools准确率 | 43.522833% | 50.232992% | 51.724138% | 56.477167% |
| devtools两侧均正确/454对 | 1 | 112 | 51 | 68 |

更大的模型没有带来所有指标一致改善：4B/9B的devtools两侧均正确低于2B，code-review和flaky-test预测全部false；所有四规格的devtools Brier及exact NLL均差于uniform。完整1073、release1071子集、原生Kev不同温度/端点分别报告，所有17项限制和原0.8B限制见链接。


## 证据与协作入口

[最新队列](Experiment-Queue-and-Dependencies) · [当前结论](Current-Conclusions) · [参考基线](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [同事接入](Experiment-Onboarding)。

本次实际终态快照保存在维护者本地evidence/current-execution/OBSERVATION-20261108.json；原始Ceph终态/释放仍为执行依据。关键最终交付：instruct08-rc1-actual-numeric-review-20261107（0.8B限定数值接受）；instruct-family-numeric-backlog-activate-20261107（三规格实际资格完成）；instruct08-test-pair-review-20261107（端点未实现）；h2-factor-functional-activate-20261107（启动快照被真实exit1终态覆盖）。未发布新的Instruct公共TEST科学指标。总目标仍未完成。
