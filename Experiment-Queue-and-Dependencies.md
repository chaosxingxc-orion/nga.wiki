# 实验队列与依赖

更新：2026-11-08 00:35 UTC（北京时间08:35）。容器快照00:30 UTC，H2摘要00:22 UTC。状态区分实际NPU、CPU执行、依赖等待及尚未实现；历史RUNNING交付不覆盖最新终态。

| 分支 | 当前事实 | 下一节点 / 真正依赖 |
| --- | --- | --- |
| H2 seed2 / seed3 | 卡2/3运行1046/3116、1054/3116，摘要errors=0 | 各自完整checkpoint发布及release后才能DEV |
| 0.8B Instruct RC1资格 | 实际完成、自动CPU通过，Sol+Astra限定数值接受 | 资格已满足；真实documents/devtools端点仍未实现 |
| 2B/4B/9B RC1资格 | 三者实际producer和CPU exit0，真实释放 | 本轮Sol保存数据复算运行，Astra逐模型后继排队；不重跑资格 |
| 0.8B documents936 / devtools1073 TEST | 上一准备只交付资格checker，未有可运行端点，TEST未启动 | 本轮Terra真实端点实现运行→定点审查→条件启动；两格独立准入 |
| H2 factor诊断 | 11月7日14:52:24 UTC exit1，卡5释放，CPU结果不存在 | 本轮有界失败诊断运行；原因未确定，不盲重试 |
| H2 DEV接续 | 未arm，旧实现/审查/执行器均已结束 | 后台arm、真实CLI全链、资源服务调用及driver摘要闭合仍须完成；不阻塞独立参考TEST |
| Base公共参考矩阵 | 4规格×2任务8/8格接受并已发布 | 不重复推理填卡；与Instruct队列分开 |

卡0/1/6/7由另一项目saea-omni-npu175-tp4-image-7e60208-v1占用。卡4/5当前无运行NPU容器，最近记录释放为11月7日14:56 UTC。旧账本free字段不足以证明可分配，调度按真实lease和Docker冲突检查。

本轮CPU实际运行任务：science/instruct-family-actual-numeric-analysis-20261108（Sol）；execution/instruct08-endpoint-complete-20261108（Terra）；science/h2-factor-failure-triage-20261108（Sol）。其余规格数值复核和0.8B端点审查/启动已接入既有事件+600秒依赖等待脚本。不存在“已持续运行的共享NPU队列”完成证据：此前三规格采用逐任务监督器执行，均已结束；真实端点ready后才可产生后继NPU工作。

CPU准备→ready→实时claim→NPU执行→terminal/release→下一ready。释放后CPU评分独立运行；每个模型/任务独立，不等待完整矩阵、文档或无关H2诊断。普通加固、完整release、新镜像和重复全量校验不作为前置。当前没有用户决策阻塞。

[详细报告与时间外推](Research-Status-and-Plan) · [当前结论](Current-Conclusions)
