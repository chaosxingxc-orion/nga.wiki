# 0.8B 半学习率 DEV 对照

**状态：两seed训练3116步完成；两路DEV推理、CPU评分、配对分析和Astra对抗审查均完成。该探索是限定范围的负 DEV 结果，不支持预注册的整体收益。** 固定 engineering-base-rc1，复用已有镜像、模型、TRAIN/DEV及同seed基线。

| 维度 | 固定设置 |
| --- | --- |
| 模型与种子 | Qwen3.5-0.8B Base，seed2、seed3，各单卡，重新从Base训练 |
| 唯一科学变化 | K1峰值学习率1e-4→5e-5；OneCycle初始与最终学习率同比缩放 |
| 训练 | TRAIN15,576，终端3,116步；LoRA r16/alpha32/dropout0.05及其余设置保持一致 |
| 对照 | 相同种子的已验收K1终端模型；直接复用保存的DEV基线 |
| 评测 | decision DEV1,264、transfer DEV656、calibration1,148及既定控制；FP32/rightpad/HF32关闭 |
| TEST | 本探索不访问TEST；当前TEST结果不用于选择配置或调整阈值 |

问题来自已验收DEV：0.8B迁移准确率提高，但NLL和ECE出现退化，PAWS等子任务也有损失。本实验检验学习率减半能否改善可靠性并保留判别能力；完成后的联合结果未支持该假设，不能据此证明过度训练是原因。

完整预注册包含两种子概率指标改善、clean准确率保留、逐source及NOTA判别控制等联合条件。所有条件在模型运行前固定，失败或负面结果完整保留；没有早停、挑种子、挑检查点或自动调参阶梯。该探索使用已知DEV，不能称作未见测试泛化结论。

## 执行完成情况

| seed | DEV推理结束（UTC） | CPU评分结束（UTC） | 推理退出→评分启动 | 状态 |
| --- | --- | --- | ---: | --- |
| 2 | 2026-11-07 04:15:42 | 04:15:56 | 10.070133秒 | 两阶段exit0，资源release有凭据 |
| 3 | 2026-11-07 04:17:31 | 04:17:44 | 7.946902秒 | 两阶段exit0，资源release有凭据 |

时间由保留容器的终态时间戳脚本计算；评分容器生命周期分别3.541374/4.284165秒，不含随后完整两seed配对比较和独立审查，不能把这些时间当成全部分析成本。

证据根目录：175 `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h1-dev-final-composition-20261107/runtime`，每seed的`infer/terminal.json`、`score/terminal.json`、`infer/cpu-handoff.json`和对应release。向量在`outputs/full-h1-0p8b-sN/result/trackk`。推理和评分终态不等于五项合取标准通过。

CPU消费者复用原同seed K1 DEV，核对概率指标、准确率、PAWS/emotion/SciQ、NOTA与控制；未增加TEST访问、未挑seed、未改阈值。Astra独立审查完成（305项检查），授权发布以下限定负结果。

## 结果与判定

| 指标 | seed2 H1 / K1 | seed3 H1 / K1 | 两seed等权变化 | 注册要求 |
| --- | --- | --- | ---: | --- |
| transfer NLL | 1.002615258 / 0.996266452 | 1.018387898 / 1.039687382 | -0.007475339 | ≤ -0.02 |
| transfer ECE10 | 0.182794774 / 0.191210211 | 0.186799224 / 0.189763135 | -0.005689674 | ≤ -0.01 |
| transfer candidate-sum Brier | 0.536953804 / 0.514291943 | 0.544307568 / 0.536700158 | +0.015134635 | 不恶化 |

五项合取标准为 **false / false / false / false / true**：概率阈值、Brier与准确率限制、PAWS/emotion/SciQ保留均未通过；clean优于保留控制成立，但控制与NOTA联合条件因NOTA退化未通过，仅两seed终态及面板完成。具体负面项包括 seed2 transfer 418/656 对 K1 425/656、seed2 NLL 与 Brier 恶化、seed3 SciQ 71/80 对 K1 72/80，以及 transfer NOTA both-right 两 seed 均下降。

结论仅适用于已注册的0.8B、两seed、DEV人口和半学习率探索，不支持整体收益，不证明过度训练机制，也不外推到TEST。模型/检查点payload沿用已接受的托管回执，Astra审查未重新哈希payload；这是明确限制。证据：本地 `.local/releases/engineering-base-rc1/tasks/science/h1-completed-dev-{analysis,review}-20261107/`，其中 `VERDICT.json` 为 `ACCEPT_SCOPED_NEGATIVE_DEV_PUBLICATION`、305项独立检查通过。

审查还保留以下边界：constant控制未在本次CPU分析中重新用TRAIN拟合；K1的NOTA/permutation沿用固定且已验收的归档；检查点摘要兼容替换属于托管回执复用，不是独立payload验证；派生命令视图不等于历史发出的原始命令，后者已另行核对。适配器的一般等价性未获接受。原始 `scientific_acceptance=false` 和各失败标志保持不变，结果可发布不等于收益成立。

[完整比较JSON](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-Half-LR-DEV-comparison.json) · [摘要JSON](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-Half-LR-DEV-summary.json) · [最终审查](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-Half-LR-DEV-review.json)。JSON保留原精度；比较字段 `k0_*` 在此明确指同seed已训练K1终端模型，并非Base。原比较SHA256：`abc2fc28bf3cacb766af1b7d7e069179ed0ebc4a56060e24c2f3de31cb4424aa`。
