# 2B DEV72 原生分片验证

2026-11-03当前结论：已在chip6实际完成并通过1893项独立检查。72项全部新计算、复用0项；完整248320维FP32 logits、输入/mask及typed算术与该模型自身参考零容差一致，原稀疏源序号至159与合并顺序完整。

| 项目 | 冻结定义 |
| --- | --- |
| 模型 | 固定Qwen3.5-2B-Base，无LoRA |
| 数据 | 原TRAIN-derived DEV72、三类型各24问；保留原prompt/候选、稀疏源序号和全局顺序 |
| 执行 | chip6，两个36问逻辑分片顺序执行，72项新的模型forward |
| 数值 | FP32、HF32 off、batch1、max4096、零容差；不读TEST标签 |
| 参考 | 已完成的2B reference/repeat/adapter三路径216forward、144组精确比较；参考HOST-PLAN与operand contract分别绑定 |
| 对照 | 每项全248320维logits、input/mask及typed读出精确对照2B参考；缺失/重复/乱序/错误身份必须拒绝 |
| 资源 | chip6最近实际2B reference release；真实claim在锁内检查当前所有权、代次和适用队列优先级 |
| 异步 | 保留detached容器、Ceph日志/心跳/终态/逐项恢复；释放后无设备CPU合并验收 |

该工程工作服务于survey defect11/12的测量完整性。无约束最优是分片与原参考语义完整一致并减少后继评测成本；直接重放旧结果是退化解，须核验真实新forward、commit来源及执行身份。保持原零容差，不根据结果调整阈值。

PLAN SHA256 eb281152831ec8713ec5a18edb12484ad55ccaac2e4fb1bb8996dd70d113cd43；参考结果收据SHA256 0c1c2b35885d9433e50b76dbeb1caa28eb9ceb923bcc2205a7a2e2d0537387f8。26项作者CPU测试通过；完整独立包审查通过26tests/101包检查/41生命周期反例，实际host及无设备预检通过。

仅允许本次单卡分片等价验证。没有多卡等价、吞吐提升、TEST质量、训练收益或科学门禁结论。后续同负载性能与条件双卡需要各自配置及准入。

实际容器d4b700258f36c84e691bce5fa4fe6f70cddc6010d7e16df0f91c2177108cd88e于11:55:08.59657226 UTC启动、11:56:02.89991171退出0，释放及宿主终态先于CPU消费。reference HOST-PLAN与operand contract两种身份已分别核验。结果收据SHA256 e3031d175ed79fb76dfd08ee5d69264db5940241321ef66c807d2be2f0278771。

更正：一次启动核验时receipt尚未出现，是异步宿主校验窗口；实际receipt晚于transport成功约26.9秒，不是派发失败，没有重复启动。独立验收器最初将有序per-item hash列表误当标量，已按真实schema修正并保留失败；未改变实验。
