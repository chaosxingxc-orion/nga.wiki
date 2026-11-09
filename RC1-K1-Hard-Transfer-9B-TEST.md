q9b-s3 terminal3116 enabled, unmerged LoRA gains five correct decisions relative to accepted own-size Base9B while discrimination both-correct, categorical probability loss and calibration regress. Ordinal results are mixed. These exact saved-output results are descriptive and exploratory on already exposed public TEST; independent descriptive-result review is accepted for the exact artifacts pinned by this review.

| Measure | Accepted Base9B | K1 q9b-s3 | K1 minus Base |
| --- | ---: | ---: | ---: |
| Correct /1088 | 588 | 593 | +5; +0.459559 pp |
| Semantic changed /134 | 79 | 77 | -2 |
| Both correct /134 | 46 | 44 | -2 |
| NLL (nats) | 1.142174644747 | 1.264977485875 | +0.122802841128 |
| Categorical Brier | 0.590596385011 | 0.618355592982 | +0.027759207971 |
| ECE10 | 0.125139696030 | 0.192566700738 | +0.067427004708 |
| Noul scalar Brier /226 | 0.164410326044 | 0.152203224457 | -0.012207101587 |
| Score mode-index MAE /36 | 0.916666666667 | 0.944444444444 | +0.027777777778 |
| Score expected-index MAE /36 | 0.826164312675 | 0.760958887044 | -0.065205425632 |
| Score normalized RPS /36 | 0.104978825369 | 0.111618433323 | +0.006639607954 |

Lower NLL/Brier/ECE and ordinal errors are better. Both existing first-maximum and local NumPy decisions are retained; they agree on all1088 vectors. Existing fields called native describe the established local full-label protocol. Every saved prediction has native_runtime_equivalence=false; publisher-native equivalence is unproved. No prompt, temperature, threshold, seed, checkpoint or selection was retuned.

| Type | Base → K1 correct / n | Semantic changed / pairs | Both correct / pairs |
| --- | ---: | ---: | ---: |
| choice | 408 → 395 / 826 | 28 → 32 / 51 | 11 → 8 / 51 |
| noul | 167 → 182 / 226 | 44 → 38 / 72 | 34 → 35 / 72 |
| score | 13 → 16 / 36 | 7 → 7 / 11 | 1 → 1 / 11 |

All1088 ordered questions from700 source records,134 different-input/different-gold discrimination pairs,268 distinct endpoints and43 pairs with changed candidate order remain. For those43 pairs semantic changed is26→32/43; both-correct11→8/43; raw position changed28→16/43. Across134 pairs raw position changed is81→61, and K1 raw/semantic judgments disagree on28 pairs. Source semantic mappings govern discrimination. Consistency is NOT_MEASURED: no equivalent-input/invariance pairs or denominator are registered. Accuracy is never the consistency metric.

Question transitions: 136 Base-wrong→K1-correct, 131 Base-correct→K1-wrong, 457 both-correct, 364 both-wrong. Pair both-correct is gained on14 pairs and lost on16; every loss remains. Of77 semantically changed pairs,33 lack two correct endpoints.

All66 frozen strata (type, source, family, subtype, null definitions, repeated descriptions and K), complete ECE bins, signed item and pair deltas and all ordinal measures remain. Family accuracy is:

| Frozen family | Base correct | K1 correct | n |
| --- | ---: | ---: | ---: |
| ambiguous | 55 | 41 | 100 |
| judge | 111 | 119 | 188 |
| long_policy | 95 | 79 | 200 |
| multi_hop | 58 | 60 | 125 |
| probability | 84 | 100 | 158 |
| temporal_numeric | 41 | 29 | 117 |
| tradeoff | 144 | 165 | 200 |

The five-decision net gain coexists with ambiguous55→41/100, long-policy95→79/200 and temporal_numeric41→29/117 regressions. NLL worsens on442 items and improves on646, with0 exact equalities; signed worsening/improvement sums470.588601713391/-336.979110566619. Confidence bin9 has Base183/214 correct at mean confidence0.964510832371, K1303/383 at0.972128476421. ECE is an aggregate functional; no per-item ECE loss is invented. Noul Brier and ordinal expected-index MAE improve, while ordinal mode MAE and RPS worsen; neither direction is omitted.

Frozen controls are descriptive context:

| Control | Correct /1088 | Semantic changed /134 | Both correct /134 |
| --- | ---: | ---: | ---: |
| first_option_constant | 299 | 34 | 2 |
| per_schema_test_majority_oracle | 931 | 0 | 0 |
| uniform | 299 | 34 | 2 |

The TEST schema-majority oracle uses gold labels and is never inference input or a learned comparator. Gold lookup is the unconstrained optimum for accuracy, pair correctness and proper loss. Arbitrary disagreement maximizes changed alone; a constant calibrated classifier may lower ECE. The existing discrimination counterparts remain mandatory; these results cannot rule out memorization, input neglect or generator heuristics. Measure-to-defect mappings are the frozen report constructs in PROSPECTIVE-PROTOCOL.md: accuracy/discrimination1/17, semantic positions6, probability16, ordinal8/17, integrity6/16/17; defect12 consistency remains unmeasured.

Original scorer replay exactly reproduces every row, all66 strata and all report fields. Independent Torch float64 formulas reproduce saved probabilities, NLL, Brier, ECE bins and ordinal metrics for K1 and Base aggregates and every stratum; maximum per-item loss error3.5527e-15. This is independent arithmetic by the same runner, not independent scientific review. 42 checks pass. Host175 used the plan-pinned CPU interpreter/environment and four numerical threads; the analysis is detached with durable log, heartbeat, terminal and exact relaunch command.

Runtime/host/CPU EXIT0 bind plan238622c7cc1b84130b1a7cc9ada6b8182a8023e166f43caf55fa14a6130316ac, summaryc703eb9014b8cf9e76582d9add5dcf28012fb0fb6290572968be60a209f19e57, and claim-linked physical release2026-11-09T07:03:54.309168Z. All1088 output commitments bind ordered requests and actual seed3 model identity. MEMBER-SIDECAR, actual seed3 DEV numeric authority from science/k1-mode-corrected-actual-dev-20261109-review and actual TEST launch binding from science/k1-seed3-remaining-test-bind-20261109-review are pinned. Accepted own-size Base9B is inherited from BASE-REUSE and its approval manifest. Original Base naming in the scorer selects the frozen rendering map; adapter sidecar binds the actual trained unmerged model. No mutable top-level STATUS is consumed.

Anomalies remain visible: 1088 distinct saved vectors, 0 top ties, 0 local-native/first disagreements, 0 infinite NLL, 35 flagged stratum cells, 30 strata below30, 251 empty and354 small nonempty ECE bins across overlapping strata. Exact zero/one rates, identical metrics and empty pair strata are retained. None establishes semantic success. There are860 null definitions across213 questions.

Weights and source dataset payloads were not rehashed; weights_rehashed=false and current_payload_byte_identity_proven=false remain inherited storage limitations. Training overlap is unknown. Known public TEST supports exploratory descriptive transfer only, without confirmatory, causal-input-use, production, significance, publisher-native or consistency claims.

| All8 registered member | Status in this increment |
| --- | --- |
| q0p8b-s2 | TEST_NUMERIC_EVIDENCE_NOT_CONSUMED; No exact seed2 completed TEST numeric evidence consumed in this scope; DEV/queue evolution is outside this report |
| q0p8b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_RESULTS; Independently accepted external result; exact review pins retained, numeric metrics not recomputed or republished here |
| q2b-s2 | TEST_NUMERIC_EVIDENCE_NOT_CONSUMED; No exact seed2 completed TEST numeric evidence consumed in this scope; DEV/queue evolution is outside this report |
| q2b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_RESULTS; Independently accepted external result; exact review pins retained, numeric metrics not recomputed or republished here |
| q4b-s2 | TEST_NUMERIC_EVIDENCE_NOT_CONSUMED; No exact seed2 completed TEST numeric evidence consumed in this scope; DEV/queue evolution is outside this report |
| q4b-s3 | EXTERNAL_ANALYSIS_PENDING_INDEPENDENT_REVIEW; 4B analysis pending; no 4B metrics or acceptance inferred by this 9B increment. |
| q9b-s2 | TEST_NUMERIC_EVIDENCE_NOT_CONSUMED; No exact seed2 completed TEST numeric evidence consumed in this scope; DEV/queue evolution is outside this report |
| q9b-s3 | ACTUAL_COMPLETE_INDEPENDENT_DESCRIPTIVE_REVIEW_ACCEPTED; 1088 scored questions;134 scored pairs; exact reviewed scope only |

q0p8b-s3: independently accepted descriptive external authority `/home/xingchao/workspace/nga/.local/releases/engineering-base-rc1/tasks/science/k1-mode-corrected-hard-test-result-20261109-review/VERDICT.json`, SHA256a4d27bd0cc3a97e3186dc16a7bb16c0bf172eef985d0ffd5fc788f3b50a28113. SOURCEPINS authority_locations resolves staged remote metadata. External metrics are neither recomputed nor republished here.

q2b-s3: independently accepted descriptive external authority `/home/xingchao/workspace/nga/.local/releases/engineering-base-rc1/tasks/science/k1-hard-q2b-s3-analysis-20261109-review/VERDICT.json`, SHA2562019ed3777ecf753d49bb690a2e82faec39f403cc8f292904ddd70c95b3082c7. SOURCEPINS authority_locations resolves staged remote metadata. External metrics are neither recomputed nor republished here.

This increment contains one numeric member, two accepted external references and five other members without consumed numeric results. 4B analysis remains pending. Missing numeric fields and all fixed two-seed metric/delta means are null; no survivor averages. Full goal=false. This CPU review neither waits for nor gates NPU work. No shared main/wiki edit, publication or delegation.

Dated independent review note (2026-11-09T07:25:47.027017+00:00): Independent host175 CPU replay used the plan-pinned interpreter/environment and four numerical threads. The unchanged original scorer exactly reproduced both models. Separately implemented saved-logit arithmetic verified all rows, all66 strata, ECE bins, Noul Brier and ordinal measures; maximum absolute discrepancy2.842170943040401e-14. All16 lost both-correct pairs remain. Review acceptance applies only to q9b-s3 descriptive saved-output results. The external member statuses above retain the producer snapshot; no later queue state or two-seed result is inferred. No quality-gate acceptance, publisher-native equivalence, consistency measurement or full-objective completion is granted.

Producer metadata locations: canonical local task `/home/xingchao/workspace/nga/.local/releases/engineering-base-rc1/tasks/science/k1-hard-q9b-s3-analysis-20261109`; remote CPU artifacts `/mnt/cephfs/xingchao/experiments/jev/r3_runs/k1_existing_hard_test_adapter_state_fix_20261109_1366148/analysis-q9b-s3-20261109-1489501`. `DELIVERABLE-PINS.json` maps both locations. Local producer `CPU-ANALYSIS-ATTEMPT-2.json`, `CPU-REPORT-LAUNCH.json`, `CPU-verify_arithmetic.json`, and `CPU-finalize_analysis.json` are launcher/metadata records at the canonical local task; their embedded command and terminal paths identify the actual remote CPU work. `SOURCEPINS.json` authority_locations maps staged remote authority records without assuming canonical /home paths exist on host175. Review metadata and accepted publication reside at `/home/xingchao/workspace/nga/.local/releases/engineering-base-rc1/tasks/science/k1-hard-q9b-s3-analysis-20261109-review`; CPU evidence is retained at `/mnt/cephfs/xingchao/experiments/jev/r3_runs/k1_existing_hard_test_adapter_state_fix_20261109_1366148/review-q9b-s3-20261109-1504849`.
