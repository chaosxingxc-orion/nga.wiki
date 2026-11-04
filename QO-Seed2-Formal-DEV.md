# QO seed2 正式控制 DEV

当前执行核查（2026-11-04 00:38 UTC）：QO DEV精确目标容器不存在；前驱PT2保留容器已于11月3日13:39:17 UTC退出1。Ceph仍不可读，终态与释放凭据未知。以下12:09启动和12:13服务验收是历史事实；不能确认guard当前存活，不绕过前驱成功门槛启动。

2026-11-03 最近已验证状态：QO seed2训练、独立postrun和执行包审查完成。12:09:09 UTC已启动受保护DEV等待服务与独立CPU报告队列；12:13:14独立29项检查确认真实进程、精确命令/环境和持久启动凭据。guard等待当前PT seed2成功结束及真实释放，CPU等待评测产物；QO DEV尚未占卡或开始推理。

目的：按既有R3预登记核验question-only训练控制，使正式训练收益能够与忽略输入的退化路径区分。继承原控制定义和门槛，不新增科学假设。既有参考指标补充将此判别对照关联至defect1/17，并为5/16的置信失效提供背景；本实验不直接证明拒答、菜单不变性或未知检测。

无约束准确率最优可来自标签查表，忽略业务input也可能利用问题先验。QO正是既定退化控制；完整input、question-only、empty-input及constant比较与clean准确率门槛保留，任何一致性结论仍使用原决策级配对协议，不以总accuracy替代。

| 项目 | 固定设置 |
| --- | --- |
| 模型身份 | 正式QO seed2候选，question-only/drop-state训练身份保留 |
| 训练证据 | 3116steps完成；372个有限FP32张量、186LoRA对；1060项独立postrun检查通过 |
| 评测 | 原R3 TrackKT，decision-v7/transfer-v4 DEV及calibration；不使用候选TEST |
| 数值 | FP32、rightpad、HF32 off、token budget16384，原指标/阈值/数据划分不变 |
| 来源 | 原27份评分源码及15份输入保持原字节，仅执行源码副本与输出路径迁移 |
| 芯片 | chip3，候选属于QO；资源前驱是当前PT seed2真实容器代次 |
| 依赖 | 独立包审查及host验证→配置化guard等待PT真实成功终态/release→锁内重新核验→QO DEV |
| 异步 | NPU推理与CPU选择性报告/独立验收分离；600秒脚本等待，无智能体高频轮询 |

CPU binder计划SHA fb305ddeaa1caad75bfeb7cb3c5855b78ed7ecb912c21e51fb1d6b0cb9b0b5ec。受保护包CONFIG SHA57f0a33ca6dab326f80114cc168578b85e2c1ea6093ba7f8409007c9ac8349ea，execution SHA56a430d16951299a9cd528cadbd232c301891eaa5418613477c453a7883c0696。精确版本若经审查修复，将保留旧包并登记新指纹。

新窄适配器显式区分control训练前驱与普通formal训练，不修改旧validator来伪装角色；未来release尚未产生，不填假hash，不沿用QO旧release抢占正在运行的PT。当前不授候选TEST、整场资格或科学结论；普通独立审查不冒称指定Astra/Fable。

部署接受：目标主机186份只读依赖可读且指纹一致，guard/CPU预检通过；guard PID3111488、CPU PID3111491。事件唤醒加600秒回退，独立验收SHA256 c9379c74acf6fc36567db36a9a60cea04ea7c810938f290a55908baf10307a05。v15脚本已注册该任务的guard、推理、CPU队列与终态，覆盖21个逻辑任务；旧v13/v14正常退出。服务接受不等于PT释放、QO推理完成或科学资格。
