# 当前 K0 身份控制

2026-11-03 前瞻登记；当前更新：v7 NPU控制与v2 CPU续消费结果已独立接受；原CPU失败和心跳异常保留。整场资格及候选TEST仍未授予。保留历史准备版本及失败证据。

目的：确认当前两份K0读出确由指定Base/Instruct权重与固定评分器产生，补齐正式DEV成员资格所需身份控制。沿用原§14.6 item3及既有身份验证阈值。旧k0_fp32抽样及R0 bf16报告身份控制有历史适用范围，不能直接改名为当前验收。无约束退化是忽略权重而复制缓存；跨模型评分必须失败作为辨别对照。

| 项目 | 事前固定定义 |
| --- | --- |
| 样本 | 当前Base/Instruct × decision-v7、transfer-v4、三类T1，各64条，共640条；单一seed20261030 RNG，保留原模型/suite/key/抽样次序 |
| 当前打分验证 | 每条own与other checkpoint各一次，共1280次question-model评估；10个own全部通过，10个cross全部失败 |
| c32与恢复 | 原10个固定cell，包含adapter；fresh exact、rp_c32、resume5和16，固定样本重新编码并核原sample SHA1；fresh exact同时与历史exact比较 |
| 数值 | fp32、HF32关闭、token budget16384、32-question calls；上限1e-3 nats，两种tie规则的eligible argmax分歧为0；低gap另列 |
| 失败后果 | 一个own cell失败作废并重算该cell，多于一个失败完整重算K0；cross通过则验证无效；不得放宽阈值 |
| 来源 | 当前execution/raw候选顺序/RUN_IDENTITY/样本/权重/报告全部绑定；运行时重新核磁盘模型哈希 |
| 生命周期 | 单卡chip0已执行并释放；detached保留容器，Ceph心跳/终态、批次恢复、600秒事件等待；释放后CPU独立重建报告 |

T1使用原注册`records_needed(CONFIG_R3)`范围，typed/openjev/akhilaaa3分别9620/12392/1292条，并非完整源文件。源ID含test不授予项目TEST权限；KEV使用实际DEV clean。当前T1 bytes与旧manifest不同，固定当前已审查member bundle版本，按原选择函数核对原始读出key，不能通过改manifest掩盖差异。

v5计划SHA：`520cf85e3454e2db0636d0fa986a455e98fb87dfa9d3c3bc0989bc6465f670c9`，922个固定输入；样本SHA1：`33ebf20127deed13049a66a70b1588c33c54f3cc`。准备阶段10测试与真实镜像无设备预检通过，完整CPU报告入口重建两份selection报告通过，原指标及报告hash不变。这些是准备证据，不代替真实NPU控制或运行后重建。

完成判据：所有规定控制真实成功、当前报告重建与样本/执行绑定、原claim对应释放、CPU终态及独立scoped裁决。任何CPU COMPLETE不自动构成成员或整场资格接受。原报告、旧身份控制和v1–v4准备版本均保留，不作静默改写。不预报未测得的总时长；历史c32约20分钟，当前还增加fresh exact等工作。

## v7 执行准入（2026-11-03）

v5拒绝保留；v6真实CPU预检发现历史source闭包缺失，v7补齐并保持样本、数值门槛和c32矩阵不变。独立2130项检查、14测试通过，原7项及新增生命周期反例共22项逐个拒绝，真实host/无设备CPU预检通过。允许按冻结脚本在chip0启动当前身份控制，NPU释放后自动CPU重建；尚无本次控制结果或科学准入。

计划SHA `84c4880a8f93f8de1c5c9b576ff0b267e404fcf7a39f157420797c59da92e091`，工程审查凭据SHA `846a08c8a79178db7032623fd42376ca892985ad87d1be26aab01f90b427cb4d`。审查使用继承模型，不是Astra/Fable。

启动状态：实际保留容器 `eb0addf47c0bd9871a41c53bc98c6b1b136a45d20548e1052719304fc567c578` 已观察为 running，chip0、固定镜像、无自动删除，host supervisor PID1514462。Docker StartedAt为2026-11-03 06:06:41 UTC。NPU/host终态均为0，07:15:05已释放。CPU于07:15:30退出1，失败不是推理失败。真实错误日志在cpu/host-1/runtime.log；原监控漏注册该嵌套路径，现通过配置补齐。


## 当前结果与恢复边界

CPU消费者原将生产者的hf32三开关字典误当布尔值；修复要求恰好conv/hf32/matmul三键且值全部为false。14项回归与20条真实描述通过，原1047依赖及原NPU生命周期保持。持久化数据诊断重建得到10个c32、10个own通过、10个cross失败；尚不等于独立完整数学重建或两份严格selection报告接受。

CPU续消费将使用独立输出目录保留原失败。首版host存在父子启动锁竞态，已被独立反例拒绝；修复版采用继承锁FD，并晋升为配置驱动的可复用工具入口；18测试及750ms延迟父进程的独立反例通过。v2已实际启动，精确镜像/命令/挂载及无设备隔离已核验，host/runtime均EXIT0，两个完整selection报告canonical重建一致；独立数学、抽样、来源及生命周期验收已完成。仅重放CPU消费，不重跑成功NPU，不授成员、campaign或TEST资格。


## 独立结果结论（2026-11-03 08:17 UTC）

10个c32单元的40项比较全部通过，最大绝对差异0.00009709596633911133 nats，低于原0.001门槛；两种tie规则的eligible分歧均为0，低gap索引保留。20个own/cross单元独立算术重建得到10 own通过、10 cross失败；own最大差异0.00007606251165270805 nats。独立实现重建同一RNG序列及640条抽样记录。

原1047依赖及两个模型磁盘权重身份重核；Base668文件、Instruct717文件的完整严格selection报告均与既有hash一致；1458证据路径前后不变。实际NPU/CPU容器退出0，镜像/命令/挂载/设备映射与计划一致，NPU释放先于CPU启动。

独立接受凭据SHA256：`fd7a2ab8bab7e7860072e42f8f55e8c26407150b43a1e47a5dbfebd56fec252a`。范围仅当前K0身份和报告来源；不授成员、campaign、候选选择或TEST权限。续消费资格适配器还在独立审查，既有v8配置保持原状；真实Astra审查要求不变。
