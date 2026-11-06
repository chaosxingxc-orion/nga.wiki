# 当前任务状态与下一阶段计划

更新依据：2026-11-06 **17:24 UTC** 资源负责人实际TEST容器核验；4B／9B DEV最近脚本观察为 **16:59 UTC**。当前仍处于三阶段中的第一阶段：工程基座和公共任务评测；后续是System1业务任务与数据评测，再基于稳定系统轨迹研究学习方法。业务范围和顺序未改变。[三阶段执行契约](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/02-three-stage-execution-contract.md)。

八路Qwen3.5训练均完成3116步、exit 0；小模型四路DEV和四个同运行时K0的DEV推理及CPU评分完成。冻结的12角色同TEST已实际启动4路，但结果包、参考对齐和科学复核尚未完成，不能宣称本轮TEST收益或完整release。无须等待新的用户决策。

## 任务状态与设备

训练卡号是历史分配；TEST卡号是17:24的实际核验，不能当成之后的实时占用。4B／9B自身DEV在16:59的摘要中仍运行，后续状态须以新终态凭据为准。

| 模型／seed | 历史训练卡／结果 | 自身DEV | 同TEST状态（17:24 UTC） |
| --- | --- | --- | --- |
| 0.8B／2 | 0，3116步exit 0 | 完成 | 已接受、CPU准备完成，等待资源 |
| 0.8B／3 | 1，3116步exit 0 | 完成 | 卡1运行 |
| 2B／2 | 2，3116步exit 0 | 完成 | 卡2运行 |
| 2B／3 | 3，3116步exit 0 | 完成 | 卡3运行 |
| 4B／2、3 | 4、5，各3116步exit 0 | 16:59在卡4、5运行 | 等待自身DEV及准入 |
| 9B／2、3 | 6、7，各3116步exit 0 | 16:59在卡6、7运行 | 等待自身DEV及准入 |
| 0.8B Base | 不训练 | matched K0完成 | 卡0运行 |
| 2B、4B、9B Base | 不训练 | 三个matched K0均完成 | 已接受、CPU准备完成，等待资源 |

12角色身份已冻结。八角色自身DEV证据已接受且CPU准备完成，其中四路TEST实际运行、四路等待资源；四个大模型adapter仍等自身DEV。27B后继回调错误地要求原四卡整组空闲；资源负责人核验历史释放后修正了运行时回调映射，第四路已于17:24在卡3运行。设备有任务不等于持续满载。

## 已验收结果与边界

| 范围 | 当前结论 | 边界 |
| --- | --- | --- |
| 本轮0.8B／2B匹配DEV | 两seed平均decision／transfer：0.8B为82.52%／64.41%，相对自身Base +24.13／+3.89个百分点；2B为84.97%／72.03%，+20.89／+8.92个百分点 | 已独立验收的描述性DEV；0.8B迁移NLL、两seed ECE恶化，PAWS等子任务退化，NOTA控制薄弱；不是本轮TEST |
| 历史0.8B同TEST | decision 83.333333%、transfer 67.530488%；相对历史自身Base +28.500000／+4.725610个百分点 | 历史协议已验收；迁移ECE变差，与PT比较区间跨零，本地Kev参考仍领先 |
| 历史公共参考 | Qwen3.5四尺寸×28面板／协议112/112格已验收，Jev-bench 88格是子集；异构参考36/38格有结果 | 28面板不是28个独立数据集，也不是所有家族与任务的完整笛卡尔积；Open-Jev×JEVal两格数值阻塞，不同接口和分母单列 |
| Qwen3.8-27B | 五条DEV×三条件，共15条记录、723次候选前向；分析359项及独立142项检查通过，full 2/5、blank和question-only各0/5 | 单个保存logit的CPU归约PASS不是独立模型前向；四卡16:41释放；尚无27B训练或公共TEST |

详细结果见[当前实验结论](Current-Conclusions)、[小模型DEV结论](RC1-Small-DEV-Conclusions)和[27B结果](Qwen38-27B-Engineering-Forward)。27B是后训练的图文模型，本次是文本探针，与Qwen3.5 Base的差异不能单独归因于参数量。

## 固定设置与执行

服务器175使用8×Ascend 910B3、每卡64 GiB，固定`engineering-base-rc1`镜像`sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d`。0.8B／2B／4B／9B各seed 2、3，单卡LoRA r16、alpha32、dropout 0.05、学习率0.0001，decision-v7 TRAIN 15,576条；两步冒烟后续训至3116。按尺寸记录的历史训练reserved显存约6.7／10.4／20.2／31.5 GiB每卡，不是当前实时读数。

DEV使用FP32、rightpad、HF32关闭、padded token budget 16,384；clean decision 1,264、transfer 656、calibration 1,148，另含固定variants及drop／blank控制。四个K0为未训练的同尺寸Base，每个共享给两个seed。同TEST固定八个adapter和四个Base：decision TEST 1,200、transfer TEST 656、独立calibration 1,148，每成员含控制7,064问题条件。按固定两seed对同一问题求平均，90%配对bootstrap 10,000次；raw-first和R0、accuracy、Brier、NLL、ECE10及控制分列，不跨尺寸或数据集混合。详见[功能训练与冻结协议](Functional-Training)。

CPU先完成成员准备，只有可执行任务进入NPU ready queue；卡由持有容器实际释放后，可供就绪后继使用，CPU评分、重建和分析异步进行。固定rc1配置和已接受凭据按身份复用，输入变化时才重新核验；事件和终态由脚本监控，600秒兜底。资源回调修复不改变科学协议。效率和时间预期以Sol的live efficiency分析及实际凭据为准，目前没有可靠的整轮完成时间。

## 下一步

1. 按已修正的资源回调接续，逐成员接收4B／9B自身DEV证据，让已准入成员按实际资源接续。
2. 完成全部12角色TEST及实际结果包，CPU重建自身Base比较并按人口count、hash、order对齐参考；保留负面结果。
3. 由Astra独立复核实际结果与绑定证据后发布。程序和生成fixture通过不等于实际科学结果完成。
4. 并行准备27B LoRA可训练分片的CPU工作；实际反向、更新、保存和恢复仍需验证。

第一阶段结束后，再讨论值得继续学习的模型／任务、业务数据与评测缺口，以及27B收益是否值得更多资源。当前不扩展业务部署，也不依据未完成的TEST改变冻结配置。
