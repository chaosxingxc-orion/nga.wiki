# 0.8B 半学习率 DEV 对照

**状态：两seed训练3116步完成；2026-11-07两路DEV推理及CPU评分均exit0，释放回执已核对。完整预注册比较正在CPU消费，尚无科学收益结论。** 固定 engineering-base-rc1，复用已有镜像、模型、TRAIN/DEV及同seed基线。

| 维度 | 固定设置 |
| --- | --- |
| 模型与种子 | Qwen3.5-0.8B Base，seed2、seed3，各单卡，重新从Base训练 |
| 唯一科学变化 | K1峰值学习率1e-4→5e-5；OneCycle初始与最终学习率同比缩放 |
| 训练 | TRAIN15,576，终端3,116步；LoRA r16/alpha32/dropout0.05及其余设置保持一致 |
| 对照 | 相同种子的已验收K1终端模型；直接复用保存的DEV基线 |
| 评测 | decision DEV1,264、transfer DEV656、calibration1,148及既定控制；FP32/rightpad/HF32关闭 |
| TEST | 本探索不访问TEST；当前TEST结果不用于选择配置或调整阈值 |

问题来自已验收DEV：0.8B迁移准确率提高，但NLL和ECE出现退化，PAWS等子任务也有损失。学习率减半能否改善可靠性而保留判别能力仍待实验；这些观察不能证明过度训练是原因。

完整预注册包含两种子概率指标改善、clean准确率保留、逐source及NOTA判别控制等联合条件。所有条件在模型运行前固定，失败或负面结果完整保留；没有早停、挑种子、挑检查点或自动调参阶梯。该探索使用已知DEV，不能称作未见测试泛化结论。

## 实际执行与下一步

| seed | DEV推理结束（UTC） | CPU评分结束（UTC） | 推理退出→评分启动 | 状态 |
| --- | --- | --- | ---: | --- |
| 2 | 2026-11-07 04:15:42 | 04:15:56 | 10.070133秒 | 两阶段exit0，资源release有凭据 |
| 3 | 2026-11-07 04:17:31 | 04:17:44 | 7.946902秒 | 两阶段exit0，资源release有凭据 |

时间由保留容器的终态时间戳脚本计算；评分容器生命周期分别3.541374/4.284165秒，不含随后完整两seed配对比较和独立审查，不能把这些时间当成全部分析成本。

证据根目录：175 `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/h1-dev-final-composition-20261107/runtime`，每seed的`infer/terminal.json`、`score/terminal.json`、`infer/cpu-handoff.json`和对应release。向量在`outputs/full-h1-0p8b-sN/result/trackk`。推理和评分终态不等于五项合取标准通过。

CPU消费者复用原同seed K1 DEV，核对概率指标、准确率、PAWS/emotion/SciQ、NOTA与控制，不增加TEST访问、不挑seed、不改阈值。科学结果需独立审查后发布；无关NPU任务无需等待本分析。
