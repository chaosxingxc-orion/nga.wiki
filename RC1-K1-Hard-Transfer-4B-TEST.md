q4b-s2 terminal3116 enabled, unmerged LoRA has independently accepted descriptive hard-v1 TEST results versus its own accepted Base4B. Accuracy, discrimination, NLL, Brier and ECE regress; ordinal errors improve. The fixed same-size seeds2/3 mean is now available because both scoped results are accepted. This is exploratory evaluation on already exposed public TEST, not a performance gate.

| Measure | Base4B | Seed2 | Seed3 (accepted) | Fixed two-seed mean | Mean minus Base |
| --- | ---: | ---: | ---: | ---: | ---: |
| Correct /1088 | 571 | 560 | 536 | 548 | -23 |
| Accuracy | 0.524816176471 | 0.514705882353 | 0.492647058824 | 0.503676470588 | -0.0211397058824 |
| Semantic changed /134 | 73 | 66 | 58 | 62 | -11 |
| Both correct /134 | 47 | 39 | 33 | 36 | -11 |
| NLL (nats) | 1.21014065988 | 1.39027962334 | 1.48580480749 | 1.43804221542 | 0.227901555539 |
| Categorical Brier | 0.622459370045 | 0.675542779634 | 0.709381262072 | 0.692462020853 | 0.0700026508078 |
| ECE10 | 0.112841877399 | 0.206965246074 | 0.243011768383 | 0.224988507229 | 0.11214662983 |
| Noul scalar Brier /226 | 0.176630650668 | 0.180616604913 | 0.194301796272 | 0.187459200592 | 0.0108285499246 |
| Score mode-index MAE /36 | 1.38888888889 | 0.916666666667 | 0.972222222222 | 0.944444444444 | -0.444444444444 |
| Score native mode-index MAE /36 | 1.38888888889 | 0.916666666667 | 0.972222222222 | 0.944444444444 | -0.444444444444 |
| Score expected-index MAE /36 | 1.07563265564 | 0.824213751523 | 0.927096661701 | 0.875655206612 | -0.19997744903 |
| Score normalized RPS /36 | 0.152676530164 | 0.116236346748 | 0.133918612977 | 0.125077479862 | -0.027599050302 |

Seed2 accuracy is 51.470588% versus Base52.481618%, a −1.011029 percentage-point change. Seed3 is49.264706%; the fixed mean is50.367647%, −2.113971 points versus Base. Count means (548 correct,62 changed,36 both-correct) are descriptive averages of two counts, not a third run. ECE is averaged across the two per-seed ECE functionals; probabilities are not pooled. The same1088 questions occur in both seeds and do not create2176 independent questions. No seed, checkpoint, temperature, threshold, prompt or eligibility rule was selected or retuned by these outcomes. The size-specific view was requested; it is not evidence of superiority across the family. Other sizes are not averaged from surviving or missing seeds.

All1088 ordered questions from700 source records remain: choice826, Noul226, score36. All134 different-input/different-gold discrimination pairs have268 distinct endpoints, including43 candidate-order changes. They are not equivalent-input invariance pairs. **Consistency is NOT_MEASURED**, with no denominator; accuracy is not consistency.

| Type | Base → seed2 correct / n | Base → seed2 semantic changed / pairs | Base → seed2 both correct / pairs |
| --- | ---: | ---: | ---: |
| choice | 390 → 370 / 826 | 36 → 33 / 51 | 17 → 11 / 51 |
| noul | 169 → 174 / 226 | 35 → 27 / 72 | 30 → 27 / 72 |
| score | 12 → 16 / 36 | 2 → 6 / 11 | 0 → 1 / 11 |

On43 order-changing pairs, semantic changed is32→31 and both-correct15→11. Raw-position changed is71→51 across134 pairs; raw and semantic change disagree on27 seed2 pairs. Semantic mapping is authoritative. Both-correct gains on19 pairs and is lost on27; all27 losses remain in retained/PAIR-NEGATIVE-CASES.json. There are27 changed pairs without two correct endpoints. Score both-correct0→1/11 is retained alongside the aggregate regression.

Decision transitions retain413 both correct,158 Base-correct→seed2-wrong,147 Base-wrong→seed2-correct and370 both wrong. NLL worsens on483 items, improves on605 and is identical on0; signed regression/improvement sums are583.146185045401/−387.154992797194. More improved items do not imply improved mean loss. Confidence bin9 has252/328 seed2 correct at mean confidence0.967312437113, versus Base141/167 at0.958474400069. Full bins are retained; no per-item ECE loss is invented.

| Frozen family | Base correct | Seed2 correct | n |
| --- | ---: | ---: | ---: |
| ambiguous | 60 | 42 | 100 |
| judge | 112 | 108 | 188 |
| long_policy | 81 | 64 | 200 |
| multi_hop | 50 | 58 | 125 |
| probability | 81 | 95 | 158 |
| temporal_numeric | 36 | 35 | 117 |
| tradeoff | 151 | 158 | 200 |

All66 frozen strata, complete calibration bins, signed item/pair deltas, ordinal metrics, null/duplicate-description/K strata and bad cases remain in retained/. No flagged or small cell was filtered:35 flagged strata,30 strata below30 questions,249 empty and355 small nonempty ECE bins across overlapping strata. Zero ties, zero local-native/first disagreements, zero infinite NLL, and1088 distinct saved vectors were checked by exact scorer replay and independent vector arithmetic; these are integrity observations, not perfect semantic performance. There are860 null definitions in213 questions.

Frozen first-option and uniform controls each score299/1088, semantic changed34/134 and both-correct2/134. The TEST schema-majority oracle scores931/1088 but0 changed and0 both-correct; it uses labels and is CPU-only descriptive context, never inference input or a learned comparator. Gold lookup is the unconstrained optimum for accuracy and proper loss; arbitrary disagreement maximizes changed alone, and constant calibration can lower ECE. Existing discrimination counterparts constrain semantic constants but cannot exclude memorization, input neglect, generator heuristics or contamination. Defect links are the report’s own constructs: accuracy/discrimination1/17, semantic mapping6, probability16, ordinal8/17, integrity6/16/17; defect12 consistency is unmeasured, as frozen in retained/PROSPECTIVE-PROTOCOL.md.

Local full-label final-position scoring uses T=1 candidate-only log-softmax from saved FP32 logits and binary64 arithmetic. NLL is unclipped; categorical Brier sums squared errors across candidates, then averages questions. Noul scalar Brier is(p_true−y)^2, distinct from categorical Brier. ECE10 uses min(floor(10 max(p)),9), weighted bin gaps and zero contribution from empty bins. Ordinal MAE uses zero-based indices0–5; expected-index MAE and cumulative RPS/(K−1) are separate descriptive measures, not physical equal-interval claims. “Native” in these artifacts means the local NumPy decision rule. Every saved prediction has native_runtime_equivalence=false. Publisher-native reference interfaces, temperatures and Brier conventions remain separate; no direct numerical equivalence is claimed.

Bounded bad-case illustrations preserve regressions and gains. At i6 judge/correct, Base false is correct and seed2 true is wrong, with NLL+2.013951089890. At i15 temporal/local, gold d and Base d become seed2 a, NLL+2.981282530025; fixture offsets imply Adelaide20:15, not a timezone-rule inference. At i1052 long_policy/outcome, gold not_covered and Base not_covered become pay_less_fee, NLL+5.527136761449. At i3 probability/bucket, Base5 becomes correct seed2 index1, NLL−1.892317134946. Full distributions, signed deltas, excerpt truncation and pointers are retained in BOUNDED-BADCASES.json and BADCASE-FINDINGS.md. Examples never determine scoring eligibility; truncated policy excerpts establish no clause-level causal diagnosis or hidden reasoning.

The review authenticated CPU attempt2 (30.07s, all four steps EXIT0), its exact source/snapshot/intent and28 deliverables, separately from original NPU TEST attempt1 and original scorer EXIT0. Plan SHA256 ae1b621a5a617fb485af4a432470e28d2b201fa52632a9fdb6ba32f5c88ca950; summary SHA256 89afa8f1b5a943ee190db0fa56390665cd6197fc9d180650995dd247165b0294; claim-linked physical release 2026-11-09T10:26:40.514335Z. Runtime/host/scorer and retained container exit0 bind the same identity. Metadata-path correction science/k1-hard-cpu-metadata-path-fix-20261109-review and accepted producer execution/k1-hard-cpu-metadata-path-fix-20261109 preserve predecessor science/k1-hard-cpu-correction-accept-20261109. The analyzer numerical AST is unchanged outside authenticated review metadata selection. Historical q0/q2 CPU exit1 attempts remain failures; they are neither erased nor q4 numerical results.

Independent review ran on host175 (k8s-node1) using the exact plan CPU interpreter/environment and four threads. It replayed the unchanged scorer and independently recomputed both models from1088 committed saved logits, including all66 strata, calibration and ordinal measures; maximum per-item loss difference 6.88e-15. No model rerun, NPU, DEV replay, observer mutation, duplicate producer analysis, or model/dataset-payload rehash occurred. Current payload byte identity remains unproved as inherited; pretraining/training overlap is unknown. Remote and local clocks differ: no cross-host duration or ordering is inferred from wall-clock comparisons.

| All8 registered member | Status within this review |
| --- | --- |
| q0p8b-s2 | NUMERIC_RESULT_NOT_CONSUMED_IN_THIS_REVIEW |
| q0p8b-s3 | EXTERNAL_ACCEPTED_POINTER_ONLY |
| q2b-s2 | NUMERIC_RESULT_NOT_CONSUMED_IN_THIS_REVIEW |
| q2b-s3 | EXTERNAL_ACCEPTED_POINTER_ONLY |
| q4b-s2 | SCOPED_DESCRIPTIVE_ACCEPTED |
| q4b-s3 | ACCEPTED_COMPANION_USED_IN_4B_MEAN |
| q9b-s2 | NUMERIC_RESULT_NOT_CONSUMED_IN_THIS_REVIEW |
| q9b-s3 | EXTERNAL_ACCEPTED_POINTER_ONLY |

Only4B seeds2/3 numeric results are consumed here. Other accepted seed3 authorities are retained as pointers; other seed2 results are not adjudicated here, which is not a claim that no result exists. Their numeric cells and0.8B/2B/9B means remain null. Separate remaining result and family aggregation reviews are required. No significance, causal mechanism, business readiness, production fitness, untouched holdout or consistency conclusion follows. Full research goal remains incomplete.

Scientific publication eligibility: this exact scoped descriptive text and table are accepted. Execution performed by this reviewer: CPU arithmetic/identity review and read-only container inspection only. Actual NPU inference and producer CPU analysis were performed earlier and are authenticated here. Publication performed=false; no main/wiki edits, external publication, delegation, launch authority or gate on other NPU work.
