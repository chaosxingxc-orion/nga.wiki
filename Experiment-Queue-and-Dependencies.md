# 实验队列与依赖

更新：2026-11-08 05:00 UTC；H2脚本进度04:52 UTC。计划、真实启动和终态分别记录。

| 分支 | 当前实际状态 | 下一节点 |
| --- | --- | --- |
| H2 seed2/3 | 卡2/3运行1224/3116、1249/3116，errors=0 | 各自完训发布检查点/释放→DEV |
| 四规格Instruct数值资格 | 4/4实际完成并独立限定接受 | 复用，不重跑；不当作TEST成绩 |
| documents0.8B TEST936/395对 | 真实尝试后容器exit2、host exit1、卡4释放；没有分数 | 修复真实镜像entrypoint/命令组合→定点审查→新绑定启动 |
| devtools0.8B TEST1073/454对 | CPU验证包已生成，尚未运行；复用同一入口缺陷 | 与documents共享修复，各格独立审查/启动 |
| 其余六格Instruct TEST | 配置化待补积压，非ready队列 | 从真正跑通入口展开各模型资格和任务配置 |
| factor修复重试 | NPU exit0、释放、自动CPU exit0；报告超原门限 | 终态脚本→Sol复算→Astra结果审查；不重跑已完成诊断 |
| H2 DEV接续 | arm实际进程测试通过；部分采集fixture通过；生产未arm | 物化/wrapper由控制器真正驱动，全链验收、真实服务交付 |
| Base公共参考矩阵 | 四规格×两任务8/8格已接受发布 | 不重复填卡 |
| 27B | 首次更新及极小DEV限定接受；当前无NGA运行 | 保留技术方案，按资源与任务就绪推进 |

另一项目占0/1/6/7，正式H2占2/3。最新终态证明factor和documents尝试均已释放；卡4/5再分配依赖实时lease和Docker检查，不能沿用旧RUNNING。

当前脚本接续：entrypoint修复→Astra定点审查→按格条件执行；factor真实终态→Sol分析→Astra审查；DEV剩余调用连通单独推进。修复的当前交付不能替代实际成功推理证据。CPU结果分析不阻塞无关NPU任务，无需用户新决策。

[详细报告](Research-Status-and-Plan) · [当前结论](Current-Conclusions)
