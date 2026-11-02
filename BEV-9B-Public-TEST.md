# Qwen3.5-9B-Base：公共 TEST 基线

2026-11-02 启动前登记已完成，独立精确准入通过。16:55:24 UTC 已在 chip7 实际启动，尚无完整结果。

目的：补齐小于10B的Qwen3.5 Base模型在同一公开数据集上的直接驱动表现。对应既有defect4数值/有序解释与测量完整性。假设9B可生成完整有效读出，各指标可能提升或退步。公开标签记忆仍可能是退化最优，因此此面板只支持描述性基线，不单独证明输入使用、业务收益或不变性。

数据：avbiswas/bev-decision、numeric_temporal、发布test，全3329行/6518问；choice3002、noul2835、score681；24条重复请求保留。请求与CPU gold和既有4B逐字节一致，与0.8B/2B使用相同人口。指标沿用本地typed exact的完整分母准确率，score另报零基索引MAE及归一化误差；失败惩罚和分母均不变。

设置：Qwen3.5-9B-Base，chip7单卡、attempt1；float32/rightpad/HF32关闭、chunk8、token budget16384、最大长度4096，原候选顺序与first-max。完整tokenizer证明最大2213，无截断或候选碰撞。gold只供独立CPU消费者，不进入推理挂载。不同于AnyJev原生46320问/标签token读出；不作为训练后候选TEST。

执行使用现有experiment_workflow的配置化bind/validate/start；启动前须完成精确独立审查，claim时再次检查所有权及设备冲突。Docker后台保留，Ceph持久日志、心跳、终态与恢复命令，逐项可恢复。CPU消费者独立等待完整终态、约600秒轮巡；结束后独立重算报告再发布结果。

精确身份：plan `3cd27f2eee069977a38a4a09a93ceb9565fca188f1919983c923e9c257d94583`；CPU `2d31c9991ffe40f2772ddd5acde78826b1e9e02bb1c65098ffc77d2ab77c069c`；PREPARED `518ccea26e4cb47c2ee7c9733814328077030870d225cccded7a17e0294fcf56`。准备成功不等于运行成功，既有4B审查不继承为9B审查。

本次独立继承模型审查核对39个来源指纹、原始parquet全人口重建、6518问tokenizer重放和35项测试；非Astra审查。真实保留容器 `01fd75ca7a5001c3c2533f489587ffbd046d1c16406fd8610ee9892cb67515d3`，AutoRemove=false，只映射chip7；supervisor PID2225855，CPU消费者PID3983876，实际进程已核对。第一次入口在资源申请前因远端缺审查文件被拒，确认无attempt/容器后同步原文件并核验SHA，再通过原配置启动；未修改协议或审查内容。
