# PT seed2 训练恢复

当前状态（2026-11-04 07:27 UTC 核验）：恢复训练已完成，真实 TRAIN_EXIT、attempt EXIT、RELEASE 与 SUPERVISOR_DONE 均为 exit 0。新增 716 步，最终 step3116；训练墙钟 2166.29 秒（约 36.1 分钟），1 卡，峰值 reserved 6.69140625 GiB。独立后验与精确执行审查已通过；DEV 已在 175 chip3 启动，指标与成员准入待完成。

目的与假设：补齐已登记 PT seed2 控制，在不改变训练方法的前提下延续中断训练，随后按原 DEV/calibration 口径评测。恢复成功不代表训练收益；训练候选 TEST 仍按原资格条件控制。

| 实验 | 模型／变体 | 设置 | 状态 |
| --- | --- | --- | --- |
| PT seed2 断点续训 | Qwen3.5-0.8B Instruct + LoRA | r16、alpha32、dropout0.05；bf16基座/FP32 LoRA；AdamW/OneCycleLR，原两轮数据与增强 | 训练与后验审查完成；DEV 运行中 |

方法保持原训练源码和配方，仅新建输出目录，导入step2400检查点及对应前2400条loss。CPU重建核对372个训练参数的名称、顺序、形状，以及优化器和调度器状态；按原逐步种子和数据游标恢复。继承原有有界重启数值验证，不宣称已测得step2400起长程逐位等价。

资源计划保持原chip3身份，在精确QO DEV容器实际释放后接续。QO科学结果不是PT训练的数据依赖；原失败、原检查点及冻结包保持不变。训练结束后的完整DEV、独立结果验收和成员接入均仍需完成。

事前登记：2026-11-04。实际执行包 `formal_pt2_training_resume_20261104_v2`，计划身份 `e92020f83cb93177a15bc493626798b1db36713d49213654da0bc28dd8d41c96`。v2 已通过独立执行审查；QO 释放后于 05:49 UTC 自动开始，06:25 UTC 训练成功退出。实际训练终态、参数及资源证据已完成独立后验审查；准备脚本临时语义替换的恢复问题已修复，真实 DEV 方案已生成，方案 SHA256 为 `681650b16837b07eee63c2d34c57e6de1d036f75333f44b607d4f6d74fdfe253`。DEV 执行包已完成：`qualification_control_dev_execution_pt2_20261104_v1`，执行身份 `544475a97e544fba2c0fc6c3be58ad85976eb6dd19491e4853f2c963f562bea7`。沿用 PT3 已有启动路径，27 个评分源码逐字节复制；仅修改只读副本及结果目录路径。预定 chip3、K1-PT seed2、Track K/T DEV/calibration，rightpad FP32、HF32 off、token budget 16384。CPU 队列在完整终态与资源释放后评分，600 秒轮询并接受事件唤醒。独立执行审查完成 130 项检查、4 个污染反例与 87 项测试。实际容器 `a559581c351b` 于 `2026-11-04T07:25:58.25989598Z` 启动；已确认 running、监督进程及心跳。CPU 消费队列已启动，NPU 释放后评分；脚本按 600 秒检查心跳、日志和终态。尚无 DEV 结果；审查不冒称具名 Astra/Fable 验收。当前不能据训练成功宣称 DEV 通过或训练收益。

[当前结论](Current-Conclusions) · [QO DEV](QO-Seed2-Release-Only-DEV)
