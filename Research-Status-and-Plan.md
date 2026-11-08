# 当前研究状态、实验设置与下一阶段计划

更新时间：2026-11-08 06:13 UTC（北京时间14:13）。H2进度来自05:42脚本摘要；公共TEST终态由05:26脚本确认；运行容器及设备映射于05:30附近核对。本文原位维护当前状态，已接受的历史指标保持原口径。

## 当前判断

项目仍在第一阶段：锁定已有Jev类任务、开源基座、评测方法和可复用工程基线。四规格基础训练、同TEST收益比较及多组公共TEST已经形成有效结果，但全局模型×任务笛卡尔积没有完成，尚不能宣布第一阶段整体结束。

当前NGA仅H2卡2/3运行。4B documents和2B devtools推理及generic CPU完成、卡4/5释放；9B documents和4B devtools已绑定、最终运行审查中。2B documents已获独立限定接受：694/936、both-correct221/395；[完整结果](Instruct-2B-Documents-Public-TEST-Conclusions)。0.8B Instruct的documents和devtools两项公共TEST推理、CPU评分均exit0，并已释放卡4/5；两格结果已获独立限定接受：documents506/936、devtools461/1073；[完整结果与限制](Instruct-08B-Public-TEST-Conclusions)。上一报告“4/5仍运行、NGA四卡均有任务”的状态已经过期。

最直接的效率缺口是后继任务尚未准备好：2B documents已执行完成；剩余五格源包均独立接受，2B devtools卡5、4B documents卡4已实际运行。已有四规格数值资格可以复用，但模型专属资产、tokenizer/人口契约、推理和评分入口的配置接入尚需完成。任务数量不等于可执行任务数量；当前不能宣称NPU持续满载。

## 1. 已完成的工作与可用结论

| 工作范围 | 已完成 | 结论边界／缺口 |
| --- | --- | --- |
| 0.8B/2B/4B/9B基础训练 | 每规格两个seed，共8次3116步训练完成 | 与当前H2新损失实验分开计数 |
| 十二成员同TEST | 四规格×Base/seed2/seed3，结果与参考对齐已独立限定接受 | 相对自身Base的准确率改善成立于冻结方案；不是所有指标或参考对比均改善 |
| Kev documents/devtools Base矩阵 | 四规格×两任务，8/8格已接受 | 原生参考与本地端点、温度、人口差异分别统计 |
| Instruct公共TEST | 四规格数值资格4/4接受；0.8B两格推理和评分完成 | 两格限定结果已接受；2B运行审查PASS、启动进程处理中，其余五格CPU包已交付、审查中；资格不是TEST成绩 |
| H1半学习率 | 两seed训练、DEV、评分及审查完成 | 五项合取收益未通过，保留负结果 |
| H2候选竞争损失 | 两seed正式训练约40%，DEV等待服务已启用 | 尚无完整DEV或TEST收益 |
| 评测效率 | CPU并行评分、9B共享前缀DEV已有限定实测 | 尚不能宣称所有生产端点均获得相同加速 |
| 27B | 四卡首次更新及五条DEV的有限工程验证已接受，技术方案保留 | 没有正式公共TEST或训练收益；当前不在NPU运行 |
| 工程与协作 | 固定RC1镜像及既有路径实际运行，接入文档已发布 | release状态仍为false；新模型任务未完全做到只改配置即可自助运行 |

已接受的同TEST结果，相对各自Base的两seed平均准确率变化（百分点）：

| 模型 | decision-v7 TEST | transfer-v4 TEST |
| --- | ---: | ---: |
| 0.8B | +28.583333 | +4.801829 |
| 2B | +21.375000 | +10.518293 |
| 4B | +10.541667 | +4.573171 |
| 9B | +7.708333 | +6.097561 |

这是既有固定训练方案的收益，不是正在运行的H2收益。校准退化、部分子任务退步继续保留。4B/9B对本地Kev参考的8个seed/任务对照中，准确率2高1平5低，NLL/Brier/ECE均较差；接口和温度不等价，不能宣称超过参考工作。[同TEST详情](RC1-Full-Family-Same-TEST) · [参考对齐](RC1-Family-Reference-Alignment)。

已接受的Base公共TEST矩阵：

| 任务／指标 | 0.8B | 2B | 4B | 9B |
| --- | ---: | ---: | ---: | ---: |
| documents正确数／936 | 606 | 694 | 751 | 775 |
| devtools正确数／1073 | 467 | 539 | 555 | 606 |
| devtools两侧均正确／454对 | 1 | 112 | 51 | 68 |

更大模型并非所有指标更好。devtools配对与校准负结果必须同时报告；总准确率不能充当一致性。[完整协议和限制](Kev-Documents-Devtools-Public-TEST)。

覆盖不限于这两个任务，已包括BEV多个协议、Typed Decisions，以及PAWS、BoolQ、MNLI、ARC、STS-B、ordinal和大候选面板等。历史异构参考清单为36/38有结果，另两格数值准入失败；近期112格、20格等是不同集合，不能相加或冒充一个统一NxM完成率。[参考清单](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [数据覆盖](Dataset-Coverage)。

## 2. 175上的资源与正在运行的实验设置

服务器：175，SSH别名`npu`，地址`100.100.135.175`。

| 物理卡 | 实际任务 | 最新可核对状态 |
| --- | --- | --- |
| 0/1/6/7 | 另一项目saea-omni四卡容器 | 有实际设备映射；不属于NGA可用卡 |
| 2 | nga-h2-4b-k2-s2 | 1257/3116，40.34%；errors=0，未见终态 |
| 3 | nga-h2-4b-k2-s3 | 1284/3116，41.21%；errors=0，未见终态 |
| 4 | 4B documents完成；9B documents待接续 | 4B host/runner/generic CPU exit0并释放；9B实际绑定完成、运行审查中 |
| 5 | 2B devtools完成；4B devtools待接续 | 2B host/runner/generic CPU exit0并释放；4B实际绑定完成、运行审查中 |

设备分配不等于芯片计算利用率；当前没有足够测量支持“满载”声明。以实际Docker映射与实时租约共同确认资源，不使用旧账本的free字段直接发起抢占。

| H2配置 | 实际设置 |
| --- | --- |
| 基座／目标 | Qwen3.5-4B-Base；H2 K2候选竞争损失 |
| 数据 | decision-v7 TRAIN，15,576题 |
| 并行 | seed2、seed3各1卡；两个独立实验，不是双卡数据并行 |
| 更新数 | 每seed 3116个optimizer updates |
| batch／长度 | global batch10；micro_tokens12000；max_length4096 |
| LoRA | rank16、alpha32、dropout0.05 |
| 精度 | bf16基座、fp32 LoRA |
| 优化器 | AdamW，配置LR1e-4、weight_decay0.01、clip1.0 |
| 调度 | OneCycleLR，total_steps3116、pct_start0.1；实际LR随步数变化 |
| reserved显存 | seed2约31.26 GiB/卡；seed3约31.30 GiB/卡 |
| 最新区间吞吐 | seed2 852.94、seed3 1098.03 tokens/s/chip，各1卡；单心跳波动很大，不用于整轮ETA |
| 容器设备 | 物理2/3分别映射为各容器逻辑0 |

固定镜像：`sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d`。

运行根目录：`/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h2-reviewed-training-fixes-3065900`；配置`host-s2.json`、`host-s3.json`；输出`q4b-s2`、`q4b-s3`。模型位于`/mnt/cephfs/xingchao/models/jev/Qwen__Qwen3.5-4B-Base`；训练数据位于`/mnt/cephfs/xingchao/experiments/jev/KEV/decision-v7/train.jsonl`。

刚完成的两格Instruct TEST：documents为936输入/395对，devtools为1073输入/454对；均使用0.8B Instruct、FP32、HF32关闭、batch1、max8192、不截断、冻结chat与输入顺序。host/runner/CPU三层终态均exit0，runner身份匹配，卡已释放；两格科学结果现已完成独立审查，限定描述性接受；不支持Instruct整体优于Base或训练收益结论。

## 3. 效率瓶颈与工程基座现状

第一瓶颈是任务供给。上一批六格准备任务结束时prepared=0，只识别了硬编码，未完成可执行交付。2B documents源与CPU接入已独立接受；05:39 UTC实际binder和endpoint/host/runtime CLI均通过，生成最终PLAN及generic/Kev/watcher三类评分配置，状态BOUND_REVIEW_REQUIRED。最终运行审查PASS，随后实际推理与通用CPU评分完成、卡4释放；Sol分析中，Kev专用评分亦exit0；监控等待状态兼容性修复已通过独立审查并部署，主仓提交ae79acd。其余五格CPU配置包已全部独立接受，无需源码修复；2B devtools实际绑定与4B documents接续准备已启动。其余五格应复用这次配置接入，避免每格再写一套运行路径。

第二瓶颈是实际启动链覆盖不足。此前CPU检查未发现固定镜像默认入口会把推理命令交给训练adapter，造成一次documents失败。该具体入口已修复，真实镜像探针和本次两格完整执行验证通过；不需要为此新增镜像版本或继续扩大通用加固。

第三是性能优化尚未全面落到生产任务。CPU评分并行的固定46320条基准从1441.01秒到248.71秒，观察比5.79倍；9B DEV192共享前缀观察比2.296–2.356倍。这些证据支持定点复用，但不能外推到所有模型、长度和协议。优化应在独立DEV上比较同负载wall time、每卡吞吐、card-hours和数值差异，再决定推广；不能用当前TEST挑参数。

H2重复性/factor诊断已经实际完成并独立接受负工程结论：冻结loss/gradient/moment/parameter距离分别为0、0.02146762883831491、0.026232716989883827、1.9995000048885379，后三者超门限。目标cotangent边界存在差异，根因未证实；不能采用这项优化或宣称已经找到内核原因。最小区分实验提案已获独立批准进入工程准备，需纳入C1–C5的因果解释、因素变化、重放边界与记录归属修正；首版实现不完整；后续采集器接入和checkpoint CPU测试已交付，D1分层checkpoint事件顺序缺陷修复已独立接受（15项CPU测试）；固定16次重放消费者审查及v2事件契约适配待闭合，无NPU启动授权，不阻塞公共TEST队列。[诊断证据](RC1-H2-Public-Factor-Conclusions)。

RC1已有路径可以支持协作者参与，但“固定镜像可用”和“整个工程基座已正式release、任意任务只改配置即运行”是不同状态。当前不新建版本，继续补齐实际阻碍运行的配置接入；协作者可以承担已支持任务的配置、评分分析和数据/协议整理。[启动报告](https://github.com/chaosxingxc-orion/nga/blob/main/docs/EXPERIMENT-STARTUP-REPORT.md) · [参与入口](Experiment-Onboarding)。

## 4. 下一阶段任务图与优先级

| 优先级 | CPU工作 | NPU工作 | 完成标准 |
| --- | --- | --- | --- |
| P0 | 完成2B documents实际配置集成、定点审查、资源绑定；随后展开另外五格 | 在4/5持续接续准备好的公共TEST | 每格有可执行配置、实际推理终态和释放；不把计划数当ready数 |
| P0并行 | 0.8B documents/devtools各自复算、坏例分析、独立审查并更新wiki | 无需等待此项，其他格可继续推理 | 可复核的指标、分母、协议、限制与审查结果 |
| P1 | 维持H2完成事件到DEV的接续，按实际任务完成资源授权与绑定 | 卡2/3继续现有训练；各seed完训后独立DEV | 真实检查点、DEV终态、CPU评分和独立结果审查 |
| P1并行 | 统一列明模型×任务×协议矩阵，分开已接受、执行完成、ready、blocked | 优先补未完成且已准备好的格 | 明确全局分母，不重复跑已完成格填卡 |
| P2 | 评估cotangent最小区分提案及已验证性能方案的适用范围 | 仅执行有明确区分价值的DEV诊断／性能对照 | 解释具体差异或形成同负载效率证据，不增加无关工程层 |
| 后续 | 工程与评测基线锁定后，明确System1业务缺口、新数据和指标 | 再开展针对业务缺口的基础模型评测与学习 | 先形成可测量业务任务，再进入依赖稳定轨迹的系统级训练 |

两条主链保持异步：

- NPU链：CPU准备完成 → live资源检查与领取 → 推理/训练 → 保存原始输出及终态 → 释放 → 下一任务。
- CPU链：消费已保存输出 → 脚本并行评分 → 数值/坏例分析 → 独立审查 → 原位发布。它不成为无关NPU任务的前置依赖。

H2 DEV后台等待已实际arm，两个lane目前等待真实训练终态，未提前占卡。真实SPEC、逐任务接受凭据和live资源绑定仍需在触发时完成；不能把“后台已启动”写成“DEV已运行”。监控继续由脚本读日志、心跳与终态，事件触发加600秒fallback；主会话读取有界摘要，不高频读取原始日志。

## 5. 预计还需要多久

| 交付 | 当前可给出的预期 |
| --- | --- |
| 0.8B两格TEST执行与评分 | 已完成；独立复算和科学审查均接受，结论已发布 |
| H2 seed2训练 | 以较长已观察窗口约39.55 updates/h外推，剩余约47.5小时 |
| H2 seed3训练 | 以较长已观察窗口约43.33 updates/h外推，剩余约42.7小时 |
| H2完整结论 | 训练外另需DEV、CPU评分及独立审查；不可把训练ETA当结果发布ETA |
| 剩余六格Instruct TEST | 目前受配置交付阻塞，不能给可信总ETA；首个2B有效运行后按实际工作量、wall time与两卡调度更新 |
| 第一阶段整体结束 | 全局矩阵缺口与工程配置接入尚未闭合，当前不承诺日期 |

H2粗略对应北京时间11月10日早晨至中午完训；输入长度、共享资源与实际吞吐可能改变估计。最新单心跳吞吐明显波动，所以不用瞬时tokens/s作精确承诺。

## 6. 需要用户决策的内容

当前没有必须由用户决策才能继续的阻塞。继续复用固定RC1、补齐既定参考矩阵、保持CPU/NPU异步、运行现有H2及独立审查，都在已有授权范围内。

后续有三类值得一起判断的科学节点，均不阻塞现在的任务：H2的DEV是否支持继续探索该损失；业务缺口盘点后哪些System1能力优先构建新数据集；27B在具备正式数据、可运行配置和合适2/4卡资源时如何安排与小模型的对照。现在不要求重新决定预算、重开多卡LoRA扩展或提前确定系统级强化学习方案。

过程证据保留本地/Ceph，远程只维护结论、当前状态及协作入口；旧进度以Git历史查询，不作为当前事实。
