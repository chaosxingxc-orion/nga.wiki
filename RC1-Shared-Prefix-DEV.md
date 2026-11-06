# 共享前缀 DEV 效率实验

状态：CPU准备完成，卡4配置已确定；具体启动集成复核中，尚未启动NPU。固定engineering-base-rc1，复用已验收数据、模型、镜像。

|项目|设置与判断标准|
|---|---|
|目的|验证复用候选共同前缀能否降低评测耗时，同时保留完整候选分数|
|模型|Qwen3.5-9B Base + seed2的3116步adapter；FP32，HF32关闭|
|数据|decision-v7 DEV物理行33–96，64题×3条件=192条件，全部候选|
|比较|冻结rightpad评分器 vs 共享前缀；每路预热一次、交替进行三对计时|
|数值|完整有序分数；最大绝对误差≤0.001 nat；报告全部翻转，参考top gap>0.002的翻转判失败|
|效率|数值通过且三对原始可比wall time均降低，才支持此范围内收益|
|资源|175单卡4；保留0–3供27B；CPU准备完成才领卡，执行后释放|
|当前结论|仅CPU准备和runner检查通过，尚无NPU数值／速度结果|

[完整预注册与精确配置绑定](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-SHARED-PREFIX-DEV.md)。这是独立DEV诊断，不改变现有TEST人口和评分口径，也不阻塞TEST结果分析与发布。
