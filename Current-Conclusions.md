# 当前实验结论

当前资源与进度（2026-11-09，175主机14:24:27 UTC脚本快照）：NGA当前无NPU实验运行；其他项目两个TP4容器映射0–3及4–7，NGA资源窗口待确认，映射不等于硬件满载。H2两路已exit137、OOMKilled=false，终止原因未明；最后心跳2603/2647，两路均有第2600步checkpoint候选，两份第2600步checkpoint已完成真实CPU完整验证并获独立内容验收；恢复源码及失败记录接续仍待完成，尚未续训。K1 hard保持7/8；9B seed2 DEV已完成9/9前向及资源释放，CPU结果误写事件已隔离，固定RC1下CPU恢复的启动终态修正已获独立源码PASS，实际CPU重算已完成（计算/服务/owner终态均exit0，约7.3秒），九份DEV保存向量及标签投影已获独立数值PASS，新结果消费路径及静态启动绑定仍在接入，尚无正式TEST。既有科学读数不变。[配置、决策与下一阶段计划](Research-Status-and-Plan)。

继续使用固定 `engineering-base-rc1`。前一轮K1四规格八路训练均完成3116步并exit0；不包括当前H2；当前运行状态与已验收指标分开维护：

| 模型／范围 | 训练 | 当前DEV／TEST状态 |
| --- | --- | --- |
| 0.8B、2B，各两seed | 四路均完成3116步、exit0 | 完整DEV与CPU评分完成；同环境Base对比已验收，见下文 |
| 4B，两seed | 两路均完成3116步、exit0 | 完整DEV及自身Base配对收益已验收；两路TEST推理及释放链完成 |
| 9B，两seed | 两路均完成3116步、exit0；八路训练全部完成 | 完整DEV及自身Base配对收益已验收；两路TEST推理及释放链完成 |
| 四个同环境Base对照 | 不训练 | 四路K0推理、评分均exit0，最后一路于15:26 UTC完成 |
| 27B四卡DEV | 不适用本次推理 | 五条DEV×三条件全部完成并独立限定验收，723次候选前向；full 2/5、blank 0/5、question-only 0/5。保存logits的CPU归约通过固定容差；exit0且四卡已释放，非公共TEST结论 |
| 本轮12成员同TEST | — | 12项推理及释放链完成，实际包访问已独立验收。身份接口修复通过独立审查后，CPU重算退出0：12成员重建、8个自身Base比较单元及参考对齐均complete，耗时20.555秒、CPU workers2。完整数值分析及独立科学审查已通过，见[十二成员结果](RC1-Full-Family-Same-TEST) |

**Open-Jev 显存优化**：[E41限定结果](Open-Jev-E41-Memory-Conclusions)已完成独立保存产物审查：两模型各10/10输出比较精确一致。单卡L1L2使2B峰值allocated/reserved从12.526002/14.142578降至10.884640/12.857422 GiB，9B从15.520148/17.572266降至15.409602/17.570313 GiB；9B的L2单项无显存收益。仅限两个固定输入，历史两个JEVal单元仍未准入，参考覆盖保持36/38。

**共享前缀效率诊断**：[共享前缀DEV实验](RC1-Shared-Prefix-DEV)独立数值复算与Astra最终审查通过（限定发布）。9B seed2 的 DEV192 上，shared-prefix 相对 right-padding 三组 paired raw wall 均更低，速度比为 2.296–2.356×，wall 降低 56.45–57.55%；最大数值差异 0.000146 nat，无 argmax flip。该结论只适用于 DEV192 的单卡 scoped feasibility，不替换 TEST 评分口径，不代表生产或多卡收益。

**H2独立探索**：[4B候选竞争损失双seed](RC1-Candidate-Loss-DEV)原为各单卡训练，现两路exit137，恢复核查中，尚无完整DEV/TEST收益。诊断producer/native已exit0并释放；66文件真实输入清单和元数据已接受，早期CPU启动因挂载检查上下文错误失败；修复经独立接受后，真实CPU容器与事件均exit0（约40.43秒）。独立复算2977行确认梯度374、moments339、参数234行超限，结论INCONCLUSIVE；没有candidate-arm比较。保存目标因素分析已独立接受，决定结束本条效率资格诊断，原H2不变，不新增诊断或采用提速。同TEST静态预置和单seed独立绑定已限定接受；事件延迟源校验修复已独立接受，CPU事件服务已实际启动并验证进程身份；最终汇总凭据循环修复已独立接受，静态部署已独立接受，均不改变成员或指标。 新增事件→审查→TEST启动桥接原候选未通过审查且未上线；六项定点修复经独立审查接受，修正版已实际启动：两个按seed独立的CPU调度进程存活，当前等待各自真实产物，事件触发加600秒兜底。配置了后续审查/绑定/启动任务，但实际H2 TEST仍未开始。

**K1 hard-v1训练迁移**：7/8 DEV数值资格通过，7/8 TEST推理完成，7/8描述性结果独立验收；无整体性能门禁PASS。统计口径固定为1088题／134判别对，已知TEST上的探索性结果，0.8B、2B和4B固定双seed均值已验收，一致性NOT_MEASURED。

| TEST／协议 | 模型／seed | Base→K1正确数/1088 | Base→K1判别对双侧正确/134 | NLL／Brier／ECE | 状态 |
| --- | --- | --- | --- | --- | --- |
| hard-v1，本地full-label | [0.8B seed3](RC1-K1-Hard-Transfer-TEST) | 355→396 | 4→24 | 均退化 | 描述性结果已验收；long_policy 42→21/200 |
| hard-v1，本地full-label | [2B seed3](RC1-K1-Hard-Transfer-2B-TEST) | 408→452 | 29→35 | 均退化 | 描述性结果已验收 |
| hard-v1，本地full-label | [4B seed3](RC1-K1-Hard-Transfer-4B-TEST) | 571→536 | 47→33 | 均退化 | 描述性结果已验收；ordinal误差部分改善 |
| hard-v1，本地full-label | [9B seed3](RC1-K1-Hard-Transfer-9B-TEST) | 588→593 | 46→44 | 均退化 | 描述性结果已验收；ordinal结果有升有降 |
| hard-v1，本地full-label | [0.8B seed2](RC1-K1-Hard-Transfer-08B-TEST) | 355→379 | 4→26 | 均退化 | 描述性结果已验收；双seed平均准确率+2.9871个百分点 |
| hard-v1，本地full-label | [2B seed2](RC1-K1-Hard-Transfer-2B-TEST) | 408→453 | 29→33 | 均退化 | 描述性结果已验收；双seed平均准确率+4.0901个百分点 |
| hard-v1，本地full-label | [4B seed2及双seed](RC1-K1-Hard-Transfer-4B-TEST) | 571→560 | 47→39 | 均退化 | 双seed平均正确548/1088，较Base −2.113971个百分点；ordinal误差改善 |
| hard-v1，本地full-label | 9B seed2 | — | — | — | 待DEV资格；不纳入均值 |

[预注册协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-K1-EXISTING-HARD-TEST-2026-11-09.md)。134对是不同输入、不同gold的判别对，不是一致性指标；本地协议不等同发布者原生端点。

**Ordinal DEV完整结论**：每格128条DEV，正确数如下；八格argmax控制严格排序均0/8，未超过常量grade2的MAE0.4453125。12组条件配对全部未通过低翻转诊断。完整分数及限制见[Ordinal DEV](Ordinal-DEV-Driver-Protocol)。

| 条件 | 0.8B正确数/128 | 2B正确数/128 | 状态 |
| --- | ---: | ---: | --- |
| chat_0_4 | 19 | 13 | 描述性结果已验收；不晋级 |
| chat_1_5 | 16 | 19 | 描述性结果已验收；不晋级 |
| plain_0_4 | 17 | 60 | 描述性结果已验收；不晋级 |
| plain_1_5 | 11 | 74 | 描述性结果已验收；不晋级 |

**H2训练效率**：[有界工作量分析](H2-Training-Efficiency)已独立验收，最近233条/seed支持慢窗口与重复候选token量关联；没有测出步内各阶段占比，不授权改batch或scalar优化。

**异步执行与效率**：Ordinal既有五次释放→后继启动间隔24.17–32.17秒，平均26.44秒，仅适用于该批次。当前K1 seed2顺序控制器已完成0.8B、2B和4B，CPU分析不作为后续NPU依赖。跨主机Ceph事件遗漏使0.8B释放后等待600秒兜底才接续；已审完成通知候选尚未在安全交接点部署。CPU执行器绑定已独立接受并实际启动，但0.8B分析因旧LAUNCH-REVIEW路径缺失而exit1，原始评分成功且失败证据保留；有限路径修复已通过独立审查，新观察器已启动，0.8B新分析四步exit0；0.8B科学审查已接受限定描述性结果，2B科学审查与发布范围澄清完成，4B科学审查已通过，双seed描述性结果已验收。[效率与限制](Research-Status-and-Plan)。

[27B首步更新](Qwen38-27B-First-Update)已完成四卡重试并获限定工程验收，四卡已释放；这不代表27B训练收益或公共TEST成绩。正式7064条件／51220候选前向的CPU准备及断点续跑、完成证据修复已独立接受并部署；尚待具体四卡窗口及启动绑定，未新增正式推理。监控维持脚本事件／600秒节奏。[实验设置](Functional-Training) · [研究状态与计划](Research-Status-and-Plan)。

[小模型DEV结论](RC1-Small-DEV-Conclusions)及同环境自身Base配对收益已独立验收：0.8B固定两seed平均decision/transfer为82.52%/64.41%，相对Base为+24.13/+3.89 pp；2B为84.97%/72.03%，相对Base为+20.89/+8.92 pp。这些是DEV描述性结果，不是本轮TEST成绩。0.8B迁移NLL均值和两个seed的ECE变差，PAWS等子任务退化；NOTA双侧正确仅15–18/36等负面诊断继续保留。[4B同环境配对DEV](RC1-4B-DEV-Conclusions)已独立验收：两seed平均decision 86.9462%、transfer 80.4878%，相对自身Base +8.860759／+10.365854 pp；两seed PAWS均从67/80降到62/80。[9B同环境配对DEV](RC1-9B-DEV-Conclusions)已独立验收：两seed平均decision 87.3813%、transfer 81.7073%，相对自身Base +8.030063／+7.774390 pp；两seed emotion和PAWS退步。四规格DEV均已验收；当前十二成员TEST结果已独立限定验收，详见[完整结果](RC1-Full-Family-Same-TEST)。

历史七成员结果：近期 Qwen 四规格112/112格已验收，其中包含大候选20格，Jev-bench88格为子集。0.8B Primary两种子均值：decision-v7 83.333333%，transfer-v4 67.530488%；相对自身Base提高28.500000/4.725610个百分点，冻结90%配对区间均高于零。七成员实际CPU来源/算子重建和发布完成，559项输入绑定复核通过。[完整结果与限制](Qwen35-Final-Same-TEST)。迁移ECE变差，不能宣称所有指标提升；与PT比较区间跨零，本地Kev参考仍领先。1856题原始参考到转换数据的字段映射已独立验收；不同接口、外层空白差异及历史audit终态绑定缺失仍保留。


**本轮十二成员同TEST**：四尺寸×Base/seed2/seed3与两任务共八个自身Base比较已独立限定验收。两seed平均相对自身Base，decision/transfer依次为0.8B +28.583333/+4.801829、2B +21.375000/+10.518293、4B +10.541667/+4.573171、9B +7.708333/+6.097561个百分点；90%条件问题bootstrap区间均大于零。43项来源控制达到或超过clean，0.8B和4B迁移ECE及4B seed3迁移NLL存在退化。准确率不是一致性；不据此宣称门禁、选型或业务就绪。[任务／模型矩阵、全部数值与限制](RC1-Full-Family-Same-TEST)。

新增参考分支与补齐任务：

| 范围 | 当前结论与状态 | 下一步 |
| --- | --- | --- |
| [Qwen3.8-27B](Qwen38-27B-Engineering-Forward) | 精确v10四卡工程探针已限定验收：4个21–22token输入，有限FP32输出，单卡峰值reserved22.127–26.963GiB；exit0及实际释放通过。 | 已纳入当前正式技术方案：参考推理→四卡LoRA→DEV→同TEST。五条DEV×三条件、723次候选前向的修复重试已完成并独立限定验收；full 2/5、两种控制均0/5，控制预测相同但数组均不同。单个保存logits的CPU归约通过固定容差，非独立模型前向；四卡已释放。四卡LoRA修复重试已exit0，实际更新、检查点及释放已独立限定验收。尚无27B公共TEST或训练结论；[方案](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/31-qwen38-27b-technical-plan.md)。 |
| [Kev documents/devtools](Kev-Documents-Devtools-Public-TEST) | Base四规格×两任务8/8已验收。 | Instruct四规格×两任务8/8已验收，[完整Base/Instruct矩阵](Instruct-Complete-Matrix-Public-TEST-Conclusions)综合审查通过。分列准确率、概率质量及判别对；无全面优胜或自身训练收益声明。 |
| [2B/4B/9B既有训练DEV](Scale-DEV-Scoped-Conclusions) | 原报告重建与配对算术已限定验收；发现额外解码非校准report-half行，未见指标聚合使用。 | 定点修复读取边界、补齐来源/数值适用凭据和实际DEV消费者；尚无新TEST资格。 |
| [Kev hard-v1](Kev-Hard-Fixed-Base-TEST) | 0.8B、2B、4B及9B Base描述性TEST已独立验收：分别355/1088、408/1088、571/1088及588/1088；语义变化32/134、63/134、73/134及79/134，双侧正确4/134、29/134、47/134及46/134。700记录／1088题，134对中43对候选顺序不同；2B概率指标较uniform更差。 | 四模型综合已独立限定验收；运行状态另行维护。4B→9B时Noul正确数169→167/226、choice双侧正确17→11/51，整体ECE10上升。4B有517题错误，9B有500题错误、ECE高于uniform；对照与来源限制见结果页。固定Base与历史Kev原生接口及温度分列，不作训练收益或门禁通过结论。 |
| [统一Docker工程基座](Engineering-Base) | 固定rc1镜像已实际完成四规格×两种子的8个训练冒烟，并启动全部续训；现有CPU评分和恢复的限定验收保持有效。 | 正式release尚未完成，但不阻塞正常实验。只优先修复运行、恢复或结果正确性问题；接续DEV、异步评分和缺失参考单元排队，扩展加固后置。 |


按任务／协议 × 模型维护当前结论与状态，**原位替换，不追加流水账**。详情见链接，历史见 Git。“已验收”仅指该项结果独立复核通过。

**参考工作对齐补充（已限定验收）**：[4B/9B同来源TEST对照](RC1-Family-Reference-Alignment)分列continuation、Kev原生/T=1及发布者聚合值。八个seed/任务单元对原生Kev准确率两升一平五降，NLL/Brier/ECE均更差；无配对显著性或训练优于参考结论，Kev-2B仍缺失。

## 参考模型 TEST / OOD

[历史参考矩阵](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md)：38 个模型×数据集单元中 36 个有结果；余 2 个 Open-Jev×JEVal 单元数值准入失败，指标为空。原因分析已限定验收：chunk8引入数值漂移，超出原始重复误差。当前观察接口不能证明完整批次显存上界，独立审查后停止扩展该工具路线；2B可行性仍未知，两个缺口保留。不同统计口径单列。

| 任务／评测协议 | 模型（Qwen3.5 Base） | 正确数／题数 | 准确率 | score MAE | 当前状态 |
| --- | --- | --- | --- | --- | --- |
| **BEV 公共 TEST · typed-exact** | 0.8B | 2847/6518 | 43.679043% | 1.157122 | 已验收 |
| **BEV 公共 TEST · typed-exact** | 2B | 3311/6518 | 50.797791% | 1.352423 | 已验收 |
| **BEV 公共 TEST · typed-exact** | 4B | 3734/6518 | 57.287512% | 1.217327 | 已验收 |
| **BEV 公共 TEST · typed-exact** | [9B](BEV-9B-Public-TEST) | 3980/6518 | 61.061675% | 0.963289 | 已验收 |
| **BEV 原生完整 TEST · full-label** | [0.8B](Native-Full-Panel) | 24329/46320 | 52.523748% | — | 已验收 |
| **BEV 原生完整 TEST · full-label** | [2B](Native-2B-Full-Panel) | 26782/46320 | 57.819516% | — | 已验收 |
| **BEV 原生完整 TEST · full-label** | [4B](Native-4B-Full-Panel) | 30552/46320 | 65.958549% | — | 已验收 |
| **BEV 原生完整 TEST · full-label** | [9B](Native-9B-Full-Panel-Recovery) | 30465 / 46320 | 65.770725% | — | 已验收（固定基座 TEST；不代表训练收益） |
| **BEV counterfactual TEST · full-label** | [0.8B](BEV-Counterfactual-Public-TEST) | 1229/2386 | 51.508801% | — | 已独立验收 |
| **BEV counterfactual TEST · full-label** | 2B | 1538/2386 | 64.459346% | — | 已独立验收 |
| **BEV counterfactual TEST · full-label** | 4B | 2123/2386 | 88.977368% | — | 已独立验收 |
| **BEV counterfactual TEST · full-label** | 9B | 2173/2386 | 91.072925% | — | 已独立验收 |
| **BEV skills TEST · hard-label** | [0.8B](BEV-Hard-Skills-Public-TEST) | 4960/10316 | 48.080651% | — | 已独立验收 |
| **BEV skills TEST · hard-label** | 2B | 6224/10316 | 60.333463% | — | 已独立验收 |
| **BEV skills TEST · hard-label** | 4B | 7221/10316 | 69.998061% | — | 已独立验收 |
| **BEV skills TEST · hard-label** | 9B | 7358/10316 | 71.326095% | — | 已独立验收；软目标见事后描述性补充 |
| **BEV hard TEST · hard-label** | 0.8B | 5677/14479 | 39.208509% | — | 已独立验收 |
| **BEV hard TEST · hard-label** | 2B | 7688/14479 | 53.097590% | — | 已独立验收 |
| **BEV hard TEST · hard-label** | 4B | 8748/14479 | 60.418537% | — | 已独立验收 |
| **BEV hard TEST · hard-label** | 9B | 9701/14479 | 67.000483% | — | 已独立验收 |

三组 BEV 的样本范围或统计协议不同，不能跨表比较收益。各组仅用于固定基座规模比较；typed-exact 准确率随规模上升但 score MAE 不单调，原生 full-label 的 4B 比 2B 高 8.139033 pp，9B 比 4B 低 0.187824 pp。所有结果均不等于训练收益；文献 vLLM/top20/Tacit 的统计口径另列。

## 大候选发布TEST · 本地代码表协议

每格1000条；表中为accuracy / macro-F1。协议保留全部候选，以共享单token代码读出；不等于原始发布端点评测。空格表示尚未验收，不代表没有执行。

| 任务 | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | --- | --- | --- | --- |
| Banking77（77类） | 2.2% / 0.009851 | 1.2% / 0.000310 | 44.0% / 0.418439 | 42.4% / 0.420573 |
| CLINC150/OOS（151类） | 0.7% / 0.000350 | 0.8% / 0.001112 | 42.3% / 0.506465 | 38.7% / 0.472384 |
| MASSIVE（60类） | 0.3% / 0.000100 | 0.3% / 0.000100 | 45.9% / 0.410654 | 40.5% / 0.355926 |
| LEDGAR（100类） | 4.6% / 0.013509 | 6.8% / 0.012560 | 60.0% / 0.450902 | 58.7% / 0.410449 |
| GoEmotions（28类） | 2.1% / 0.018145 | 3.5% / 0.010085 | 16.1% / 0.182929 | 19.1% / 0.093968 |

Banking0.8B/2B仅预测5/2类，AA代码占941/992题；CLINC0.8B/2B仅预测4/3类，O/AA代码占853/991题，两者OOS召回均0（支持187条）。全部5000题的源、prompt、tokenizer、候选映射、保存logit和评分核验通过，每格1000个概率向量各不相同。可以报告决策集中，不能据固定映射证明代码/位置偏置的因果；CLINC常量OOS的描述性准确率18.7%明显高于两小模型。Banking每类仅6–20题，CLINC150类低于30题，细类指标须连同分母使用。[完整指标与证据](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-LARGE-CANDIDATE-INCREMENT-2026-11-04.json) · [前瞻协议与限制](Large-Candidate-Fixed-Base-TEST)。这些固定基座结果不是训练收益。

Banking9B准确率低于4B，但macro-F1略高、NLL更好而Brier更差；不存在所有指标一致的规模收益。CLINC4B仍完全不预测OOS，召回0/187。新增两格完整2000题映射、tokenizer与保存算术诊断通过，保持同一冻结协议。

MASSIVE2B对1000题全部预测AA/iot_hue_lighton（该类仅3条gold），保存概率向量仍不同；4B/9B对无TEST支持的cooking_query分别预测134/285次。MASSIVE保留60注册类、58有支持类，LEDGAR为100/95，macro-F1与balanced accuracy分母因此不同；不能事后删除零支持类抬分。新增七格7000题完整诊断通过。MASSIVE与发布train/validation精确重叠3/1条；LEDGAR无定义字段保留null。

## Typed Decisions 公共 TEST

| 模型 | Accuracy | KL(q‖p) | Brier | ECE10 | 状态 |
| --- | ---: | ---: | ---: | ---: | --- |
| 0.8B Base | 38.4% | 0.639049439 | 0.319158819 | 0.208538028 | 已独立验收 |
| 2B Base | 46.0% | 0.489223254 | 0.247655881 | 0.123971923 | 已独立验收 |
| 4B Base | 55.7% | 0.404785680 | 0.194924770 | 0.070808215 | 已独立验收 |
| 9B Base | 58.5% | 0.308770753 | 0.157799407 | 0.037623090 | 已独立验收 |

每模型400states／2000questions。评分公式已逐条核对发布者实现；单问full-label推理不同于发布者五问端点。2B总体指标更优，但score子类准确率34.0%→32.5%；不是训练收益。[协议与详细结果](Typed-Decisions-Qwen-Public-TEST)。

## 非 BEV ordinal 公共 TEST：固定基座

下表每格依次为accuracy／argmax MAE；每模型、每面板1000条，八格均已验收。

| 面板 | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | --- | --- | --- | --- |
| HelpSteer2 verbosity | 16.7%／1.091 | 15.5%／1.119 | 31.6%／1.212 | 35.0%／0.966 |
| STS-B | 23.6%／1.616 | 21.6%／1.620 | 42.4%／0.782 | 43.8%／0.678 |

HelpSteer2四规格均弱于描述性常数grade2（61.9%／0.463）；STS-B 4B／9B优于常数grade3（20.3%／1.322）。常数是TEST人口诊断，不是学习得到的留出结果。STS-B 9B的expected-index MAE仍比4B差；完整概率指标与限制见[面板结果](Jev-Bench-Ordinal-Public-TEST)。本地ordinal口径不等于Jevify原生端点／scorer；没有训练收益声明。

## 训练与 DEV 对照

下表 decision / transfer 为各自 DEV 准确率。不同控制与评测协议不合并成一个总分。

| 实验 | 模型／变体 | 当前结论 | 状态 |
| --- | --- | --- | --- |
| **正式 DEV** | [0.8B primary s2](Formal-Primary-S2-DEV) | decision 82.911392%；transfer 64.481707% | 已验收、成员已绑定 |
| **正式 DEV** | [0.8B primary s3](Formal-Primary-S3-DEV) | decision 81.882911%；transfer 65.853659% | 已验收、成员已绑定 |
| **正式 DEV** | [0.8B samechip s2](Formal-Samechip-S2-DEV) | decision 83.148734%；transfer 65.548780% | 已验收、成员已绑定 |
| **正式 DEV** | [0.8B diffchip s2](Formal-Diffchip-S2-DEV) | decision 83.781646%；transfer 64.024390% | 已验收、成员已绑定 |
| **正式控制 DEV** | [0.8B PT s3](PT3-DEV-Qualification) | decision 83.781646%；transfer 65.548780% | 已验收、成员已绑定 |
| **正式控制 DEV** | [0.8B QO s2](QO-Seed2-Release-Only-DEV) | drop-input 控制：decision 40.110759%；transfer 44.359756% | 已独立验收、成员已绑定 |
| **正式控制 DEV** | [0.8B PT s2](PT-Seed2-Training-Recovery) | decision 83.860759%；transfer 65.701220%；ordinal控制存在近全拒答 | 完整成员及九成员整体资格通过；最终TEST计分、CPU重建与限定范围科学审查均完成 |
| [PT3 / R0 对照](PT3-R0-Control) | 0.8B Instruct，PT s3 与重评分 R0 | 20 条 B1 均未通过，10 条 B4 均不准入；仅单种子诊断 | 结果已验收；无训练收益结论 |
| [K0 身份控制](K0-Current-Identity-Control) | 0.8B Base / Instruct（成对控制） | 10 c32、10 own 通过，10 cross 失败 | 已验收；两个成员已绑定 |
| **工程 DEV** | 0.8B LoRA，历史 v15 两种子 | decision 平均 +24.9604 pp；transfer +2.5152 pp，90% CI 跨 0 | 已完成；不代表正式 TEST 收益 |
| **工程 DEV** | [9B LoRA，seed2](9B-Two-Seed-Engineering-DEV) | decision 87.420886%；transfer 82.926829% | 已验收；描述性 DEV |
| **工程 DEV** | 9B LoRA，seed3 | decision 87.420886%；transfer 81.097561% | 已验收；描述性 DEV |

2B／4B／9B六个已训练适配器及三个同规格K0的前瞻复用方案获Astra有条件接受，实际资格未通过；来源重建、配对统计与规模专用验收仍待闭合。CPU长度核查已复现：最长7505tokens、225题超过4096，评测不截断。保留历史工程来源，不重训以补审批记录。

九成员DEV资格及first-K1预先选择保持不变。七成员同 TEST 计分和CPU发布均成功，14个唯一模型/任务消费记录已核验；独立科学审查接受冻结范围内的准确率、配对对比、T=1概率及完整诊断字段。详见[同 TEST 结果](Qwen35-Final-Same-TEST)。不据 TEST 更换模型、种子、阈值或训练方案。

## 工程验证与效率

本轮rc1 TEST的早期calibration计时已限定复核：0.8B Base／0.8B seed3／2B seed2为2.828／2.541／1.822问题条件/秒/卡，均1卡，reserved为5.504／5.584／10.063GiB/卡。计时包含加载、CPU及NPU同步工作；不是纯算子吞吐，也不支持整轮ETA。整组资源回调阻塞已修复，见[当前状态与效率](Research-Status-and-Plan)。

| 模型（Qwen3.5 Base） | 原生 DEV72 参考等价 | DEV72 分片 | 长上下文／配置复用 | 同负载性能比较 |
| --- | --- | --- | --- | --- |
| 0.8B | [精确一致 · 已验收](Native-DEV72-Equivalence) | [精确一致 · 已验收](Native-DEV72-Shard-Validation) | [配置复用已验收](Native-08B-Configuration-Reuse-DEV) | — |
| 2B | [精确一致 · 已验收](Native-2B-DEV72-Reference) | [精确一致 · 已验收](Native-2B-DEV72-Shards) | — | [6516 问 · 数值一致已验收](Native-2B-Matched-Performance) |
| 4B | [精确一致 · 已验收](Native-4B-DEV72-Reference) | — | — | — |
| 9B | [精确一致 · 已验收](Native-9B-DEV72-Reference) | — | [精确一致 · 已验收](Native-9B-Long-DEV) | — |

参考等价每模型 216 次新 forward；分片每模型 72 次新计算，仅验证单卡数值等价。长上下文三长度×三路径的结论仅适用于 0.8B 和 9B 链接，9B 覆盖 8192 长度。2B 同负载数值等价与描述性计时已验收，但两组计算时间比方向不一致，不能认定稳定生产提速；以上均不构成跨卡加速或训练收益；“—”表示本页暂无结论。

| 能力／测量 | 当前结论 | 状态 |
| --- | --- | --- |
| [评测 profiling](DEV-Evaluation-Profile) | 1024 问、单卡；5.133668 问/秒/卡（1 卡，reserved 7.810547 GiB）；同步 trace 解析有显著额外开销 | 已测量；开销比不作提速比 |
| [异步解析与具名 forward](DEV-Named-Forward-Profile) | CPU/NPU 分离；已验证释放后 CPU 消费与逐 forward 归属 | 已验收；端到端提速仍待同负载实测 |
| [CPU 数值评分并行](CPU-Parallel-Numeric-Scoring) | 46320 条读数结果精确一致；消费者测量区间 1441.01→248.71 秒，本次观察比 5.79× | 全量基准已验收；hard/skills已绑定4线程评分，生产加速待实测 |
| 最终评测异步生命周期 | 十二成员同TEST推理、释放后CPU消费及结果独立验收已完成 | 既有路径结果有效；H2按seed事件接续已部署，真实完成后的端到端执行仍待验证 |
| [编码复用／长度分桶](Evaluation-Efficiency) | 优化探针；编码复用收益不稳定；分桶未通过零容差 | 尚无可发布的稳定生产提速 |
| [大候选协议探针](Large-Candidate-Protocol-DEV) | 四模型短204次、长36次forward均完成，独立完整词表重建精确一致 | 探针不是TEST成绩；正式结果另列 |
| [交叉候选接口 DEV](Crossed-Candidate-Interface-DEV) | 四模型576份保存数组完整词表精确一致，数值复核通过 | 四规格各672请求NPU推理已完成；2B/4B exploration与0.8B诊断confirmation的限定范围CPU复算完成。2B/4B语义探索为负，confirmation保持锁定；0.8B诊断18/18要求失败，9B为17/18失败。不晋级 |
| [自动队列与接续](Experiment-Queue-and-Dependencies) | Ordinal8/8实际推理完成，队列exit0；六格内部自动接续24–32秒 | 本批推理/评分/描述性科学验收均已结束；无驱动晋级，已完成任务不算新ready库存 |

近期六面板／协议×四规格共24格：24格结果均已验收。这不是完整跨来源NxM分母；历史36/38是异构参考清单。skills每模型1280条软标签题的概率质量已完成独立CPU复算，按choice/Noul/score列为事后描述性补充，不新增推理格。现有非BEV [HelpSteer2 verbosity和STS-B](Jev-Bench-Ordinal-Public-TEST)共8格结果均已验收；STS-B保留已发现的train/validation重叠标记。当前无需新增业务决策。固定基座公共TEST继续独立推进，九成员资格与first-K1选择已完成；冻结候选同 TEST 收益已限定范围验收，继续补齐任务矩阵与参考语义证据。

[详细指标与协议](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) · [数据覆盖](Dataset-Coverage) · [端到端审查](System-Review) · [研究状态与计划](Research-Status-and-Plan)

| Released TEST / local full-label | Qwen0.8B Base | Qwen2B Base | Qwen4B Base | Qwen9B Base |
| --- | --- | --- | --- | --- |
| [PAWS](Jev-Bench-PAWS-BoolQ-Public-TEST) | 68.4%, accepted | 74.4%, accepted | 82.6%, accepted | 82.5%, accepted |
| [BoolQ](Jev-Bench-PAWS-BoolQ-Public-TEST) | 67.6%, accepted | 79.6%, accepted | 82.7%, accepted | 86.2%, accepted |

PAWS2B's higher total accuracy coexists with lower Yes recall (46.53% versus85.19%); not uniform class-wise improvement. Released-subset lineage and local endpoint limits remain binding.

| Released TEST / local full-label | Qwen0.8B Base | Qwen2B Base | Qwen4B Base | Qwen9B Base |
| --- | --- | --- | --- | --- |
| [SMS Spam](Jev-Bench-SMS-MNLI-ARC-Public-TEST) accuracy | 85.5% | 74.75% | 94.375% | 96.375% |
| SMS spam recall | 2/115 | 99/115 | 80/115 | 91/115 |
| [MNLI](Jev-Bench-SMS-MNLI-ARC-Public-TEST) accuracy | 35.9% | 64.2% | 78.5% | 81.2% |

八格已完成全量独立复算，主智能体再次核验14662份证据。MNLI0.8B有999/1000个entailment预测、另两类召回零，已核查映射和保存logit，不是成功能力声明；因果诊断仍需独立DEV探针。SMS总分需结合spam召回；always-ham为85.625%描述性对照。派生发布TEST、已知重叠与端点限制见[精确结果](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-SMS-MNLI-INCREMENT-2026-11-04.json)，不代表训练收益。

| ARC derived-release TEST | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | ---: | ---: | ---: | ---: |
| Accuracy（各1000题） | 57.1% | 77.5% | 91.1% | 93.5% |

ARC四格及skills9B已完成独立重建，主复核28812证据指纹一致。ARC候选数3/5的子组仅4/3题；skills完美qid中的一个n30单元为常量gold，均不作泛化或一致性成功声明。[精确结果及限制](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-ARC-SKILLS-COMPLETION-2026-11-04.json)。

| 新增 released TEST | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | ---: | ---: | ---: | ---: |
| StrategyQA closed correct/687 | 344 | 407 | 402 | 384 |
| StrategyQA grounded correct/687 | 414 | 557 | 555 | 547 |
| SST5 accuracy／argmax MAE | 18.2%／1.923 | 31.5%／1.074 | 52.3%／0.565 | 53.0%／0.540 |

十二格已独立验收。StrategyQA提供证据后的读数更高，但不是训练收益或配对一致性；closed表现不随规模单调提高。SST5 0.8B的974/1000预测集中于最高等级，前三等级召回零，已完整核查映射和算术，仍属能力负面结果。[完整指标与限制](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-STRATEGYQA-SST5-INCREMENT-2026-11-04.json)。

## Yelp5／HelpSteer helpfulness：固定基座 TEST

每格1000题；本地ordinal口径，非发布者原生端点复现、非训练收益。精确数据见[主仓结果](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-YELP-HELPFULNESS-INCREMENT-2026-11-04.json)。

| 任务／指标 | 0.8B | 2B | 4B | 9B |
| --- | ---: | ---: | ---: | ---: |
| Yelp5 accuracy | 25.1% | 52.5% | 62.7% | 60.8% |
| Yelp5 argmax MAE | 1.658 | 0.594 | 0.410 | 0.438 |
| Yelp5 expected MAE | 1.251373 | 0.529634 | 0.441932 | 0.514208 |
| Yelp5 RPS | 0.234082 | 0.085530 | 0.075226 | 0.084412 |
| Helpfulness accuracy | 38.9% | 38.9% | 37.7% | 37.7% |
| Helpfulness argmax MAE | 1.064 | 1.074 | 0.940 | 0.956 |
| Helpfulness expected MAE | 0.969857 | 0.998699 | 0.960818 | 0.922211 |
| Helpfulness RPS | 0.171084 | 0.175266 | 0.159068 | 0.156607 |

Yelp5的4B优于9B四项读数。Helpfulness四模型accuracy均低于该TEST人口常量最高等级41.8%；0.8B只预测两个最高等级。映射与保存logits算术已独立复核，类别塌缩作为负结果保留，不作checkpoint/prompt因果归因。常量是描述性对照，不是训练所得留出基线。

## FEVER supplied-evidence binary TEST

FEVER evidence四规格完整独立复算通过，均1000/1000有效；本地gold-evidence二分类，非official FEVER三分类/检索分数，非训练收益。

| 指标 | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | ---: | ---: | ---: | ---: |
| Accuracy | 52.8% | 85.9% | 93.2% | 94.5% |
| Support correct/502 | 500 | 490 | 456 | 468 |
| Refute correct/498 | 28 | 369 | 476 | 477 |

0.8B有970/1000个support预测，refute召回仅28/498；映射及保存logits已核验，保留为能力负结果。常量support为50.2%描述性对照。源发布TEST与其train/validation无精确重叠，但原始上游split与预训练不重叠尚未证实。NEI未覆盖。

[协议与完整结论](Jev-Bench-FEVER-Public-TEST)。

## MMLU positioned released TEST

MMLU四规格共4000条完整独立复算通过，均1000/1000有效；本地positioned-candidate released TEST，不等于上游完整MMLU或发布者原生端点。验收状态以对应结果页为准。

| 指标 | 0.8B | 2B | 4B | 9B |
| --- | ---: | ---: | ---: | ---: |
| Accuracy | 37.4% | 52.7% | 70.7% | 74.9% |
| A位置预测数/1000 | 682 | 512 | 224 | 190 |

重复描述A/D题保留，gold D，四模型都选A，按冻结指标计错。57个学科中52个n<30，全部极端0/1分组也属小样本，不作泛化结论。没有精确release train/validation请求重叠，但有1条validation同state异问题。无训练收益声明。

[完整协议与结果](Jev-Bench-MMLU-Public-TEST)。

## ChaosNLI / Civil Comments hard and soft TEST — accepted, 2026-11-04

All 14,396 saved readouts were independently reconstructed; parent rehashed 29,536 evidence files without mismatch. Metrics are NGA prospectively specified formulas, not original publisher endpoint/scorer equivalence.

| Panel / metric | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | ---: | ---: | ---: | ---: |
| chaosnli Accuracy | 46.278924% | 55.597248% | 50.343965% | 59.787367% |
| chaosnli TVD human | 0.374126194 | 0.303080188 | 0.343244182 | 0.289369624 |
| chaosnli Soft Brier vector | 0.331774344 | 0.206601265 | 0.278169589 | 0.192805710 |
| chaosnli Soft CE nats | 1.292310694 | 1.098808273 | 1.272348657 | 1.123949422 |
| chaosnli ECE15 | 0.266674887 | 0.089062904 | 0.261470631 | 0.095945442 |
| civil_comments Accuracy | 92.300000% | 87.300000% | 76.950000% | 82.750000% |
| civil_comments TVD human | 0.279914412 | 0.295926175 | 0.248135100 | 0.192701535 |
| civil_comments Soft Brier vector | 0.176807675 | 0.204694789 | 0.205619339 | 0.142711265 |
| civil_comments Soft CE nats | 0.464435554 | 0.490515605 | 0.464949310 | 0.385201015 |
| civil_comments ECE15 | 0.251565683 | 0.224792749 | 0.027242978 | 0.032746543 |

ChaosNLI n=1599/model; Civil Comments n=2000/model. ChaosNLI 0.8B predicts entailment 1597/1599; neutral/contradiction recalls are zero. Civil 0.8B predicts non-toxic for all 2000, so 92.3% equals the majority constant and toxic recall is 0/154. Toxic recalls for 2B/4B/9B are 33/154, 100/154, 70/154. High total accuracy is not toxic-detection success.

TEST mean-human distributions are descriptive oracle baselines. ChaosNLI TVD baseline=0.316499958; only 2B/9B beat it. Civil TVD baseline=0.140898570; all models are worse. Civil scalar Brier is half the vector value; do not mix the two conventions.

Civil has 3 exact TEST requests overlapping release train, none with validation. ChaosNLI train/validation are not published; overlap is unassessed, not zero. No internal duplicate full requests. Upstream lineage/pretraining disjointness unestablished. No training gain, original ChaosNLI JS, Civil AUROC, AURC, consistency or unknown-handling claim.

Historical coverage recorded for this November 4, 2026 subsection was **92 accepted cells across 23 panels/protocols**, still not global NxM. [Exact metrics, bins and diagnostics](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-SOFTLABEL-INCREMENT-2026-11-04.json). For the later 112-cell summary, see the opening status summary.

## Measuring Hate Speech released TEST — accepted, 2026-11-04

Four 1,000-item cells were independently reconstructed with hard, soft-label and ordinal metrics; parent checked 8,620 evidence and delivery pins without mismatch. This is the Jev-bench three-level derivative, not the original continuous-scale publisher endpoint.

| Metric | Qwen3.5-0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | ---: | ---: | ---: | ---: |
| Accuracy | 26.5% | 27.9% | 44.9% | 29.7% |
| Argmax MAE | 1.421000000 | 1.393000000 | 0.898000000 | 0.812000000 |
| Expected MAE | 1.274756431 | 1.175263448 | 0.883842974 | 0.856993902 |
| TVD human | 0.608189135 | 0.569669295 | 0.477129528 | 0.549525650 |
| Soft Brier vector | 0.848328821 | 0.718086091 | 0.514462330 | 0.578949954 |
| Soft CE nats | 1.580016790 | 1.466452244 | 1.310475258 | 1.338569811 |
| Hard RPS normalized | 0.517458684 | 0.451768063 | 0.318639757 | 0.281880351 |
| Soft RPS normalized | 0.413067450 | 0.347626743 | 0.223327055 | 0.192792267 |
| ECE15 | 0.575925317 | 0.500561566 | 0.255161377 | 0.303460712 |

All four hard accuracies are below the descriptive constant no_hate 68.6%, and argmax MAE is worse than its 0.579. The 0.8B model predicts hate for all 1,000 items; 2B never predicts borderline. All saved score vectors, class ordering and zero/one recalls were checked. 4B leads accuracy/TVD; 9B leads MAE/RPS, so model-size benefit depends on the target metric. TEST mean-human controls are oracle diagnostics, not deployable baselines. Release train/validation exact request overlaps are zero; upstream and pretraining disjointness remain unknown. No training gain is claimed.

[Exact results, confusion matrices and limitations](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-MEASURING-INCREMENT-2026-11-04.json).

## BEV skills soft targets — descriptive supplement, 2026-11-04

This is a post-inference descriptive supplement, not retrospective preregistration or a selection signal. All41,264 existing saved records were independently audited; each model has exactly1,280 source soft targets (choice280, Noul659, score341). Parent rehashed82,579 evidence files. No NPU inference was repeated, hard-label metrics changed or inference cells added.

| Type / metric | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | ---: | ---: | ---: | ---: |
| choice TVD | 0.588671451 | 0.374661008 | 0.354847645 | 0.381284810 |
| choice Soft Brier vector | 0.513868496 | 0.276242487 | 0.280899689 | 0.304140470 |
| choice Soft CE nats | 1.901516824 | 1.397824523 | 1.480636981 | 1.486961149 |
| noul TVD | 0.262084125 | 0.243557489 | 0.184752505 | 0.174146939 |
| noul Soft Brier vector | 0.174980548 | 0.163492967 | 0.135013715 | 0.124743900 |
| noul Soft CE nats | 0.619612490 | 0.604589577 | 0.592360390 | 0.564888551 |
| noul Soft Brier scalar | 0.087490274 | 0.081746483 | 0.067506858 | 0.062371950 |
| score TVD | 0.592788632 | 0.571100856 | 0.462679719 | 0.469017145 |
| score Soft Brier vector | 0.551540409 | 0.582594084 | 0.414799388 | 0.391320995 |
| score Soft CE nats | 1.618246304 | 1.584629303 | 1.354282549 | 1.288605623 |
| score Soft RPS normalized | 0.231233146 | 0.229331544 | 0.132425493 | 0.117335822 |

Means are question-weighted within type; no pooled cross-type headline. Source targets are not renormalized (maximum sum deviation about1e-6). Noul scalar and vector Brier are separately named; score RPS divides cumulative squared errors by K−1. Choice4B→9B hard accuracy improves while TVD/Brier/CE worsen; score9B improves Brier/CE/RPS but worsens TVD. Larger models do not improve every metric monotonically.

0.8B predicts No on650/659 soft Noul questions and index0 on226/280 soft choice questions. All reconstructed probability vectors are distinct within each type/model; constant-index strata are retained and diagnosed, without assigning a semantic cause. Original74 duplicate full-panel requests remain. No training gain, significance, decision consistency or publisher-native probability endpoint claim follows.

[Exact results, formulas, strata and diagnostics](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-SKILLS-SOFT-SUPPLEMENT-2026-11-04.json).


已发布[去重后的模型×任务结果清单](Reference-Inventory)：指标读数保持不变，保留历史验收缺口与Base负面结果；其进度是11:17快照，当前调度状态以本页为准。
