# 0.8B 半学习率 DEV 对照

**状态：科学协议已预注册，配置候选与启动集成正在 CPU 审查；未领卡、未运行。** 固定 engineering-base-rc1，复用已有镜像、模型、TRAIN/DEV 及同种子基线读数。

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

工程候选新增明确的学习率配置及检查点身份，原K1默认路径保留；CPU候选已通过独立限定审查：4项原测试、6项独立测试通过。训练资源控制器已交付并通过5项生命周期测试，双种子CPU比较命令已交付并通过4项端到端测试；真实终态接口、独立容器名和设备映射已修正，推理命令生成器8项测试及CPU消费器10项测试复跑通过；两份主机配置限定物理0/1，完整集成正在独立审查，尚未放行执行。科学预注册不等于可执行包已就绪。NPU未来运行结束后释放资源，CPU评分和评审异步接续。

[预注册](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-HALF-LR-DEV.md) · [已验收DEV证据](RC1-Small-DEV-Conclusions) · [任务队列](Experiment-Queue-and-Dependencies)
