# 当前研究状态与下一阶段计划

更新：2026-11-08；公共TEST运行核对05:16 UTC，H2读数05:12 UTC；DEV实际CPU arm核对05:20 UTC（北京时间13:20）。当前状态原位替换，既有已接受科学指标不变。

## 当前判断

修复后的0.8B Instruct documents与devtools已经通过独立审查并实际启动。05:16 UTC重新核对，两容器分别在物理4/5运行，runner心跳更新，终态与释放尚未出现。H2正式训练继续在2/3运行，NGA当前四张可用卡均已接上任务；这是占用及存活证据，不是硬件利用率或TEST成功声明。

factor重试的Sol复算与Astra结果审查已完成，接受有限描述性和负工程结论。冻结loss/gradient/moment/parameter距离为0/0.02146762883831491/0.026232716989883827/1.9995000048885379，数值门限仍未通过。下一问题是目标反向cotangent差异从何处进入，不采用优化、不宣称内核根因。详见[接受的诊断结论](RC1-H2-Public-Factor-Conclusions)。

旧documents尝试因默认镜像入口错误exit2并释放，失败证据保留；新入口保留CANN初始化并明确执行推理CLI，真实无设备镜像探针及逐格独立审查通过后才启动。已有分数不变，本轮尚无新增公共TEST成绩。

## 175资源与当前设置

| 物理卡 | 任务 | 当前事实 |
| --- | --- | --- |
| 0/1/6/7 | 另一项目saea-omni四卡任务 | 仍运行，不计入NGA满载、不抢占 |
| 2 | nga-h2-4b-k2-s2 | 1235/3116，39.63%，errors=0，无终态 |
| 3 | nga-h2-4b-k2-s3 | 1260/3116，40.44%，errors=0，无终态 |
| 4 | 修复后documents0.8B TEST | 运行中，936输入/395对，runner心跳更新，未见终态 |
| 5 | 修复后devtools0.8B TEST | 运行中，1073输入/454对，runner心跳更新，未见终态 |

服务器175（ssh npu，100.100.135.175）。卡4/5分配仍以实时lease和实际Docker冲突检查为准；旧账本对另一项目卡号的free字段不可靠。快照新增的c-question-mean5-3to2-admit-v1容器没有设备映射，随后已退出，不是NGA NPU实验。占卡情况不代表芯片计算利用率。

| 配置项 | H2实际设置 |
| --- | --- |
| 模型／方法 | Qwen3.5-4B-Base；H2 K2候选竞争损失 |
| 数据 | decision-v7 TRAIN，15,576题 |
| 并行形式 | seed2和seed3各单卡，两个独立实验；不是双卡数据并行 |
| 训练长度 | 每seed 3116个optimizer updates |
| 批与长度 | global batch10；micro_tokens12000；max_length4096 |
| LoRA | rank16，alpha32，dropout0.05 |
| 精度 | bf16基座，fp32 LoRA |
| 优化器 | AdamW，配置LR1e-4，weight_decay0.01，clip1.0 |
| 调度器 | OneCycleLR，total_steps3116，pct_start0.1；LR并非每步恒定 |
| 显存reserved | seed2约31.26 GiB；seed3约31.30 GiB；均为单卡 |
| 当前心跳吞吐 | seed2约1113.60、seed3约933.27 tokens/s/chip；每路1卡，只代表该心跳区间 |
| 设备映射 | 分别映射物理2/3，容器内均为逻辑ASCEND_RT_VISIBLE_DEVICES=0 |

固定镜像：`sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d`。

175运行目录：`/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-reviewed-training-fixes-3065900`；启动配置`host-s2.json`、`host-s3.json`，输出`q4b-s2`、`q4b-s3`。模型`/mnt/cephfs/xingchao/models/jev/Qwen__Qwen3.5-4B-Base`；训练数据`/mnt/cephfs/xingchao/experiments/jev/KEV/decision-v7/train.jsonl`。固定镜像配合已接受的挂载代码与配置运行，不能只凭镜像存在就宣称所有新任务已支持。

## 本轮实际交付与剩余缺口

| 分支 | 本轮实际交付 | 尚未完成 |
| --- | --- | --- |
| factor导入修复 | 只增可信同目录导入路径；旧/新真实RC1无设备探针对照分别exit1/0；Astra定点接受；新目录两次单步NPU诊断+自动CPU完成 | Sol复算和Astra限定接受负工程发现；仍为INCONCLUSIVE_BASELINE_CEILING_BREACH，无根因或训练等价声明 |
| documents0.8B | 旧失败后入口已修复，真实镜像探针及新独立审查通过，实际卡4运行 | 等待真实推理终态、释放、自动CPU与独立数值审查 |
| devtools0.8B | 入口独立修复接受，实际卡5运行，1073输入/454对 | 独立终态与评分；不等待documents |
| H2 DEV后台启动 | 独立审查接受，39文件部署校验、prepare和实际arm完成；后台进程/心跳核对 | CPU等待真实两路训练终态；尚未生成真实DEV SPEC、未领卡，逐任务资源接受仍须完成 |
| H2 DEV采集 | 发现并候选修复JSON列表与内存元组比较不一致；部分fixture首次/重复采集通过 | 后续合成链已由控制器调用物化、经fake Docker触发wrapper，首次/重复采集完成；仍非真实NPU/生产证据，服务接入与arm已独立接受限定功能范围 |
| Instruct四规格数值资格 | 四者均已独立限定接受，继续复用 | 不重复资格推理；不是chat质量、TEST成绩或训练收益 |

factor重试目录：`/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-factor-import-repair-20261108`。实际producer `e7dc696a400b509de4783f45a85b567d28743a569eb69a9137e09972e130d8bb`在04:53 UTC exit0；CPU容器`3c3a79a6a6ccea67d6d2f408acdf234f631b82e882df99e2bde5c801a3a48ea3` exit0，CPU耗时约11.16秒。固定RC1、物理5/逻辑0，两独立进程各1更新，12展开问题/18chunk，冻结损失/梯度/优化器/门限和公共接口采集范围不变。没有改动正式H2。

documents失败目录：`/mnt/cephfs/xingchao/experiments/jev/r3_runs/instruct08_documents_working_20261108`；保留容器`b5855e33aecd8b866cdc3507f4f886ebfea7297fa2d4cbe8b2d1f4f96a5666e2`。默认`/opt/nga/entrypoint.sh`在CANN准备后调用训练adapter，旧Docker Cmd却以`python3 -B -P`开始，导致参数拒绝。本轮新包已显式绑定正确推理入口并保留CANN环境，通过真实image ENTRYPOINT+Cmd探针与实际启动；旧失败目录保持不变。

## 下一阶段任务图

| 优先级 | CPU实际工作／状态 | NPU下一任务 | 完成依据 |
| --- | --- | --- | --- |
| P0 | documents/devtools入口修复及逐格审查完成，两路实际运行 | 4/5分别执行冻结documents/devtools TEST | 实际开始处理冻结TEST并产生有效终态；不以CPU预检代替 |
| P0 | 六格批量准备未交付可运行格；2B documents单格数值/资产/协议集成已启动，后接定点审查 | 缺失TEST按ready队列持续接续 | NPU释放后即接下一格，CPU评分不成为跨格前置 |
| CPU并行 | factor独立复算和Astra审查完成；下一诊断提案CPU分析中 | 不重复此次已成功执行的诊断 | 根据已保存因素确定下一可证伪问题，保持旧门限 |
| P1 | DEV合成链/服务交付与arm独立审查接受；实际CPU等待已启用 | 各H2 seed完训并发布检查点/释放后独立DEV | 完训前接续可用，两个seed不互相等待 |
| 后续 | 基于阶段wall、每卡吞吐与card-hours选择batch/shared-prefix/必要数据并行对照 | 隔离DEV，不中途改现役H2 | 数值及科学解释保持原范围，再决定推广 |

监控仍由脚本读取日志、心跳和终态；主会话读有界摘要及分析交付。依赖等待使用完成事件+600秒fallback，原始日志不交给主会话逐条轮询。两格实际运行各有终态→Sol→Astra后继，六格批量准备结束但未完成；已启动2B documents单格实际集成；当前无新增公共TEST科学分数，原已接受基线保持不变。

## 效率判断与时间

本轮从长实现任务改为小范围功能交付，实际跑通了factor修复→NPU→释放→CPU，并交付documents/devtools启动包。但documents真实执行证明，先前CPU集成检查仍漏掉镜像默认入口。该具体问题现已修复并通过真实启动；未增加镜像版本、框架或无关加固。

当前瓶颈仍是可运行任务供给及真实入口适配。共享前缀9B DEV192已有2.296–2.356倍限定提速证据，尚未推广到全部端点；不能把单卡慢或多卡快作为未经测量的结论。阶段耗时与NPU队列连续性需要分别衡量。

按00:22至04:52 UTC进度，H2 seed2/3从1046/1054增至1224/1249，每卡约39.55/43.33更新每小时，线性外推剩余约47.8/43.1小时，仍约北京时间11月10日中午/早晨完训。估计不含DEV/评分/审查，输入长度和资源竞争会改变速度。TEST整体工期须以首格成功后的实际进度/吞吐计算；目前心跳只证明运行存活，不编造完成百分比。

## 用户决策与业务顺序

没有必须由用户决策才能继续的阻塞。已授权的入口修复、任务接续与独立审查继续执行。待实际H2结果形成后讨论是否延续该损失方向；固定工程基线完成后，再明确System1业务缺口对应的新数据集/评测；稳定轨迹和系统采集具备后进入系统级学习方法阶段。27B保留既有技术分支，不改变当前小于10B主线。

## 已完成工作与实验结论



| 工作 | 可复核的完成状态 | 当前解释与边界 |
| --- | --- | --- |
| 四规格基础训练 | 0.8B/2B/4B/9B × seed2/3，共8次3116步训练完成 | 不为填卡重复已完成训练 |
| 十二成员同TEST | 每规格Base、seed2、seed3，共12成员；8个模型规格×任务自身Base比较单元已限定接受 | [完整同TEST结果](RC1-Full-Family-Same-TEST)，固定两seed描述性结果，不能概括成普适收益 |
| 参考工作对齐 | 4B/9B本地Kev参考映射已接受 | [参考对齐](RC1-Family-Reference-Alignment)：8个seed/任务对照中准确率2高1平5低，NLL/Brier/ECE均较差；接口与温度不等价 |
| Kev公共TEST基座矩阵 | 四规格Base × documents/devtools，8/8格已接受相应描述性范围；新六格已发布 | [矩阵、负面结果和口径](Kev-Documents-Devtools-Public-TEST)；Instruct八格另计，未完成；这不是全局所有模型×数据集已完成 |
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

已接受的Base公共TEST矩阵：

| 公共TEST / 指标 | 0.8B | 2B | 4B | 9B |
| --- | ---: | ---: | ---: | ---: |
| documents正确数/936 | 606 | 694 | 751 | 775 |
| documents准确率 | 64.743590% | 74.145299% | 80.235043% | 82.799145% |
| devtools正确数/1073 | 467 | 539 | 555 | 606 |
| devtools准确率 | 43.522833% | 50.232992% | 51.724138% | 56.477167% |
| devtools两侧均正确/454对 | 1 | 112 | 51 | 68 |

更大的模型没有带来所有指标一致改善：4B/9B的devtools两侧均正确低于2B，code-review和flaky-test预测全部false；所有四规格的devtools Brier及exact NLL均差于uniform。完整1073、release1071子集、原生Kev不同温度/端点分别报告，所有17项限制和原0.8B限制见链接。



既有参考覆盖还包括BEV公共/原生/反事实/hard/skills、Typed Decisions、Open-Jev、JEVal、Nimble及STS-B、PAWS、BoolQ、MNLI、ARC、MMLU等任务，不能把最近补齐的documents/devtools误解为全部数据集。各原生口径、派生口径、子集及限制见[参考基线](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)。不同分母和统计方法不能合并成一个总准确率。

## 证据与协作入口

[当前结论](Current-Conclusions) · [任务队列](Experiment-Queue-and-Dependencies) · [同事接入](Experiment-Onboarding)。固定RC1已有路径可用，released=false；新的推理端点尚在具体适配，不能宣称所有实验已自助可用。

本地实际终态快照`evidence/current-execution/OBSERVATION-20261108-EXECUTION.json`；关键交付`execution/h2-factor-import-repair-20261108`、`science/h2-factor-import-repair-review-20261108`、`execution/instruct08-documents-reviewed-activate-20261108`、`execution/instruct08-devtools-working-endpoint-20261108`。过程材料保留本地/Ceph；远程维护当前结论与状态。总目标未完成。

六格配置准备交付更正：原进程终态为INCOMPLETE，prepared=0；发现0.8B数值和资产凭据硬编码后未完成实现。新的2B documents实现进程已启动，要求卡忙时完成CPU集成，最终live资源绑定另行执行；不把六格积压写成ready队列。

本轮实际TEST目录：`/mnt/cephfs/xingchao/experiments/jev/r3_runs/instruct08_documents_entrypoint_repair_20261108`（容器6d4c893e6d54…）；`/mnt/cephfs/xingchao/experiments/jev/r3_runs/instruct08_devtools_entrypoint_repair_20261108`（容器4c6b374a4310…）。两者均0.8B Instruct、FP32、HF32关闭、batch1、max8192、不截断、固定原始chat/输入顺序，使用固定RC1。CPU评分按冻结各任务公式执行，科学指标待独立审查。

DEV实际等待根目录：`/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-dev-detached-arm-complete-20261108`，controller PID2135034、supervisor PID2135033，身份含startticks已核对；600秒循环，两个lane真实PENDING，RELAUNCH/日志/心跳留存，无issued lease。这不是已开始DEV推理，也不等于未来逐SPEC接受已经完成。
