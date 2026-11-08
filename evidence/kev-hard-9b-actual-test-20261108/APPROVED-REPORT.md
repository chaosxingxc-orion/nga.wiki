Actual Qwen3.5-9B-Base hard-v1 TEST attempt 1 is accepted for descriptive publication after independent scientific review. All 37 checks passed: production lineage, all 1,088 saved outputs, 134 semantic pairs and 66 strata. This acceptance establishes result integrity; no quality-gate or four-cell-completion claim follows.

| Mandatory Base cell | Correct / questions | NLL (nats) | Brier | ECE10 | Semantic change / pairs | Both correct / pairs | Status |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.8B | — | — | — | — | — | — | Separately accepted evidence pending in this matrix |
| 2B | — | — | — | — | — | — | Separately accepted evidence pending in this matrix |
| 4B | — | — | — | — | — | — | Separately accepted evidence pending in this matrix |
| 9B | 588/1088 | 1.1421746447 | 0.5905963850 | 0.1251396960 | 79/134 | 46/134 | Accepted descriptive actual TEST |

| Type | Correct / questions | NLL | Brier | ECE10 | Semantic change / pairs | Both correct / pairs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| choice | 408/826 | 1.3087140512 | 0.6595534352 | 0.1403399374 | 28/51 | 11/51 |
| noul | 167/226 | 0.4964442666 | 0.3288206521 | 0.0745357583 | 44/72 | 34/72 |
| score | 13/36 | 1.3747723028 | 0.6517850576 | 0.2059237553 | 7/11 | 1/11 |

Categorical Brier sum is 642.5688668924887/1,088; finite NLL sum is 1242.6860134850756/1,088. Infinite NLL count is 0; top ties=0; native/first-maximum disagreements=0. Native NumPy argsort decisions were checked directly in the pinned environment; general tie equivalence is not inferred. Brier is the summed one-hot categorical form, not divided by candidate count. ECE uses ten fixed bins, with confidence 1 included in the last bin; every count, correct count and confidence sum is retained.

Noul scalar Brier is 37.1567336859924/226 = 0.1644103260. Score first/native mode-index MAE is 33/36 = 0.9166666667; expected-index MAE is 29.7419152563111/36 = 0.8261643127; normalized RPS is 3.7792377132788/36 = 0.1049788254. These score errors use ordinal indices. All 66 strata, exact sums/counts and ten-bin data are in RECOMPUTED-METRICS.json.

There are 500/1,088 hard errors and 88/134 pairs not both correct. Of 134 different-input/different-gold source-selected pairs, 79 change semantic decision and 46 are both correct. Score pairs: {'both_correct': 1, 'changed': 7, 'n': 11}. The 43 source-order permutations have 26 semantic changes and 11 both correct; the 91 same-order pairs have 53 and 35. Raw positions would count 81 changes, and 22 individual change judgments differ. PAIR-CHECKS.json retains all pairs; PAIR-SUMMARY.json retains denominators. Changes are not consistency, invariance, causal sensitivity or generalization evidence.

The frozen uniform/first-maximum control has 299/1,088 correct, NLL 1.3370926132, Brier 0.7165747549, ECE10 0.0100796569, semantic changes 34/134 and both correct 2/134. This cell has 289 more correct decisions and lower NLL/Brier, but higher ECE. Its ECE is therefore a retained negative comparison. First-option constant and TEST schema-majority oracle are also retained in RECOMPUTED-CONTROLS.json with infinite-NLL counts and exact pair outcomes. Oracle labels come from TEST and do not define a deployable comparator. No TEST fitting, threshold changes or new controls occurred.

Across overall plus 66 strata, the first variant has 247 empty bins and 346 nonempty bins below 30; 30 strata have fewer than 30 questions. Empty bins have null rates and zero weight; a stratum with no complete pairs has no pair-rate estimate. Structural bin indices and per-item MAE 0/1 are not performance-rate anomalies. ANOMALIES.json and ANOMALY-CLASSIFICATION.json retain and classify all semantic extremes, small strata and pairless groups; APPROVED-RESULT.json retains negative strata. There are 1088 unique saved logit vectors. Eligible exact-equality diagnostics: []. Null-definition and repeated-description groups share exactly the same members, explaining equality across those dimensions. Native and first-maximum metrics match here because there are no top ties. No blanket suspicion invalidation or cross-model equality claim is made.

The observer is mutable and its captured digest is stale. Its snapshot is pinned for diagnostic provenance only; no historical observer flag totals are used. This implements concrete finding F1 of the 0.8B independent method review. The analyst supplied a warning diagnosis for digest-designated lines; this review did not read raw runtime logs and does not claim independent warning-log verification. Actual terminal files, not observer state, establish completion.

PLAN SHA256 3a618d4ddbf438b377096378401c4c9868a16d610c9fdbebe63e6f59cbd99dce; CPU summary SHA256 6f8f4ee49551cecfa11d25ecb6ac901de4f2a072290748cc187e070832627a59. Host, runner and CPU terminal triplet reports exit 0 and matches this exact PLAN/attempt. Retained host-175 container adabbce380f75689b5354136b043ac9edb5a86543f73298d63e8c6f2e44c853b matches the release generation, image, exited-zero state, chip and zero restart count. Claim-to-release, SERVICE/intent/config/command, post-release CPU lineage and all 1,088 commitment hashes passed. Historical CPU process generation is pinned-bootstrap evidence; a terminated process cannot be re-observed live.

The original frozen source has 700 records, 826 choice, 226 Noul and 36 score questions, 134 disjoint semantic discrimination pairs and 43 candidate-order permutations. Source state/schema/gold/request and record commitments match. Published prospective amendment 78d8446a64a0fdc115a67826bc13200baf60a3e6 was verified at 2026-11-08T12:29:48.375815+00:00; exact 9B per-cell binding/acceptance publication ad504806e1c7a41f7021fd0c4010636eaf056964 was verified at 2026-11-08T14:08:10.888368+00:00; both precede actual claim 2026-11-08T14:08:40.285294Z and launch. Accepted source/numeric/binder proofs were checked by hashes; DEV, model payloads and rendering were not rerun.

The frozen scorer reproduces all 33,923 leaves exactly. Independent review used Torch 2.10.0+cpu float64 rows and separate Python aggregation under PLAN-pinned Python 3.12.13/NumPy 1.26.4. All 23,336 row leaves and 10,581 aggregate leaves agree; maximum row difference is 5.33e-15 and maximum aggregate difference is 2.85e-14. Integer counts and identities match exactly. These arithmetic tolerances do not amend scientific thresholds. The review CPU exited zero with complete metric coverage.

- Descriptive public source-selected TEST; no frozen quality pass threshold. Accuracy is not a consistency metric.
- 134 different-input/different-gold discrimination pairs are not invariance classes or minimal causal counterfactuals. Changes alone are not success.
- 860 missing candidate definitions across 213 questions remain missing; source names preserved, expert-defined-level requirement not established.
- Exact training overlap and pretraining contamination remain unknown. Inherited overlap screening is not a clean-training proof.
- Accepted unchanged-storage proof reused: current_payload_byte_identity_proven=false; weights_rehashed=false. No DEV, weights, template or dataset rendering replay.
- CPU SERVICE is historical bootstrap/intent/command evidence; a terminated CPU generation cannot be re-observed live. Retained production container freshly inspected.
- Base final-position answer-token readout differs from historical trained Kev adapter/pointer-head. Native-T/raw-T1 remain separate; Kev 2B is absent.
- No own-training gain, native equivalence, stage-gate pass, architecture adoption, or global completion.
- Small strata, sparse bins and genuine zero/one cases remain descriptive. Mutable observer totals excluded; independent anomalies fully recomputed.
- Four-model comparison and cross-cell equality checks require separately accepted sibling evidence; this CPU analysis does not gate any following NPU cell.

The unconstrained optimum for accuracy and both-correct discrimination is record-to-label lookup; descriptive performance does not establish generalization. The frozen discrimination counterpart is retained without treating it as an invariance test.

Historical trained Kev adapter/pointer-head references are preserved in HISTORICAL-CONTEXT.json as six distinct native-temperature/raw-T1 rows for 0.8B/4B/9B; Kev 2B is absent. Their checkpoint, pointer readout and calibration differ from this Base final-position answer-token interface. No matched native pair vectors were consumed and no own-training gain is inferred.

All four Base cells remain mandatory. The other three rows remain null pending separately accepted evidence in this artifact; this says nothing about the completion of asynchronous sibling reviews. Four-cell synthesis and cross-model equality checks remain outstanding. Exact publication paths, sizes and SHA256 identities are in APPROVED-ARTIFACTS.json. Recheck pins when copying.
