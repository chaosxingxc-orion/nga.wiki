# 统一工程基座

更新：2026-11-05。**工程基座优先，新增实验 HOLD；现有运行保留。完整 CPU 保存面板评分已限定验收，统一推理/训练稳定版尚未发布。**

| 能力 | 当前证据 | 发布状态 |
| --- | --- | --- |
| 统一镜像 / CPU入口 | 175实际构建，固定镜像ID，镜像内依赖和代码，无主机venv/代码执行依赖 | 限定CPU能力已验收 |
| 完整保存面板评分 | 46320条，逐条算术零差异；提交、独立复算、恢复后的汇总均与参考字节一致 | 已验收，仅保存候选算术 |
| CPU并行 | 4workers、chunk100；最多2×workers待处理块，顺序输出，实测并行 | 已验收，整体仍O(n)内存 |
| 中断恢复 | 7200/46320处SIGKILL，exit137无运行终态；新容器重新计算全部，结果一致 | 已验收手动全量重放，不是逐项缓存恢复或自动协调 |
| 配置 / 类型 / 来源校验 | 闭合schema、重复字段拒绝、记录与来源join、错误身份/布尔索引/伪造算术拒绝 | 新panel分支已验收，旧单样本分支缺陷未自动修复 |
| 依赖环境 | 固定CANN路径、恶意外部PYTHONPATH拒绝，镜像TBE可用 | CPU导入和隔离已验收 |
| 推理组件 / 固定阶段路径 | 二进制完整向量、原子提交、恢复前验证已实现；175同一候选镜像的三个独立CPU容器完成合成推理→导出→评分，原配置不变、评分与合成基线逐字节一致，镜像内14项测试通过 | 实际Docker路径已有证据；独立复核中，消费者包装器、真实模型和NPU仍未验收 |
| LoRA / 训练恢复 | 四规格注册与有界执行组件已交付；实际随机LoRA的CPU跨进程恢复测试通过 | 独立审查中；顶层入口、镜像源码清单、完整拓扑和最终适配器发布待集成，未验收实际NPU训练 |
| 自动运行协议 | 资源租约四项缺陷已修复，15项交付+26项独立审查通过；HOLD阻止新任务且允许旧任务安全释放；主机50项CPU测试通过 | 主机54项测试、21项原探针及48项新增独立检查通过，CPU生命周期限定验收；CPU消费者子路径和命名空间修复已交付、复审中；持久事件服务开发中，保持HOLD |
| 监控分类 | 零失败计数不再误报；真实错误、重复字段、极小非零值、极端指数和可疑指标保持报警；252项回归及独立审查通过 | 代码修复已推送 main；不自动替换既有运行 |

镜像：`sha256:5904bd2bdbce7e67a4dfb920879db40f96bd8370af20796781775c565a43dfd9`（175本地镜像ID，未声称已发布镜像仓库）。参考/复算汇总：`5809e7cded0944611d701e850639b1c9030d3e5693966a427f2af8c10c677368`。主会话复核21项交付绑定及114项独立审查产物。30,465/46,320是原有9B保存结果的评分复现，不是新模型前向或新增训练收益。

剩余功能集中在同一入口和主机包装器：推理/训练配置集成；检查点身份绑定；校验失败及SIGKILL的自动终态协调；精确重启命令、不可变镜像与attempt绑定；持久stdout/stderr；并发心跳写入修复；逐项恢复。提交的v4启动脚本仍使用可变tag，独立验证已使用精确ID，该启动脚本需要修复后才能作为稳定启动规范。记录哈希证明内容一致，不等于可信来源授权。

工程实现按组件拆分，集成时使用已冻结的源码版本并保留回归测试。验收顺序：完整CPU功能/故障事务 → 固定工作负载效率验证 → 有界真实运行资格验证 → 独立验收 → 可恢复边界迁移。首版能力逐项声明，不把单个模型路径通过外推为所有规模和训练均可用。已有运行继续使用原冻结执行包；新增实验暂缓，NPU释放与CPU分析异步。

本地默认Python已安装NumPy/SciPy/jsonschema/pytest/CPU PyTorch；必要依赖直接安装、验证并固定清单。[安装脚本与说明](https://github.com/chaosxingxc-orion/nga/blob/main/tools/LOCAL-CPU-ENVIRONMENT.md)。本地fixture、容器CPU回归和NPU能力证据分别报告。

27B四卡短输入探针已另行限定验收，但使用旧冻结镜像；它不自动验证统一镜像的27B推理或训练。2/4卡预算继续有效。

[规范与验收要求](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/25-stable-config-engineering-base.md) · [任务队列](Experiment-Queue-and-Dependencies) · [当前结论](Current-Conclusions)

当前优化优先级：打通实际执行与资源交接；以完成事件触发CPU消费者、600秒轮询仅作兜底；减少重复权重校验；将新推理完整logit的JSON存储改为精确二进制；完善评分恢复。八向量Ceph微基准文件体积减少79.62%，该数字不代表端到端实验提速。资源组件已限定验收；候选镜像CPU资格通过仍不能解除整体HOLD。

[中文效率分析、当前进度与下一阶段计划](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/27-engineering-optimization-status.md) · [详细效率审计及发布条件](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/26-engineering-efficiency-and-release-plan.md) · [结论统计JSON](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ENGINEERING-EFFICIENCY-SUMMARY.json)。冻结统计已独立复核：6项统计测试、快照精确重放、99份结构化凭据的63项核对。优化排序是工程行动优先级，不是各项可节省耗时的已测排序。

当前CPU候选镜像：`sha256:27b2f9a84cbc3bc3eca95bb5ded98431f1a87ca8f0ef5d895970f4060ec4f325`（源码提交`72c4214`，三个独立CPU阶段；合成模型限定验证），位于175；[源码、依赖清单和能力边界](https://github.com/chaosxingxc-orion/nga/tree/main/docker/engineering-base)。当前候选未迁移旧实验，未获得新研究实验派发资格。
