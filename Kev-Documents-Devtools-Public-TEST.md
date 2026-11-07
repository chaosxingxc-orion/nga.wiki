# Kev documents/devtools 公共 TEST 基线

更新：2026-11-07。Qwen3.5 Base四规格×两任务共8格；0.8B两格已通过限定科学验收。其余六格的CPU数值／来源复核已恢复，独立Astra审查按分析终态自动接续；未验收格保持空值。状态原位维护，历史修改见Git；冻结计划和原始证据保留。

| 公共TEST / 指标 | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | --- | --- | --- | --- |
| documents，正确数/936 | **606/936** | 推理进度936/936；正确数待验收 | 历史v11已执行；终态与数值复核中 | 历史v11已执行；终态与数值复核中 |
| documents，accuracy | **64.743590%** | — | — | — |
| documents，Brier / exact NLL / ECE10 | 0.552300412 / 1.202589362 / 0.162389881 | — | — | — |
| documents，changed / both-correct（395对） | 301 / 152 | — | — | — |
| devtools，正确数/1073 | **467/1073** | 四阶段完成，科学验收待完成 | 四阶段完成，科学验收待完成 | 四阶段完成，科学验收待完成 |
| devtools，accuracy | **43.522833%** | — | — | — |
| devtools，Brier / exact NLL / ECE10 | 0.676046829 / 1.178862904 / 0.200511448 | — | — | — |
| devtools，changed / both-correct（454对） | 12 / 1 | — | — | — |

其余六格为2B/4B/9B × documents/devtools。仅从已经保存的实际输出进行CPU复算，不重复NPU推理；逐格核对终态、释放、输入身份、配对及统计口径后才发布。`936/936`在未验收2B documents单元中表示处理进度，不能当作正确数或100%准确率。

[完整读数、对照、支持数和限制](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/KEV-FIXED-BASE-TEST-2026-11-05.json)。两个0.8B单元的独立算术/来源/配对复核通过，主会话复核4166个不同原始远程文件指纹一致。科学接受范围为固定基座、适配标签读出的有限公共TEST描述；不代表训练收益、原生端点等价或因果一致性。

0.8B devtools的748个布尔预测全部为false，454对只有12对改变且仅1对两边均正确。documents原始574记录无重复；devtools保留位置682/744的重复来源，在配对28/29中按冻结的earliest-unused ordinal规则区分。配对均为同schema、不同input和标签的观察性样本，不是等价类或最小干预。

| 来源 / 统计口径 | documents | devtools |
| --- | --- | --- |
| 本地适配完整TEST | 606/936，64.743590% | 467/1073，43.522833% |
| 本地适配release1071子集（描述性） | 不适用 | 465/1071，43.417367%；不替代完整1073或454对 |
| 发布者原生Kev（参考上下文） | n936，85.149573%；Brier0.243962854，ECE0.071048121 | n1071，63.678805%；Brier0.442331050，ECE0.084693186 |

原生Kev使用训练后的LoRA/pointer head、不同渲染和标签顺序及T=2.3510958125672174；本地Base为choice字母与Yes/No标签读出、T=1。原生TEST逐题向量及NLL在审查证据中缺失，不能做匹配显著性或训练效果推断。devtools原生1071与本地完整1073必须单列。

对照的精确概率、tie规则、schema分组和支持数属于注明日期的描述性补充。常量首项、uniform和TEST-majority全部保留在结果文件；majority使用TEST标签，是oracle，不是可部署基线。devtools oracle有108个schema组、66个单例。uniform硬预测取首项，与随机抽样期望不同。one-hot对照的数学NLL为+∞；发布者概率口径将p截到1e-9，必须另列。documents有3个、devtools有8个零支持类别，recall未定义而非0。小样本、0/1率及标签质量限制均保留。

仅保存候选logits，不能独立重放原始全词表数值；原始硬件执行由绑定回执和生产检查支持，不能据此证明预训练无污染或未来泛化。devtools旧预登记Wiki提交335b212未在本地审查中找到，精确历史措辞不作独立认证。完整限制见结果文件。

共同执行协议：175/k8s-node1，冻结Ascend镜像，FP32、HF32关闭、batch1、最大8192tokens、不截断；原始gold/join/pairs仅CPU可见。逐项恢复、保留分离容器、Ceph日志/心跳/终态，真实释放后异步CPU评分。已有devtools三个大规格四阶段完成；2B documents v11已启动，脚本观察936/936，资源账本记录释放，最终科学结果待核验。4B/9B documents的前驱已释放，v11精确工程审查及主会话181项输入绑定复核通过，分别使用卡3/0；实际主机启动及CPU接续器均返回0，资源由执行器原子申请。共同模型、936题/395对和统计协议不变。

| 已运行单元 | 冻结PLAN SHA256 |
| --- | --- |
| documents0.8B v7 | `17b27999fcfd403ebbf89cc993128f6c0631ea5d3f8cc6f5c43a812d08476492` |
| devtools0.8B v9 | `82cc6ef579311b4e607d7ad1dfbe081dd34e949465d56317c339ddccd9fdc1af` |
| devtools2B v9 | `b8c0a38a1135f99f89f8ab17f899df56a95c26f30e68f44c8386d72ad6b6cfc7` |
| devtools4B v9 | `04022a149f11f335ea1591c6b8468e438bcad7aea40babf7811822e2613ec9b4` |
| devtools9B v9 | `c0e016984202f2d45261a60acf1e5dfb876a73c488f4737777316c88110dd916` |
| documents2B v11 | `fab71882ab26472812c3266391712b49470732f1ab541ae0b85c7b19c3c358b6` |

纠正日期2026-11-05：早期页面把未完成审查当作放行，最终原代际为BLOCKED；修复后的独立代际才执行。此事实、原始失败与冻结设置保留在Git及本地/Ceph证据中；当前表不沿用旧启动状态。

| 新增运行前配置（2026-11-05） | PLAN SHA256 |
| --- | --- |
| documents4B v11 | `c30c43c2b1f4e9349e574f7bd25f2ad9a6c61b5142529ee258fea53fe6a1dcfe` |
| documents9B v11 | `8d15fc770ab4b2fb92097865e314ea237b432a8ef972ab1723e19ccb3bacf5da` |
