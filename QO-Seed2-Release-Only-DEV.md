# QO seed2 正式 DEV：独立数据依赖与资源释放依赖

前瞻登记：2026-11-04。新执行包已独立审查通过，尚未占卡或启动。

任务及评测人口沿用原 QO 正式 DEV 登记：Qwen3.5-0.8B-Base 加 QO seed2 自身训练 adapter，DEV/calibration，Track K/T，rightpad FP32、HF32 off、token budget16384、record-grade，单卡chip3。任务定义、指标、阈值、数据拆分与原预注册保持一致；不读取候选TEST。

本版仅修复资源调度依赖：QO 自身训练必须真实成功，PT2 attempt1仅作为chip3的物理前驱，允许其exit1但必须有真实释放、精确claim及容器代次和明确重建来源。PT2失败不是QO科学证据。旧冻结包不改；前驱未释放、代次变化或设备活跃时拒绝。

预期流程：独立审查→root启动无设备CPU watcher→root启动guard→锁内资源核验→detached保留NPU容器→真实释放→CPU报告。监控事件/600秒，原数值评分源码及人口不变。新执行计划SHA 15b9236dbe63479cacabb5f13d752210947e222ceba3d4684852d8dade5f9da6，guard配置SHA e45d14c9bfc4e31d57144720b5c667ea95accf43acfd7bb92c9c592b1220dba7。数值结果未产生，不能报告性能改善或科学接受。

独立审查更正：CPU watcher应在本地主机启动，以便调用已配置的ssh npu检查实际容器；NPU guard在175启动。root先持久化CPU一次性启动意图，核实服务后再启动guard，不重发不确定启动。25原测试、15独立检查、44指纹通过；接受回执SHA256 c1fa34cb46028502784d8132afe6400c5dfd1a5b4af6ebb46c1b454adb2619fc。
