# K1 hard-v1：2B seed3 独立结果

以下为独立审查接受的原文。其其他成员状态是审查输入快照；当前跨成员状态以 [结果总览](RC1-K1-Hard-Transfer-TEST) 和 [Current Conclusions](Current-Conclusions) 为准。

q2b-s3 terminal3116 enabled, unmerged LoRA improves hard-v1 accuracy relative to accepted own-size Base2B, while probability losses and calibration worsen. Semantic pair both-correct improves and changed decreases. This scoped descriptive analysis on already exposed public TEST has passed independent saved-output review. It remains exploratory.

| Measure | Accepted Base2B | K1 q2b-s3 | K1 minus Base |
| --- | ---: | ---: | ---: |
| Correct /1088 | 408 | 452 | +44; +4.044118 pp |
| Semantic changed /134 | 63 | 62 | -1 |
| Both correct /134 | 29 | 35 | +6 |
| NLL (nats) | 1.572674504489 | 1.653654996744 | +0.080980492254 |
| Categorical Brier | 0.761535353567 | 0.787267261031 | +0.025731907463 |
| ECE10 | 0.192781665452 | 0.271501745070 | +0.078720079619 |
| Noul scalar Brier /226 | 0.227900401863 | 0.217168073940 | -0.010732327923 |
| Score mode-index MAE /36 | 1.750000000000 | 1.222222222222 | -0.527777777778 |
| Score expected-index MAE /36 | 1.001313947966 | 1.082096999009 | +0.080783051043 |
| Score normalized RPS /36 | 0.144538312046 | 0.149169668068 | +0.004631356022 |

Lower NLL/Brier/ECE and ordinal errors are better. The local NumPy decision rule and first-maximum decisions agree for all1088 saved vectors; both decision reports are retained in REPLAYED-METRICS.json. Here “native” denotes the established local full-label protocol only. No publisher-native interface or runtime equivalence is established; every prediction records native_runtime_equivalence=false. No temperature, threshold, prompt, seed or checkpoint was retuned.

| Type | Base → K1 correct / n | Base → K1 semantic changed / pairs | Base → K1 both correct / pairs |
| --- | ---: | ---: | ---: |
| choice | 253 → 283 / 826 | 26 → 24 / 51 | 5 → 8 / 51 |
| noul | 143 → 157 / 226 | 34 → 34 / 72 | 24 → 27 / 72 |
| score | 12 → 12 / 36 | 3 → 4 / 11 | 0 → 0 / 11 |

The exact original1088 ordered questions,700 source records,134 different-input/different-gold pairs,268 distinct endpoints and43 order-changing pairs remain. On the43 order-changing pairs, semantic changed is24→24/43 and both-correct4→8/43. Across all pairs raw-position changes are64→69/134; semantic changes are63→62/134. Raw versus semantic judgments disagree on 23 K1 pairs. The existing semantic map handles candidate order; raw positions are not semantic decisions. Consistency is NOT_MEASURED: no registered equivalent-input/invariance pairs or consistency denominator exist. Accuracy and discrimination do not measure consistency.

Decision transitions are 149 Base-wrong→K1-correct, 105 Base-correct→K1-wrong, 303 both correct and 531 both wrong. Pair both-correct is gained on 16 pairs and lost on 10; the complete lost-pair list is retained. Changing alone is insufficient: 27 changed pairs do not have both endpoints correct. Score both-correct remains0/11 despite four semantic changes. Empty pair strata retain n=0, not evidence of perfect discrimination.

All66 frozen strata, every ECE bin and signed per-item and per-pair deltas are retained. Family accuracy is:

| Frozen family | Base correct | K1 correct | n |
| --- | ---: | ---: | ---: |
| ambiguous | 30 | 40 | 100 |
| judge | 103 | 104 | 188 |
| long_policy | 38 | 27 | 200 |
| multi_hop | 27 | 43 | 125 |
| probability | 68 | 68 | 158 |
| temporal_numeric | 30 | 27 | 117 |
| tradeoff | 112 | 143 | 200 |

Long-policy NLL worsens by 0.861948110530 nats/question alongside the38→27/200 hard-decision regression. Temporal_numeric falls30→27/117. Score exact hits stay12/36 and mode-index MAE improves, but expected-index MAE and RPS worsen. These descriptive differences support uneven transfer and do not establish a training mechanism or a significance result.

NLL worsens on 497 items and improves on 591, with 0 exact equalities; signed regression/improvement sums are 506.762241177337 and -418.655465604737. In confidence bin9, K1 is correct on 181/270 at mean confidence 0.957269770926. Frozen controls are retained: uniform and first-option each299/1088 correct,34/134 changed and2/134 both-correct; TEST schema-majority oracle931/1088 correct,0/134 changed and0/134 both-correct. The oracle uses TEST labels; it is descriptive context. Lookup remains an unconstrained optimum (perfect accuracy/pair correctness and zero proper loss), and these pairs cannot exclude memorization or generator heuristics. ECE alone permits calibrated constant predictors. The original measure-to-defect mappings and methodological limits remain in PROSPECTIVE-PROTOCOL.md.

The unchanged original scorer exactly reproduces all rows,66 strata and report fields. Host175 runs the exact plan-pinned CPU interpreter/environment with four numerical threads and Torch2.10.0+cpu. Independent float64 saved-vector arithmetic differs by at most 3.553e-15 in NLL/Brier. The producer’s 35 identity/arithmetic checks pass; independent review additionally reproduces the material metrics and all 66 strata from saved logits, with the same maximum per-item loss difference of 3.553e-15. Runtime/host/CPU EXIT0 bind plan7fb3143ba2b2057ce70ad5ac1e0df04916731f8f641acc459a619d9a6655b3ef; claim-linked physical release is2026-11-09T06:30:35.405561Z. CPU summary SHA256 isbdc1a7127f7ebb45bbfcba851f5318ca862d1a748c32ab1a133f82922a216323. All1088 output commitments bind the exported predictions, model identity and ordered requests. The scorer's Base model-name field selects the frozen rendering map; the authenticated MEMBER-SIDECAR binds actual trained seed3 LoRA without merging.

Actual DEV numerical authority is science/k1-mode-corrected-actual-dev-20261109-review q2b-s3; TEST binding is science/k1-test-stage-identity-fix-20261109-review q2b-s3. Exact plan outputs override stale mutable executor STATUS. Zero ties, native/first disagreements and infinite NLL survive all-row checks; all1088 saved logit vectors differ. These checks establish saved-output integrity, not general runtime equivalence or semantic success. The frozen anomaly record retains 41 flagged stratum cells, 30 strata below30, 249 empty and 350 nonempty first-decision ECE bins below30 across overlapping strata. No rows were filtered. Bounds are descriptive, not new exclusion/significance thresholds.

The task preserves860 null definitions across213 questions. No model or dataset payload was rehashed; current_payload_byte_identity_proven=false and weights_rehashed=false remain inherited storage limits. Training/pretraining overlap remains unknown. Known public TEST makes this exploratory training transfer from continuation training into the frozen final-position LM-label interface. It does not support pristine confirmatory, causal-input-use, production, consistency or significance claims.

| All8 registered member | Status in this increment |
| --- | --- |
| q0p8b-s2 | TEST_UNAVAILABLE_DEV_CONSUMER_REVIEW_REJECTED; consumer independent review rejected, correction required |
| q0p8b-s3 | EXTERNAL_ANALYSIS_PENDING_INDEPENDENT_REVIEW; Preserve prior-first-member/VERDICT.json authority pointer; no metrics reaccepted or copied in this increment |
| q2b-s2 | TEST_UNAVAILABLE_DEV_CONSUMER_REVIEW_REJECTED; consumer independent review rejected, correction required |
| q2b-s3 | ACCEPTED_SCOPED_DESCRIPTIVE_ANALYSIS; 1088 scored questions;134 scored pairs; independently reviewed in this increment |
| q4b-s2 | TEST_UNAVAILABLE_DEV_CONSUMER_REVIEW_REJECTED; consumer independent review rejected, correction required |
| q4b-s3 | TEST_PENDING_NO_COMPLETE_RESULT_IN_SNAPSHOT; Bound TEST queued in captured STATUS; no completed result consumed |
| q9b-s2 | TEST_UNAVAILABLE_DEV_CONSUMER_REVIEW_REJECTED; consumer independent review rejected, correction required |
| q9b-s3 | TEST_PENDING_NO_COMPLETE_RESULT_IN_SNAPSHOT; Bound TEST queued in captured STATUS; no completed result consumed |

The first0.8B member remains at `/home/xingchao/workspace/nga/.local/releases/engineering-base-rc1/tasks/science/k1-mode-corrected-hard-test-analysis-20261109/VERDICT.json` (SHA256 382758a6f93e698080d6e171cb5f8b4b62c5f52b747ce742ea010d7d7b433bf7), status `SCOPED_FIRST_MEMBER_ACTUAL_ANALYSIS_COMPLETE_INDEPENDENT_REVIEW_PENDING`. Its metrics are not copied or accepted here. Six other members have no authenticated numeric result consumed in this scope; pending states derive from the captured06:26:26 executor snapshot and are not live scheduling claims. This increment contains one numeric member and seven absent numeric cells, including that external0.8B pointer. All four fixed two-seed means and deltas are null; no survivor mean is computed. Overall goal remains incomplete. This CPU analysis neither waits for nor gates NPU work. No shared main/wiki edit, publication or delegation occurred in the analysis or review. Review acceptance applies only to this exact q2b-s3 descriptive package; it is neither a model-quality gate nor authorization to infer missing members or general runtime equivalence.

Independent review evidence is in CHECKS.json, RECOMPUTED-METRICS.json, NEGATIVE-EVIDENCE.json, SOURCEPINS.json and CONTAINER-STATE.json in the review package. Support artifacts from the producer are bound through APPROVED-ARTIFACTS.json. A fresh read-only inspection confirmed the exact retained container exited0, with the same finish timestamp as the physical release record. Inherited model/data storage authority was reused; no NPU computation or broad payload rehash was performed.
