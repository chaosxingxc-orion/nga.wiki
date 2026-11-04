# BEV counterfactual 公共 TEST

当前状态：四个 Qwen3.5 Base 规模的配置已生成；尚未启动、尚无模型指标。此页原位维护结论与状态。

## 目的与预注册设置

补齐固定基座跨任务比较中的 counterfactual 面板，观察规模变化在此发布任务上的单题决策表现；不预设规模增加必然带来改善。它独立于训练候选 PT2 的 DEV 资格，不用于选择训练候选。能力对应沿用[覆盖计划](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/24-dataset-coverage-expansion-v10-20261102.md)中规则状态变化与扰动任务的映射。

数据为 avbiswas/bev-decision 的 counterfactual_15k/test.parquet，2,386 行、2,386 题；choice 1,180、yes/no 804、score 402。源 SHA256：`233c7ae93f07808f5e31b335c600a72588237e7aaef7d83b91b0d48b007ae64b`。全量映射，无排除、无去重；四规模请求最大414 tokens，无截断。

使用固定 Qwen3.5 Base 0.8B/2B/4B/9B，本地已有权重。沿用 AnyJev 标签读出与 first-index scorer：Transformers full-label、fp32、HF32关闭、batch1、单次 forward、最大长度8192。输出总体正确数/题数与accuracy，按choice/yes_no/score分别列出。score是有序离散标签准确率，不是回归误差。各模型输出完整受限候选读数供CPU重建，保持原始题序与分母。

## 模型结果与状态

| 模型 | 计划卡号（175） | 状态 | TEST accuracy | 已准备计划 SHA256 |
| --- | ---: | --- | --- | --- |
| 0.8B | 0 | 已准备，待独立执行核查 | — | `c0ecd5b8e55b13a51945937dbc6d766139ba234b248db92de698503a7e6c4acb` |
| 2B | 1 | 已准备，待独立执行核查 | — | `8bfe75b6d7a56a8efa7a2d6c480c2c39c74795db01d1ba93dba8ca0c53945c71` |
| 4B | 2 | 已准备，待独立执行核查 | — | `3d3255f9f41ffd6f102f8d63510b03996df18a1dff62f26ac20c22fe4dbbd3e4` |
| 9B | 4 | 已准备，待独立执行核查 | — | `f7ccd42ae4692715201350983b2b5ea56db5a4a875ff85ed68a5013cf1ce92f7` |

配置计划当前为 v3，独立审查若发现问题须生成新版本；表中准备状态不表示执行授权或实际占卡。启动后记录真实计划与容器，结果以产物独立重建为准。NPU使用保留容器、Ceph日志/终态/恢复命令；释放后CPU并行评分，监控由脚本约600秒处理。

## 指标边界

公开数据缺少可用pair ID，因此只能报告本协议单题结果，不能报告决策级配对一致性或声称解决了反事实一致性。BEV各配置属于同一来源族，不能当作独立数据集数量累加。此协议不等于typed-exact，也不等于文献vLLM/top20/Tacit推理方式。该固定公开TEST比较不提供未见来源泛化或训练收益证明。

[当前结论](Current-Conclusions) · [队列与依赖](Experiment-Queue-and-Dependencies) · [数据覆盖](Dataset-Coverage)
