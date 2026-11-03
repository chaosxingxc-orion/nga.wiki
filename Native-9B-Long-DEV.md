# 9B 固定基座：原生长 DEV 数值与执行验证

2026-11-03 事前登记。当前已完成配置包和无设备 CPU 预检；独立调度审查已通过，实际 NPU 已完成 9/9 forward，host/runtime 均退出 0，08:53:40 已释放；独立完整操作数验收进行中。

本实验验证 Qwen3.5-9B-Base 在长输入下，配置化原生读出与参考路径是否精确一致，并检验实际 8192 长度能否执行。它是公共完整面板的工程前置条件，关联 survey §2.2.4 defect 4 的测量基座，不测量或宣称修复算术／时间推理能力，也不构成训练收益。

无约束的退化做法是复制参考缓存或输出恒定结果，使“路径一致”成为空结论。辨别检查要求三个路径各有真实 forward、各自完整操作数及输入绑定；独立消费者重建标签算术和 typed 输出，并核对模型、代码、输入和运行身份。不同长度的输入必须分别持久化；跨题预测相同本身不算错误，也不能替代完整操作数检查。

| 固定项 | 设置与判据 |
| --- | --- |
| 模型与输入 | Qwen3.5-9B-Base，无训练 adapter；三条合成 DEV 输入，长度 4097、5296、8192；不读取 TEST |
| 路径 | reference、reference_repeat、adapter 各三次，共九次 forward；这里 adapter 指原生读出软件适配器 |
| 数值协议 | Transformers full-label、batch1、float32、HF32 关闭、max8192、不截断 |
| 数值判据 | 沿用既有长 DEV 的零容差；逐题完整 `(1,248320)` fp32 logits、input_ids、attention_mask、restricted log-probabilities 和 typed prediction 精确一致；保存非有限值检查与原始操作数 |
| 执行配置 | `native-experiment-config-v1` 选择模型、协议、资源和已注册 predictor/validator/executor；固定执行器通过接口组合，无 model×chip 新分支 |
| 资源 | 单卡 chip0；锁内核验已释放 K0 前驱、准确 free generation、优先级证据及实际设备冲突；不要求其他卡的队列全部为空 |
| 生命周期 | 后台保留容器；Ceph 日志、运行与 host 心跳、终态、claim/release 和重启命令；逐项 COMMITTED；不确定启动或部分输出须显式核对，不自动重试 |
| 监控与结果消费 | 脚本约 600 秒读取日志、心跳、进度、终态及释放；释放设备后独立 CPU 复核。退出 0 不自动授予科学接受或完整 TEST 执行权限 |

配置计划 SHA256：`d107c91ba0ee97326a025f2681833a911db1040196387ab5033ea64e4222b516`。固定镜像：`sha256:8190b3ec51929baca2388452039ccf05d681c01b7c91cc55dd1e7ac5570a76b7`。运行标识：`native_9b_long_dev_config_20261103_v4`。

准备证据：19 项组件测试通过；目标镜像 CPU 预检保留容器 `d0b8448b99dfa2cb81531ed8cb36c1a2a93a074de576379f1bf2b463757d06f0`，约 38 秒、exit0、无设备、无网络。预检只核配置与来源，未加载模型或执行 NPU forward。独立调度审查已通过 16 项额外拒绝探针，仅接受该计划 attempt 1；凭据 SHA256 `4b02e77d26781635b45af29a2ab0fd2118c5ad22490e69b321e8e63f25170e7c`。实际启动仍须通过锁内资源检查。

实际九份操作数、终态及资源释放接受后，再单独冻结并审查 9B 完整公共面板配置。既有 9B typed TEST 的 55.049 GiB 来自另一负载，不能证明本实验 8192 长度适配；本次也不推算完整面板吞吐或精度。

启动环境更正（2026-11-03）：首次 host 验证因宿主 Python 缺 NumPy 在占卡前失败。显式选择本地已有 CPU 依赖环境后，真实 host preflight 退出 0；冻结计划、执行代码和容器命令未改。随后已发起后台 host 启动，须以实际容器凭据核验，不将 host 启动等同于 forward 完成。

当前执行结果（2026-11-03）：保留容器 `a0b9a0af0d628925c10f2036ac962ae097cfba78f3edc1b171166dbdfb7aa733` 已退出 0；运行报告为 9 项完成、0 项复用、all_raw_exact=true，单卡 reserved/peak 38.607421875 GiB。该报告支持实际 8192 长度已执行，且九份操作数、完整 logits、输入 mask 与受限算术已独立重建；不代替完整面板质量或 TEST 准入；无性能加速主张。启动等待已结束，不应据旧宿主核验状态重复启动。

独立验收（2026-11-03 09:01 UTC）：PASS_EXACT_SYNTHETIC_LONG_DEV。三长度×三路径的 9 份全量 logits 与 restricted arithmetic 通过独立 NumPy 重建；仅覆盖 3 个 synthetic choice 输入，不代表完整 public panel 的显存、吞吐或质量。凭据 acceptance SHA `122c864d5d93b2641a857045a12e2c46e59c6c57dd7f7ac992260a0bc8be4c89`。
