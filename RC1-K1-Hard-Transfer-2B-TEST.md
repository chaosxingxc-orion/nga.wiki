# K1 hard-v1：2B双seed同TEST结果

更新：2026-11-09。两seed独立描述性验收通过；不代表模型质量门禁通过。发布范围澄清确认本页获审原文可在既有用户授权下同步；原审查的publication_authorized=false指子进程操作范围，未遗留科学阻塞。

q2b-s2 terminal3116 enabled, unmerged LoRA versus accepted own-size Base2B passes independent saved-output review for scoped descriptive reporting. Accuracy and both-correct discrimination improve, while aggregate NLL, categorical Brier and ECE worsen. This is exploratory transfer on known public TEST; acceptance is not a model-quality gate or business-readiness decision.

Objective and method: authenticate the exact completed CPU attempt2 and its accepted metadata-path correction, preserve the predecessor correction and failed attempt1 evidence, then replay the unchanged scorer and independently compute float64 saved-logit metrics on host175 in PLAN.cpu_python/environment with four threads. No model forward, NPU, DEV replay, data rebuild, source payload rehash, production edit or nested agent was used.

| Measure | Accepted Base2B | K1 seed2 | Seed2 minus Base | Accepted K1 seed3 | Fixed two-seed mean | Mean minus Base |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Correct /1088 | 408 | 453 | 45 | 452 | 452.500000000000 | 44.500000000000 |
| Accuracy | 0.375000000000 | 0.416360294118 | 0.041360294118 | 0.415441176471 | 0.415900735294 | 0.040900735294 |
| Semantic changed /134 | 63 | 61 | -2 | 62 | 61.500000000000 | -1.500000000000 |
| Both correct /134 | 29 | 33 | 4 | 35 | 34.000000000000 | 5.000000000000 |
| NLL (nats) | 1.572674504489 | 1.585530418118 | 0.012855913628 | 1.653654996744 | 1.619592707431 | 0.046918202941 |
| Categorical Brier | 0.761535353567 | 0.772224534789 | 0.010689181221 | 0.787267261031 | 0.779745897910 | 0.018210544342 |
| ECE10 | 0.192781665452 | 0.239753957624 | 0.046972292172 | 0.271501745070 | 0.255627851347 | 0.062846185896 |
| Noul scalar Brier /226 | 0.227900401863 | 0.223265292568 | -0.004635109295 | 0.217168073940 | 0.220216683254 | -0.007683718609 |
| Score first-mode index MAE /36 | 1.750000000000 | 1.111111111111 | -0.638888888889 | 1.222222222222 | 1.166666666667 | -0.583333333333 |
| Score local-native mode index MAE /36 | 1.750000000000 | 1.111111111111 | -0.638888888889 | 1.222222222222 | 1.166666666667 | -0.583333333333 |
| Score expected-index MAE /36 | 1.001313947966 | 0.921160959013 | -0.080152988953 | 1.082096999009 | 1.001628979011 | 0.000315031045 |
| Score normalized RPS /36 | 0.144538312046 | 0.124869741290 | -0.019668570756 | 0.149169668068 | 0.137019704679 | -0.007518607367 |

Seed2 gains45/1088 correct (+4.136029 percentage points); the fixed two-seed mean gain is44.5/1088 (+4.090074 percentage points). Fractional counts are arithmetic seed means, not additional questions. Both fixed seeds2/3 and checkpoint3116 are supported by exact independent acceptance. No best-seed selection occurs. TWO-SEED-DESCRIPTIVE.json retains scalar means/deltas overall and across all66 frozen strata; ECE is the mean of two seed ECE functionals, not pooled predictions. These are two training seeds on the same known TEST, not independent TEST replications. No uncertainty or significance inference is made.

The population is unchanged:1088 ordered questions,700 source records,826 choice/226 Noul/36 score questions,134 different-input/different-gold pairs with268 distinct endpoints, and43 candidate-order changes. Pair type denominators are51 choice/72 Noul/11 score. All questions and all losses remain. Consistency is NOT_MEASURED with no denominator: these discrimination pairs are not equivalent-input invariance pairs, controlled permutations or minimal counterfactuals. Accuracy is not consistency.

| Type | Base → seed2 correct / n | Base → seed2 semantic changed / pairs | Base → seed2 both correct / pairs |
| --- | ---: | ---: | ---: |
| choice | 253 → 285 / 826 | 26 → 25 / 51 | 5 → 8 / 51 |
| noul | 143 → 153 / 226 | 34 → 33 / 72 | 24 → 25 / 72 |
| score | 12 → 15 / 36 | 3 → 3 / 11 | 0 → 0 / 11 |

On the43 order-changing pairs, semantic changed is24→25 and both-correct4→8. Across134 pairs, raw-position changed is64→65 while semantic changed is63→61;28 seed2 pairs disagree between raw and semantic change. Candidate semantic mapping is required. Seed2 has28 changed pairs without both endpoints correct; score both-correct remains0/11. Pair both-correct gains16 and loses12. NEGATIVE-EVIDENCE.json and the original PAIR-NEGATIVE-CASES.json retain every lost pair; no example affects eligibility.

Decision transitions are151 Base-wrong→K1-correct,106 Base-correct→K1-wrong,302 both-correct and529 both-wrong. The following frozen families retain unfavorable results:

| Family | Base correct | Seed2 correct | n | Seed2 NLL minus Base |
| --- | ---: | ---: | ---: | ---: |
| ambiguous | 30 | 41 | 100 | -0.004884382602 |
| judge | 103 | 101 | 188 | -0.063209025126 |
| long_policy | 38 | 33 | 200 | +0.441446888925 |
| multi_hop | 27 | 41 | 125 | -0.200919732606 |
| probability | 68 | 70 | 158 | -0.078451984927 |
| temporal_numeric | 30 | 29 | 117 | +0.004263721348 |
| tradeoff | 112 | 138 | 200 | -0.124594419883 |

Long-policy drops38→33/200 with NLL worsening+0.441446888925; judge drops103→101/188 and temporal_numeric30→29/117. Seed3 also retains adverse results: long-policy38→27/200 and temporal_numeric30→27/117; its score expected-index MAE and RPS worsen even though its mode-index MAE improves. Averaging must not hide either seed's losses. Seed3's accepted publication and negative-evidence package remain pinned in APPROVED-ARTIFACTS.json.

Seed2 NLL worsens on489 questions and improves on599, with0 equal; signed sums are+405.244011361551 and-391.256777333816. Its highest confidence bin is145/210 correct at mean confidence0.954797771789, versus Base29/40 at0.949074269802. Aggregate NLL/Brier/ECE all worsen despite accuracy improvement. Seed2 ordinal metrics improve, but score pair both-correct remains zero. These are descriptive outcomes, not evidence for a causal training mechanism.

All66 frozen strata and all ECE bins remain in the pinned source and recomputed metrics, including41 flagged stratum cells,30 strata below30 questions,256 empty and348 nonempty ECE bins below30 across overlapping strata. Zero ties, zero local-native/first disagreements and zero infinite NLL were checked;1088 saved logit vectors are distinct. Exact zeros are integrity/anomaly observations, not proof of task success. No flags, small cells or negative results were removed.

Frozen controls remain: uniform and first-option each299/1088 correct,34/134 changed and2/134 both-correct; per-schema TEST-majority oracle931/1088 correct,0/134 changed and0/134 both-correct. The oracle uses TEST labels and is descriptive. Record-to-label lookup is the unconstrained optimum for accuracy, proper losses, ordinal errors and both-correct pairs; arbitrary disagreement can optimize changed alone, and calibrated constant confidence can minimize ECE. Discrimination and controls do not exclude memorization, generator grammar or contamination. Defect mappings remain the report's own survey§2.2.4 constructs, as registered in PROSPECTIVE-PROTOCOL.md: accuracy1/17, contextual3/4/10/5, discrimination1/17/6 with defect12 interpretation boundary, probabilities16/1/17, and ordinal8/17. No new invariance target or mechanism is asserted.

The local protocol computes binary64 log-softmax at fixed T=1 over full candidate-label logits. NLL is unclipped; categorical Brier sums squared errors over candidates before averaging questions; Noul scalar Brier is only the true-event squared error (and is distinct from categorical Brier). ECE10 uses floor(10×maximum probability), capped at bin9, question weighting, and zero contribution for empty bins. Score indices0–5 use separately reported mode MAE, expected-index MAE and RPS normalized byK−1. No temperature or threshold was fitted. “Native” here is the retained local NumPy decision; every saved prediction has native_runtime_equivalence=false. Publisher-native interface, probability temperature and Brier conventions are separate; these results establish no publisher-native equivalence and do not normalize or silently compare publisher numbers.

Bounded badcases include i6/i22 Boolean regressions and i23 long-policy deny_unauthorised_repair→pay_sublimit; the source gold and saved decisions are retained. The largest NLL regressions include i155/i656/i824 ambiguous cases. Prompt excerpts may truncate policy clauses, so no full-clause causal diagnosis is claimed. Independent arithmetic verifies the retained fixed source calculations, including failure probability0.1789435,60 order-to-request days,793 eligibility days and3388/(171+137)=11 hours rather than22. BOUNDED-BADCASES and BADCASE-FINDINGS remain exact, with source pointers.

Evidence:312 initial authentication checks bind accepted pathfix science/k1-hard-cpu-metadata-path-fix-20261109-review to execution/k1-hard-cpu-metadata-path-fix-20261109 and preserve science/k1-hard-cpu-correction-accept-20261109. Original q0/q2 CPU attempt1 exit1 markers remain historical failures. Actual q2 CPU attempt2 completed four stages with exit0 in30.733611 seconds, exact source/snapshot/intent and28 deliverable pins. NPU TEST attempt remains1. Original runtime, host and scorer EXIT0, exact member binding, adapter identity, claim-linked physical release, plan and retained exited0 container were independently verified. Neither old scorer success nor any terminal alone constitutes this result acceptance. SOURCEPINS records immutable member/source evidence, not a mutable aggregate hash. The private unchanged replay and independent Torch arithmetic pass, including1088 commitments, all66 strata and134 signed pair deltas. Max independent per-item NLL/Brier difference is3.11e-15; numerical tolerance1e-11 is arithmetic verification only, not a scientific threshold.

A private reviewer attempt initially assumed an absent Base predictions.jsonl. Its failure is retained; the corrected reader verifies Base committed per-item predictions and completed exit0. This is separate from the producer's preserved failed attempt1 and successful attempt2. No producer file was changed. Model weights and source dataset payloads were not rehashed; current_payload_byte_identity_proven=false remains inherited. Training-split overlap/pretraining contamination is unknown. Prior Base/DEV/TEST exposure and task/recipe selection history prevent pristine confirmatory claims; fixed roster reporting avoids selecting results after seeing this run but cannot undo known TEST exposure.

| Registered member | Evidence consumed in this review |
| --- | --- |
| q0p8b-s2 | NUMERIC_RESULT_NOT_CONSUMED_IN_THIS_REVIEW |
| q0p8b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_AUTHORITY_ONLY |
| q2b-s2 | ACCEPTED_SCOPED_DESCRIPTIVE_RESULTS |
| q2b-s3 | PRIOR_ACCEPTED_DESCRIPTIVE_RESULTS_CONSUMED_FOR_TWO_SEED_MEAN |
| q4b-s2 | NUMERIC_RESULT_NOT_CONSUMED_IN_THIS_REVIEW |
| q4b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_AUTHORITY_ONLY |
| q9b-s2 | NUMERIC_RESULT_NOT_CONSUMED_IN_THIS_REVIEW |
| q9b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_AUTHORITY_ONLY |

Remaining work: q0p8b-s2, q4b-s2 and q9b-s2 numeric results are not consumed or accepted here; their absence from this package is not a claim about live scheduling. q0p8b-s3/q4b-s3/q9b-s3 remain exact external descriptive acceptances only, without metric republication in this increment. Other-size two-seed means remain null here. Complete all8 result consumption and separate full-roster synthesis remain outstanding. The 2B mean does not establish scaling, significance, production fitness, business readiness, consistency, causal input use or generalization. Full goal remains incomplete. This exact scientific review introduces no new framework, performance gate or dependency for unrelated NPU work. No main/wiki edit or publication occurred; the text is accepted for downstream reporting, not itself a publication action.

修订说明：以获审双seed完整结果替换原seed3单成员页面；seed3既有指标不变，新增seed2和固定均值。发布范围凭据：science/k1-q2-result-publication-scope-20261109/PUBLICATION-SCOPE.json。
