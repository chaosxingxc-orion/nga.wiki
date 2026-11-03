# Jev 当前结论与下一阶段执行计划

## 2026-11-03 02:15 UTC：完成状态核对与下一阶段重排

现场Docker、持久终态与CPU摘要核对：正式primary_s2、samechip_s2、primary_s3、diffchip_s2四项训练均exit0。primary_s2完整DEV与PT seed3完整DEV均exit0、释放成功、CPU报告done，但报告仍明确scientific_acceptance=false，不能提前宣布训练收益或TEST资格。其余三个正式角色的训练后handoff处于REVIEW_REQUIRED，尚未接上各自完整DEV。

guarded v4实际接续成功：samechip_s2训练于11月2日17:45:17 UTC退出，primary_s2 DEV容器于17:46:13 UTC开始，约56秒（退出→下一容器开始，不是严格释放→启动指标）；DEV于23:25:18 UTC完成。PT3 DEV于22:03:33 UTC完成。两项CPU报告哈希分别为primary_s2 `396fb838c24e6c7a4f4eef4a637083bdcebb3fe7afe676475efdf6e2fc13bd7a`、PT3 `4183aee8c5b2931b3244058594b190515cf5dbb148e155b0ef50bb1a8ae702b0`，完整独立结果接受尚未完成。

9B公共TEST已于19:09:53 UTC容器exit0，CPU报告exit0。生产报告初读：总体3980/6518=61.061675%，choice1838/3002、noul1888/2835、score254/681，score MAE0.9632892804698973、归一化误差0.30922662750856583；报告SHA `a8b0e3adc00714e58364c747f21c3a9c59405c1510a224014e1b635ffeb7f8a2`。**待独立完整重算，不作为最终接受读数**；这是固定基座规模对比，不是LoRA训练收益，仍与AnyJev原生计算方法单列。

实际只有chip3和chip5两个9B工程评测容器在跑；账本chip0/1/2/4/6/7空闲。按各卡最近释放时间到本次核对累计约31卡时账本空闲（非硬件利用率测量）。持续满载要求尚未达到，主要缺口是后继准备/审查/接续，而非只需优化kernel。QO seed2仍等待chip3前驱，PT seed2排在QO之后；这些控制阻塞正式campaign，不能用PT3或已有基座TEST替代。

外部审查通道出现真实限制：profile修复复审与资格配置v4复审子会话均因接口预扣费余额不足返回403，未形成完整复审。之前显式Astra调用仅返回指令确认，也不计为审查。取消NPU预算与外部接口账户余额是不同问题；已授权本地开发、CPU核验和现有NPU任务仍可继续，不能制造缺失的独立审查收据。

下一阶段优先级：先收齐四项训练后证据并接续剩余正式DEV，同时将9B/PT3/primary_s2已完成报告独立重算；对已登记无依赖后继补齐配置化队列，记录每张空卡原因。QO/PT2按既定顺序继续，禁止擅自迁移正式角色以填卡。其次完成profile修复复审及真实host生命周期、原生标签读出NPU loader/数值验证。完整DEV与控制资格通过后才开放训练候选的相同TEST；若未通过，保留负结果并调整下一轮训练。现阶段无需重新决定模型范围或LoRA多卡训练；需要处理的是独立审查接口可用性。不能承诺整个campaign在某一固定日期完成：剩余完整0.8B DEV历史约5.7小时/次，chip2两项按既定顺序至少构成约11.4小时计算链，另加控制训练、评测与审查；不是从现在起的保证ETA。

## 2026-11-02 17:30 UTC：正式DEV自动接续已激活

guarded v4通过实际独立复审，154项回归及24项独立检查通过；FDG-1真实接口和FDG-2双进程竞态均确认修复。host175 watcher PID2378833已运行，状态为`waiting_successful_training`；独立CPU watcher PID3990507等待完整推理。primary_s2 DEV尚未开始，它将遵守samechip_s2成功释放后的固定chip1顺序。源码已推送1ea948b，启动登记和精确身份见[正式primary_s2 DEV](Formal-Primary-S2-DEV)。这次为继承模型独立审查，非Astra。

同一提交包含原生DEV72操作数探针，20项测试和26项独立检查通过，范围仅CPU源码/输入合同；真实NPU loader、生命周期与数值资格未完成。profile面板32cells/1024问从148542条记录逐字节重建一致，但独立变异发现model/adapter未绑定及candidate-selection标志未拒绝，修复前禁止启动；没有实际加速结论。资格消费者配置正继续绑定最终guarded v4输出，旧配置保留。

## 2026-11-02 16:55 UTC：9B公共基线已实际接续

chip7 已启动 Qwen3.5-9B-Base 同协议6518问公共TEST，保留容器 `01fd75ca7a5001c3c2533f489587ffbd046d1c16406fd8610ee9892cb67515d3` 于16:55:24 UTC running，独立CPU消费者PID3983876等待完整终态。39项来源指纹、全人口/tokenizer重放及35项测试通过，实际继承模型审查不冒称Astra。目的、设置和初次部署缺失文件的修复见 [9B公共TEST](BEV-9B-Public-TEST)。不是训练后候选TEST，结果仍待完成。

正式资格配置v3已修正PT3与primary_s2的派生路径，55项固定指纹与四份源码字节一致，独立精确配置审查通过。当前真实检查为41/139依赖存在、98项缺失，仍WAIT；未启动资格watcher或授予候选资格。主指标异步消费者源码已推送6b99a7f但未生产部署，正式train→DEV成功前驱守护器仍在实现与测试。

2026-11-02追加：资格readiness服务及配置说明源码已推送740f1b6，未激活。正式DEV守护器v2虽通过151项测试和静态verify，独立跨组件复现发现FDG-1：producer写evaluation根目录的前驱证明，launcher却从attempts目录读取，导致申请资源前必然失败。v2明确禁止启动，保留旧证据；新代修复须加入真实producer→launcher消费测试后复审。该问题未影响在跑冻结实验。

2026-11-02 17:18 UTC追加：v3已通过真实producer→launcher→claim callback重放，FDG-1修复确认；152项测试通过。独立双进程反例又发现FDG-2：SERVICE写入前两个start都能Popen，产生两次watcher spawn。尚未证明重复NPU执行，但服务身份可能遗失，因此v3仍禁止激活；v4正补充启动锁与spawn前持久意图。实际资源快照为7个容器、chip6空闲，不能写成8卡满载。分段profile和原生读出DEV探针准备继续，不改变在跑冻结实验。

当前 v4 已完成 FDG-2 修复并准备新包：154 项测试通过，修复版配置与执行 SHA 已登记；正在独立复审，未激活。原生 DEV72 探针也已形成 CPU_PREPARED 包，20 项测试在 reviewer runtime 通过，仍缺 Ascend loader、detached 生命周期和真实 NPU 等价验证。普通分析环境没有 torch，不能把失败环境当作探针失败；正确 runtime 的测试结果才是当前依据。

## 2026-11-02 16:27 UTC：正式训练与 PT3 DEV 继续，后继提前准备

现场确认正式 primary_s3 与 samechip_s2 容器均在运行；PT3 DEV 已于 16:23:28 UTC 在 chip4 实际启动，保留容器 `88eb2886323c7ab983de8eaf9c6b91ae4739fa5a80e4c81459f06cdd5653068f`，CPU watcher PID3976048 独立等待完整终态。配置、目的和启动状态见 [PT3 DEV](PT3-DEV-Qualification)。这是执行进展，尚非完整 DEV 资格或训练后 TEST 收益。

primary_s2 的后继 DEV 包已准备：27 个源码文件保持原字节，路径归一化后规格一致，正式 seed2/chip1/角色绑定重放及 host/CPU verify 通过。尚需独立准入与 samechip_s2 成功终态/释放门禁，不能仅凭设备空闲自动启动。旧资格 watcher 配置仍指向早期预留输出路径，需要在新执行路径确定后生成新配置，禁止改写旧证据。

最近资源核验有六个实验容器运行；chip6、chip7 在所有权账本中已释放，尚不满足八卡持续满载。chip7 后继为同协议 9B 固定基座公共 TEST 准备；chip6 拟用于单独 DEV 效率测量。没有为填卡重复已完成实验或移动冻结正式角色。显式 Astra 新调用仅返回指令确认，未形成实际审查产物，不计为通过；科学接受仍未闭合。

## 2026-11-02：4B 公开 TEST 完成，三个规模可同口径比较

Qwen3.5-4B-Base 已完成同一 numeric_temporal 发布 TEST：3329 行、6518 问、24 条重复保留。独立继承模型审查完整重建 CPU 报告，核对 6561 项来源/产物/终态指纹，并从原始 parquet 重建请求和 gold；与 0.8B、2B 逐字节一致。真实保留容器于 15:57:46 UTC exit0，runner、host、CPU 终态一致且释放已核验。该审查不是显式 Astra 审查。

| 本地 typed exact | 0.8B correct/n | 2B correct/n | 4B correct/n | 4B 相对 2B |
| --- | --- | --- | --- | --- |
| 总体 | 2847/6518，43.679043% | 3311/6518，50.797791% | 3734/6518，57.287512% | +6.489721 个百分点 |
| choice | 1307/3002，43.537642% | 1514/3002，50.433045% | 1676/3002，55.829447% | +5.396402 个百分点 |
| noul | 1353/2835，47.724868% | 1618/2835，57.072310% | 1838/2835，64.832451% | +7.760141 个百分点 |
| score | 187/681，27.459618% | 179/681，26.284875% | 220/681，32.305433% | +6.020558 个百分点 |

三个模型均有 6518 个合法预测。score 索引 MAE 依次为 1.15712187958884、1.3524229074889869、1.2173274596182084；归一化误差依次为 0.3625795398923157、0.4264561918746941、0.3898678414096919，分母均为 681。4B 的准确率各项高于 2B，但序数误差仍高于 0.8B，因此不能概括为所有指标随规模单调改善。

4B 报告 SHA256：`2a399cf5e72c01ef97e007bff711cda776dc11c205c308d98c09fc16cf1c61c0`。这是固定基座在本地 `bev-local-typed-exact-release-test-v1` 下的描述性 TEST 对比，仍与 AnyJev 原生 46320 问口径单列；不构成训练收益、一致性、显著性或新训练候选资格。历史 38 单元参考矩阵不变，本增量另计三个模型面板。后续正式训练同 TEST 收益、原生协议对齐和实际追加 Astra 审查仍未完成。以下旧里程碑的 4B“待完成”状态由本段取代，历史读数保持。

## 2026-11-02：评测异步消费的部署限制

主指标诊断源码已通过 76 项既有测试和 16 项独立攻击检查，且严格不授予 TEST、候选或资源释放。独立审查发现，若把诊断和正式 CPU 报告放进同一混合队列，`observation_uncertain` 可能暂时阻塞其他 ready 任务。首版应隔离诊断队列，完成真实 producer、模型/adapter/launcher 闭包和完整报告对账后再部署；当前没有实际延迟收益声明。

## 2026-11-02 15:54 UTC：真实postrun核验已推进到DEV准备

primary_s2实际collection已成功，SHA c75da87971663627d5a7165e368d0bc2ed9c8e6541312714d87f76ae14b77a8e；独立实际postrun审查核对250项快照来源、199项训练依赖、3116步以及372个F32张量/10,822,656元素有限payload，真实Docker exit0一致。REVIEW 96be95af7679d02a1b5711b810333d0ee3587aa22786f979a08e7aeec37a5f0a已注入handoff，准许CPU准备，未准许NPU或TEST；仍按冻结顺序等待samechip_s2释放后执行primary_s2 DEV。

PT seed3真实postrun审查及未修改资格器training_runtime重放通过，REVIEW f1fbdea8f2ef9e73127eba1aef8363fe391f20e6e30638dbe75f8b2c6ddba5df已注入，后台已产出DEV spec 5de0944de4a99bb1f6d5bddd202e9a62eb8ea7145553fc127d3c1202f2481b80；固定chip4执行包正在准备，尚未启动DEV。以上实际审查均为继承模型独立审查，不冒称Astra。

源码f6b2e1e已推送：原生runtime三项输入/数值校验修复经独立13测试及上游CPU模拟对照接受；配置化collector v2经25测试及真实资源转换重放接受。原生NPU数值、实际模型资格与相同TEST上的训练收益仍未完成。早反馈CPU队列集成另行开发，不修改在跑正式协议。

## 2026-11-02 15:30 UTC：两项训练完成，重复训练已接续

正式 primary_s2 保留容器于14:50:11 UTC exit0；同卡重复 samechip_s2 于15:12:25 UTC实际启动，容器1e6d0bca8c60cba8612754274f7935886f1d4f2330159f40a055fe08a235de2f。前项退出至后项启动22.24分钟；期间启动器执行依赖检查，不能记作连续NPU满载。PT seed3控制于15:09:26 UTC exit0。两项CPU handoff均已捕获并等待独立postrun证据，尚未授予正式DEV或TEST资格。

控制组DEV启动器修复09daf97已推送：支持实际冻结计划缺省顶层arm并从规范argv核验，同时拒绝短缩写/重复/未知参数。37项回归及独立519项前缀反例通过，接受范围仅控制身份验证；未部署新DEV执行包。实际review报告声明继承模型，不能仅凭请求的Astra task名称将它算作Astra审查。

正式primary_s2真实采集首次失败，未发布collection：旧验证器要求updated_by为guarded successor release，当前冻结资源适配器实际为r3_resource_adapter release。递归状态差异仅此标签；修复将绑定已接受资格检查器的完整claim/release转换校验，保留旧失败证据，不改资源收据。原生runtime两项校验修复后复审又发现额外tokenizer张量未绑定，正在补齐；原生NPU路径仍未准入。

## 2026-11-02：评测效率累计结论更新

当前效率计划以 [Evaluation Efficiency](Evaluation-Efficiency) 为准：LoRA 单卡保持，多卡训练及 1 卡/2 卡训练基准延期。两个 0.8B 历史完整评测容器各约 5.70 小时，占训练开始至评测结束约 64%；先做独立 clean DEV 反馈和 CPU/NPU 异步接续，再按分段计时优化原批次热路径，之后验证评测分片。分片属于独立推理副本方案，尚无实测提速。

编码复用固定 DEV72 耗时减少 1.6253%，一轮更慢，无稳定生产收益。分桶已真实运行且零容差失败：226/259 raw 组件改变，72 个最终 index/status/tie 未变，0/6 计时完成；不得据 CPU 计数宣称提速。提前反馈 hook 已有源码 777602a 与独立 CPU 接受，尚缺真实身份接入、CPU 消费、最终对账及 NPU 验证，未部署。以下旧里程碑中的“尚未启动”“尚未实现”和双卡建议保留其历史含义，由本段与专题页更新取代；历史数值不修改。

## 2026-11-02 14:21 UTC：4B公开TEST已实际启动

chip7保留容器9b94dae36ab85a657055db59aba0ffc3ea410cb76ae968bf55d55b1a2cf9598d于14:21:36.22391599 UTC实际running，AutoRemove=false，实际命令与4B固定plan一致。supervisor1524355，独立CPU消费者3951621，主会话核验/proc完整命令。分桶失败容器14:03:58退出到本次启动约17.6分钟，用于准备和准入，不能记作持续满载。4B全6518问结果待终态和独立核验。

当前功能进展：仓库参考表已同步两项已完成本地TEST基线；原生CPU映射/统计身份修复通过并推送；下一代主指标提前反馈具体接入点已锁定但尚未实现。正式训练仍继续，训练后相同TEST收益和实际显式Astra追加审查仍未闭合，整体目标未完成。


## 2026-11-02：4B公开TEST启动前登记

目的：补齐Qwen3.5-4B-Base在相同numeric_temporal公开TEST人口上的直接驱动基线，对应defect4数值/有序解释及测量完整性；允许总体或子项退步。公开标签记忆为可能退化最优，不据此宣称输入使用、不变性或业务收益。全3329行/6518问，choice3002、noul2835、score681，24重复保留；与0.8B/2B请求和gold逐字节一致。

本地typed exact协议、原候选顺序/first-max、noul true/false、score零基序数，fp32/rightpad/HF32off/chunk8/budget16384/max4096。按类型correct/full accuracy及明确标记本地总体；score索引MAE及归一化误差沿用原公式/分母/失败惩罚。gold仅CPU目录，完整终态和独立结果核验前不发布完成指标。不是原生AnyJev或训练后候选TEST。

精确plan b5185a622259240e11465de5742c0ec46287ad79949f4c5acba453856bf844d9，CPU36942aea4a6d9dd38b519879d5397ff6aae8e82655def447f348be193ad27614，PREPARED8e3b8c2054930342914e4a2813632d851a66517289315cfe1cfe3debc6d927c6。实际独立继承模型准入PASS：37来源指纹、6518全tokenizer重放及35测试（25public+10workflow）通过，真实host只读兼容核验通过。主会话另跑相关51测试通过。显式Astra追加调用尚无有效产物，不冒称其审查。使用固定workflow bind/validate/start，后台保留容器、Ceph持久产物、600秒CPU消费，chip7申请时重查。此为登记，尚非已启动。


## 2026-11-02：原生BEV人口和CPU公式边界锁定

原生源码的mapper与summarise已在两个完整发布人口重放：default为24386行/46320问（choice18808、noul17572、score9940），numeric_temporal为3329行/6518问；实际均无过滤，分别保留9/24重复。native qid非全局ID。原生choice用criteria值、noul为Yes/No、score显示1..K而输出零基index，首遍通过prefill标签token logits读取；不能将本地候选分支评分改名原生。

新CPU协议修复v2通过实际独立继承模型复审、16测试和17个附加反例。N1完整人口/source/model/runtime及逐请求绑定、N2非法route/margin/bool索引与one_forward不一致记录均修复；源码23af56c。接受范围仅CPU映射/公式/身份检查，非模型推理等价或原生成绩。原生可能出现无限margin，新严格包装器拒绝非有限值；adaptive全局窗口预算尚未验证。下一步仍需原生NPU读取路径、gold分离builder、长度/数值合同及精确执行准入，已有本地TEST结果保持单列。

仓库experiments/REFERENCE-BASELINE-LATEST.md及增量JSON已同步0.8B/2B完整TEST读数（a9085e0），不改历史38单元统计。4B同人口固定基座包已准备，独立准入审查中，尚未启动。


## 2026-11-02：分桶数值检查失败，未产生速度结论

已启动v3探针在bucketed逐项比较失败，0/6次计时完成，runner/host/Docker exit1并释放资源。冻结零容差保持，失败证据保留，正在独立核对raw差异与typed决策；不会把CPU工作量减少写成NPU提速。下一项公开基线准备与差异分析并行。正式0.8B及控制训练继续，训练后同TEST收益尚未闭合。详见[Evaluation Efficiency](Evaluation-Efficiency)。


## 2026-11-02 14:02 UTC：分桶DEV实际启动

chip7保留容器f8f5468ad28239ab39d75522d147d0051548f758278ad7586e92ff505165274b于14:02:45.75073901 UTC实际running，AutoRemove=false，仅映射chip7，命令绑定v3固定plan。控制器PID1437741、supervisor1439858；前驱2B TEST已exit0释放。启动采用已实际完成的独立继承模型审查，明确不冒称显式Astra；追加Astra调用尚无实际审查产物。DEV72数值门禁及三轮计时结果待完成，不是已验证提速。2B退出到本探针启动约19分51秒，原因是修复/独立审查/发布准备，不能计为持续满载。


## 2026-11-02：2B完整结果与分桶v3执行登记

2B公开numeric_temporal TEST已完成6518问，runner/host/CPU exit0。实际独立子智能体重算报告，主会话重建一致并核对6568份证据哈希。该独立审查使用继承模型，不是显式Astra；新Astra调用仅返回指令确认，尚未形成实际追加审查。

| 本地typed exact | 0.8B correct/n | 2B correct/n | 变化 |
| --- | --- | --- | --- |
| 总体 | 2847/6518，43.679043% | 3311/6518，50.797791% | +7.118748个百分点 |
| choice | 1307/3002，43.537642% | 1514/3002，50.433045% | +6.895403个百分点 |
| noul | 1353/2835，47.724868% | 1618/2835，57.072310% | +9.347443个百分点 |
| score | 187/681，27.459618% | 179/681，26.284875% | −1.174743个百分点 |

score MAE从1.15712187958884变为1.3524229074889869，归一化误差从0.3625795398923157变为0.4264561918746941，均变差。报告SHA2cfa38ed7035f2735074b7ad131a26178ed30b13867d2e7fe7bb0851eac4a699；同一3329行/6518问含24重复，全部有效。仅本地协议下模型规模描述比较，不是原生AnyJev、训练收益、一致性或显著性结论；Astra追加核验仍待实际执行。

分桶接续v3经过实际独立继承模型审查与86项BEV测试；锁内两次前驱/释放代次核验、实际命令与计划绑定、原始竞争反例均通过。源码c16443e。拟启动精确config5335d79f3e0ae3b9ddd673042b5d8c44197b2f6abe9ee1a6a277478ba5ca6fe4、probe plana2a966045e79d44179b2cabf66575061aa75d48aef2e690e2c17c6e4e5f9d97d。只改变执行依赖，原DEV72/模型/scorer/零容差/三轮配对协议不变，规范BEV-LENGTH-BUCKET-DEV-v1仍适用。双独立准备审查绑定后采用固定后台入口；chip7须在实际锁内再核验。当前段落是启动前登记，非已启动或实测提速；追加Astra审查仍待真实产物，不能冒称已完成。


## 2026-11-02 13:47 UTC：CPU控制交接v5实际启动并核验

固定LAUNCH.sh启动后，独立工具调用VERIFY.sh返回running_verified：PID3940408，session3940408，/proc启动ticks及完整argv匹配SERVICE，Ceph digest/heartbeat已产生。三个控制任务均waiting_training，完成后捕获产物并等待真正独立postrun审查。该CPU服务已脱离工具会话；不授予DEV推理或TEST资格。源码推送3d7f459；失败v4及其空日志保留。后台服务修复已实际落地，NPU训练无需等待CPU分析。


## 2026-11-02：控制CPU交接v5精确启动前登记

v5已通过独立复审与23项CPU测试，隔离bootstrap跨工具调用存活证据也已独立核验。仅增加setsid后台bootstrap、启动意图锁、PID/start ticks/argv/session身份及新鲜心跳验证，原训练前驱证明和科学条件不变。拟运行固定LAUNCH.sh，再用独立调用VERIFY.sh要求running_verified；不会把shell返回0当启动成功。精确config d43660da28a5e3798b02869ee8db609788bae5f5eb7de091cc81efd0efd3c8ee，controller101e3d961622af522a70329d0ed01b22570b0ddeeafd4ff3f2c99d40a49a976c，bootstrap90e91427428e74eb22b0bb964e8121266bd621fd54193c7fe4c249f9a28c8449。仅CPU捕获/等待真实postrun审查/准备DEV，不启动推理或授予TEST资格。失败v4保留。

2B公开TEST已有6518问完整runner与host exit0，CPU最终指标与独立结果核验尚待完成。分桶后继修复仍在进行，不把该推理完成当训练收益。


## 2026-11-02：CPU交接部署更正

控制CPU交接v4首次后台启动未形成PID、digest或终态，不能计作服务已启动。独立诊断验证Python及固定配置有效；隔离对照中plain nohup未存活、setsid --fork存活，支持工具会话清理为原因。前述源码/前驱证明审查仍有效，运行部署接受已撤回；保留失败v4，修正部署方式并增加独立启动核验后再启。现有NPU训练/推理未因该CPU部署尝试重启。分桶后继控制器v1仍被拒绝且未部署，完整分桶NPU性能结果仍待实际执行。


## 2026-11-02：评测效率实测与异步交接

最新累计结论见[Evaluation Efficiency](Evaluation-Efficiency)：两次0.8B完整scorer约339分钟，是训练的2.1–2.2倍。DEV72编码复用实测耗时减少1.6253%，一轮更慢，不宣称稳定生产提速。全量DEV分桶CPU审计为2,008→1,575次forward、23,322,177→17,901,736计算位置；尚无分桶NPU速度结果。LoRA多卡训练继续暂缓。

分桶诊断源码及规范已推送016a10f；65项BEV回归、4项形状测试和独立精确准备审查通过。启动前登记：Qwen3.5-0.8B-Base、同一TRAIN-derived DEV72、fp32/rightpad/HF32off、chunk8/budget16384/max4096，仅改变题目顺序；原版、重复及分桶全操作数先保存，逐ID token/candidate/raw/typed零容差，三轮完整人口配对计时。失败保留、不放宽阈值、不用TEST选实现。plan为9e137ca6c3dcaebbb2ffb7fe9a889566b3cb68778cba14277f0b4386f236aa24；规范为主仓库experiments/efficiency/BEV-LENGTH-BUCKET-DEV-v1.md。准备审查不预留设备，尚未启动。

2B公开TEST仍待完整终态与CPU核验，已有0.8B读数不变。后继控制器v1被独立审查拒绝：未在锁内绑定前驱释放代次、实际命令绑定不足；未部署，另代修复中。

控制训练→DEV的CPU交接v4已通过独立复审，16项测试、实际PT3的76份前驱哈希通过。部署前登记：config24358a35cdffc5900279467f35f0ace3a7d2ee371d9fb15f29694dd9f2de23ea，controller3af566f08d93895b3260006a71276f1e4390fed26d26cf4554c88d4e058d407e，固定LAUNCH.sh启动CPU监听，Ceph日志/心跳/终态、事件加600秒兜底。仅捕获训练终态、等待独立postrun审查并准备DEV规格，不授予推理、资源或TEST资格；此刻未声明服务已部署。


## 2026-11-02 13:00 UTC：2B公开TEST已实际接续启动

真实Docker核验chip7容器cb59658bb607a416165aa8e91bcf7d8521f469801807b352c7ced09584c445bf于13:00:12.26313604 UTC启动、running、AutoRemove=false，仅映射chip7，命令与精确计划一致。supervisor PID1155503；独立CPU消费者PID3922955，主会话核对/proc命令与SERVICE一致。前序DEV性能实验已完整退出并释放，配置化workflow完成绑定和启动，未重跑0.8B。

此次完整6518问指标仍待结束及独立结果核验。CPU分析、长度分桶探针开发、正式/控制训练并行；没有以启动代替结果，也没有宣称训练收益。常规监控事件/600秒，PT3新增专用无NPU采样watchdog PID3921745，仅监控已实际启动的控制训练。

## 2026-11-02 13:00 UTC：2B公开TEST固定基座启动前登记

目的：在与已发布0.8B相同的numeric_temporal公开TEST上补齐Qwen3.5-2B-Base直接驱动基线，支持同人口模型尺寸比较，不做训练后候选选择。对应defect4数值/有序解释及测量完整性；假设指标可能改善、下降或接近退化基线。公开标签记忆是可能退化最优，因此不据此宣称输入使用、不变性或业务收益。

全3329行/6518问，choice3002、noul2835、score681，24条重复请求原身份保留。固定本地typed exact协议，原候选顺序/first-max、noul true/false、score零基序数；fp32/rightpad/HF32off/chunk8/budget16384/max4096，gold只在CPU目录。按类型correct/full accuracy，明确标记本地总体；失败/缺失保留分母计错；score索引MAE及归一化误差报告各自分母，失败惩罚按原协议。完整终态/来源核验前不发布完成指标。不称AnyJev原生复现。

实际独立精确审查PASS，76项CPU测试、38份来源及全量人口重建通过；真实CPU prepare/validate/dry-run终态exit0。计划SHA f880bf95fff2876094452526174f3167b8363ee00693931ee74ff21f0b1a2367；CPU配置SHA 77dfd4206da7ddf160725a9e2cb477da1b9aef707d7578fa189cf4dbc55d9c21；审查SHA fce0d8c95a75742d385566a0f51825acf57b113463d477617574dbe0f9f51060。编码复用仅消除重复CPU工作，评分算法不变；没有声称已运行2B额外数值探针。

拟chip7 attempt1，独立CPU消费者等待完整终态，detached retained Docker、逐项恢复、持久日志/心跳/terminal、锁内claim与资源重查。DEV性能实验已成功退出并释放chip7。此为启动前登记，不是已启动或指标结果。

## 2026-11-02：性能实测验收与资格源码修复接受

编码复用DEV72完整完成。独立复核152项通过、主会话103份来源及54测量复算一致；整体评分48.733885→47.941791秒，仅1.016522×，三轮中一轮略慢。CPU代理1.007602→0.537399秒；单芯片12581.205→12789.072 tokens/s，shared reserved6.171875GiB。只接受固定样本描述性结果，无稳定生产提速或训练收益声明。详见[Evaluation Efficiency](Evaluation-Efficiency)。chip7已释放；2B基座同6518公开TEST已通过实际CPU prepare/validate/dry-run，等待独立精确准入，不是训练后候选选择。

生产DEV资格源码通过实际独立复审、主会话79项测试及49份来源核验，提交a5b51c7。接受真实review闭合；删除未登记正贡献suite门槛和外部mapping授权。确实缺少a/c承载定义时仍INDETERMINATE，真实不完整campaign仍WAIT；源码接受不等于全流程完成或TEST许可。真实campaign配置/异步服务准备继续。

## 2026-11-02 12:39 UTC：DEV性能实验与PT3控制训练已实际启动

真实Docker核验：chip7 DEV编码探针v2容器 `ba4c0257f4bdd624e9ead2db99e7134aa7d5f12eaf723caa4cd6f06eaaab36e0` 于12:38:48.93275749 UTC启动，running、AutoRemove=false，只映射chip7；supervisor PID1059683。12:39:10心跳进入equivalence，已完成首批检查，计时尚0/54。源码与两代协议已推送70bbe4b；预登记Wiki1332092。不从运行状态推断精确等价已全通过或已有提速。

控制PT seed3容器 `36fb3ab1dbc9efe340a66ccfebd3a3dcf3d4a95c74a7639e278beee9f72b5b9a` 于12:32:58.21734204 UTC启动，running、AutoRemove=false，只映射chip4，真实命令与原seed3计划一致；修复后的控制v3已实际驱动NPU。主训练12:38 watchdog进度440/3116，单卡983 tok/s、6.7GiB仅该时刻快照。CPU接续与训练/评测并行，事件/600秒监控，无八卡持续满载推断。

DEV资格消费者独立复审接受PQ1真实审查收据消费，拒绝PQ2新增的“所有正贡献suite逐一过floor”规则；它不由原登记授权，不能靠额外签名追认。正在移除该规则：保留原a/b/c与各自floor，确实缺少承载定义的情况明确INDETERMINATE。77项测试通过不等于科学语义接受；未授予候选或TEST资格。

## 2026-11-02 12:38 UTC：DEV编码提速探针v2启动前登记

首attempt误用外来计时的问题已修复：申请前和runner锁内检查新运行，排他创建测量目录/产物，完全移除计时复用，v2只允许fresh attempt1。实际独立审查PASS，59项CPU测试及额外提交竞争反例通过，主会话复跑59项通过。所有样本、scorer、模型、批次与数值协议保持；v1不运行且原拒绝记录保留。

拟执行chip7、Qwen3.5-0.8B-Base、72条固定TRAIN-derived DEV、九批/三轮交替54项测量；先通过原版重复与新版的零容差token/layout/raw/typed比较。计划SHA `4e7c228bf313fb1645595ad24f3a6fbdd7ec4042998307f511f15a77e70becca`，精确独立review SHA `d80fd7c2b45c4a0b17c396da2cfb2526cf3716795638b961bdca74393ccdf19e`。同进程模型，fp32/rightpad/HF32off、chunk8/budget16384/max4096；不读取TEST、不授权科学结论或恢复attempt。

仅报告完整54项后原/新版score_batch同步墙钟、三轮差异、每卡吞吐及共享进程reserved高水位。单独CPU代理计时包括render/tokenize/validate/decode，不能称纯编码耗时。新版可能无收益；数值不等则失败，不放宽阈值。本段仍是启动前登记，真实启动和测量结果随后更新。

## 2026-11-02 12:32 UTC：控制v3已接续，效率探针修复中

控制v3已在175 detached启动，SERVICE记录PID1008996；PT seed3已请求启动，supervisor PID1009568，正在做完整CPU验证，尚未观察到NPU LAUNCH_RECEIPT。QO等待原DEV、PT2等待QO。源码已推送12468db，实际队列并未重启v2；不把CPU进程存活说成NPU已训练。主训练12:28 watchdog为250/3116，单芯片806 tok/s、reserved6.7GiB，仅该时刻快照。

DEV编码性能探针的独立审查发现首attempt可误用外来计时记录，v1没有获准启动；原实施者正补齐申请前与runner锁内的新运行隔离，另出v2。源码编码复用已通过的47项回归不等于端到端性能资格，目前仍无NPU加速实测。公开TEST读数和在跑训练不变。

生产DEV资格消费者PQ1/PQ2已完成修复和77项CPU测试，真实v4/control审查收据形态可消费，实际不完整campaign仍WAIT。关于b-floor不确定时a/c承载的精确语义与来源闭合正做独立复审，尚无候选资格或TEST授权。

## 2026-11-02 12:29 UTC：控制v3精确审查通过，独立重新激活登记

v3已通过实际gpt-6-astra独立操作审查；54项冻结源码测试通过，主会话亦复跑54项通过。16份新包来源与31份历史来源核验未变，三个原控制job不变。QO缺失host依赖按原计划哈希部署；PT3历史launcher接口采用明确绑定源/前驱哈希的适配，拒绝未声明回退。真实host只读校验所有job通过，PT3前驱已释放且76份证据一致；QO等待原DEV、PT2等待QO。

本节为控制v3独立激活的启动前登记：配置SHA `a366bde892869f54e41ae944921288d2016118325259eff1777e83c854dd5368`，控制器SHA `c8f14e8ad3d46f68e10e84385795c2ab3c608f32242ee552a2ee5953fbe070a3`。拟用/usr/bin/python3.12及哈希固定启动器独立启动watch，chip3按QO→PT2，chip4为PT3；真实claim仍需锁内重查前驱/冲突。v2终态保留且绝不重启。本节不是已启动、训练完成或科学资格。

正式v4 primary_s3的精确前驱接口另行核验具备result_directory，不受本次历史接口缺陷影响；未修改在跑v4。CPU分析与NPU队列继续异步，观察仍事件/600秒。

## 2026-11-02：评测效率方案与DEV探针启动前登记

LoRA多卡训练及1卡/2卡训练对照明确暂停，待训练集扩大、需要数据并行时再开展。效率分析已补充到[Evaluation Efficiency](Evaluation-Efficiency)：两个0.8B历史实验完整scorer约339分钟，是训练154–162分钟的2.1–2.2倍。优先缩短反馈等待、消除重复CPU编码，再按实测优化批处理/评测分片/缓存；不能将源码调用数减少解释为NPU加速。

拟在chip7执行72条固定TRAIN-derived DEV输入的编码复用探针，Qwen3.5-0.8B-Base、同进程同模型、fp32/rightpad、HF32关闭、chunk8/token budget16384/max4096。按choice/noul/score及长度分层固定九批，原版重复与原/新版的token、布局、raw score、typed输出均要求精确相等，再做三轮交替54项计时。退化最优是跳过评分/常量输出，以完整同输入分数和敏感性测试排除；只做工程测量，不改变模型或科学指标。

计时覆盖score_batch及最终同步、不包含持久写入；另外测CPU render/tokenize/validate/decode代理，不把它称为纯编码耗时或从整体时间直接相减。报告每轮、每批、总计、每卡吞吐、卡数与reserved显存。精度失败即停止，不换样本或放宽误差。测试集不用于选择性能实现，正式测试人口和口径保持。

精确v1计划SHA `871fa6f2dabf5fbe4501d4d9fce2272da5e78051d4df50f2b3b69aa2d835584e`；冻结协议SHA `dc9c44a42f4c8005efad69627b90b953a060f8bd87d1fcba668c0de16c3da02e`。56项CPU测试通过、独立精确准入审查进行中，尚未申请资源/启动。运行须detached保留容器、持久逐项产物/失败标记与终态；仅首attempt审查，恢复另审，不把恢复后的混合计时自动当连续基准。

正式primary seed2仍按冻结队列训练。控制v2宿主兼容失败已有新v3修复：54项CPU测试通过、真实host只读校验PT3前驱就绪，独立精确审查进行中；尚未启动v3，原失败记录保留。

## 2026-11-02 12:16 UTC：正式primary seed2已实际训练

175真实Docker核验：Qwen3.5-0.8B-Base正式v4 primary seed2容器 `e851bd6c923379ceef46a2deeae84a03ae693757aa7d5dc136b5fcf879e4e49e` running，StartedAt为host12:13:24.67428629 UTC，只映射chip1，AutoRemove=false。训练进程实际命令为K1 seed2、2epochs/3116步、ref kernel、gradient checkpointing、micro_tokens12000、max_len4096、未合并LoRA，与精确已审计划相符。启动前完整CPU验证、claim前驱重查均经固定队列执行，原前驱BEV9B保留容器和释放血缘已验。

队列PID905176与训练supervisor PID929460独立存活；chip2 seed3继续等待原DEV释放，两个辅助重复按FIFO接续。CPU handoff PID3903344已运行并等待四角色完整训练终态。此为实际执行里程碑，不是训练完成、DEV资格或同TEST收益；不由单容器存活推断整机满载。控制v2失败记录仍保留，v3真实host兼容修复进行中。下游定时600秒/完成事件，未因观察超时重启任何NPU任务。

## 2026-11-02：实际队列部署与评测优化源码接受

正式v4队列已在175实际detached启动，PID905176；chip1 primary seed2已进入launch_requested，实际supervisor PID929460在做启动前完整CPU验证，尚未观察到NPU LAUNCH_RECEIPT，因此不能说训练已开始。chip2仍等待原DEV完整释放，两个aux保持FIFO。CPU DEV handoff PID3903344独立运行，四角色waiting_training，事件/600秒接续。16份精确原审查收据已同步到175原路径并重哈希一致。

控制v2在175真实部署后exit1，尚未申请NPU或启动训练：QO缺少host路径r3_control_data_contract.py；PT3因加载的评测启动器缺result_directory失败。真实host缺陷未被51项合成测试覆盖，原失败终态完整保留，当前不自动重放。v3修复由原实施者进行，要求编译精确绑定依赖、真实host只读前驱验证后再审查部署。原v2两项Astra问题已修复，但不等于已完成运行环境兼容。

BEV编码复用补丁已由实际显式请求gpt-6-astra的独立子智能体接受为source-only：47项回归通过；独立旧/新runner+真实冻结scorer接口探针保持token、Enc、展开行和输出一致，合成tokenizer调用61→32；主会话复跑47项通过。源码已推送53fd9c6；无NPU数值/性能提速声明。DEV-only固定样本、单卡重复对照探针准备中，原TEST不重跑。控制队列源码e17d98d亦已推送，其现场部署问题以本段为最新状态。

## 2026-11-02：正式v4训练与控制v2接续启动前登记

正式v4将执行Qwen3.5-0.8B-Base K1单卡LoRA，两epoch/3116步、TRAIN哈希与固定ref配方不变。chip1按primary seed2→samechip seed2，chip2按primary seed3→diffchip seed2接续；同/异卡重复仅估计数值与运行底噪，不进入候选均值。假设训练后决策可改进且效果超过登记退化控制/底噪，结果也可能不满足；对应既有defect registry及预注册中的输入使用、稳定性和typed判别问题。任务最优的退化解（忽略输入/标签先验）以既定QO、空输入、K0及任务判别对照排查。既有v15 DEV曝光明确保留，非全新未知DEV。

四份精确计划已通过实际Astra独立审查，队列SHA `06985d05836a5bf6b70ce3a8ede19168177c9559f0b9bca574ff7e598eaf6073`，WAVE SHA `2fb86d40325b3dcebda22a37b94e4240cb5a3c9e3483b6cc5182b736f695315e`。新训练仅TRAIN，不触发TEST；DEV在训练产物完整且独立后验审查后由CPU handoff制作，推理另行准入。模型/数据/指标/阈值与四角色定义以冻结计划为准。

175上实际验证了chip1 BEV9B前驱exit0、retained Docker和claim/release一致；chip2前驱仍运行，队列须等待其完整释放。没有现存formal successor进程，host审查证据已逐字节同步。CPU torch2.10.0可用；队列在实际claim锁内再次检查前驱和设备冲突。事件/600秒监控，固定脚本配置启动、detached、持久日志/终态及逐项恢复。

控制v2的Astra两项运行时缺陷已修复并复审PASS，51项测试通过。拟执行chip3现有DEV→QO seed2→PT seed2，以及chip4现有K0 DEV→PT seed3；三个原控制计划和review不改。配置SHA `85698efab5ff731692d3508aaa4b27262d3a6e18ce7eaeb2643905744175e32e`，控制器SHA `682ced1f6a6320cad55e66f1cb8deeebbd6e6ceb9a7457cab60608d88821a82e`。两lane独立，孤儿/不确定启动不重放，失败不阻塞另一lane。此段登记目的和设置，不等于服务或NPU已启动；激活还需外部精确ticket及现场资源检查。

## 2026-11-02 11:57 UTC：公开TEST直接基座结果已独立复算

Qwen3.5-0.8B-Base公开numeric_temporal TEST全6518问已完成。原NPU容器于11:41:27.89369714 UTC退出0；新CPU兼容消费者完成exit0。通过collaboration显式请求gpt-6-astra的独立结果审查，重算完整report与保存结果完全一致，核对6563份来源哈希，并独立从raw/gold重算各指标一致；主会话认证实际dispatch/完成状态，不宣称backend运行时身份认证。真实retained Docker、claim/release、原事前审查和新兼容审查血缘通过。

| 类型 | correct / 全分母 | 准确率 |
| --- | ---: | ---: |
| 本地问题加权总体 | 2847 / 6518 | 43.679043% |
| choice | 1307 / 3002 | 43.537642% |
| noul | 1353 / 2835 | 47.724868% |
| score | 187 / 681 | 27.459618% |

score索引MAE为1.15712187958884，归一化误差0.3625795398923157，分母均681。全部6518输出合法，24条重复请求按原身份保留，无tie；accuracy异常flags为空，100%合法性另行核验不是恒定预测或完美任务表现。

这是未训练Base在发布TEST上的固定本地typed协议结果；不等于AnyJev原生协议复现、输入使用能力、一致性或训练收益。报告SHA `c23b44791454b9c9471772f0c33ebbf8c0eaede1088e511322ab733e7686bf88`，独立审查SHA `420952678ab810d96236e8d64c651eaf47437c79ca2c1d92ad5b6dff53d2a734`。与参考原生口径的对齐及同TEST训练后比较仍未完成。

正式v4两个primary与两个aux已分别通过精确Astra审查并附加，286份aux依赖核验无差异。正式队列已组装并通过reviewed=True验证：QUEUE SHA `06985d05836a5bf6b70ce3a8ede19168177c9559f0b9bca574ff7e598eaf6073`，CPU handoff SHA `6596b3cb7a61d6f5e2f56e80a01fa5a819f8333434e7275d5dda5a970c903e5d`。尚未激活NPU，下一步核验前驱释放与竞争服务，完成精确启动登记后部署。

## 2026-11-02：评测效率审计交付与CPU接收完成

评测详细分析见[Evaluation Efficiency](Evaluation-Efficiency)：完整0.8B评测scorer约339分钟，为训练2.1–2.2倍；全量148,542读出，Track T占读出93.59%。完整Track KT padding4.625%，BEV DEV23.30%。主会话重核37份来源，源码证实BEV重复编码及候选prefix重复前向。优先编码复用/分段计时和独立主指标反馈，再按测量优化批处理、评测分片及缓存；LoRA多卡训练延期，尚无新提速实测。

公开TEST新CPU消费者已在预登记8c49511和Astra接受后接替原服务，原PID精确核验并通过pidfd停止，NPU未重跑。新消费者PID3895887完成exit0，完整报告SHA c23b44791454b9c9471772f0c33ebbf8c0eaede1088e511322ab733e7686bf88，独立结果审查进行中；暂不把该读数发布为已验收结论。兼容修复源码已推送40efe51，主会话65项回归通过。

正式v4 primary审查已附加，两个aux已实际准备并完整CPU验证exit0；新Astra正审查精确aux计划，NPU启动仍未授权。控制接续两个运行时审查问题由原实施者修复中。

## 2026-11-02：评测效率优先与CPU接收兼容修复

用户明确暂缓LoRA多卡训练，待训练集扩大、确需数据并行时再开展；此前1卡/2卡训练基准建议暂停执行。当前性能工作聚焦评测：候选前向、批处理、独立评测分片及CPU异步接续，保持完整TEST人口和指标口径。具体代码审计进行中，不预支速度收益。

公开TEST v5新CPU消费者bind-order修复通过真实Astra精确审查：65项回归、720种真实挂载顺序排列和13个拒绝反例；主会话复跑65项通过。仅对完整多重集合一致的挂载顺序差异兼容，原推理计划、原审查、原消费代保留。新配置SHA `685264c1f6674a95977c32b124eee11da072f72986a2573c4153c51788c1bbc8`，消费者SHA `498b2e9e23ce988529015318b71c3a969335198ce7124d33f284527746a0174b`，审查SHA `8dab99a86c734504291224fa7beff4cf8f040e36cb73215cd1fdf2878d9d4626`。本节预登记仅切换CPU接收服务，NPU不重跑；最终指标仍需完整终态验证。

正式v4 primary已通过真实精确Astra审查并附加；aux由独立CPU进程准备中，未授予NPU启动。控制自动队列审查发现孤儿容器和跨lane失败隔离两个运行时缺陷，待修复，不将44项测试通过视为部署资格。

## 2026-11-02 11:30 UTC：正式控制准备完整通过

QO seed2、PT seed2和PT seed3已附加真实Astra精确审查，三份冻结launcher的完整reviewed=True验证全部通过；主会话核验CPU保留容器 `a1028e108499bdcfb591035c9bf73a02227cca9d55ee13d88e85436a9a7085ce` 实际exited/exit0、无NPU设备，与持久终态一致。只更新review_sha256，原canonical、配方、输入和源不变。仍需前驱释放后按chip3 QO→PT2、chip4 PT3自动接续；配置化控制队列正开发，尚未启动训练。

正式v4两个primary的真实准备和完整CPU验证也已exit0，aux尚未生成，下一步是真实精确计划审查。原v3保持不变。公开TEST v5继续运行；挂载列表顺序修复已在真实Docker容器上通过，但新CPU消费代和独立兼容审查尚未完成，暂不发布其指标。

## 2026-11-02 11:22 UTC：实际容器核验发现CPU兼容缺陷

主会话用已审消费者检查真实运行中的公开TEST容器，发现Docker对HostConfig.Binds重新排序。完整挂载多重集合一致、实际挂载路径与模式一致，但消费者使用列表顺序相等判断，导致错误拒绝。NPU推理继续，原始v5计划/消费者/审查均保留；原始消费者若最终失败，终态也保留。正在修复为完整集合与重复检查，并准备独立审查的新CPU消费代，不重跑NPU、不改变人口/评分、不宣称当前结果已可接受。实际证据属于部署兼容问题，之前的合成Docker测试未覆盖此顺序变化。

正式审查传输修复已由实际Astra接受：140项测试及10个额外拒绝反例通过，源码已推送 `b63406d`。新v4已冻结并运行真实CPU primary准备，PID3882081；原v3未改。三个正式控制的原始Astra审查已附加，完整reviewed=True验证通过独立CPU容器持续执行。生产DEV资格消费者和正式控制自动队列同时开发中，均不阻塞在跑NPU实验。

## 2026-11-02 11:09 UTC：公开TEST已实际启动

完成真实Astra精确审查、Wiki启动前登记和chip7即时资源核验后，固定配置工作流已在host175启动Qwen3.5-0.8B-Base公开numeric_temporal TEST。实际Docker StartedAt为11:09:15.22922456 UTC，容器 `b106a432a895866fb7581f5900d735b06b5a97b8434c9129d6a7536cbbfc0931`，仅映射chip7，AutoRemove=false；11:11 UTC再次实查running。CPU消费者PID3877698，实际命令与SERVICE一致，状态waiting_inference，按600秒周期消费完整终态。

这是6518问固定本地typed协议的未训练基座公开TEST基线。最终指标、生命周期接受和参考对齐尚未完成；不能当作训练收益、候选选择或AnyJev原生协议复现。代码已推送 `cafa246`，启动前登记Wiki提交 `06654cf`。当前领取设备覆盖八卡，不由此推断持续算子满载。

正式准备另有进展：v3两个primary已真实生成并完成全部CPU unreviewed验证，worker exit0；QO seed2、PT seed2/seed3也均通过实际完整CPU验证。它们还不是可启动资格。实际子智能体review传输与旧策略强制OS退出码不匹配，正在新增兼容真实collaboration完成信号的策略，保留旧v3不改；不会填造worker exit0。DEV生产资格消费者同步开发，以正确区分缺证等待、证据错误、完整负结果和DEV可选资格。

## 2026-11-02：BEV公开TEST启动前登记与独立准入

拟运行Qwen3.5-0.8B-Base的固定直接驱动基线，chip7、attempt1。目的：补齐公开numeric_temporal测试集读数；假设固定模型可形成完整有效readout，准确率可能高、低或接近退化基线。对应defect4数值/有序解释与测量完整性；公开标签记忆是可能的退化最优解，因此本实验只报告描述性公开split基线，不宣称输入使用能力或不变性。

人口：发布TEST全部3329行、6518问（choice3002/noul2835/score681），24条重复请求按原row/question身份保留。数据SHA `d06e1948260e07f70435fab8435b687fbff3fcae4e7db871b02127aed60416b8`。协议 `bev-local-typed-exact-release-test-v1`：原候选顺序、first-max、noul true/false、score零基序数；fp32/rightpad、HF32关闭、batch8、token budget16384、max4096。不截断、抽样、调参或做TEST标签oracle；CPU gold不挂载到NPU。

预定指标：各类型correct/full accuracy及明确标记的本地问题加权总体；缺失/拒答/失败/非法/超长保留分母计错。score同时报告valid-only索引MAE、归一化绝对误差及各自分母；全分母归一化误差对失败取1。只有完整6518项有效有限输出及生命周期核验通过后才能发布已完成基线；不从部分活动输出生成最终指标。此口径不等于AnyJev默认原生TEST，不宣称训练收益、一致性或候选选择。

实际Astra对v5精确计划审查PASS：60项回归通过，原额外gold挂载/额外芯片/变更有效环境反例现均拒绝；43项依赖重哈希和3329行全人口重建一致。主会话复跑41项public/workflow测试通过。plan SHA `291257d7e91796e8e35c6a6f41bef19aa76074407c4cf0d3f438c29231901952`；CPU config SHA `f6d8e1b1005bb1b6d34d3755537ed0547f39ed691eb5c258564b275d02cd78b3`；review SHA `3d99b7793951ee484c6c1dc58baa2c0a9e2cbf4890c2cfffeb2b86725f94f935`；代码提交 `cafa246`。v4拒绝记录保留，不沿用其授权。

即时检查BEV4B前驱runner/host/retained容器均exit0、释放匹配，chip7账本free且无运行容器占用；启动器仍须原子claim与重查冲突。使用配置化固定脚本、detached保留容器、逐项恢复、持久心跳/终态和异步CPU消费者；模型观察事件或600秒。本段是启动前登记，不是已启动或测试结果。

## 2026-11-02：正式准备工具已验收，公开 TEST v4 仍需修复

正式 successor 的两个终态缺陷已修复：失败的 BEV 前驱不再永远等待 COMPLETE；失败 lane 不再使整个队列永不结束，另一 lane 可独立继续。新增两阶段配置化准备与四角色 CPU DEV handoff。实际 Astra 对精确源给出 PASS_SCOPED_CPU_PREPARATION_SOURCE，独立与主会话各复跑129项CPU测试通过；源代码已提交推送 `664d552`。允许冻结新v3并实际生成primary，尚未批准未来计划、启动或科学资格。

公开 TEST v4 的57项回归通过，但实际 Astra 的额外反例发现gold挂载、额外芯片和有效环境变更可绕过消费校验，且缺少CLAIM到RELEASE血缘检查，因此裁决为CHANGES_REQUESTED，v4不启动。原实施者正修复并准备新冻结代；6518问、24条重复请求、固定typed指标及无候选选择的作用域保持。

2026-11-02约10:56 UTC，host175实际Docker观察到七个实验容器运行：9B K0、9B K1两个种子、4B K0、BEV9B、0.8B重复DEV两个种子。此为容器存活证据，不等同持续算子满载。chip7前驱BEV4B已释放，公开TEST尚未接续；不得宣称八卡满载。常规监控仍事件驱动/600秒，未重跑已有K0或R0。

正式控制准备中，QO seed2及PT seed2已通过真实完整CPU验证；PT seed3继续准备。三个控制都尚缺独立精确审查和实际训练；后续DEV、选择、校准与候选TEST准入仍须完成。四角色CPU handoff对从未启动且被前驱失败阻塞的角色仍需父会话显式停止/核对，不宣称该边界已自动闭合。

## 2026-11-02：BEV 4B 工程 DEV 已完成

4B直接驱动完成同一6516问，runner、host、保留容器均exit0，chip7于host10:36:16 UTC正常释放。CPU消费者自动完成后，主会话使用固定消费者重新验证生命周期、全部输出身份/哈希并复算，完整报告与已保存结果一致。

| 模型 | 总准确率（6516问） | choice（2976） | noul（2851） | score精确率（689） | score索引MAE（689，越低越好） |
| --- | --- | --- | --- | --- | --- |
| 2B | 50.936157% | 50.571237% | 56.296036% | 30.333817% | 1.300435 |
| 4B | 59.039288% | 58.198925% | 65.485794% | 35.994194% | 1.098694 |

4B相对2B总准确率增加8.103131个百分点，score索引MAE减少0.201742；4B全部6516预测合法。4B单芯片完整runner耗时5788.28秒（1.608小时），reserved24.004GiB；4124.505 forwarded tokens/s/芯片使用scorer rightpad时间分母，不是端到端吞吐。9B在10:39:42 UTC heartbeat为3904/6516，仍待最终结果。

这些是相同TRAIN-derived DEV下的未训练基座尺寸比较，不是原生TEST、训练收益或业务收益。0.8B既有总准确率43.815224%保留；2B相对0.8B的score MAE恶化结论也保留。chip7后继优先准备公开TEST固定入口，尚待完整功能测试与独立精确审查，不用无信息重复填卡。证据：本地 bev-4b-dev-verification-current.json；CephFS bev_dev_4b_cpu_20261102_v1/report.json SHA01a7b16bb75be7406ed5e387d8ed4633e150962b1921839487e5203928ce4346。

## 2026-11-02 10:40 UTC：来源审查与下一批执行准备

实际通过 collaboration.spawn_agent 显式指定 gpt-6-astra 的独立子智能体完成审查：181项CPU测试及2个额外反例。R0既有精确重建被接受为新DEV资格消费者的可复用来源证据，无需重复NPU重评分；Instruct K0预检的六项检查、报告和成功终态链已复核存在。此接受不等于候选资格、精确计划启动许可或TEST许可。此前无法认证模型身份的报告保留为普通独立输入，不追认成Astra审批。

正式队列冻结v2存在两个失败终态问题：BEV前驱无COMPLETE时可忽略失败终态；failed_released lane可使整队列永久等待。下一版本正在修复，旧包保持不变。新wave采用两阶段真实审查：先准备/审查primary并附加真实review，再按最终primary原始字节生成/审查auxiliary，最后组装队列。历史QO seed2、PT seeds2/3均为engineering/PENDING，不能充当正式事前审批；新三个控制包正在基于已完成预检准备，不再等待过期的“缺少Instruct K0”状态。

BEV公开TEST固定入口正在实现：public_release_test独立scope、6518问及原始重复请求、gold-free推理输入、全分母评分和失败路径。尚未完成独立精确准入，尚未启动公开TEST。当前八个NPU实验容器在10:31 UTC真实Docker观察均运行；这是单次存活证据，不是持续满载证明。完成的两次重复训练被旧watchdog错用EXIT.json识别为stalled；已按真实TRAIN_EXIT.json校正为done并停止该已结束训练的多余监控，DEV任务与CPU消费者未中断。

下一里程碑：接受终态修复与配置化handoff、完成公开TEST包及正式primary/控制精确审查；资源前驱正常释放后按既定队列执行。CPU分析、准备、审查继续并行，常规监控仍采用事件/600秒。完整同TEST训练收益尚未形成，不宣告任务完成。

更新：2026-11-02；本次整合历史指令、最新运行收据与独立核验。旧状态报告本地归档，历史指标保留。下列状态有各自采样时间，不能当作实时八卡利用率。

**仍处于 S1。当前优先推进 NPU 后继、已有公开任务的 TEST 准入和配置化真实闭环；固定一名子智能体持续改善已验收组件的非功能特性。** S2 业务缺口数据与稳定轨迹、S3 系统级学习按依赖推进。

## 单卡独立实验与多卡训练的效率判断（2026-11-02）

增量核验：八次训练源文件与终态共88项检查通过，关键路径算术独立复核。v15完整评估占64.3%–64.4%，训练占29.0%–30.5%；仅评估翻倍的假设可将此历史链路缩至约6小时，不是已实现收益。单卡利用率、评估内部分段和本机DDP/HCCL缩放仍待测。

本地八次成功LoRA训练核验：0.8B约2.6h、2B约2.8h、4B约5.4h、9B约6.1h，每任务1芯片，reserved约6.7/10.5/20.2/31.6GiB。它们使用同TRAIN、两epoch和3,116步；尚无本地多卡缩放实测，现冻结trainer没有DDP。v15每种子完整评估约5.70h，训练至评估结束约8.85h；仅把训练理想加速2倍，其余不变，端到端为1.17–1.18倍，即墙钟只缩短约14.5–15.2%，不是减半。

有充足独立ready任务时，k卡分组训练的整机吞吐相对单卡多任务约为实测加速比/k；优先拿到一个关键结果与完成整批矩阵不是同一目标。若任务不足而卡闲置，多卡可以缩短关键任务等待；若评估是长尾，只提速训练的收益受限。当前应保留单卡多任务主线，优先改善评估分片/早反馈和后继准备，并对4B/9B设计1卡对2卡受控验证，实测后决定混合调度，不直接全机切换。

详见[Training Parallelism](Training-Parallelism)，其中实测、公式和假设算例分开。global batch固定10题、全step响应token归一化、随机性、optimizer更新与恢复都须保持；扩大batch属于新训练方案。没有用显存空余推断算力空闲，也没有预支多卡收益。

## chip6 后继已实际接续（2026-11-02）

独立准入、Wiki预登记及即时训练/BEV2B终态、retained容器和chip6无冲突核验后，固定launcher在host10:07:10 UTC启动seed2重复训练后的工程DEV诊断；容器 `024ed288f7443242c3153da42c87a49066502d88128a0c8caf90eccfdd548d0d` running，仅chip6，保留容器，supervisor PID368465。CPU独立消费者PID3845917已启动，600秒/事件消费。跨推理芯片身份明确保留；非纯训练变异或正式floor，配对消费者仍待实现。

## Seed2 跨芯片工程读出启动前登记（2026-11-02）

拟用chip6 attempt1，对已完成的full-repeat seed2训练产物执行原v15固定Track K DEV/calibration与Track T读出，目的是观察重复训练产物在真实决策上的变化。原训练chip1身份保留；此次推理chip6，不能将结果解释为纯训练变异、同芯片重复或正式底噪。与原v15保持相同数据、提示和评分，原/重复可正、可负或一致，不改候选、不混入均值。DEV decision n1,264/transfer n656；CPU只报告原selection范围，专门配对消费者另行验收，无候选TEST。

plan SHA `0fb082a9a90876d430160bc903624d3d0e595f50dffd5ce657ccd8928e2b27cc`；execution SHA `e7cdc1e6f528bd99f88600e55c5fc7fe52b0f20f47b33c1728bd0802a2ae406f`；CPU queue SHA `5f9112c3a26b5bc53225e190cd95253ab24b316f82fa5de602c4a842d71cbec4`；预注册SHA `efdd8fc3e78fdcbdd8cf114565a619930e218954da2b2453eb9089f89b50c0bd`。复用既有独立launcher.bind接口、65文件绑定；独立准入进行中。启动前须真实核验BEV2B保留容器成功退出/释放及chip6无冲突。本节不宣称已启动或获得科学资格。

2026-11-02 10:06 UTC 启动前补充：独立70项测试、65绑定、4项拒绝用例与真实新实例verify通过，限定chip6 attempt1；前驱及训练保留容器退出成功，启动时再次复核实际资源。

## 固定非功能负责人首轮接受（2026-11-02）

只读时延诊断工具已提交推送 `725ca3c`，21项行为测试、14项独立CLI边界检查和6份真实收据复算通过。两份CPU报告计算39.182446/40.216449秒，比较计算119.565909秒；报告齐全到比较启动的历史等待约570.891538秒。新工具从原float端点复算570.8915379047394秒，与旧ISO微秒取整读数相差0.477微秒，保留两者及原因，不改历史文件。异域或未知时钟输出null，不把时钟差当精确反馈延迟。

接受范围是固定收据的有界诊断，不是生产提速或主机校时认证。固定负责人后续按节奏验证已实现的CPU事件/并发在新代次中的实际收益；当前没有新增常驻模型轮询。操作合同见[反馈时延工具](https://github.com/chaosxingxc-orion/nga/blob/main/configs/experiments/NFR-FEEDBACK-LATENCY.md)。

## chip6 seed2 后继已启动（2026-11-02）

独立准入及启动前 Wiki 登记完成后，固定 launcher 在 host175 **10:07:10 UTC** 启动 seed2 重训后 DEV/Track T 工程诊断：保留容器 `024ed288f7443242c3153da42c87a49066502d88128a0c8caf90eccfdd548d0d`，仅映射 chip6，supervisor PID368465；CPU 消费者 PID3845917，事件唤醒/600秒回退。原训练 chip1 身份和跨芯片限制保持。此项不是正式 floor、候选 TEST 或训练收益。

## 当前未完成推理与交付边界（2026-11-02 10:45 UTC 更新）

| 任务 | 最新已核验证据 | 剩余工作 |
| --- | --- | --- |
| BEV 4B | 6516问全部完成；生命周期和CPU报告重新核验通过，chip7已释放 | 59.039288%工程DEV结果已发布 |
| BEV 9B | 10:39:42 UTC heartbeat为3904/6516 | 完整推理、异步CPU评分、结果核验；不把阶段进度当最终结果 |
| 9B K0 | 10:25:50 digest中一个scorer为11840/12392，无stalled | 多阶段总剩余时间未测，完整终态后才能比较 |
| 9B K1 seed2/seed3 | 10:31 UTC实际容器均在运行 | 完整评估和两种子比较 |
| 4B学习比较 | K1两seed已有selection report；K0在10:31 UTC实际容器运行 | K0终态、CPU评分和对照比较 |
| 0.8B重复训练诊断 | 两训练TRAIN_EXIT均exit0；chip2/6的DEV正在运行 | DEV终态、原/重复配对消费者及核验；非正式floor |
| BEV公开TEST | v5修复获实际Astra PASS，11:09 UTC chip7已启动；CPU独立等待 | 完整6518问终态、生命周期核验、评分和参考口径说明 |
| 正式wave及控制 | 两primary与三控制均完成真实CPU准备；尚未启动 | 实际review传输兼容、精确审查、aux准备，运行及DEV/选择/校准后独立TEST票据 |

此前09:52 UTC的推理ETA已归档，不继续作当前承诺。各任务只有满足真实终态和对应消费条件才计完成；没有证据支持S1或正式同TEST收益已完成。

## 最新接续：chip2 已运行（2026-11-02）

seed3 完整重训后的固定 DEV/Track T 诊断已实际启动：host175 09:47:44 UTC，保留容器 `c80cbc7adb56e537d1c02be797d1580401b9ff7f4f7c1ae75792423dc92bfa38`，仅映射chip2，AutoRemove=false，supervisor PID280465。启动前核验前驱真实退出/释放、账本空闲与无设备冲突；沿用独立接受的精确execution，不改正在运行的其他包。CPU消费者PID3831989，命令核验一致，状态waiting_inference，事件唤醒加600秒回退；配对诊断消费者仍待实现。此为启动事实，不是完成或科学收益。

## 最新已确认的进展

| 工作 | 最新证据 | 边界与下一步 |
| --- | --- | --- |
| BEV 9B | host 09:18:40 在 chip1 启动，容器 `da93340b39c9`；09:24 结构化核验 running；CPU PID3822700 独立等待 | 6,516 问 TRAIN-derived DEV；尚无最终指标。等待器 SSH60s 超时，原 EXIT1/启动意图保留，另附 reconciliation；没有重复启动 |
| BEV 2B | 推理与 CPU 评分完成、独立重建通过；chip6 host09:09:38 释放 | 总精确率 50.936157%；score 距离误差较 0.8B 变差，详见下表；非 TEST/训练收益 |
| BEV 4B | host10:36:16释放chip7；6516问与CPU报告完整复算一致 | 总准确率59.039288%，工程DEV；非TEST或训练收益 |
| 0.8B 完整工程重复 | seed2/seed3成功训练；旧watchdog终态误报已校正 | seed3 DEV在chip2、seed2跨芯片DEV在chip6运行；非正式floor |
| 9B K0 / seed2 DEV | 09:25:50 digest：K0 一个 scorer 8,864/12,392；seed2 DEV running，约2,509 tok/s/chip，reserved40.6GiB | 均非最终比较；摘要中的分片进度不能当整实验进度 |
| 固定配置工作流 | BEV prepare/bind/validate/dry-run/start/start-cpu/status 已接受；后继脚本已运行 | 同模板范围已接通；训练、新任务 adapter 与发布仍未全部统一 |
| 启动时限修复 | 下一版 start 等待300秒，普通观察60秒；11项测试复核通过 | 超时仍不自动重放，不修改已运行冻结等待器 |
| 正式资源 claim | 独立审查发现 release 语义/hash 双读缺陷，已改同字节快照并自测146项 | 独立146项测试与三个替换窗口反例接受；精确四角色计划、DEV顺序、来源资格与真正前瞻审查仍是独立前置条件 |
| 资格消费者 v2 / R0 | 实际Astra已接受精确R0来源复用；旧v2固定WAIT未变 | 新生产资格消费者待实现/审查；不需重复R0 NPU，不自动授予候选资格 |
| 固定非功能负责人 | `nonfunctional_steward` 已启动首轮，计入三个并发名额 | 已验收组件持续改进；每日小迭代/milestone汇总为工作节奏，尚未部署离线自动唤醒 |

释放收据说明可进一步核验资源，不是实时占用证明。当前后继储备仍不足，没有证据证明八卡持续满载。新任务正在按价值和准入条件准备，不能复制无意义实验填卡。

## 下一项启动前登记：seed3 重复训练 DEV 诊断（2026-11-02）

目的：把已完成的全量3,116步同种子重训与真实成对决策差异关联；假设在原协议上读出可执行，差异可正、可负、可为零。使用原 v15 实际 selection_cpu_closure_20261031_v2，保留原 Track K DEV/校准与 Track T 读出协议；CPU 只消费原 selection 半，不打开或汇报 report 半指标，不读候选 TEST。decision-v7 DEV n1,264、transfer-v4 DEV n656；预先固定准确率、repeat-minus-original、argmax flip、stable-correct/wrong、两方单独正确计数与概率差异，身份不符/缺失/重复/非有限值拒绝，不能删行。

本实例仅拟用 chip2 attempt1。plan SHA `763585577c799f2440d3bf6b14265293e0f78f6eefce376a1213c8e92f22390c`，execution SHA `51e3d71915fb8ed7fee0b11e510b2c8753c3e9dbb277e2851d24d4a72832e7b1`，CPU queue SHA `95c63f95139dcc37280022d42d6edaa660a025250ab22bf752411fa8d6bdd643`，预注册 SHA `f5894944c5d2ff05f0fc8b5f9c6c0254b5be6e07bb7a04fb9aeeb7b8b0e3790a`。独立准入进行中，启动仍须即时核验前驱保留容器退出、释放和无资源冲突。沿用已提交工程 launcher，CPU 事件/600秒消费与NPU释放独立。

2026-11-02 09:46 UTC 启动前准入补充：独立70项测试、65文件绑定、4项拒绝检查与真实配置验证通过，限定 chip2 attempt1 工程执行。即时资源复核及固定命令调用仍由启动器完成；无正式科学/TEST授权。

本登记不是已启动声明。已有选择评分可消费，专门配对诊断消费者仍待实现和独立验证；该诊断不替换原候选、不并入双种子均值、不授予正式同卡/异卡底噪资格或科学接受。所有历史读数保持。

## 本轮新增：BEV 2B 与 0.8B 同人口比较

| 类型 | 2B 正确 / 分母 | 2B 精确率 | 相对 0.8B |
| --- | --- | --- | --- |
| 全部 | 3319 / 6516 | 50.936157% | +7.120933 pp |
| choice | 1505 / 2976 | 50.571237% | +5.645161 pp |
| noul | 1605 / 2851 | 56.296036% | +8.803928 pp |
| score | 209 / 689 | 30.333817% | +6.531205 pp |

全部6,516预测有效。2B score索引MAE为1.3004354136429608，归一化误差0.4079583938074505；0.8B分别为1.2525399129172714、0.3889695210449933。**精确率提高，距离误差变差。** 两者基础模型、同DEV协议的比较不构成学习收益。完整报告重建与独立逐项重算一致，报告SHA `84896833c2620130f2ec7e7ff44347c3fa2715f81957f2b2503df4509c60fb6a`。

## 3. 已取得的指标与边界

### 参考任务 TEST

完整读数见 [REFERENCE-BASELINE-LATEST.md](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)。覆盖 Kev、Nimble、Typed Decisions、Open-Jev、JEVal/OOD；保留发布者原生温度与 T=1、hard/expected accuracy、full/valid 分母、binary/multiclass Brier 等差异，不拼未经定义的跨任务总分。两个 null 不记为零或完成。

### 自有训练的 DEV 收益

K0 为同骨干基座，K1 为学习后结果；pp 为百分点。历史与 v15 分代保留，不能跨代拼接。区间是对问题进行配对 bootstrap，不能代替跨训练重复的不确定性或一致性指标。

| 代次 / 模型 | DEV 任务 / n | K0 | K1 | 增益 pp | 配对 90% CI（pp） |
| --- | --- | --- | --- | --- | --- |
| 历史 0.8B | decision-v7 / 1,264 | 58.3861% | 均值 82.9114% | +24.5253 | [22.1519, 26.9778] |
| 历史 0.8B | transfer-v4 / 656 | 60.5183% | 均值 64.1006% | +3.5823 | [0.2287, 7.0122] |
| 历史 2B | decision-v7 / 1,264 | 64.0823% | seed2/3：85.6013% / 85.3639% | 均值 +21.4003 | [19.1456, 23.6570] |
| 历史 2B | transfer-v4 / 656 | 63.1098% | seed2/3：69.2073% / 71.4939% | 均值 +7.2409 | [3.8872, 10.5183] |
| v15 0.8B | decision-v7 / 1,264 | 58.3861% | seed2/3：82.6741% / 84.0190%；均值 83.3465% | +24.9604 | [22.5475, 27.4921] |
| v15 0.8B | transfer-v4 / 656 | 60.5183% | seed2/3：62.8049% / 63.2622%；均值 63.0335% | +2.5152 | [−0.7622, 5.8689] |

v15 在 decision DEV 上有明确改善；transfer 的区间含零，不能确认稳定迁移收益。实际 Astra 已复算，不再是“未开展审查”，但旧执行缺少的事前资格不能倒签。现有工程重复也不满足正式登记的 seed2 同卡/异卡 DEV accuracy/flip 底噪要求。新候选同 TEST 的正式发布仍未完成。共享 K2 历史负结果保持：transfer 相对 K1 下降 1.1433 pp，超过原 1 pp 界限，因此不采用；不把此结论套到其他 K2 代次。

### BEV 直接驱动 DEV

0.8B 结果已完整独立重建，并从逐项分数复算；所有 6,516 个输出有效。

| 类型 | 正确 / 分母 | 模型准确率 | 固定首项 | DEV 多数位置 oracle |
| --- | --- | --- | --- | --- |
| 全部 | 2855 / 6516 | 43.815224% | 33.379374% | 37.446286% |
| choice | 1337 / 2976 | 44.926075% | 22.311828% | 24.731183% |
| noul | 1354 / 2851 | 47.492108% | 46.615223% | 53.384777% |
| score | 164 / 689 | 23.802612% | 26.415094% | 26.415094% |

score 索引 MAE 为 1.2525399129172714，归一化误差 0.3889695210449933；位置对照分别为 1.6545718432510885、0.5076197387518144，分母均 689。noul 低于多数位置 oracle，score 精确率低于固定首项，距离误差却更低，不能只选好看的指标。oracle 使用 DEV 标签，是描述性对照；choice 两条越界位置保留分母。BEV 发布 TEST 的3,329行已审定为6,518问；本地typed协议固定入口已实现、待独立精确准入，不宣称AnyJev原生协议复现。2B 沿用同一人口与协议，没有利用 0.8B 结果改阈值；新增2B结果见上表。


## 历史指令如何共同生效

| 历史要求 | 当前执行含义与先后关系 |
| --- | --- |
| 先汇报各参考模型、各数据集测试集指标，再讨论训练计划 | 参考 TEST 表先成为事实基础；不同文献口径分别呈现。已经授权的训练工程验证继续，业务训练方案的取舍依据同任务结果，不能只凭 DEV 改善定案 |
| 推理也是实验，自动驱动和执行要完成 | 推理、训练、DEV 评分和必要重复性实验都纳入队列；不能把“训练是否开始”当唯一进度 |
| 暂时取消算力预算 | 不预设总算力预算；按信息价值、真实依赖与完成时间调度，仍记录代价并控制不必要的模型监控 token 消耗 |
| 暂不考虑真实业务；后来明确 System1 + System2 的三阶段 | 不做生产部署。S1 先锁定已有任务和开源模型；S2 再正式构造业务缺口任务、评测、稳定轨迹；S3 基于轨迹研究系统级学习和 RL |
| 早期“不扩展”，后来指出数据集选少了 | 后续扩展要求生效：保留旧参考面板和数值，按增量版本扩展任务。来源登记不等于数据准入，不因登记更多来源就声称覆盖增加 |
| NPU 满载、实验效率最高，CPU 与 NPU 异步 | NPU 持续消费有价值、已就绪的任务；CPU 并行做准入、评分、错误分析和后继准备。只等待本任务必需依赖，不等待整批报告完成 |
| 功能先完备，用测试锁定，再集中优化非功能特性 | 真实配置→启动→终态→评分→比较→发布先贯通。错误统计、重复占卡、断线丢失实验立即修；通用重构、极限吞吐、展示增强后置 |
| 工程基座脚本化，启动配置化 | 固定版本脚本与配置 schema；同类新实验只新增配置。新任务类型才新增 adapter、测试和版本，不逐轮复制启动程序 |
| 三个子智能体并行，直接管理状态 | 主会话负责优先级、NPU 接续和验收；三条 CPU 工作者分别补执行功能、准备任务、分析结果。审查与实现独立；需要指定模型的正式审查须记录真实模型身份 |
| 最新补充：固定子智能体持续优化非功能特性 | 固定负责人计入三个并发席位；已验收组件持续小步优化，未验收新功能先补齐；阶段发布前集中验收，功能主线和 NPU 执行保持推进 |
| 事件或约十分钟监控 | 常规运行由脚本处理，模型读取有界摘要；异常事件触发针对性诊断。十分钟是观测周期，不要求已收到终态信号的调度器额外等待十分钟 |
| 每个 milestone 刷新累计报告，远程只留最新结论 | Wiki 当前结论是协作入口；保留参考指标文件、必要执行代码与配置。远程不堆积过程文稿，原始证据留本地/CephFS |
| 三天归档 | 过期过程材料进入 archive，当前报告、活跃任务输入和冻结依赖受保护；旧报告可查，不继续充当当前状态权威 |

无法仅由历史消息中 D5/D6 等编号恢复的条目，不重新猜测内容；按已明确的后续要求及现有冻结合同执行。当前没有因此必须暂停的工作。

## 当前关键判断

已有参考面板为 **38 个模型×数据集单元，36 个有结果，2 个 Open-Jev×JEVal 单元仍 blocked/null**；这不是 38 个独立数据集，也不是完整 N×M。新增来源审计曾登记 12 个来源族，但那批审计没有新增准入面板。后续 BEV 已完成工程 DEV，不能据此把来源审计或原生 TEST 状态改为完成。

已有训练工程结果表明部分任务能改善，但正式自有候选同 TEST 比较仍未完成。BEV 0.8B 的 6,516 问为 TRAIN-derived DEV；2B/4B/9B 沿用同一协议的实验用于工程与模型尺寸比较。它们不能替代公开 TEST 对齐。0.8B v15 在 decision DEV 有改善，transfer 区间含零；必须保留这一负向或不确定信息。

当前瓶颈主要是任务准备和集成：来源→评测合同→adapter/scorer→精确可执行配置的转化不足；后继准备晚于设备释放；部分组件测试没有覆盖真实入口；启动通信超时与远端实际执行状态需要显式核对。现有证据不足以宣称八卡持续满载，也不能把“运行容器数”当有效利用率。

## 下一阶段的工作顺序

这些是增量里程碑，不是必须全局串行通过的大闸门。M0–M2 的独立工作并行；每一个就绪任务都可以进入队列。

| 里程碑 | 立即要做的事 | NPU 与 CPU 分工 | 完成标准 |
| --- | --- | --- | --- |
| M0：接续与功能入口闭合 | 9B 超时交接已核对、CPU 已接续；正式 claim 双读缺陷已修并通过独立复审；把同类实验建包、验证、启动、评分、比较接到固定配置入口 | NPU 保持当前有效实验；CPU 修复真实入口、准备后继配置 | 至少一条真实生产配置完成全链路；身份错误、重复启动、不确定终态、恢复/释放失败有测试；写明尚不支持的任务类型 |
| M1：直接驱动 TEST 矩阵增量 | 冻结本批 N、M 与逐格状态；优先将现成公开任务转成原生 TEST 可执行合同 | NPU 跑已准入 TEST 单元；CPU 并行处理下一面板与已结束结果 | 每格记录模型/数据版本、split、公式、分母、数值、证据；缺失与不适用说明原因；不同口径分表 |
| M2：已有学习方法与正式候选闭环 | 收尾已有 9B/重复诊断；接受正式资源 guard 后，生成精确四角色训练与 DEV 计划，完成真实前瞻审查 | 工程训练继续；满足本任务准入后执行正式新代次，CPU 独立评分与资格判断 | 同配置可训练、恢复、评估、比较；正式候选选择与校准冻结，再按原合同执行 TEST；工程接受与科学接受分别记录 |
| M3：非功能集中验收 | 在功能锁定版本上测有效利用、交接延迟、吞吐、稳定性、恢复、反馈时延和维护成本 | 正常实验持续运行；专项探针限于预先登记的负载与目的 | 先定负载、测量窗口和门槛；前后可比、功能回归和数值契约通过；形成可复用版本与限制清单 |

M1 首批准备顺序：先处理已有工程输入的 BEV 发布 TEST 合同，再关闭 Jevals Banking77 的原生 Decision Score、样本重叠与分母问题，随后推进 public-231 等现有镜像中的独立文本任务。此为 CPU 准备优先级；若其中一项阻塞，已就绪的其他面板先跑。BEV 当前已知发布集为 3,329 行，行数不能直接当问题分母，未准入前不启动其 TEST。

这次不把所有登记来源都塞进一个版本的完成条件。按已有覆盖计划保留全部来源登记，先冻结一批能闭合输入、评分和来源身份的文本面板；排序、coherence、鲁棒性、多语言等专项矩阵分批推进。多模态、网页闭环与业务自建任务单列依赖，不能用文本单轮结果代表完成。

M2 的训练与重复性工作必须服务具体未解决的问题：区分工程可运行、数值底噪、同卡/异卡稳定性、同 TEST 学习收益。已有工程重复不能事后改称正式重复性实验，已有结果不能倒签事前审查。正式审查要求阻塞的只应是对应实验，不是所有公开基线推理。

## 队列、优先级与子智能体分工

任务状态固定区分 planned、preparing、ready、running、completed、blocked。ready 需要精确配置、数据与模型身份、协议、必要准入和当前可满足的资源条件；“脚本已经写好”不够。仍在等待前驱释放的任务单列“条件就绪/等待前驱”，不计为可立即执行的 ready。

1. 当前有效运行保持；正确性、数据泄漏、资源冲突或明确失效优先处置。用户授权的优先级调整可安全抢占，但须保留恢复身份、输出及中断成本，不能破坏冻结实验。改动进入下一版本。
2. 对即将释放的设备，提前准备可执行后继。新增直接驱动 TEST 覆盖和关乎阶段验收的必要实验优先，重复无信息任务不进入填卡队列。
3. 同优先级内按就绪顺序执行；依赖未满足的任务单独阻塞，不堵住后面独立任务。
4. CPU 评分、比较和发布与后续 NPU 工作重叠。CPU 积压时调整消费者并发与任务顺序，不把整条 NPU 队列绑到人工解读上。
5. 空闲记录具体原因和下一步补救；“持续满载”作为调度目标，以实际设备与有效产出证明，不写成未经测量的现状。

| 执行角色 | 当前责任 | 向主会话提交什么 |
| --- | --- | --- |
| 主会话 | 优先级、跨任务依赖、资源交接、结果验收与范围判断 | 当前队列、阶段结论、确需用户决定的取舍 |
| 固定非功能负责人 | 已验收组件的性能、可靠性、稳定性和维护改进；每日小迭代、milestone 汇总 | 同负载前后证据、功能/数值回归、回滚方法、可复用约束 |
| 执行功能工作者 | 配置 adapter、集成、故障路径修复及测试 | 精确变更、真实入口测试、支持范围与剩余阻塞 |
| 任务与结果工作者 | 新任务准入、后继准备、CPU 重建与比较，按当前瓶颈排序 | 可执行配置、原生 TEST 合同、结果及负结果 |

后两席滚动承担独立审查，不能让实现者自己完成独立接受；固定负责人保留身份和待办，一轮完成后可待命。当前负责人 `nonfunctional_steward` 已启动首轮，日常由活跃主会话在工作开始、milestone 或异常事件派发后续轮次；尚未部署无人值守每日自动唤醒。正常监控由脚本处理，避免三位智能体重复读取同一运行状态。模型名称以实际可用工具为准，不用普通子智能体冒充指定的 Astra 或其他审查模型。

非功能负责人可以在已验收组件上边测量边改进，不等所有功能完成；M3 是版本发布前的集中验收。每轮只处理一个有证据的问题，先固定负载、目标和回滚，再开发、回归、独立审查；改动进入下一版本，当前 NPU 包保持冻结。这一安排吸收了最新授权，也保留功能优先原则。

## 报告固定保留四个维度

| 维度 | 每次更新要回答的问题 |
| --- | --- |
| 模型与收益机制 | 不改参数的驱动方式、结构改造、任务和训练设计、学习方法分别有什么证据？四类可以重叠；文献宣称与本地实测分列 |
| 任务与数据集 | 发布者的原生指标、参考工作表现、本地复现、不同公式/温度/mask/分母各是什么？哪些不可直接比较？ |
| System1 业务要求 | 哪些要求已有任务承载，哪些只有部分证据，哪些从问题定义上缺失？当前只维护映射与假设，正式缺口数据构建在 S2 |
| 自有实验 | N×M 直接驱动、开源学习/优化闭环、业务缺口基线、系统级 RL 依次到了哪一步？运行、完成、验证和收益不能互相替代 |

每个 milestone 用累计结论刷新 Wiki 当前页，保留历史指标的版本和读数，修正附日期与原因。参考 TEST 表仍在主仓库 `experiments/REFERENCE-BASELINE-LATEST.md`；远程不增加逐步日志。下一次报告应能直接看出新增了哪些准入面板、哪些已跑格、哪些正式比较，而不仅是新增了多少脚本或测试。

## 什么需要你决定

现在没有必须等待你确认的事项。无算力预算、三阶段、功能优先、配置化、并行执行、数据增量覆盖、十分钟监控和三天归档已明确授权。常规实现与排程继续推进。

到 S2 前再提交具体样例和基线，请你决定 System1/System2 职责边界、错误成本、升级策略，以及中文等级定义/证据状态/规则任务的业务优先顺序。模型尺寸与训练方法先用同任务比较收敛，不让你提前凭印象选型。需要改变已冻结科学协议时，先给出明确变更与影响，不能看到结果后悄悄调整门槛。

S1 的完成意味着本版本承诺功能、矩阵、学习闭环和必要非功能验收闭合；S2 的完成还需要新业务任务基线及稳定轨迹；S3 才据此探索系统级训练。三个阶段都不等于真实业务上线。

## 当前事实与长期合同入口

- [参考 TEST 完整表](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)：固定38单元中36有结果，原生统计口径分列。
- [三阶段执行契约](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/02-three-stage-execution-contract.md)；[可复用非功能约束与固定负责人规则](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/03-reusable-nonfunctional-requirements.md)。
- [配置工作流](https://github.com/chaosxingxc-orion/nga/blob/main/configs/experiments/WORKFLOW.md)；[数据覆盖计划](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/24-dataset-coverage-expansion-v10-20261102.md)。
- 参考矩阵SHA `03459facf6f86a919e10d9a0acef413b89c5a5d4ffd232352260722b05d0266e`；增量SHA `fd5fc213295de50d8ffe4a38fd5c8b4fbc81517474bbd378341412286e3ab74b`。
- v15比较SHA `bcf037cf8b036d91955f46d080bbf535d873b96529c42321f4d519e002b091cb`；BEV0.8B报告SHA `8efd6d8205940a0b979fcd453b025e01a85c86240546a26d66b663639fa22615`。
- 本次本地证据：`bev-9b-deployment-current.*`、`bev2b-result-independent-current.*`、`next-npu-candidate-current.*`、`formal-claim-independent-current.*`、`formal-claim-snapshot-fix-current.*`、`next-stage-replan-review-current.md`。

阶段计划不是实验预注册。指标、阈值、输入身份仍由各冻结合同与实际报告约束；更正记录日期和原因，过程文件不上传远程Wiki。
