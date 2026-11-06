# RC1 functional training campaign

Status observed **2026-11-06 20:10:55 UTC (175 host clock)**. All eight adapters completed training and full DEV, and all four matched Base DEV runs completed. All twelve TEST roles are admitted. Eight execution/release chains are verified (0.8B/2B Base and seeds2/3, plus4B seeds2/3). The4B Base has newly observed zero inference/host terminals and an exited container; its full release-chain review remains pending. Only9B Base/seed2/seed3 remain running. The completed twelve-role packet and scientific comparison remain absent. DEV acceptance and actual clean reference-population alignment do not establish current TEST gains.

## Fixed setup and protocol

On server 175, eight Ascend 910B3 chips have 64 GiB each. Qwen3.5 Base 0.8B, 2B, 4B and 9B each use seeds 2 and 3, one chip per training run. The existing k1-family-train-v2 recipe uses decision-v7 TRAIN 15,576 rows, LoRA r16/alpha32/dropout 0.05, learning rate 0.0001, a two-step functional smoke and checkpoint resume to step 3116. The fixed `engineering-base-rc1` image is `sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d`. All seeds and failures are retained; DEV does not select a seed, checkpoint or TEST threshold. This campaign tests runnable training and produces adapters for the frozen comparisons; it makes no numerical-equivalence or full-release claim. Defect 12 is the measurement prerequisite and the existing task discrimination counterparts remain normative.

DEV uses FP32, right padding, HF32 off and padded token budget 16,384; the budget is not a truncation length. Clean populations are decision DEV 1,264, transfer DEV 656 and calibration 1,148, with fixed variants and same-adapter drop/blank controls. Eight adapters comprise 57,760 question conditions, not forward passes. The four K0 controls are untrained own-size Bases, each shared by two seeds; their three clean groups total 12,272 question conditions. Historical image 8190 and current 4726 are not interchangeable merely because their descriptors match. [Frozen DEV scope](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-FUNCTIONAL-DEV.md) · [matched K0 contract](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-MATCHED-K0.md).

The [same-TEST contract](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-FUNCTIONAL-TEST.md) freezes 12 roles: all eight terminal adapters plus four own-size Bases. Track K uses decision TEST 1,200, transfer TEST 656 and separate calibration 1,148; each member has 7,064 question conditions including controls. Raw-first and R0, accuracy, Brier, NLL, ECE10, controls and paired diagnostics are reported. The fixed two seeds are averaged per question; the paired 90% bootstrap uses 10,000 resamples, without mixing sizes or datasets. Track T and the legacy report stage are excluded. No aggregate training gain is claimed from the incomplete actual TEST packet.

## Actual campaign state

The training-chip column records a **past** assignment. TEST assignments reflect the20:10:55 host snapshot; these are not promises of later occupancy.

| Model / seed | Past training chip and result | Own DEV | Same-TEST role at20:10 host UTC |
| --- | --- | --- | --- |
| 0.8B / 2 | 0; 3116, exit 0 | Complete | TEST inference/CPU exit0; population exported; released |
| 0.8B / 3 | 1; 3116, exit 0 | Complete | TEST inference/CPU exit 0; released |
| 2B / 2 | 2; 3116, exit 0 | Complete | TEST inference/CPU exit 0; released |
| 2B / 3 | 3; 3116, exit 0 | Complete | TEST inference/CPU exit 0; released |
| 4B / 2 | 4; 3116, exit 0 | Inference and CPU scoring exit 0 | TEST exit0 and release chain verified |
| 4B / 3 | 5; 3116, exit 0 | Inference and CPU scoring exit 0 | TEST exit0 and release chain verified |
| 9B / 2 | 6; 3116, exit 0 | Complete; member evidence accepted | Running on chip6 |
| 9B / 3 | 7; 3116, exit 0 | Complete; member evidence accepted | Running on chip7 |

| Own-size Base | Matched K0 DEV | Same-TEST role at20:10 host UTC |
| --- | --- | --- |
| 0.8B | Inference and CPU scoring exit 0 | TEST inference/CPU exit 0; released |
| 2B | Inference and CPU scoring exit 0 | TEST inference/CPU exit0; released |
| 4B | Inference and CPU scoring exit 0 | New zero inference/host terminal; full release chain pending |
| 9B | Inference and CPU scoring exit 0 | Running on chip 3 |

All twelve roles have accepted own-DEV evidence and completed CPU preparation. Eight TEST lifecycle chains are verified; the4B Base has an additional metadata-only terminal and three9B roles remain live. The latest ledger lists0,1,2,4,5 free, which is not a fresh global device census. The27B group still awaits9B Base on chip3. New single-chip diagnostics should prefer4/5 after their actual dispatch-time resource check, preserving the27B group. No metric analysis or publication holds a card.

## Accepted DEV and historical TEST

[9B matched DEV](RC1-9B-DEV-Conclusions) is independently accepted: fixed two-seed decision87.3813% and transfer81.7073%, own-Base differences+8.030063/+7.774390 pp. Emotion and PAWS regressions remain visible. All four size-specific DEV comparisons now have scoped acceptance; current TEST results remain pending.

The matched current-runtime small-model DEV comparison is independently accepted and descriptive. Fixed two-seed mean accuracies for decision/transfer are 82.52%/64.41% for 0.8B, versus own Base gains of +24.13/+3.89 percentage points; 2B is 84.97%/72.03%, with +20.89/+8.92 points. The 0.8B transfer mean NLL and both seed ECEs worsen; PAWS and other subtask regressions and NOTA control weaknesses remain. These are DEV results, not current TEST results. [Details](RC1-Small-DEV-Conclusions).

The matched 4B DEV comparison is also independently accepted: fixed two-seed decision/transfer means are 86.9462%/80.4878%, with own-Base gains +8.860759/+10.365854 points. Both seeds regress on PAWS (62/80 versus 67/80). Probability metrics improve in aggregate, but neither universal transfer nor current TEST success follows. [4B results and controls](RC1-4B-DEV-Conclusions).

The earlier, separately accepted 0.8B same-TEST Primary result was decision 83.333333% and transfer 67.530488%, respectively +28.500000 and +4.725610 percentage points versus its own historical Base. Transfer ECE worsened; the comparison with PT had an interval crossing zero and the local Kev reference remained ahead. These historical results do not establish the current campaign's TEST outcome. [Historical result](Qwen35-Final-Same-TEST).

## 27B and execution order

Qwen3.8-27B's bounded actual DEV probe completed five inputs × full/blank/question-only: 15 records, 723 candidate forwards. Independent analysis and review accepted the 359-assertion analysis and 142 additional checks. Full was correct on 2/5 and each control on 0/5. A saved-logit CPU reduction passed its tolerance; it was not an independent model forward. The four chips were released at 16:41 UTC. This post-trained multimodal model's text probe is not a size-only comparison to Qwen3.5 Base; no 27B training or public TEST result exists. Four-card LoRA CPU preparation continues in parallel. [27B scope](Qwen38-27B-Engineering-Forward).

CPU preparation happens before an executable member enters the NPU ready queue. On verified release, a ready successor can claim a chip while CPU scoring and analysis proceed asynchronously; reuse fixed rc1 configuration and accepted receipts, invalidating only changed inputs. Scripts monitor events and terminal markers with a 600-second fallback. Priority is continued resource handoff and admission of the two pending 9B adapters, then completion of TEST, CPU reconstruction and reference alignment, Astra review and publication. A complete actual score packet and population binding are required; source/fixture acceptance alone does not supply them. No new user decision is required. Timing will use the live efficiency analysis when available; no whole-campaign finish time is established.

[Actual population alignment](RC1-TEST-Reference-Alignment) matches decision1200/transfer656 full content and ordered identities, with native/T1 historical reference context separated. This scoped acceptance does not authorize a future full packet or establish current TEST gains.
