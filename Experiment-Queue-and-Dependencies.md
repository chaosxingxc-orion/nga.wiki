# 实验队列与依赖

更新：2026-11-07 14:45 UTC。真实容器采于14:28 UTC，H2进度采用14:22 UTC脚本摘要。只有实际完成的CPU准备才进入可运行NPU队列，排队的worker不是正在运行的NPU任务。

| 分支 | CPU准备/审查 | NPU状态 | CPU后续 |
| --- | --- | --- | --- |
| 基础四规格×两seed | 已完成 | 8次3116步训练已完成 | 十二成员同TEST比较已接受；不重复填卡 |
| H2 seed2 | 原训练设置固定 | 卡2运行618/3116 | 自身完训后独立DEV；最终双seed比较才等待两边 |
| H2 seed3 | 原训练设置固定 | 卡3运行603/3116 | 同上 |
| Instruct RC1 0.8B资格 | 物理4→逻辑0修复已获定点Astra接受；条件retry执行进程运行，实际NPU启动待其回执确认 | 上次完成0项、exit1，12:59:46释放卡4；新尝试未启动 | 成功后释放，再数值资格复核；随后才开展两个公共TEST |
| H2 factor诊断 | 针对4类实际准备/解释问题的修复进程运行，复核和条件启动排队 | 卡5新诊断未启动；上次12:13:17已释放 | 保存factor/梯度独立复算；不宣称根因已定 |
| H2 DEV自动接续 | 本轮仍未完成后台arm、实际全链CLI及资源调用；部分修复已交付，Astra审查运行 | 未arm、未启动DEV；不得提前占卡等checkpoint | 各seed释放后独立评分；两边完整才最终collector |
| Kev Base公共TEST | 六格独立审查完成 | 四规格×两任务已完成8格 | 本轮[发布精确结果](Kev-Documents-Devtools-Public-TEST)，保留原0.8B值 |
| Instruct 2B/9B/4B资格 | 三个模型的CPU启动包准备已实际运行，复用现有修正执行器；逐模型审查与动态执行已接入依赖队列 | 三个候选NPU任务，CPU-preparing，不是ready/running | 每个模型独立，不等待0.8B结果；producer释放后CPU比较，下一NPU任务独立接续 |
| Instruct0.8B两个公共TEST | documents936/devtools1073的配置和评分包独立准备进程运行 | 两个候选NPU任务，等待自身真实RC1数值接受及TEST配置复核 | 真实终态→Sol数值分析→Astra数值接受，与TEST源代码准备并行；双条件满足后自动触发执行器 |
| microbatch/world2等效率优化 | 保留方案，先解释数值资格问题 | 未启动，不修改现役H2 | 准确性与每卡吞吐/card-hours一起比较 |

实际资源：另一项目容器saea-omni-npu175-tp4-lmfe-compat-v1占0/1/6/7，本项目H2占2/3，4/5为候选空闲卡。旧账本free记录不是当前可用凭据，启动时用现有资源锁、实际Docker冲突及真实释放证据判定。不得动另一项目或现役H2。

本轮三个CPU实现任务分别为execution/instruct-rc1-visibility-fix-20261107、execution/h2-factor-functional-fix-20261107、execution/h2-dev-functional-repair-20261107。截至14:38 UTC，visibility与DEV实现已结束进入审查，factor实现仍运行；后继定点复核与条件执行通过既有事件+600秒兜底脚本触发。没有配置化执行成功证据前，不把worker exit0写作功能完成。当前没有用户决策阻塞。

CPU准备 → ready → 实时claim → NPU训练/推理 → 终态与release → 下一项ready。释放后CPU计分/分析另行开展，不阻塞无关NPU。只保留真实输入/正确性依赖；不新增一般加固、release门、新镜像或全矩阵验收门。

[详细状态、实际设置与时间估计](Research-Status-and-Plan) · [当前结论](Current-Conclusions)

本次补队列具体为四个模型资格任务（含0.8B修复后重试）及0.8B两个TEST任务。新增CPU准备进程已核实存活；实际运行状态必须由容器和回执确认，不按计划数量宣称占卡。普通加固不在这些任务前置条件中。
