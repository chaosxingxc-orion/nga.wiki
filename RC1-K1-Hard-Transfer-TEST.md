# K1 hard-v1：训练迁移 TEST

更新：2026-11-09。DEV数值资格7/8，TEST推理7/8，描述性结果独立验收7/8。0.8B、2B和4B双seed均值可报告，9B双seed均值仍待完整验收。状态原位维护，历史版本见Git。

| 模型 | Base正确/1088 | seed2正确/1088 | seed3正确/1088 | Base→seed2／seed3判别对双侧正确/134 | 状态 |
| --- | ---: | ---: | ---: | --- | --- |
| [0.8B](RC1-K1-Hard-Transfer-08B-TEST) | 355 | 379 | 396 | 4→26／24 | 两seed均已独立验收 |
| [2B](RC1-K1-Hard-Transfer-2B-TEST) | 408 | 453 | 452 | 29→33／35 | 两seed均已独立验收 |
| [4B](RC1-K1-Hard-Transfer-4B-TEST) | 571 | 560 | 536 | 47→39／33 | 两seed均已独立验收 |
| [9B](RC1-K1-Hard-Transfer-9B-TEST) | 588 | — | 593 | 46→待验收／44 | seed2尚缺DEV资格及TEST |

2B固定两seed平均准确率41.59007353%，相对Base37.5%提高4.09007353个百分点；平均判别对双侧正确34/134，对照29/134。两seed总体NLL/Brier/ECE均退化，score双侧正确均为0/11。平均score expected-index MAE略差于Base，不能只报告mode MAE改善。

4B固定双seed平均正确548/1088、准确率50.36764706%，较Base下降2.11397059个百分点；平均双侧正确36/134，对照47/134。两seed整体NLL/Brier/ECE退化，ordinal误差改善。

“—”表示本页尚无已验收结果，不等于没有执行。四个seed3的NLL/Brier/ECE均退化；4B准确率也下降。接受这些负面描述性结果不代表整体质量门禁通过。

0.8B两seed平均准确率35.61580882%，相对Base32.62867647%提高2.98713235个百分点；平均判别对双侧正确25/134，对照Base4/134。但平均NLL、Categorical Brier、ECE10分别增加0.0474405613、0.0031583317、0.0318118409。均值是两次完整运行指标的算术平均，不是集成或新增独立样本，也不是合并概率后的ECE。

0.8B seed2的choice正确218→212/826，score正确12→11/36，long_policy正确42→28/200；总体收益掩盖了部分子任务退化。ordinal误差改善不代表exact accuracy改善。两个seed均不得根据TEST结果重新选择。

冻结口径：700记录、1088有序问题、134不同输入/不同gold判别对、43对候选顺序变化；全66重叠分层和负案例保留。一致性NOT_MEASURED；准确率与判别对不是不变性一致性指标。实验在已知公共TEST上开展，属于探索性描述，不能据两seed作显著性、机制或业务就绪判断。训练/预训练重叠未知。

本地full-label、T=1、Categorical Brier、Noul scalar Brier等协议分列，不与发布者原生端点或温度混合。每个模型页给出完整指标和限定条件。未改评测样本、阈值、模型选择或训练步骤。

[0.8B获审完整结果与两seed均值](RC1-K1-Hard-Transfer-08B-TEST) · [当前执行计划](Research-Status-and-Plan) · [预注册协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-K1-EXISTING-HARD-TEST-2026-11-09.md)

修订说明：本次以当前矩阵替换早期2/8快照；既有seed3数值不变，新增独立验收的0.8B/2B/4B seed2与固定双seed均值。历史过程与旧缺失状态不再作为当前事实。
