# Open-Jev E41 显存优化：已验收的限定结论

2026-11-09独立审查接受E41 v3两项历史工程结果（PASS_SCOPED_RETAINED_RESULTS）。本次只复核保存产物，没有重新调用模型。原实验每项单卡，各模式重复两次。

| 模型／固定输入 | 完整候选形状 | 模式 | 峰值allocated GiB/卡 | 峰值reserved GiB/卡 | 状态 |
| --- | --- | --- | ---: | ---: | --- |
| Open-Jev-2B／8409 | 24×3480 | original | 12.526001930 | 14.142578125 | 两次读数相同；限定验收 |
| Open-Jev-2B／8409 | 24×3480 | L1 | 10.914671421 | 12.857421875 | 两次读数相同；限定验收 |
| Open-Jev-2B／8409 | 24×3480 | L2 | 11.916470528 | 13.503906250 | 两次读数相同；限定验收 |
| Open-Jev-2B／8409 | 24×3480 | L1L2 | 10.884640217 | 12.857421875 | 两次读数相同；限定验收 |
| Open-Jev-9B／4200 | 15×186 | original | 15.520147800 | 17.572265625 | 两次读数相同；限定验收 |
| Open-Jev-9B／4200 | 15×186 | L1 | 15.409601688 | 17.570312500 | 两次读数相同；限定验收 |
| Open-Jev-9B／4200 | 15×186 | L2 | 15.520147800 | 17.572265625 | 两次读数相同；限定验收 |
| Open-Jev-9B／4200 | 15×186 | L1L2 | 15.409601688 | 17.570312500 | 两次读数相同；限定验收 |

每个模型的四组重复比较及六组变体对原实现比较，共10/10完整保存输出精确一致；两模型共20/20。复核包含保存logits、原生概率、wire答案／概率／置信度等字段，并检查候选顺序、向量完整性、非有限值与signed zero。结论针对保存的序列化输出，不代表未保存的中间张量或重新运行的NPU结果。

L1删除已不再使用的早期／三角中间变量；L2在递归循环后删除输入与中间变量。独立AST核对确认只插入预注册的Delete语句，去除这些语句后与原生算术AST相同；算术顺序、矩阵表达式及C64保持不变。

组合L1L2使2B allocated减少1.641361713 GiB、reserved减少1.285156250 GiB；9B分别减少0.110546112 GiB和0.001953125 GiB（2 MiB）。**9B的L2单项allocated与reserved均无收益。** 全部数值是单卡inclusive峰值，不是纯权重大小，不能再叠加baseline显存。

原协议保留BF16未合并SDPA基座、FP32 head、完整候选batch、global padding和各自发布温度。两个输入的结果不能证明全形状内存可行、实际逐阶段释放、通用吞吐提升或完整JEVal准入。历史chunk8数值不一致仍有效，两个Open-Jev×JEVal单元继续为`blocked_numerical_admission`、`metrics=null`。参考覆盖仍为36/38，不因本次工程结果验收增加。

后续复用这些已完成实验，不重复运行相同案例。2B最大形状的storage/workspace等内存界仍未闭合；9B小输入上的收益也不推翻既有最大形状条件性排除。该CPU审查不作为H2或K1 hard的前置依赖。

独立审查完成518项检查、0失败，核对96个引用文件。审查脚本重算逐项保存输出比较、原生概率归约、显存与控制读数，并包含数值变化、截断、候选错序、signed zero和非有限值反例；没有读取原始日志或TEST文本／标签。主会话复核最终五份交付文件指纹及发布表的显存差值。

证据位置（过程材料仅本地保留）：

- 独立审查：`.local/releases/engineering-base-rc1/tasks/science/reference-e41-retained-result-20261109-review/`，含VERDICT、CHECKS、CALCULATIONS、SOURCEPINS及HANDOFF。
- 2B产物：`/mnt/cephfs/xingchao/experiments/jev/reference_inference/e41_lifetime_openjev2_long_20261031_v3/`。
- 9B产物：`/mnt/cephfs/xingchao/experiments/jev/reference_inference/e41_lifetime_openjev9_short_20261031_v3/`。

独立VERDICT SHA256：`fc6d3c3e8f97b33a00c94a02d4244a7e8be42998339909d37286e17e83e3d152`。

修订说明（2026-11-09）：补齐这两项历史实验的独立结果验收；历史预注册、运行读数与失败记录均保留，不改写为完整JEVal通过。

当前参考缺口处置：2026-11-09独立源码审查确认，现有接口和保存源码不能建立完整存储归属／释放观察，也不能给出255×2156（padding2176）的完整workspace、reservation、fragmentation、delayed-free上界。2B可运行性保持UNKNOWN，上界null。停止继续扩展该观察器路线；这不等于证明所有原生实现不可行。只有取得固定版本的实际分配器语义和eager GDN／MLP／SDPA调度依据，或有明确无设备分配保证的完整阶段规划接口后，才重新评估。该处置经过213项独立检查、0失败，不改变E41已验收结果，不阻塞H2／K1。
