# Kev documents/devtools 公共 TEST 基线

首格启动前登记，2026-11-05。目标是补齐 Qwen3.5 Base 0.8B/2B/4B/9B × documents-v1/devtools-v1 共8格；本页当前仅登记已材料化的0.8B documents首格。检验固定模型在来源保真映射后的任务表现，不能将适配协议称为发布者原生端点或训练收益。

首格：175 / k8s-node1，物理卡0，Qwen3.5-0.8B-Base，固定Ascend镜像，FP32、HF32关闭、batch1、最大8192 tokens、不截断。documents-v1完整936个choice问题，原始记录ID与问题键、候选顺序和标签保留；395对不同input/标签的同schema样本用于描述性response-change与both-sides-correct，不作为因果干预或等价类。

同时报告固定候选概率、accuracy、Brier、ECE及注册的源协议指标，常量首项、uniform和TEST-majority oracle控制单列；oracle不当作可部署基线。数值统计使用CPU脚本；没有新的总体一致性指标。原始labels、join和配对文件仅在CPU侧可见，不挂入推理容器。

PLAN SHA256：`da085a6f6a049d5605cf7819c2b5586c624f7a8db3046561ea627f1a938edbde`。CONFIG SHA256：`73e29290626f2f05e2e1bdf4605122a1e78daffee952b9bc7af8b68866580a25`。独立工程审查：`2eb8b3f0058aec537f56aaa46b8fb7ee3910fde8f355e86bdb2f4b2e1cadb120`。冻结原始源、映射、公式与完整分母由该计划和CPU合同约束，不在运行后改变。

执行采用保留的分离容器、逐项恢复、持久日志/心跳/终态。主机监督确认退出并释放卡后自动启动通用CPU重建；独立watcher接续Kev评分，600秒/事件监控。NPU释放不等待结果分析。936题/395对合成事务和资源回归已通过，仍不代表模型结果。实际指标与独立科学验收待运行后补充。
