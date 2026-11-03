# 2B 原生 DEV72 模型参考

2026-11-03当前结论：2B原DEV72参考/重复/适配三路径已实际完成并独立接受。216次真实forward、216份新commit；72×2共144组完整248320维FP32 logits、int64输入/mask及typed读出精确一致，原稀疏源序号与顺序完整。

目的：为2B模型建立原DEV72的reference/repeat/adapter操作数，使后继分片验证能使用该模型自身参考。完整TEST与长合成DEV均不能替代这一固定72问人口；不重复已完成任务。

| 项目 | 冻结定义 |
| --- | --- |
| 模型 | 本地Qwen3.5-2B-Base，无LoRA |
| 数据 | 原TRAIN-derived DEV72；三类型各24问、原prompt/候选/源序号和顺序，最大稀疏源序号159 |
| token身份 | 2B四项tokenizer指纹与原定义相同；输入token数组保持一致 |
| 数值协议 | 原生全标签FP32、HF32 off、batch1、max4096、零容差 |
| 一次NPU工作 | reference、reference_repeat、adapter各72项，共216个forward；新计算及逐项恢复分别记录 |
| 资源 | chip6；实际2B完整面板release为资源前驱，锁内核验设备/所有权/适用队列 |
| CPU依赖 | 原始操作数持久化并释放后异步消费；不等待2B TEST的CPU质量接受才补位 |
| 验收 | 全248320维logits及input/mask精确等价、完整人口与顺序、实际容器/终态/释放/恢复来源可核验 |

对应测量完整性的工程问题（survey defect11/12），不声称解决科学缺陷。无约束目标是新模型参考和适配路径语义全等且降低后续实验准备成本；直接拷贝旧结果是退化解，故须核验真实forward、新操作数及运行身份。异常不得通过改阈值或改人口消除。

PLAN SHA256 5be8feb4ac726d42967168c69a970bec3d85dd33e75ec82d8daab73cf242dba1。后继为独立数值接受→2B分片DEV72→同负载性能探索；不存在候选TEST或训练收益授权。

4B/9B同方向仅为候补：tokenizer指纹不同，须先按同72个prompt/候选身份明确登记各自tokenization，不能借用2B/0.8B原token。9B资源前驱接口亦待绑定。

审查更正（2026-11-03）：v1资源前驱检查缺少容器StartedAt/FinishedAt与release的精确绑定。v2补齐并通过独立反例；v1保留且从未启动。精确执行收据SHA256 ed9213e5917dfbd0e4703f0dabe6d60fe1ff7c881ca03214b54b0607d4268e02。

实际容器8bdfae0c64951673f209e70958a9aa1a0cf4ab0e2da41f518318c511ad13e1ef的镜像、命令、chip6与保留策略已核验。首次派发遗漏宿主PYTHONPATH，在claim前失败；完整环境preflight通过后首次真实运行。失败与更正保留，原科学协议未变。

3264项独立检查通过。11:32:18启动、11:34:06退出0、11:34:09释放；CPU pre-spawn INTENT晚于release，继承冻结代码fsync后Popen的因果顺序，不伪称另有CPU进程实际开始时间。HOST-PLAN身份与operand contract身份分别绑定；后继分片必须同时核验。该结果不代表TEST质量、跨卡等价、加速或科学门禁。收据SHA256 0c1c2b35885d9433e50b76dbeb1caa28eb9ceb923bcc2205a7a2e2d0537387f8。
