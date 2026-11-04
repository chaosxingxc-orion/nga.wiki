# 9B 固定基座完整原生公共面板

2026-11-03 前瞻登记。当前为**v6 已实际启动，完整结果待产出与复核**。关联 defect 4 与测量完整性，属于 S1 同协议基座规模比较。检验固定 Qwen3.5-9B-Base 在相同完整公共人口上的直接驱动表现；不预设优于较小模型。公开标签查表是无约束退化最优，因此本实验不作为学习有效性或业务泛化证据。

| 项目 | 冻结设置 |
| --- | --- |
| 模型 | Qwen3.5-9B-Base，固定本地模型清单，无 LoRA |
| 数据 | avbiswas/bev-decision default TEST：24386 行、46320 问 |
| 类型与重复 | choice 18808、yes_no 17572、score 9940；保留 9 个语义重复请求与原序号 |
| 原生读出 | Transformers full-label，fp32、HF32 off、batch1、max8192、不截断；每新题一次 forward |
| 资源 | host175 / k8s-node1，chip0 单卡；真实锁内确认前驱释放、所有权及优先级后启动 |
| 主统计 | one_forward correct/46320；按类型 correct/denominator 是 NGA 补充分层；adaptive 为 NOT_EVALUATED |
| 运行方式 | 配置驱动、后台保留容器、Ceph 日志与终态、逐项持久化和恢复；先释放 NPU，再分离执行 CPU 评分 |
| 配置包 | native_9b_panel_config_20261103_v6 |
| PLAN SHA-256 | `89bf9add40267255d4db6337da6ee9ccad3861ea36488bb648e87d90b2c37125` |
| CONFIG SHA-256 | `71da81cb9ba0353166816abe8516aa29f3a5ddb58f624d6b2d24e5b97dfef254` |

人口与 0.8B/2B/4B 完整原生面板一致；逐题用真实 9B tokenizer 重渲染并核验。6518 问 numeric_temporal 结果单列，文献 vLLM top20/H100/Tacit 权重口径单列，不混作同协议。

先决证据：配置化长 DEV 已完成 4097/5296/8192 × 三路径的 9 次真实 forward，完整 248320 维 fp32 logits 及受限标签算术精确一致；独立接受凭据 SHA-256 `122c864d5d93b2641a857045a12e2c46e59c6c57dd7f7ac992260a0bc8be4c89`。单卡长 DEV reserved/peak 38.607421875 GiB 仅对应三条合成 choice 输入，不外推完整面板。完整面板自身宿主及无设备目标镜像 CPU 预检通过，31 项功能测试、92 项精确包检查和 11 项 host approval 检查通过；独立凭据 SHA-256 为 5eae9e9f07ab2e8913c21d05b18511de90078ad880a8647ab5e7d5cd6088623d，CPU 小样本评分一致性不替代实际面板结果。

完成后按终态、claim/release、完整逐项记录与 gold 严格身份 join 生成报告，再独立重建统计。报告实际墙钟、卡数、每卡吞吐与 reserved memory。没有任何完整面板质量指标，固定基座公共 TEST 不授权训练候选 TEST；实际指定 Astra 审查仍是独立未完成项。

前瞻版本更正（2026-11-03）：v5 的 CPU 错误持久化与系统挂载隔离缺陷在 v6 修复，v5 保留未启动；完整人口重新校验，数值及统计协议不变。实际启动仍须资源锁内检查当前所有权与优先级。

实际执行（2026-11-03）：容器 e996567207cc112f530394b14196cd76f6a797bf2d8ba1a6fb1ebd59ba0d8582 于 10:20:02.784 UTC 启动，running；单卡 chip0、固定镜像、命令、计划与收据匹配，claim 已持久化。v8 脚本已注册该任务，旧 v7 正常退出 0；15 项任务、600 秒周期不变。当前没有完整质量结果。

恢复状态（2026-11-04）：原attempt1退出1，现已真实释放chip0并保存失败来源。30808条提交已完成hash/代次/selected-label算术验证；新run将只补15512条，独立执行审查中，尚未启动。见[前瞻恢复登记](Native-9B-Full-Panel-Recovery)。原历史阶段进度不作为当前运行状态。
