# BEV hard 与 skills 公共 TEST

当前状态：hard/skills × Qwen3.5 Base四规模共八个完整准备包已生成；资源绑定与精确执行核验分批进行，hard四规模已分别在175 chip0/1/2/4真实启动；skills 0.8B/2B/4B已分别在chip5/6/7真实运行（开始时间2026-11-04 09:31:29、09:32:09、09:33:06 UTC）；hard0.8B／2B、skills0.8B／2B已完成推理并释放；skills两项CPU评分完成，独立结果重建进行中。尚无本页已接受模型指标。

## 目的与固定评测协议

补齐固定基座在hard与skills面板的共同模型比较，检验已选模型在困难样本与多技能任务上的直接驱动表现。能力与缺陷映射沿用[覆盖计划](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/24-dataset-coverage-expansion-v10-20261102.md)，本次不新增训练选择或通过阈值。公开TEST表现不能替代未见来源泛化证明。

| 任务 | TEST来源行数 | 问题数 | choice / yes_no / score | 人口处理 |
| --- | ---: | ---: | --- | --- |
| BEV hard_50k | 8,000 | 14,479 | 8,220 / 6,185 / 74 | 无排除、无截断，无语义重复 |
| BEV skills | 6,755 | 10,316 | 4,463 / 5,100 / 753 | 无排除、无截断，保留74个重复请求 |

源文件分别为avbiswas/bev-decision的hard_50k/test.parquet、skills/test.parquet；SHA256分别为 `a1bc345fab713cb6ea07d0e31f3114bd30c61eb56efca78c35c76d8534e007a0`、`b215ef268c775a38e2b1848e97b17b5548c9b4d5e241ee9cb2dfd3bfc1ef3c09`。真实请求最大长度分别2399、3626tokens，完整分母固定。

四模型为固定Qwen3.5 Base0.8B/2B/4B/9B；沿用已验证Transformers full-label、fp32、HF32关闭、batch1、一次forward、长度上限8192与AnyJev first-index scorer。报告总体正确数/题数/accuracy及按三种类型分层准确率；类型分层是本项目附加统计。score是离散有序标签准确率，不称回归分数。不同原生文献vLLM/top20/Tacit口径另列，不将本地推理改称相同协议。

## 模型结果与状态

| 面板 | 模型 | 当前状态 | TEST accuracy |
| --- | --- | --- | --- |
| hard | 0.8B | 推理已完成并释放，结果待验收 | — |
| hard | 2B | 推理与CPU评分完成，待独立验收 | — |
| hard | 4B | chip2运行中，完整14479题 | — |
| hard | 9B | chip4运行中，完整14479题 | — |
| skills | 0.8B | 推理与CPU评分完成，待独立重建 | — |
| skills | 2B | 推理与CPU评分完成，待独立重建 | — |
| skills | 4B | chip7运行中，完整10316题 | — |
| skills | 9B | 完整输入与模型绑定，待精确执行核验 | — |

skills包含1280个软标签问题，硬标签结果不代表校准评价完成。保留完整受限概率与原始读数，未来软指标需先独立固定公式，再在CPU重建，不能以硬准确率替代。BEV两个面板属于同一来源族，不能累计为两个独立业务来源。

## 执行约束

来源、模型、评分与执行依赖在具体计划中固定；物理资源在锁内验证并领取。推理完成且容器退出后释放卡，CPU线程评分与后继NPU推理异步。脚本读取日志/心跳/终态，约600秒轮巡。独立结果重建通过后原位更新结果，过程文件仅本地/Ceph维护。固定基座公开TEST不等待PT2候选资格。

[当前结论](Current-Conclusions) · [队列与依赖](Experiment-Queue-and-Dependencies)
