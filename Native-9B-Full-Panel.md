# 9B 固定基座完整原生公共面板

2026-11-03 前瞻登记。当前为**实际配置包准备完成、等待独立审查，尚未启动**。关联 defect 4 与测量完整性，属于 S1 同协议基座规模比较。检验固定 Qwen3.5-9B-Base 在相同完整公共人口上的直接驱动表现；不预设优于较小模型。公开标签查表是无约束退化最优，因此本实验不作为学习有效性或业务泛化证据。

| 项目 | 冻结设置 |
| --- | --- |
| 模型 | Qwen3.5-9B-Base，固定本地模型清单，无 LoRA |
| 数据 | avbiswas/bev-decision default TEST：24386 行、46320 问 |
| 类型与重复 | choice 18808、yes_no 17572、score 9940；保留 9 个语义重复请求与原序号 |
| 原生读出 | Transformers full-label，fp32、HF32 off、batch1、max8192、不截断；每新题一次 forward |
| 资源 | host175 / k8s-node1，chip0 单卡；真实锁内确认前驱释放、所有权及优先级后启动 |
| 主统计 | one_forward correct/46320；按类型 correct/denominator 是 NGA 补充分层；adaptive 为 NOT_EVALUATED |
| 运行方式 | 配置驱动、后台保留容器、Ceph 日志与终态、逐项持久化和恢复；先释放 NPU，再分离执行 CPU 评分 |
| 配置包 | native_9b_panel_config_20261103_v5 |
| PLAN SHA-256 | `8f794cfd8fe2c95a690de01a51450e52e6b6095b807cf750f92582ab731049a7` |
| CONFIG SHA-256 | `74382e02fab157c1f096750010d3fe29cd1278ef65bb682e7420462ea4b03937` |

人口与 0.8B/2B/4B 完整原生面板一致；逐题用真实 9B tokenizer 重渲染并核验。6518 问 numeric_temporal 结果单列，文献 vLLM top20/H100/Tacit 权重口径单列，不混作同协议。

先决证据：配置化长 DEV 已完成 4097/5296/8192 × 三路径的 9 次真实 forward，完整 248320 维 fp32 logits 及受限标签算术精确一致；独立接受凭据 SHA-256 `122c864d5d93b2641a857045a12e2c46e59c6c57dd7f7ac992260a0bc8be4c89`。单卡长 DEV reserved/peak 38.607421875 GiB 仅对应三条合成 choice 输入，不外推完整面板。完整面板自身宿主及无设备目标镜像 CPU 预检通过，30 项功能测试通过；完整包独立审查仍待交付，CPU 小样本评分一致性不替代实际面板结果。

完成后按终态、claim/release、完整逐项记录与 gold 严格身份 join 生成报告，再独立重建统计。报告实际墙钟、卡数、每卡吞吐与 reserved memory。没有任何完整面板质量指标，固定基座公共 TEST 不授权训练候选 TEST；实际指定 Astra 审查仍是独立未完成项。
