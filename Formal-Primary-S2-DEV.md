# 正式 primary_s2 DEV：成功前驱后自动接续

## 2026-11-03 状态更正

该 DEV 已实际完成。guarded v4 在 chip1 于 2026-11-02 17:46:13 UTC 启动，23:25:18 UTC 结束，退出码为 0；随后写入资源释放证明。CPU selection 报告已生成，SHA256 为 `396fb838c24e6c7a4f4eef4a637083bdcebb3fe7afe676475efdf6e2fc13bd7a`，但报告明确 `scientific_acceptance=false`，范围是 development/selection-half evidence。继承模型独立结果重建已完成，与原报告逐字节一致；decision DEV 为 1048/1264（82.911392%），transfer DEV 为 423/656（64.481707%）。该核验不授予候选资格或开放训练后 TEST。

本次更正取代旧页的等待状态，启动前目的与协议保持。独立训练来源审查已完成，冻结review已注入后继handoff，samechip_s2 DEV现已按既定chip1顺序启动；这两步不能由本次 primary_s2 DEV 报告替代。

## 目的与冻结协议

2026-11-02 启动前登记已完成。目的：为已完成训练的Qwen3.5-0.8B-Base K1 seed2获取完整DEV/calibration/Track T证据，按既有正式顺序等待samechip_s2训练成功释放chip1；不读取训练候选TEST，不改变正式角色或指标。

人口、模型、未合并adapter、scorer与阈值沿用冻结规范：11个K cell、Track T r3既定来源/角色，float32/rightpad/HF32关闭、budget16384、shard0/1。检验训练效果及输入使用/稳定性假设，允许不提升或控制失败；退化解仍由既定QO、PT、空输入与K0控制排查，不用总体准确率替代成对一致性。

守护器v4在资源claim锁内复核成功前驱、真实容器退出、3116步、模型/adapter/命令/设备及释放代次；缺失、非零、不确定或竞争占用不启动。watcher事件唤醒、600秒兜底，独立CPU消费者等待完整终态，Ceph持久证据和恢复命令。启动意图先于spawn，不能因观察超时重复运行。

独立继承模型审查通过（非Astra）：154项回归与24项独立检查，63个spec依赖一致；仅输出路径变更，正式primary_s2/seed2/chip1与数值协议不变。FDG-1路径错误和FDG-2双启动缺陷已分别由真实接口/双进程重放验证修复，旧v2/v3不激活且保留。

配置SHA `d24fc24733efbfac07d23dda67163df83e258613bc7d19df39918ea3331b3b26`；execution `ce7a99ae3b07cd3c38c0633abb353bc15bcf7cabce481e9f6d62cab79cdbb646`；CPU队列 `a63a67ec55ade57ab7905e818e4ed0c5c45fe56116a7abc01219c37dab1c2a29`；审查 `30f53f733fea9d80f71624befbd7356cea93371d8e090578093bf0fc05b2b336`。本次执行完成不等于正式资格通过。

实际保留容器 `601b73ce1d48b22d483f5bc2cc39ec5c8b127bfa7f642e6ed0de7351d8639cfd`。guard 和 CPU watcher 已正常退出；原始启动记录、终态和逐项产物保留于 CephFS，不在本页重复过程日志。

结果边界：实际独立核验覆盖每份 148,542 条来源读出，并另行复算 9,516 条 Track K 决策；不是指定 Astra/Fable 审查。B2 selection 10 个单元中 5 fail、1 pass、4 void，不能用主指标掩盖诊断失败，也不能把全部 B2 单元通过发明为 first-K1 新门槛。PT B-4 还需独立 R0 配置评分，完整科学裁决仍依赖全套成员。核验依据：本地 `completed-formal-dev-independent-current.md/json` 及其指向的 Ceph 持久重建产物。

## 完整成员证据验收（2026-11-03）

primary_s2已在v6消费者的原读取边界中通过完整`member()`，包括历史预启动审查来源与时间顺序、训练/评测生命周期、完整报告逐字节重建及training_lineage。410项输入前后哈希核验通过；独立审查用实际父/子会话事件及host175原retained容器重新观察认证来源，撤销review/observation认证的两个反例均被拒绝。

父会话核验后绑定成员描述SHA `fc4f6fa6fb6d44582abfd5ba7355398bf1eb7189dd93f9162b295755571abfff`；原指标和报告SHA不变。这是九成员中的一个精确成员证据接纳，尚无campaign门槛结论、训练后TEST权限或新Astra审查。旧null裁决、原历史批准与冻结v5保持；v6仅使用独立审查的两对精确源码兼容关系。
