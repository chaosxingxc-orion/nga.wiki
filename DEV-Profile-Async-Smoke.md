# DEV profiler 采集与解析分离验证

登记与状态更新，2026-11-03。**采集→释放NPU→独立CPU完整解析已成功；逐forward具名范围覆盖仍未证明。**

原1024问性能实验中，同步CPU解析约1003.64秒期间容器继续占用NPU。本实验验证能否在raw采集持久化后释放设备，再由独立无NPU的CPU容器解析；不研究模型精度或声称forward提速。

| 项目 | 事前定义 |
| --- | --- |
| 人口 | 原固定profile面板的首个完整32问chunk，原顺序和shape；全部七阶段，禁止按分数挑选 |
| 模型/数值 | 原0.8B Base+formal primary_s2 adapter，fp32/rightpad/HF32关闭/budget16384 |
| 数值门槛 | 编码、raw数组、argmax、tie全等；不同即失败 |
| 设备 | 新smoke单卡chip6；不改变正式角色与控制队列 |
| 采集 | 固定Ceph目录，handler analyse_flag=False；stop/finalize后manifest+report+terminal |
| 接续 | 原claim对应成功释放后启动CPU独立容器；原raw只读，复制到独立输出后解析，无NPU devices |
| 完成 | 采集终态、释放、CPU终态与必需导出哈希均绑定到本代；trace覆盖另行核验 |
| 恢复 | 采集仅fresh attempt1；CPU已失败且实际退出后可显式attempt2，禁止自动超时重启 |

拒绝条件包括raw不完整/篡改/外来路径、错误终态退出码、外来CPU plan/attempt/report、导出缺失/哈希不同和重复启动。成功终态证明生命周期与指定产物完成；不等于全量trace覆盖、质量收益或生产提速。

v3独立审查发现采集report→manifest与CPU完成代际绑定缺口；v4已修复，自测15项及原88项检查通过，独立15测试/88原检查/18附加反例及host预检全部通过。启动凭据SHA `df5b169ae19442d206e6a5725ce519e65000b4397e446f44593286a66402ad12`，真实继承模型审查非Astra，仅smoke。v4计划SHA `b1770ee475a977b2b56534e2e68f555cfc14d0cb144059e1c4db53533c83693f`。无TEST或科学资格。

2026-11-03 状态更正：先前“05:00现场running”的启动观察不能作为该时刻的完成状态。现已交叉核对终态与保留容器：采集容器`565b0d61cbfe`于04:59:27 UTC退出0，04:59:30写入与原claim绑定的release；CPU容器`0d9f4f6e77f7`于05:00:00启动，没有NPU设备映射或特权，于05:00:35退出1。两侧运行终态与host终态一致，COMPLETE不存在。释放先于CPU解析启动成立；解析产物和完整trace覆盖未验收。保留原采集，先诊断失败，不重复占卡采集。

2026-11-03 修复结论：固定镜像的真实离线入口为`torch_npu.profiler.profiler.analyse`。新 CPU-only 续解析包 v3 保留旧采集、失败 attempt 和源码，只读复用同一 raw。独立116检查/8测试及无设备真实API探针通过，允许一次 fresh 续解析；计划SHA `b736fedc5b3e9599648566acc797336d7a54c5b494f1a2f681a1e40f43a177b8`，审查凭据SHA `e97a9e1fcc2d70815247ecd702b8267317b7a236bb8850610aced7b2339832ec`。不重新占NPU采集，完成后另验导出覆盖。

续解析容器`735af87f5ac9`启动观察为running，devices=[]、privileged=false，镜像匹配。随后两个终态均退出1，实际保留容器亦退出1，COMPLETE不存在。2026-11-03更正：续解析仍失败，摘要指出CANNExportParser/Analyze/Timeline失败，缺少kernel_details.csv；正确Python入口已调用，但不能认定完整离线解析可用。原始采集保留、NPU早已释放。后续限定诊断已完成，结论如下。

## CPU 环境诊断结论（2026-11-03）

三次无设备、非特权容器对照表明：不挂载 host driver/sbin/install.info 时，直接 CANN 导出退出0（9.024秒）；恢复该组挂载并导入 torch_npu 时退出255（22.019秒），报 driver 平台初始化失败；移除该组挂载并保持 torch_npu、环境和长路径时，再次退出0（9.022秒）。三项挂载作为一组测试，尚未定位到某个单独文件。

这支持在新的 CPU 续解析包中移除该组 host 挂载，继续复用原 raw、固定镜像与正确 API。直接导出成功尚不能证明完整 torch_npu 解析和 trace 覆盖成功；v4 修复正在准备，精确审查后再运行。无需重新占 NPU 采集。原失败代次完整保留。

完整CPU续解析v4已获独立171项检查/9测试通过；计划SHA `2dafcbdac749fd2807d1d906ff14dcb90c169cf59ef28198b5fdd4c29251aa40`，凭据SHA `98e49d5b2b14619ea94dc444f03f88c349545a7141944dc35db87e5700ce40ed`。准许无设备运行完整解析；完成后另审trace覆盖。此处记录执行准入，不代表解析已经成功。

v4实际启动：保留容器 `c0ef0cad1a3e73420ddfbe2e5b2de483ee71fc1e5c15507af9369c1b1418f3be` 已观察为 running，devices=[]、privileged=false、AutoRemove=false、镜像匹配。Docker StartedAt为2026-11-03 06:06:48 UTC。完整解析与覆盖仍待终态验收。

## 当前验收结论（2026-11-03）

CPU v4实际退出0，host/parse/COMPLETE同代成功；原58文件未变。七阶段各32问数值、argmax、tie全等；188365个框架算子与38329个设备任务导出对齐。父会话复核45项证据及实际保留容器成功退出。完整analyse调用14.250851秒，此32问负载不可与旧1024问解析时间作提速比。

原始数据未记录forward/ProfilerStep具名范围，不能证明三个forward各自完整覆盖，coverage_adjudicated=false保持。下次前瞻性能采集增加稳定范围标记；本次已建立释放设备后独立解析的功能基线，无须重跑正式评测补历史标记。
