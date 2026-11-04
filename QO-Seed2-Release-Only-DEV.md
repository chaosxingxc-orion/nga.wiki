# QO seed2 正式 DEV：独立数据依赖与资源释放依赖

当前状态（2026-11-04 13:46 UTC核验）：QO seed2 DEV/calibration 已完成，结果工程完整性独立验收通过；未读取 TEST，未采用为正式成员。目的与协议已在启动前登记。

任务及评测人口沿用原 QO 正式 DEV 登记：Qwen3.5-0.8B-Base 加 QO seed2 自身训练 adapter，DEV/calibration，Track K/T，rightpad FP32、HF32 off、token budget16384、record-grade，单卡chip3。任务定义、指标、阈值、数据拆分与原预注册保持一致；不读取候选TEST。

本版仅修复资源调度依赖：QO 自身训练必须真实成功，PT2 attempt1仅作为chip3的物理前驱，允许其exit1但必须有真实释放、精确claim及容器代次和明确重建来源。PT2失败不是QO科学证据。旧冻结包不改；前驱未释放、代次变化或设备活跃时拒绝。

执行流程已完成：独立审查→NPU 释放→CPU 报告。使用原预注册的 DEV/calibration、Track K/T、rightpad FP32、HF32 off、token budget 16384、record-grade 和单卡 chip3；未读取候选 TEST。新执行计划 SHA 15b9236dbe63479cacabb5f13d752210947e222ceba3d4684852d8dade5f9da7，结果与独立审查证据保存在本地 review 目录。

独立结果（工程验收）：decision-v7/dev **507/1264 = 40.110759%**；transfer-v4/dev **291/656 = 44.359756%**；decision-v7/calibration **479/1148 = 41.724739%**。该控制使用 drop input，数值不是业务模型性能结论；`adoption_candidate=false`，正式资格仍为 7/9。
独立审查更正：CPU watcher应在本地主机启动，以便调用已配置的ssh npu检查实际容器；NPU guard在175启动。root先持久化CPU一次性启动意图，核实服务后再启动guard，不重发不确定启动。25原测试、15独立检查、44指纹通过；接受回执SHA256 c1fa34cb46028502784d8132afe6400c5dfd1a5b4af6ebb46c1b454adb2619fc。
