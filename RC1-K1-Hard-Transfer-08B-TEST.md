# K1 hard-v1：0.8B双seed同TEST结果

更新：2026-11-09。独立描述性验收；不是性能门禁通过。下文保留获审指标、负结果和完整统计限制。

The q0p8b-s2 actual hard-v1 TEST result is independently accepted for descriptive publication. The objective was to test transfer of existing terminal3116 continuation training to the frozen final-position LM-label interface against accepted own-size Base0.8B. Seed2 improves overall hard accuracy and pair discrimination while worsening overall NLL, categorical Brier and ECE. This is a measured mixed result, without a performance gate, significance claim or business-readiness inference.

Both fixed 0.8B seeds now have independent descriptive acceptance. The following mean is the arithmetic mean of seed2 and seed3 metrics on the same 1088 questions, not an ensemble, additional independent questions, pooled probabilities or pooled ECE. Seed3 values are consumed from its exact accepted matrix; seed3 inference is not rerun. Deltas are K1 minus the shared accepted own-size Base.

| Measure | Base0.8B | Seed2 | Seed2 − Base | Accepted seed3 | Two-seed mean | Mean − Base |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Correct /1088 | 355 | 379 | 24 | 396 | 387.5 | 32.5 |
| Accuracy | 0.3262867647 | 0.3483455882 | 0.0220588235 | 0.3639705882 | 0.3561580882 | 0.0298713235 |
| Semantic changed /134 | 32 | 67 | 35 | 51 | 59 | 27 |
| Both correct /134 | 4 | 26 | 22 | 24 | 25 | 21 |
| NLL (nats) | 1.6377367151 | 1.6866688595 | 0.0489321444 | 1.6836856933 | 1.6851772764 | 0.0474405613 |
| Categorical Brier | 0.8300747543 | 0.8349895291 | 0.0049147749 | 0.8314766428 | 0.8332330859 | 0.0031583317 |
| ECE10 | 0.2386477784 | 0.2765335171 | 0.0378857386 | 0.2643857216 | 0.2704596193 | 0.0318118409 |
| Noul scalar Brier /226 | 0.2473701351 | 0.2215682033 | -0.0258019318 | 0.2322065729 | 0.2268873881 | -0.020482747 |
| Score mode-index MAE /36 | 1.9444444444 | 1.0555555556 | -0.8888888889 | 1.1388888889 | 1.0972222222 | -0.8472222222 |
| Score native mode-index MAE /36 | 1.9444444444 | 1.0555555556 | -0.8888888889 | 1.1388888889 | 1.0972222222 | -0.8472222222 |
| Score expected-index MAE /36 | 1.397364317 | 1.1721184226 | -0.2252458944 | 1.1654954843 | 1.1688069534 | -0.2285573635 |
| Score normalized RPS /36 | 0.2011245905 | 0.15108422 | -0.0500403705 | 0.146386533 | 0.1487353765 | -0.052389214 |

Higher accuracy and both-correct are better; lower NLL, Brier, ECE, MAE and RPS are better. Semantic change alone is not a correctness measure.

Seed2 gains 24 correct questions (+2.2059 percentage points); seed3 gains 41 (+3.7684 points). The fixed two-seed mean accuracy gain is +2.9871 points. The fractional 387.5 mean correct count is an average of two complete runs, not a count from a new run. Both seeds worsen overall probability losses and ECE. Means for 2B, 4B and 9B remain unavailable in this review.

| Type | Base correct/n | Seed2 correct/n | Base → seed2 semantic changed/pairs | Base → seed2 both correct/pairs |
| --- | ---: | ---: | ---: | ---: |
| choice | 218/826 | 212/826 | 25 → 35 / 51 | 1 → 3 / 51 |
| noul | 125/226 | 156/226 | 6 → 28 / 72 | 3 → 23 / 72 |
| score | 12/36 | 11/36 | 1 → 4 / 11 | 0 → 0 / 11 |

The frozen population is 1088 ordered questions from 700 records, with 134 different-input/different-gold discrimination pairs and 268 distinct endpoints. Candidate order differs on 43 pairs. On that subset, seed2 semantic changes are 35/43 and both-correct 3/43, versus Base25/43 and1/43. Across all pairs seed2 raw-position changes are38/134, with31 disagreements between semantic and raw-position judgments; only semantic mapping defines discrimination. No equivalent-input or invariance classes exist here. Consistency is NOT_MEASURED; aggregate accuracy and paired discrimination are not consistency metrics.

Selection was fixed to seeds2/3 at terminal3116 before these TEST runs; no outcome-based checkpoint, seed, prompt, threshold or temperature choice is introduced. This campaign was proposed after Base, prior K1 and historical Kev results were known. It is exploratory transfer on exposed public TEST, with unknown training/pretraining overlap. Two seeds do not support a significance, causal-mechanism, generalization, hidden-reasoning or production-fitness conclusion. Lookup can attain perfect labels, zero proper losses/ordinal errors and both-correct pairs. Always changing can maximize change rate while being wrong; a constant confidence can look calibrated. Both-correct and frozen controls therefore accompany all change/calibration claims, but cannot exclude lookup, generator grammar or contamination. The registry associations and constructs are the report's own: defects1/17 (decisions/discrimination),6 (semantic order mapping),16 (probability context),8/17 (ordinal), and defect12 as an unmeasured consistency boundary.

Probability conventions are local and fixed: saved FP32 candidate-label logits, binary64 log-softmax at T=1, first maximum in source order, with native decisions and ties retained separately. Categorical Brier sums squared errors across candidates before averaging questions. Noul scalar Brier uses (p_true − y)^2 and is distinct from categorical Brier. ECE10 uses min(floor(10 max(p)),9), question-weighted gaps and empty-bin zero contribution; its delta is a difference of aggregate functionals. Score MAE uses indices0–5; normalized RPS averages the five cumulative squared errors. Native and first-max decisions happen to agree on these saved outputs; that does not establish publisher-native runtime equivalence. Historical publisher-native readout/temperature and raw-T1 reference results remain separate context. Their temperature and Brier conventions are not silently substituted or used as the own-training comparator.

Seed2 has139 Base-wrong→K1-correct transitions,115 Base-correct→K1-wrong,240 both-correct and594 both-wrong. Pair both-correct is gained on24 pairs and lost on2; all losses remain. NLL worsens on514 questions and improves on574, with signed sums +395.4275300624 and −342.1893569560. In confidence bin9 seed2 is correct102/152 at mean confidence0.9404952960; Base is4/7 at0.9134284568. These bins are retained, not fitted.

| Frozen family | Base correct/n | Seed2 correct/n |
| --- | ---: | ---: |
| ambiguous | 36/100 | 33/100 |
| judge | 88/188 | 98/188 |
| long_policy | 42/200 | 28/200 |
| multi_hop | 27/125 | 24/125 |
| probability | 41/158 | 44/158 |
| temporal_numeric | 29/117 | 28/117 |
| tradeoff | 92/200 | 124/200 |

Choice exact accuracy falls218→212/826 and score exact accuracy falls12→11/36, despite improved ordinal errors. Score both-correct remains0/11. Long-policy falls42→28/200 and tradeoff rises92→124/200. All66 overlapping strata, native/first variants, ECE bins, signed item/pair deltas, ordinal outputs and negative cases remain in retained artifacts. APPROVED-TWO-SEED-MEANS.json also preserves fixed-seed scalar means/deltas for all66 strata; ECE bins remain per seed. Small strata are not removed or promoted into inferential claims.

All1088 saved logit vectors are distinct; top ties, native/first disagreements and infinite NLL are zero and independently audited. There are30 strata below30 questions,272 empty ECE bins and316 nonempty bins below30 across overall and overlapping strata. Extreme rates and identical-metric flags remain in SUSPICIOUS-CASES.json. Uniform, first-option and per-schema TEST-majority controls replay exactly; TEST-majority is a label-derived descriptive oracle, not a learned comparator. Missing definitions (860 entries across213 questions) remain. Diagnostic counts across overlapping strata are not independent sample sizes.

Bounded examples preserve observed errors and improvements without filtering rows: i1 correctly crosses the ≤24ms requirement boundary; i42 incorrectly accepts22 hours where3388/(171+137)=11; i737 remains wrong with NLL deterioration +4.070228696272. Source arithmetic for i3,5,15,16,17 was independently checked, including soft-dependency exclusion, given timezone offsets, missing delivery date and tenure. Policy excerpts can be truncated: no full-clause causal diagnosis is inferred. Full selected examples and every lost both-correct pair are retained.

The direct CPU input is authenticated independently of delayed local observer collection: exact correction acceptance, unchanged numerical AST, all28 deliverables, source/snapshot/intent and all four successful CPU steps (29.9412691593s) bind attempt2 analysis. Runtime/host/original-scorer exit0 and claim-linked physical release belong to NPU TEST attempt1, PLAN9466563f2a2a11641bb841b17eaf2991b02a0359dfaff54c80e1ae643732db3f, container4000774ed8a720e0c75c4a6968f5c6c0721b8f916102b288357c8a4f60d49e0b. Physical release occurred2026-11-09T09:40:17.791965Z. Original CPU scorer success alone was not treated as successful analysis. Original q0/q2 CPU analysis exit1 evidence remains preserved as failed historical attempts. No mutable aggregate hash or exit code substitutes for member scientific acceptance.

The unchanged scorer replayed in a private copy on host175 (k8s-node1), plan-pinned Python3.12/Torch2.10 CPU environment and four threads. Reviewer-owned float64 formulas independently recomputed all2176 K1/Base probability rows, material metrics,66 strata, bins, pair/item deltas and bad-case distributions. Maximum arithmetic discrepancy was2.2737367544323206e−13, a numerical roundoff check rather than a changed scientific threshold. Actual enabled/unmerged LoRA provenance remains bound by the accepted strict-loader and post-correction DEV numeric authority; no DEV/model run or weight/dataset payload rehash occurred. current_payload_byte_identity_proven=false remains inherited.

| Registered member | Evidence consumed by this review |
| --- | --- |
| q0p8b-s2 | ACCEPTED_DESCRIPTIVE_IN_THIS_REVIEW |
| q0p8b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_CONSUMED_FOR_TWO_SEED_MEAN |
| q2b-s2 | NOT_ACCEPTED_OR_NUMERICALLY_CONSUMED_IN_THIS_REVIEW |
| q2b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_AUTHORITY_PINNED_METRICS_NOT_CONSUMED |
| q4b-s2 | NOT_ACCEPTED_OR_NUMERICALLY_CONSUMED_IN_THIS_REVIEW |
| q4b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_AUTHORITY_PINNED_METRICS_NOT_CONSUMED |
| q9b-s2 | NOT_ACCEPTED_OR_NUMERICALLY_CONSUMED_IN_THIS_REVIEW |
| q9b-s3 | EXTERNAL_ACCEPTED_DESCRIPTIVE_AUTHORITY_PINNED_METRICS_NOT_CONSUMED |

The other three seed3 acceptances are exact pinned external authorities; their metrics are not republished here. Seed2 cells for2B/4B/9B require separate actual result acceptance; their numeric values and size means remain null. These are review-scope statuses, not claims about live executor progress. Full all8 synthesis and the overall goal remain incomplete. This review does not gate other NPU work. No main/wiki edit, external publication or experiment rerun occurred.
