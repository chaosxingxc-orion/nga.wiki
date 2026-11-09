q4b-s3 terminal3116 enabled, unmerged LoRA regresses hard-v1 accuracy, discrimination and probability losses relative to accepted own-size Base4B. Ordinal errors improve. This exact saved-output descriptive analysis is independently accepted within the scope of the retained outputs. It remains exploratory on already exposed public TEST.

| Measure | Accepted Base4B | K1 q4b-s3 | K1 minus Base |
| --- | ---: | ---: | ---: |
| Correct /1088 | 571 | 536 | -35; -3.216912 pp |
| Semantic changed /134 | 73 | 58 | -15 |
| Both correct /134 | 47 | 33 | -14 |
| NLL (nats) | 1.210140659878 | 1.485804807492 | +0.275664147615 |
| Categorical Brier | 0.622459370045 | 0.709381262072 | +0.086921892027 |
| ECE10 | 0.112841877399 | 0.243011768383 | +0.130169890984 |
| Noul scalar Brier /226 | 0.176630650668 | 0.194301796272 | +0.017671145604 |
| Score mode-index MAE /36 | 1.388888888889 | 0.972222222222 | -0.416666666667 |
| Score expected-index MAE /36 | 1.075632655642 | 0.927096661701 | -0.148535993941 |
| Score normalized RPS /36 | 0.152676530164 | 0.133918612977 | -0.018757917187 |

Lower NLL/Brier/ECE and ordinal errors are better. The local NumPy decision rule and first maximum agree on all1088 saved vectors, with both reports retained. “Native” in existing artifacts denotes the established local full-label protocol. Every prediction has native_runtime_equivalence=false; no publisher-native interface or runtime equivalence is claimed. No temperature, threshold, prompt, selection, seed or checkpoint was retuned.

| Type | Base → K1 correct / n | Base → K1 semantic changed / pairs | Base → K1 both correct / pairs |
| --- | ---: | ---: | ---: |
| choice | 390 → 355 / 826 | 36 → 31 / 51 | 17 → 9 / 51 |
| noul | 169 → 167 / 226 | 35 → 23 / 72 | 30 → 23 / 72 |
| score | 12 → 14 / 36 | 2 → 4 / 11 | 0 → 1 / 11 |

All1088 ordered questions,700 source records,134 different-input/different-gold discrimination pairs,268 distinct endpoints and43 order-changing pairs remain. On those43 pairs semantic changed is32→29/43 and both-correct15→9/43. Raw-position changed is71→51/134. Raw and semantic change judgments disagree on23 K1 pairs; source semantic mapping remains authoritative. Consistency is NOT_MEASURED: there are no registered equivalent-input/invariance pairs or consistency denominator. Aggregate accuracy is never the consistency metric.

Decision transitions: 134 Base-wrong→K1-correct, 169 Base-correct→K1-wrong, 402 both correct, 383 both wrong. Pair both-correct is gained on14 pairs and lost on28; all losses are retained. 25 changed pairs lack two correct endpoints. Score pair both-correct improves0→1/11; a small positive subgroup does not erase aggregate regression.

All66 frozen strata, complete ECE bins, signed item/pair deltas and null/duplicate-description/K strata remain. Family accuracy is:

| Frozen family | Base correct | K1 correct | n |
| --- | ---: | ---: | ---: |
| ambiguous | 60 | 40 | 100 |
| judge | 112 | 109 | 188 |
| long_policy | 81 | 62 | 200 |
| multi_hop | 50 | 58 | 125 |
| probability | 81 | 85 | 158 |
| temporal_numeric | 36 | 31 | 117 |
| tradeoff | 151 | 151 | 200 |

Tradeoff exact accuracy is unchanged151/200; its full probabilities and losses remain. Long-policy81→62/200, ambiguous60→40/100 and temporal_numeric36→31/117 regressions coexist with multi_hop50→58/125 and probability81→85/158 improvements. NLL worsens on510 items, improves on578, with0 exact equalities. Signed worsening/improvement sums are651.288939126961/-351.366346522258. Confidence bin9 contains261/353 K1 correct at mean confidence0.967303207257, versus Base141/167 at0.958474400069. ECE is an aggregate functional; no per-item ECE loss is invented.

Frozen CPU controls are descriptive context:

| Control | Correct /1088 | Semantic changed /134 | Both correct /134 |
| --- | ---: | ---: | ---: |
| first_option_constant | 299 | 34 | 2 |
| per_schema_test_majority_oracle | 931 | 0 | 0 |
| uniform | 299 | 34 | 2 |

The TEST schema-majority oracle uses labels and is never inference input or a learned comparator. Gold lookup is the unconstrained optimum for accuracy, pair correctness and proper loss. Arbitrary disagreement maximizes changed alone; constant calibration can lower ECE. Existing discrimination counterparts remain mandatory. These data cannot rule out memorization, input neglect or generator heuristics. Measure-to-defect mappings are the prospectively frozen report constructs in PROSPECTIVE-PROTOCOL.md: accuracy/discrimination1/17, semantic positions6, probability16, ordinal8/17, integrity6/16/17; defect12 consistency is unmeasured.

The unchanged original scorer exactly replays every row, all66 strata and report fields. Independent Torch float64 formulas reproduce NLL/Brier/ECE/ordinal metrics and all66 strata; maximum per-item loss difference is3.331e-15. 41 checks pass. The producer supplied an independent arithmetic implementation. A separate reviewer replayed the unchanged scorer for both models and independently recomputed both models from their committed saved logits in Torch float64, including every stratum and ECE bin. All review checks passed; maximum per-item loss difference was 3.331e-15. Acceptance covers these descriptive results only. Host175 used the exact plan CPU interpreter/environment and four numerical threads. Durable CPU EXIT0 and log/heartbeat/relaunch are retained.

Runtime/host/CPU EXIT0 bind plan575899638586cff4cb27e6fa992d6dc3f490158665e95a28c9d9dcb4eda96823, summary327fbd54a4b1c2a79e329542e7e2beb06b007f39bf80654c1444f3df66fe70c3, and claim-linked release2026-11-09T06:50:44.241117Z. All1088 output commitments bind ordered requests and actual seed3 model identity. Exact plan, MEMBER-SIDECAR, seed3 actual DEV numeric authority, science/k1-seed3-remaining-test-bind-20261109-review TEST binding and independently accepted science/k1-seed3-queue-reconcile-20261109-review restoration are pinned. The scorer Base name chooses the frozen rendering map; sidecar identity binds the trained unmerged adapter. No mutable executor STATUS is used.

Zero ties, local-native/first disagreements and infinite NLL remain checked across all1088 vectors;1088 saved vectors are distinct. The anomaly file retains38 flagged stratum cells,30 strata below30,253 empty and353 small nonempty first-decision ECE bins across overlapping strata. Exact zero/one rates, empty pair strata and identical values remain visible without filtering. Integrity checks do not establish semantic success.

There are860 null definitions across213 questions. Weights and dataset payloads were not rehashed: weights_rehashed=false and current_payload_byte_identity_proven=false remain inherited storage limitations. Pretraining/training overlap is unknown. This known public TEST supports exploratory descriptive transfer only, without confirmatory, causal-input-use, production, publisher-native, significance or consistency claims.

| All8 registered member | Status in this increment |
| --- | --- |
| q0p8b-s2 | TEST_NUMERIC_EVIDENCE_NOT_CONSUMED; No exact seed2 completed TEST numeric evidence consumed in this scope; DEV/queue evolution is outside this report |
| q0p8b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_RESULTS; Independently accepted external result; exact review pins retained, numeric metrics not recomputed or republished here |
| q2b-s2 | TEST_NUMERIC_EVIDENCE_NOT_CONSUMED; No exact seed2 completed TEST numeric evidence consumed in this scope; DEV/queue evolution is outside this report |
| q2b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_RESULTS; Independently accepted external result; exact review pins retained, numeric metrics not recomputed or republished here |
| q4b-s2 | TEST_NUMERIC_EVIDENCE_NOT_CONSUMED; No exact seed2 completed TEST numeric evidence consumed in this scope; DEV/queue evolution is outside this report |
| q4b-s3 | ACTUAL_COMPLETE_DESCRIPTIVE_ACCEPTED; 1088 scored questions;134 scored pairs; independent descriptive review accepted |
| q9b-s2 | TEST_NUMERIC_EVIDENCE_NOT_CONSUMED; No exact seed2 completed TEST numeric evidence consumed in this scope; DEV/queue evolution is outside this report |
| q9b-s3 | TEST_NUMERIC_EVIDENCE_NOT_CONSUMED; Exact completed TEST summary not consumed in this increment; immutable 06:58 evidence records q9b-s3 progress400/1088 without CPU terminal, not a current live status |

q0p8b-s3 has independently accepted descriptive external evidence at `/home/xingchao/workspace/nga/.local/releases/engineering-base-rc1/tasks/science/k1-mode-corrected-hard-test-result-20261109-review/VERDICT.json` (SHA256 a4d27bd0cc3a97e3186dc16a7bb16c0bf172eef985d0ffd5fc788f3b50a28113); its accepted publication and review pins resolve through SOURCEPINS authority_locations. No external metrics are recomputed or republished.

q2b-s3 has independently accepted descriptive external evidence at `/home/xingchao/workspace/nga/.local/releases/engineering-base-rc1/tasks/science/k1-hard-q2b-s3-analysis-20261109-review/VERDICT.json` (SHA256 2019ed3777ecf753d49bb690a2e82faec39f403cc8f292904ddd70c95b3082c7); its accepted publication and review pins resolve through SOURCEPINS authority_locations. No external metrics are recomputed or republished.

This increment has one numeric member, two accepted external pointers, and five other members without numeric evidence consumed here. Those absent numeric fields are null with explicit reasons. The immutable06:58 evidence records q9b-s3 progress400/1088 and no CPU terminal; it makes no current scheduling claim. Every fixed two-seed metric/delta mean remains null; no survivor average is computed. Full goal is false. This CPU task neither waits for nor gates NPU work. No shared main/wiki edit, publication or delegation occurred.
