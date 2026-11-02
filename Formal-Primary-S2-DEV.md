# 正式 primary_s2 DEV：成功前驱后自动接续

2026-11-02 启动前登记已完成。guard watcher已启动并处于`waiting_successful_training`，CPU队列也已独立启动；尚未claim chip1或产生DEV结果。目的：为已完成训练的Qwen3.5-0.8B-Base K1 seed2获取完整DEV/calibration/Track T证据，按既有正式顺序等待samechip_s2训练成功释放chip1；不读取训练候选TEST，不改变正式角色或指标。

人口、模型、未合并adapter、scorer与阈值沿用冻结规范：11个K cell、Track T r3既定来源/角色，float32/rightpad/HF32关闭、budget16384、shard0/1。检验训练效果及输入使用/稳定性假设，允许不提升或控制失败；退化解仍由既定QO、PT、空输入与K0控制排查，不用总体准确率替代成对一致性。

守护器v4在资源claim锁内复核成功前驱、真实容器退出、3116步、模型/adapter/命令/设备及释放代次；缺失、非零、不确定或竞争占用不启动。watcher事件唤醒、600秒兜底，独立CPU消费者等待完整终态，Ceph持久证据和恢复命令。启动意图先于spawn，不能因观察超时重复运行。

独立继承模型审查通过（非Astra）：154项回归与24项独立检查，63个spec依赖一致；仅输出路径变更，正式primary_s2/seed2/chip1与数值协议不变。FDG-1路径错误和FDG-2双启动缺陷已分别由真实接口/双进程重放验证修复，旧v2/v3不激活且保留。

配置SHA `d24fc24733efbfac07d23dda67163df83e258613bc7d19df39918ea3331b3b26`；execution `ce7a99ae3b07cd3c38c0633abb353bc15bcf7cabce481e9f6d62cab79cdbb646`；CPU队列 `a63a67ec55ade57ab7905e818e4ed0c5c45fe56116a7abc01219c37dab1c2a29`；审查 `30f53f733fea9d80f71624befbd7356cea93371d8e090578093bf0fc05b2b336`。启动watcher不等于NPU已开始；完成与资格须由后续真实终态和独立结果审查证明。

实际启动：guard watcher PID `2378833`，CPU watcher PID `3990507`；两者命令和配置哈希已核对。guard digest 明确为 `waiting_successful_training`，因此没有在仅设备空闲时启动后继。
