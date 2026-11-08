# Qwen3.5 Instruct公共TEST矩阵

更新：2026-11-08 05:37 UTC。本页在2B/4B/9B正式TEST启动前记录用途、固定设置及状态；指标、人口、配对和阈值继续由各任务原有冻结协议约束，不以本页修改。0.8B两格已独立接受限定描述性结论，详见[结果及完整限制](Instruct-08B-Public-TEST-Conclusions)。

## 目的与固定问题

检验四规格本地Qwen3.5 Instruct在documents-v1和devtools-v1公开TEST上的直接读出表现，并与已接受的同来源Base结果及发布者Kev原生结果分列比较。假设是Instruct检查点可能改善部分决策，但不预设优于Base；允许准确率、配对或校准退化。不同检查点、chat模板和原生接口意味着该比较不能隔离继续训练的因果收益。

准确率的无约束最优可以是标签查表；常量预测也可利用人口偏置。保留已有changed-input/changed-gold配对的changed与both-correct统计，并分列常量/均匀描述性对照，不把整体准确率或预测不变解释为一致性。registry映射及理论构造沿用原冻结协议，不在TEST结果后增设成功门槛。

## 固定设置

| 项目 | 设置 |
| --- | --- |
| 模型 | 本地Qwen3.5 Instruct：0.8B、2B、4B、9B；固定检查点 |
| 数据 | documents：936输入、395冻结配对；devtools：1073输入、454冻结配对 |
| 子集 | devtools release-ID 1071另列，不移植454对指标；documents原936人口保持 |
| 驱动 | 各检查点冻结chat模板、thinking disabled、单次前向候选读出、无生成推理token |
| 数值／长度 | FP32、HF32关闭、batch1、max8192、不截断、原输入及候选顺序 |
| 评分 | 原协议accuracy、Brier、exact NLL、ECE10、置信诊断及配对指标；发布者公式与不同人口单列 |
| 温度 | 本地候选softmax T=1；native Kev T=2.3510958125672174另列 |
| 工程 | 固定RC1 sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d；每格独立终态、释放、CPU消费 |
| 选择约束 | 不据TEST调整模板、阈值、温度、checkpoint或候选顺序；资格4/4已接受，继续复用 |

Native Kev使用已训练LoRA/pointer-head、不同分支接口和候选顺序；发布者聚合值仅作单列背景。不同分母、接口及温度不得合并。低支持数、常量决策、零/一比率与校准负结果随主表一起报告。

## 当前矩阵

| 公共TEST | 0.8B Instruct | 2B Instruct | 4B Instruct | 9B Instruct |
| --- | --- | --- | --- | --- |
| documents936／395对 | 已接受：506/936；both-correct107/395 | 已接受：694/936；both-correct221/395 | 推理及generic CPU exit0并释放；Kev CPU待终态，分析后继已安排 | 最终包已绑定，运行审查中 |
| devtools1073／454对 | 已接受：461/1073；both-correct3/454 | 推理及generic CPU exit0并释放；Kev CPU待终态，分析后继已安排 | 最终包已绑定，运行审查中 | 源包接受，待卡5前驱释放后绑定 |

0.8B两格结果获限定描述性接受，Instruct矩阵为3/8格已接受。2B documents最终PLAN和评分包已完成，运行审查PASS；启动进程已触发，实际运行状态以容器与心跳确认。正式H2卡2/3和另一项目卡0/1/6/7保持。

## 执行与发布

2B documents已部署CPU包：`/mnt/cephfs/xingchao/experiments/jev/r3_runs/instruct2b_documents_runtime_integrate_20261108`。其实际接续已安排为资源绑定/最终包验证→独立运行审查→有条件启动。终态观察脚本及Sol数值分析→Astra科学审查后继也已安排。其余五格的CPU配置准备依赖可复用包交付，不依赖2B科学评分完成。

这些是已启动的CPU控制流程，不是NPU已启动声明。监控采用脚本600秒fallback，不以智能体高频读日志。评分在NPU释放后运行；各格分析不阻塞无关推理。失败保留终态和原目录，重试不得改科学协议。

[Base矩阵与原生参考限制](Kev-Documents-Devtools-Public-TEST) · [当前结论](Current-Conclusions) · [队列](Experiment-Queue-and-Dependencies)

[2B documents结果与同规格Base对比](Instruct-2B-Documents-Public-TEST-Conclusions)：正确数相同，但132条预测不同；54改善、54退步，配对两侧均正确及Brier/NLL较差，ECE较低。
