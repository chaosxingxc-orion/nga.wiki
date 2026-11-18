# NGA experiment collaboration

[ NGA Jev类模型训练路线验证：对标 Kev，走向业务专精](NGA-SFT-Strategy-Validation)：K1专项SFT与0.8B combine的准确率结果，以及业务专精的后续验证方向。

[同事实验接入与经过验证的启动指南](Experiment-Onboarding)：175资源位置、镜像自检、任务配置、运行与评分交接、协作分工及当前可用边界。

[当前实验结论](Current-Conclusions)按任务／评测协议 × 模型展示指标、结论和当前状态，原位替换更新；[研究状态与下一阶段计划](Research-Status-and-Plan)解释阶段进度、待决策事项和执行顺序。工作顺序为 **工程基座 → System1 业务任务与数据评测 → 基于稳定系统轨迹的学习方法**；当前处于第一阶段。

工程开发先完成功能，并用测试锁定基线，再集中优化可用性、可靠性、稳定性与性能。[工程基座](Engineering-Base)统一为版本化Docker镜像与固定入口，常规实验通过配置触发；当前已有配置组件，完整镜像集成与验收仍待完成。NPU 持续消费实验队列；CPU 分析、调度和后继准备异步开展，按终态事件或约十分钟周期监控。

2026-11-02 最新补充：固定非功能负责人已启动，基于已验收组件持续小步改进，其他组件的功能开发与 NPU 实验并行。默认每日小迭代、milestone 汇总；版本发布前仍集中验收。当前由活跃主会话触发后续迭代，尚未部署离线自动唤醒。

- [三阶段执行契约](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/02-three-stage-execution-contract.md)
- [可复用非功能要求](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/03-reusable-nonfunctional-requirements.md)
- [Dataset Coverage](Dataset-Coverage)：任务覆盖与缺口。
- [Experiment Efficiency](Experiment-Efficiency)：已测效率瓶颈与改进边界。
- [Evaluation Efficiency](Evaluation-Efficiency)：评测耗时拆解、单卡提速与评测分片计划；LoRA多卡训练已暂缓。
- [Token Efficiency Audit](Token-Efficiency-Audit)：本地历史用量、口径限制与编排优化建议。
- [Training Parallelism](Training-Parallelism)：单卡独立实验与多卡协同训练的实测基线、条件分析和验证方案。

远程保留最新结论与必要的证据标识，过程文稿和原始运行证据留在本地/CephFS。DEV 工程结果、参考 TEST 和正式候选 TEST 分列；历史数值与冻结统计口径保持不变。
