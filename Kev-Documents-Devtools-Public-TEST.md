# Kev documents/devtools 公共 TEST 基线

首格启动前登记，2026-11-05。目标是补齐 Qwen3.5 Base 0.8B/2B/4B/9B × documents-v1/devtools-v1 共8格；本页当前仅登记已材料化的0.8B documents首格。检验固定模型在来源保真映射后的任务表现，不能将适配协议称为发布者原生端点或训练收益。

首格：175 / k8s-node1，物理卡0，Qwen3.5-0.8B-Base，固定Ascend镜像，FP32、HF32关闭、batch1、最大8192 tokens、不截断。documents-v1完整936个choice问题，原始记录ID与问题键、候选顺序和标签保留；395对不同input/标签的同schema样本用于描述性response-change与both-sides-correct，不作为因果干预或等价类。

同时报告固定候选概率、accuracy、Brier、ECE及注册的源协议指标，常量首项、uniform和TEST-majority oracle控制单列；oracle不当作可部署基线。数值统计使用CPU脚本；没有新的总体一致性指标。原始labels、join和配对文件仅在CPU侧可见，不挂入推理容器。

PLAN SHA256：`da085a6f6a049d5605cf7819c2b5586c624f7a8db3046561ea627f1a938edbde`。CONFIG SHA256：`73e29290626f2f05e2e1bdf4605122a1e78daffee952b9bc7af8b68866580a25`。独立工程审查最终结论：**BLOCKED**，审查SHA256：`e9044aead41271b5590fa5bbc9abd126f06ff7e620294d5c3c7854d06556fef8`。冻结原始源、映射、公式与完整分母由该计划和CPU合同约束，不在运行后改变。

执行采用保留的分离容器、逐项恢复、持久日志/心跳/终态。主机监督确认退出并释放卡后自动启动通用CPU重建；独立watcher接续Kev评分，600秒/事件监控。NPU释放不等待结果分析。936题/395对合成事务和资源回归已通过，仍不代表模型结果。实际指标与独立科学验收待运行后补充。

纠正（2026-11-05）：前版引用了仍在执行的审查中间产物，不能作为最终放行依据。最终审查在175复现主机包装器扩展PLAN后传入严格CPU配置校验，报`plan object differs`；启动批准和自动CPU交接两处均受影响。当前未启动真实Kev NPU任务，未创建资源claim。正在新一代配置中修复对象边界，保留严格校验和原始包；本页设置保持预登记状态，修复并完成实际入口验证后才启动。

候选设置修订（2026-11-05）：v7修复两处主机到CPU的canonical PLAN边界，严格对象比对保持不变。新PLAN `17b27999fcfd403ebbf89cc993128f6c0631ea5d3f8cc6f5c43a812d08476492`，CONFIG `e51a7305536b16420f98caf53242d7895498806d6897929029bfb1fafe6ca366`。模型、936题/395对、芯片0及统计协议不变；实际主机批准入口和拦截派发的交接测试通过，独立最终审查仍在进行。此登记不声称已启动。

启动前最终验收（2026-11-05）：v7独立工程审查 FINAL PASS，审查SHA256 `2d2d466dfceb0776a300a4d6e3509039b1042e69ffc00563314896b314badb5b`。实际初始主机入口、自动CPU交接/SERVICE、八项拒绝用例及资源检查均通过。首格已通过主会话最终资源检查并启动：175物理卡0，保留容器 `59506733d984528e68a8f556da9a2253ae00c07b49bced5edaff83b26a60943e`，主机监督与watcher SERVICE均已落盘。NPU、主机监督、通用CPU与Kev CPU四阶段均exit0，卡0已于06:36:22 UTC释放。936题/395对已消费；独立结果重建与科学验收待完成，暂不发布数值结论。

0.8B devtools运行前登记（2026-11-05）：175物理卡1，attempt1；完整1073题/454对，保留重复ID对应位置682/744。Qwen3.5-0.8B-Base，FP32、HF32关闭、batch1、最大8192 tokens、不截断；实际最大输入2771 tokens。PLAN `82cc6ef579311b4e607d7ad1dfbe081dd34e949465d56317c339ddccd9fdc1af`，CONFIG `d8857139ac92619be19c6b88edf9f3c06ce568d742838895aa25c90c7fa0d017`。独立工程审查最终PASS，完整host/SERVICE/watcher/CPU合成链1073/454和15项CPU来源隔离均通过。主会话已核对证据并接受这一个精确启动配置；已通过实际资源申请并启动，保留容器 `449f11972eddb5b6397db0b7458a9ecbc3753d875d0de9e6f2881f4363c1b927`，主机监督PID820871、watcher PID820918；监控脚本PID824294，600秒周期。固定基座公共TEST，不涉及候选选择或训练收益。已完成1073/1073题，NPU与主机exit0，卡1在账本中于07:28:48.040821UTC转为空闲，释放凭据于07:28:49.558151UTC完成；通用CPU与Kev评分均exit0。独立科学验收待完成。四阶段完成后的监控脚本已按精确PID退役。

2B/4B/9B devtools运行前登记（2026-11-05）：三个独立精确执行包均获工程PASS及主会话接受，各1073题/454对、保留重复位置682/744，FP32/HF32关闭/batch1/最大8192且不截断，指标与配对协议不变。依次分配2B→物理卡2、4B→卡3、9B→卡0；各自原子申请、保留容器、独立释放后通用CPU及Kev评分。每格完整CPU进程fixture均通过，15项CPU来源隔离和已有同模型数值证据复用通过。

| 模型 | PLAN SHA256 | 状态 |
| --- | --- | --- |
| devtools-v1_2b | `b8c0a38a1135f99f89f8ab17f899df56a95c26f30e68f44c8386d72ad6b6cfc7` | 启动前已验收，实际执行待启动 |
| devtools-v1_4b | `04022a149f11f335ea1591c6b8468e438bcad7aea40babf7811822e2613ec9b4` | 启动前已验收，实际执行待启动 |
| devtools-v1_9b | `c0e016984202f2d45261a60acf1e5dfb876a73c488f4737777316c88110dd916` | 启动前已验收，实际执行待启动 |

Prospective 2B documents v11 launch, 2026-11-05: independent engineering review PASS and parent838input-pin verification completed. PLAN `fab71882ab26472812c3266391712b49470732f1ab541ae0b85c7b19c3c358b6`, review `eeda05cd3d45eb308fbb034223587301dc8c89605fc7b1b6b296536620f504c4`. Frozen936questions/395observational pairs, FP32/HF32off, batch1 and max8192 remain unchanged. Physicalchip1 follows real0.8Bdevtools release; fresh guard and atomic claim precede start. This generation repairs scheduling-authority representation only. No scientific result is yet asserted.
