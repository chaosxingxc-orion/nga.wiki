# K1 hard-v1：训练迁移 TEST

已独立接受0.8B和2B seed3的描述性结果（2/8），均为同一1088题TEST与自身Base比较。两个规格均提高准确率与判别对双侧正确，但NLL、Brier、ECE均退化；没有整体性能门禁PASS，也没有双seed均值。其他成员继续执行。

| 指标 | 0.8B Base | 0.8B K1 seed3 | 2B Base | 2B K1 seed3 |
| --- | ---: | ---: | ---: | ---: |
| 正确数 /1088 | 355 | 396 | 408 | 452 |
| 判别对双侧正确 /134 | 4 | 24 | 29 | 35 |
| 语义变化 /134 | 32 | 51 | 63 | 62 |
| NLL | 1.6377367151 | 1.6836856933 | 1.572674504489 | 1.653654996744 |
| Categorical Brier | 0.8300747543 | 0.8314766428 | 0.761535353567 | 0.787267261031 |
| ECE10 | 0.2386477784 | 0.2643857216 | 0.192781665452 | 0.271501745070 |

[2B完整独立结果、负结果与限制](RC1-K1-Hard-Transfer-2B-TEST)。以下保留0.8B获审原文，其其他成员清单是当时的分析快照；当前执行状态见 [Current Conclusions](Current-Conclusions)。

The q0p8b-s3 actual hard-v1 TEST and saved-output analysis are independently accepted as descriptive results for this member only. No scientific performance gate or family-level acceptance is inferred. Relative to accepted own-size Base, hard decisions and pair discrimination improve while overall probability losses and calibration worsen. This is one registered seed on exposed public TEST; no fixed two-seed mean or full-family result is available.

| Measure | Accepted Base0.8B | K1 q0p8b-s3 | K1 minus Base |
| --- | ---: | ---: | ---: |
| Correct / questions | 355/1088 | 396/1088 | +41 correct; +3.7684 pp |
| Semantic changed / pairs | 32/134 | 51/134 | +19 |
| Both correct / pairs | 4/134 | 24/134 | +20 |
| NLL (nats) | 1.6377367151 | 1.6836856933 | +0.0459489782 |
| Categorical Brier | 0.8300747543 | 0.8314766428 | +0.0014018885 |
| ECE10 | 0.2386477784 | 0.2643857216 | +0.0257379431 |
| Noul scalar Brier /226 | 0.2473701351 | 0.2322065729 | -0.0151635622 |
| Score mode-index MAE /36 | 1.9444444444 | 1.1388888889 | -0.8055555556 |
| Score expected-index MAE /36 | 1.3973643170 | 1.1654954843 | -0.2318688327 |
| Score normalized RPS /36 | 0.2011245905 | 0.1463865330 | -0.0547380575 |

Lower NLL, Brier, ECE and ordinal errors are better. Categorical Brier sums across candidates before averaging questions. ECE is a difference of aggregate functionals, with every bin retained; it is not a per-item loss. T=1 and original thresholds/formulas are unchanged.

| Type | Base correct / n | K1 correct / n | Base → K1 changed / pairs | Base → K1 both correct / pairs |
| --- | ---: | ---: | ---: | ---: |
| choice | 218/826 | 233/826 | 25 → 25 / 51 | 1 → 4 / 51 |
| noul | 125/226 | 153/226 | 6 → 24 / 72 | 3 → 20 / 72 |
| score | 12/36 | 10/36 | 1 → 2 / 11 | 0 → 0 / 11 |

All1088 ordered questions and134 source-selected different-input/different-gold pairs remain, with268 distinct endpoints and43 candidate-order changes. On the43 order-changing pairs, semantic changes are 25/43 and both-correct 4/43 versus Base 25/43 and 1/43. Raw positions would report 43/134 changes and disagree with 28 semantic judgments; scoring uses the frozen semantic map. These pairs measure descriptive discrimination. No equivalent-input/invariance protocol or consistency denominator exists here, so consistency is explicitly NOT_MEASURED. Accuracy is not consistency.

The paired decision ledger contains 183 Base-wrong→K1-correct and 142 Base-correct→K1-wrong transitions, 213 both-correct and 550 both-wrong decisions. All per-item signed correctness/NLL/Brier/ordinal deltas and probabilities are retained in ITEM-DELTAS.jsonl; all134 pair deltas are in PAIR-DELTAS.jsonl. All66 strata and full ECE bins remain in STRATIFIED-COMPARISON.json. No row was filtered or outcome selected.

The long_policy family falls from 42/200 to 21/200 correct; tradeoff rises from 92/200 to 130/200. These registered strata show uneven transfer, without a new significance claim. Score exact accuracy falls while mode/expected-index MAE and RPS improve: closer ordinal predictions do not imply more exact hits. Score both-correct remains0/11. Temporal_numeric pair changes and both-correct remain0/6; these failures are retained.

Probability behavior is mixed: 496 questions worsen and 592 improve NLL, with signed sums 448.4764649602 and -398.4839767205. In the existing confidence bin9, K1 is correct on 99/147 at mean confidence 0.947412. Full bins and all saved probabilities are available; no temperature or threshold is fitted. Frozen uniform, first-option and TEST schema-majority controls are reproduced in FROZEN-CONTROLS.json. The schema-majority oracle uses TEST labels and is descriptive only; lookup and generator heuristics remain degenerate optima these pairs cannot exclude.

The unchanged original score.py reproduces every row, every stratum and all report fields exactly. Host175 uses the plan-pinned Python/environment; independent Torch float64 checks saved-logit probability and loss arithmetic (details in CHECKS.json). Runtime/host/CPU EXIT0 bind PLAN 9d001b68be724f62d7d9946b3eb37fa6939b2d53115313ba16825dded46cb9b5; CPU summary is 0fdc29d8c9411dbb2fed5429aebc1fab3c7cac899305750d4d93b6828168e309. Claim-linked physical release is2026-11-09T06:18:41.017783Z. All1088 compact prediction commitments were checked against the exported predictions and completion receipt. The scorer's model name is the frozen Base rendering-map key; MEMBER-SIDECAR.json binds actual seed3 terminal3116 enabled/unmerged LoRA and combined model identity. New actual DEV numeric authority is science/k1-mode-corrected-actual-dev-20261109-review; no old predecessor numeric PASS transfers.

Zero top ties, zero native/first disagreements, zero infinite NLL and 1088 distinct saved logit vectors were observed. These clean zeros pass bounded all-row checks and do not establish general native-runtime equivalence. All frozen extremes and small strata are retained in SUSPICIOUS-CASES.json, including 30 strata below30 questions, 263 empty first-decision ECE bins and 327 nonempty bins below30 across overall and overlapping strata. No eligible within-report same-metric equality is flagged. Equal Base/K1 counts such as choice-pair changed25/51, order-changed-pair changed25/43, score both-correct0/11, and temporal_numeric changed/both-correct0/6 were independently checked; equality is not evidence of a broken scorer here. Across all8 K1 members an equality test is unavailable with only one completed member. Counts across overlapping strata are diagnostic counts, not disjoint sample sizes.

This is exploratory transfer from decision-v7 continuation training into the frozen final-position LM-label interface. It is neither the native literature training/readout protocol nor an untouched confirmatory result. Historical Kev native-temperature and raw-T1 references remain distinct context, not the own-training comparator. Missing definitions (860 entries across213 questions), unknown training/pretraining overlap and accepted storage provenance limit interpretation. current_payload_byte_identity_proven=false and weights_rehashed=false remain unchanged. No model, dataset or accepted training/scoring artifact was altered; no NPU work, publication or shared-main/wiki edit occurred.

The following roster preserves the executor snapshot at 2026-11-09T06:26:26.965015+00:00. Unavailable statuses describe evidence in that snapshot, not current live executor status. Only q0p8b-s3 receives scientific-result review in this artifact.

| Registered member | Actual result in this increment |
| --- | --- |
| q0p8b-s2 | TEST_UNAVAILABLE_DEV_CONSUMER_REVIEW_REJECTED; consumer independent review rejected, correction required |
| q0p8b-s3 | ACCEPTED_DESCRIPTIVE_ACTUAL_TEST_ONLY |
| q2b-s2 | TEST_UNAVAILABLE_DEV_CONSUMER_REVIEW_REJECTED; consumer independent review rejected, correction required |
| q2b-s3 | TEST_PENDING_NO_COMPLETE_RESULT_IN_SNAPSHOT; Active TEST supervisor in captured STATUS; no completed result consumed |
| q4b-s2 | TEST_UNAVAILABLE_DEV_CONSUMER_REVIEW_REJECTED; consumer independent review rejected, correction required |
| q4b-s3 | TEST_PENDING_NO_COMPLETE_RESULT_IN_SNAPSHOT; Bound TEST queued in captured STATUS; no completed result consumed |
| q9b-s2 | TEST_UNAVAILABLE_DEV_CONSUMER_REVIEW_REJECTED; consumer independent review rejected, correction required |
| q9b-s3 | TEST_PENDING_NO_COMPLETE_RESULT_IN_SNAPSHOT; Bound TEST queued in captured STATUS; no completed result consumed |

All four fixed two-seed means/deltas are null because at least one registered seed is unavailable. The all8 matrix is an incremental snapshot, with seven unavailable cells rather than survivor averaging. The parent can extend it as exact member results arrive; this CPU report does not gate successor NPU work. Overall goal incomplete.

Independent review used the plan-pinned Torch CPU interpreter/environment to recompute all1088 K1 and accepted Base probability rows, all66 frozen strata, complete pair/item deltas, ECE bins, and bounded bad-case arithmetic. The unchanged original scorer also replayed exactly. The maximum independent arithmetic discrepancy was 2.2737367544323206e-13, a roundoff check rather than a changed experimental threshold. Actual enabled/unmerged LoRA provenance is inherited from the pinned strict-loader execution and exact post-correction numerical authority; weights were not reloaded or rehashed.

AGGREGATE-DIAGNOSTICS.json originally labels semantic-choice counts as position_counts_by_type. Use the review-approved replacement named APPROVED-AGGREGATE-DIAGNOSTICS.json, whose semantic_choice_counts_by_type field preserves the exact counts. These counts do not independently measure candidate-position bias.


## 有限 bad case 解释

Saved-output integrity checks found no join, candidate-order or dropped-row explanation for the mixed result. The scorer exactly reproduces all metrics from the committed outputs. The remaining findings describe observable decision errors, not an established mechanism of training.

At i42 (hard-v1/judge/test/00050/correct), script arithmetic gives 11.0 hours from3388/(171+137); the submitted22.0-hour answer is false. Base selects false at confidence 0.611990; K1 selects true at 0.960380, increasing NLL by 2.737383. This is a bounded example of accepting an incorrect stated calculation with high confidence. It does not prove a general agreement bias or hidden reasoning path.

At i805 (tradeoff/00060/choice), none of the four providers satisfies cost≤2225 and SSO together; BADCASE-ARITHMETIC.json enumerates eligibility. Both models choose buildkite_lite, which fails both requirements; K1 reduces gold probability further (NLL 3.117722→7.094444). This is observable failure to enforce a conjunction of explicit business constraints. The largest-regression selection is diagnostic only, not a new scored subset.

At i1087 (multi_hop/00056/affected), CPU graph closure follows search_indexer→billing_api→auth_service→notification_hub→payments_gateway along reversed depends-on edges. Only payments_gateway among the listed services is affected. Base selects pricing_engine; K1 selects reporting_etl, and NLL worsens by 4.293454. This illustrates an incorrect dependency traversal decision. It cannot identify which internal operation failed.

The apparent ordinal success is limited: mode-index MAE improves while exact score hits fall12→10/36 and both-correct remains0/11. The zero temporal_numeric pair-change/both-correct counts0/6 survive semantic-map verification and are retained failures. Zero tie/native-first/infinite-loss counts were checked across all1088 vectors; probabilities normalize and all saved logit vectors are distinct. Null-definition/repeated-description groups overlap and must not be treated as independent evidence. No diagnostic changes scoring, thresholds or roster membership.

BOUNDED-BADCASES.json contains the bounded prompt excerpts, complete candidate distributions, exact qids, prediction file line numbers and compact-record pointers. Full arithmetic is CPU-produced in BADCASE-ARITHMETIC.json. Long-policy excerpts are truncated and support only the scored regression, not a complete causal diagnosis. Training overlap and contamination are unknown; no model reload, raw log reading or weight/dataset rehash was used.
