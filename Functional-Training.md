# RC1 functional training campaign

Status observed **2026-11-06 17:24 UTC** for TEST containers; the last cited DEV script observation is **16:59 UTC**. All eight Qwen3.5 Base adapters completed 3116 training steps with exit code 0. Four small-model DEV runs and all four matched current-runtime Base (K0) DEV runs completed inference and CPU scoring. Four 4B/9B adapter DEV runs were still running at the last observation. The fixed twelve-role same-TEST campaign has started; its actual score packet and scientific review remain incomplete.

## Fixed setup and protocol

On server 175, eight Ascend 910B3 chips have 64 GiB each. Qwen3.5 Base 0.8B, 2B, 4B and 9B each use seeds 2 and 3, one chip per training run. The existing k1-family-train-v2 recipe uses decision-v7 TRAIN 15,576 rows, LoRA r16/alpha32/dropout 0.05, learning rate 0.0001, a two-step functional smoke and checkpoint resume to step 3116. The fixed `engineering-base-rc1` image is `sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d`. All seeds and failures are retained; DEV does not select a seed, checkpoint or TEST threshold. This campaign tests runnable training and produces adapters for the frozen comparisons; it makes no numerical-equivalence or full-release claim. Defect 12 is the measurement prerequisite and the existing task discrimination counterparts remain normative.

DEV uses FP32, right padding, HF32 off and padded token budget 16,384; the budget is not a truncation length. Clean populations are decision DEV 1,264, transfer DEV 656 and calibration 1,148, with fixed variants and same-adapter drop/blank controls. Eight adapters comprise 57,760 question conditions, not forward passes. The four K0 controls are untrained own-size Bases, each shared by two seeds; their three clean groups total 12,272 question conditions. Historical image 8190 and current 4726 are not interchangeable merely because their descriptors match. [Frozen DEV scope](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-FUNCTIONAL-DEV.md) · [matched K0 contract](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-MATCHED-K0.md).

The [same-TEST contract](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-FUNCTIONAL-TEST.md) freezes 12 roles: all eight terminal adapters plus four own-size Bases. Track K uses decision TEST 1,200, transfer TEST 656 and separate calibration 1,148; each member has 7,064 question conditions including controls. Raw-first and R0, accuracy, Brier, NLL, ECE10, controls and paired diagnostics are reported. The fixed two seeds are averaged per question; the paired 90% bootstrap uses 10,000 resamples, without mixing sizes or datasets. Track T and the legacy report stage are excluded. No aggregate training gain is claimed from the incomplete actual TEST packet.

## Actual campaign state

The training-chip column records a **past** assignment. TEST assignments are the independently verified snapshot at 17:24 UTC, not a promise of later occupancy. Four large-model DEV runs were observed on their former training chips at 16:59; no later terminal is asserted here.

| Model / seed | Past training chip and result | Own DEV | Same-TEST role at 17:24 UTC |
| --- | --- | --- | --- |
| 0.8B / 2 | 0; 3116, exit 0 | Complete | CPU prepared; waiting for resource |
| 0.8B / 3 | 1; 3116, exit 0 | Complete | Running on chip 1 |
| 2B / 2 | 2; 3116, exit 0 | Complete | Running on chip 2 |
| 2B / 3 | 3; 3116, exit 0 | Complete | Running on chip 3 |
| 4B / 2 | 4; 3116, exit 0 | Running at 16:59 on chip 4 | Awaiting own DEV admission |
| 4B / 3 | 5; 3116, exit 0 | Running at 16:59 on chip 5 | Awaiting own DEV admission |
| 9B / 2 | 6; 3116, exit 0 | Running at 16:59 on chip 6 | Awaiting own DEV admission |
| 9B / 3 | 7; 3116, exit 0 | Running at 16:59 on chip 7 | Awaiting own DEV admission |

| Own-size Base | Matched K0 DEV | Same-TEST role at 17:24 UTC |
| --- | --- | --- |
| 0.8B | Inference and CPU scoring exit 0 | Running on chip 0 |
| 2B | Inference and CPU scoring exit 0 | CPU prepared; waiting for resource |
| 4B | Inference and CPU scoring exit 0 | CPU prepared; waiting for resource |
| 9B | Inference and CPU scoring exit 0 | CPU prepared; waiting for resource |

Eight roles have accepted own-DEV evidence and completed CPU preparation: the four small adapters and four Bases. Four were actually running and the other four were awaiting resources; four large adapters still require their own DEV evidence and acceptance. The former 27B callback incorrectly required all four chips to be free after release; the owner verified the historical release and corrected the operational callback mapping. The fourth TEST member then started on chip 3. Resource release and container state are distinct from utilization measurements.

## Accepted DEV and historical TEST

The matched current-runtime small-model DEV comparison is independently accepted and descriptive. Fixed two-seed mean accuracies for decision/transfer are 82.52%/64.41% for 0.8B, versus own Base gains of +24.13/+3.89 percentage points; 2B is 84.97%/72.03%, with +20.89/+8.92 points. The 0.8B transfer mean NLL and both seed ECEs worsen; PAWS and other subtask regressions and NOTA control weaknesses remain. These are DEV results, not current TEST results. [Details](RC1-Small-DEV-Conclusions).

The earlier, separately accepted 0.8B same-TEST Primary result was decision 83.333333% and transfer 67.530488%, respectively +28.500000 and +4.725610 percentage points versus its own historical Base. Transfer ECE worsened; the comparison with PT had an interval crossing zero and the local Kev reference remained ahead. These historical results do not establish the current campaign's TEST outcome. [Historical result](Qwen35-Final-Same-TEST).

## 27B and execution order

Qwen3.8-27B's bounded actual DEV probe completed five inputs × full/blank/question-only: 15 records, 723 candidate forwards. Independent analysis and review accepted the 359-assertion analysis and 142 additional checks. Full was correct on 2/5 and each control on 0/5. A saved-logit CPU reduction passed its tolerance; it was not an independent model forward. The four chips were released at 16:41 UTC. This post-trained multimodal model's text probe is not a size-only comparison to Qwen3.5 Base; no 27B training or public TEST result exists. Four-card LoRA CPU preparation continues in parallel. [27B scope](Qwen38-27B-Engineering-Forward).

CPU preparation happens before an executable member enters the NPU ready queue. On verified release, a ready successor can claim a chip while CPU scoring and analysis proceed asynchronously; reuse fixed rc1 configuration and accepted receipts, invalidating only changed inputs. Scripts monitor events and terminal markers with a 600-second fallback. Priority is continued resource handoff and admission of the four pending adapters, then completion of TEST, CPU reconstruction and reference alignment, Astra review and publication. A complete actual score packet and population binding are required; source/fixture acceptance alone does not supply them. No new user decision is required. Timing will use the live efficiency analysis when available; no whole-campaign finish time is established.
