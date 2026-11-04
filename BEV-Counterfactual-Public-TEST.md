# BEV counterfactual 公共 TEST

当前状态：四规模完整推理、CPU评分与物理释放均已完成；下表为运行产物读数，全部待独立结果重建，不计入已接受基线。

## 目的与预注册设置

补齐固定基座跨任务比较中的 counterfactual 面板，观察规模变化在此发布任务上的单题决策表现；不预设规模增加必然带来改善。它独立于训练候选 PT2 的 DEV 资格，不用于选择训练候选。能力对应沿用[覆盖计划](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/24-dataset-coverage-expansion-v10-20261102.md)中规则状态变化与扰动任务的映射。

数据为 avbiswas/bev-decision 的 counterfactual_15k/test.parquet，2,386 行、2,386 题；choice 1,180、yes/no 804、score 402。源 SHA256：`233c7ae93f07808f5e31b335c600a72588237e7aaef7d83b91b0d48b007ae64b`。全量映射，无排除、无去重；四规模请求最大414 tokens，无截断。

使用固定 Qwen3.5 Base 0.8B/2B/4B/9B，本地已有权重。沿用 AnyJev 标签读出与 first-index scorer：Transformers full-label、fp32、HF32关闭、batch1、单次 forward、最大长度8192。输出总体正确数/题数与accuracy，按choice/yes_no/score分别列出。score是有序离散标签准确率，不是回归误差。各模型输出完整受限候选读数供CPU重建，保持原始题序与分母。

## 模型结果与状态

| 模型 | 计划卡号（175） | 状态 | TEST accuracy | 已准备计划 SHA256 |
| --- | ---: | --- | --- | --- |
| 0.8B | 0 | 推理/评分完成；待独立结果重建 | 1229/2386 · 51.508801%（待验收） | `18ab40190563f343df5e5aba9df10f25b4b9280e5bfb8d8181034062616b84da` |
| 2B | 1 | 推理/评分完成；待独立结果重建 | 1538/2386 · 64.459346%（待验收） | `5db36ac75a6f9f8d6bd44ab21d9e30f7036245cd473466cb53764199cd3f05fc` |
| 4B | 2 | 推理/评分完成；待独立结果重建 | 2123/2386 · 88.977368%（待验收） | `ab46018bf68866951702c01271123817cb6f4928348f5e87dbf8b185d4755a54` |
| 9B | 4 | 推理/评分完成；待独立结果重建 | 2173/2386 · 91.072925%（待验收） | `5ef6b148f806b5b9b0a13c1a5167cbc86a2c067625f3a7b9a6fc76a4f237e9b3` |

配置计划当前为 v5，独立审查若发现问题须生成新版本；表中准备状态不表示执行授权或实际占卡。启动后记录真实计划与容器，结果以产物独立重建为准。NPU使用保留容器、Ceph日志/终态/恢复命令；释放后CPU并行评分，监控由脚本约600秒处理。

## 指标边界

公开数据缺少可用pair ID，因此只能报告本协议单题结果，不能报告决策级配对一致性或声称解决了反事实一致性。BEV各配置属于同一来源族，不能当作独立数据集数量累加。此协议不等于typed-exact，也不等于文献vLLM/top20/Tacit推理方式。该固定公开TEST比较不提供未见来源泛化或训练收益证明。

[当前结论](Current-Conclusions) · [队列与依赖](Experiment-Queue-and-Dependencies) · [数据覆盖](Dataset-Coverage)
