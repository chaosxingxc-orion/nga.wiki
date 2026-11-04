# 4B 原生 DEV72 参考验证

状态：待独立最终包审查及启动。尚未占卡或运行。

目的：在4B模型上锁定原生单次typed readout与上游参考路径的数值等价，承接已完成原生公共面板释放后的工程验证；不等待公共TEST CPU质量验收。方法属于工程数值一致性验证，不主张模型训练或性能收益。

冻结人口为原DEV72，同一稀疏源序号、prompt、输入token、候选及候选顺序。每题执行reference/reference_repeat/adapter三条路径，共216次forward；FP32、HF32关闭、batch1，保存完整248320维logits、输入、mask及typed读出，零容差比对。最优退化实现可以复用保存结果，因此要求实际新forward证据、两条独立路径及原候选身份完整，不能以聚合准确率代替数值一致性。

单卡chip5；前驱为4B原生完整TEST实际容器代次、对应claim/release/launch spec/receipt。CPU验收在NPU释放后异步进行，600秒或事件监控，运行包保持冻结。

准备期更正：原family prepare错误假设旧panel LAUNCH_RECEIPT含attempt/scientific_acceptance，导致在创建目标包之前KeyError。失败记录保留。新v2只对固定旧4B source schema读取exact命令中的attempt，拒绝重复flag、错误source/attempt和额外授权字段；原receipt与原冻结源码保持原字节。新执行包待独立审查，不把旧能力审查冒充新v2接受。

不读取候选TEST；无性能、质量、科学接受结论。实际结果将在独立验收后更新。

执行包：HOST-PLAN SHA256 01cdc50f284c6486a6457f2c61342e8ee41d96d8440464be8a85920a999bf816；目标主机只读预检已通过，最终独立包审查与启动尚未完成。继承既定DEV72工程缺陷定位与原候选判别；不新增任务质量假设。
