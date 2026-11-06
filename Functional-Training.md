# RC1 functional training campaign

Owner instruction: prioritize runnable experiments and NPU occupancy; deferred engineering hardening is not an execution gate. This is a new execution campaign, not the previous 36-process numerical-equivalence protocol.

Fixed before launch: Qwen3.5 Base 0.8B/2B/4B/9B, seeds 2 and 3, existing k1-family-train-v2 recipes, decision-v7 TRAIN 15576 rows, original project model/data manifests, fixed image sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d. One chip per run. LoRA r16/alpha32/dropout0.05, production schedule3116, existing optimizer/kernel/token budgets unchanged. Two-step functional smoke, then exact checkpoint resume to3116 on the same chip. Eight lanes and sixteen DAG nodes.

Purpose: verify runnable fixed-image training and produce reproducible adapters for the existing same-TEST comparisons. Hypothesis: existing recipe executes and yields nondegenerate trained artifacts; no accuracy gain or numerical equivalence asserted before evaluation. Defect12 measurement prerequisite; existing task discrimination counterparts remain normative. No new TEST access, thresholds or selection. All two seeds retained; failures retained. Later evaluation uses existing frozen same-TEST protocols with independent result review before publication.

Config inputs and executable queue: local fixed rc1 configuration; remote /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/functional-20261106. Docker retained detached, logs and actual exit markers, checkpoints per existing trainer, monitor600s. Model/data checked by existing trainer at load; no admin-resistant custody claim. No claim of formal release.

Current status (script digest 2026-11-06 10:28:59 UTC): 8/8 two-step smoke exits0; all eight continuation containers running without log error flags. This is execution status, not training completion or scientific acceptance. All eight lanes are progressing: 0.8B440/440,2B410/420,4B210/208,9B179/180 steps of3116. Sampled reserved memory is approximately6.7/10.4/20.1/31.4GiB per chip respectively. Early sampled rates are not steady-state performance or utilization claims.

| NPU chips on175 | Qwen3.5 Base | Seeds | Active work | Prepared successors per seed |
| --- | --- | --- | --- | --- |
| 0–1 | 0.8B | 2,3 | Resume training to3116steps | decision-v7 DEV → transfer-v4 DEV |
| 2–3 | 2B | 2,3 | Resume training to3116steps | decision-v7 DEV → transfer-v4 DEV |
| 4–5 | 4B | 2,3 | Resume training to3116steps | decision-v7 DEV → transfer-v4 DEV |
| 6–7 | 9B | 2,3 | Resume training to3116steps | decision-v7 DEV → transfer-v4 DEV |

The original BF16 diagnostic followup was stopped before any DEV launch after protocol review found it incompatible with the frozen FP32/rightpad/HF32-off/16384-token-budget instrument. Training and its observer continue. A replacement using the existing resumable Track K evaluator is now running as a detached waiting host process. Independent review has approved the exact wrapper/queue/config for bounded smoke then DEV, and the remote approval was installed after source hashes and live queue identity matched. The queue now waits for successful terminal training before any DEV launch. Five supplied tests plus seven independent checks passed, including real frozen-stage mock execution and zero-score-call resume; actual FP32 NPU evaluation remains untested. The reviewed CPU/NPU-separated successor has now replaced that waiting dispatcher, before any DEV launch and without stopping training. Inference exits and releases its chip before a separate CPU scoring container runs (two CPU jobs, four cores each). Five feature tests, terminal identity regressions and the unchanged installed-image CPU integration passed bounded independent review; the actual NPU smoke is pending. The four-card 27B waiter is active and depends on chips0–3 completing training and full DEV inference, not CPU scoring. The sixteen clean DEV cells are grouped into eight single-model-load bundles with calibration, same-adapter input-drop/input-blank and fixed variants. [Frozen DEV measurement scope](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-FUNCTIONAL-DEV.md). This is measurement preparation, not selection or TEST authorization.

All four same-size K0 DEV comparison inputs were located and validated by369CPU checks, including the missing0.8B source; reuse avoids a new Base inference pass. Actual comparison remains conditional on matching new runtime descriptors, completed adapters and their DEV results; no gain is claimed.

The bounded reference inventory confirms no missing cells in the accepted28-panel ×4-size subset. Historical Open-Jev2B/9B ×JEVal remain blocked by candidate-batch numerical admission; accepted baseline cells will not be rerun to create device occupancy. New adapters remain distinct from historical adapters even with identical size/seed names.

Monitoring reads logs, heartbeats and actual exit markers through scripts: Docker phase events plus600-second fallback. CPU scoring/analysis runs asynchronously. Optional custody/UID/resource hardening is deferred and does not block dispatch. Historical metrics remain unchanged.
