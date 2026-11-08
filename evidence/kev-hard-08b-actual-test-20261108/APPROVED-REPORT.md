Actual Qwen3.5-0.8B-Base hard-v1 TEST is accepted for descriptive reporting after independent review of the completed production run and frozen saved-output arithmetic. This is no performance-gate or four-model-completion claim.

| Mandatory Base cell | Correct / questions | NLL (nats) | Summed one-hot Brier | ECE10 | Semantic changes / pairs | Both correct / pairs | Status |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.8B | 355/1088 | 1.6377367151 | 0.8300747543 | 0.2386477784 | 32/134 | 4/134 | Accepted descriptive actual TEST |
| 2B | — | — | — | — | — | — | Pending separate actual analysis |
| 4B | — | — | — | — | — | — | Pending separate actual analysis |
| 9B | — | — | — | — | — | — | Pending separate actual analysis |

| Type | Correct / questions | NLL | Brier | ECE10 | Semantic changes / pairs | Both correct / pairs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| choice | 218/826 | 1.8722781424 | 0.9193978449 | 0.2936536529 | 25/51 | 1/51 |
| noul | 125/226 | 0.6877485664 | 0.4947402702 | 0.0579904466 | 6/72 | 3/72 |
| score | 12/36 | 2.2201284563 | 0.8857614348 | 0.2111588645 | 1/11 | 0/11 |

All 700 original source records, 1,088 questions, native candidate order, gold/request identities, 1,088 saved-output commitments and 134 frozen pairs were checked. The 43 pairs with differing candidate order have 25 semantic changes and one both-correct result. The remaining 91 have seven changes and three both-correct. Raw positions would count only 21 changes, and would disagree with 31 individual semantic-change judgments. These source-selected pairs measure descriptive input discrimination; they do not establish causal sensitivity, invariance, consistency, or generalization.

NLL sum is 1781.8575460220807 and categorical Brier sum is 903.1213326266624, each divided by 1088. Noul scalar Brier is 55.90565053416876/226 = 0.2473701351. Across 36 score questions, mode-index MAE is 70/36 = 1.9444444444, expected-index MAE is 50.30511541033136/36 = 1.3973643170, and normalized RPS is 7.240485258709536/36 = 0.2011245905. All seven frozen stratum dimensions and all 66 strata are retained in RECOMPUTED-METRICS.json. Zero top ties, zero native/first disagreements, and zero infinite NLL cases were observed. Agreement here makes no general claim about native tie handling.

There are 733 hard errors, and only 4/134 pairs are both correct. The 0/11 score both-correct result, 0/6 temporal_numeric changes and both-correct results, and 0/4 accuracy in each of recurring_business_days and recurring_monthly_rollback are retained negative results. There are 30 subtype strata below 30 questions. Across overall plus all strata, the first-decision ECE tables contain 331 empty bins and 273 nonempty bins below 30; native counts duplicate these because decisions agree. Empty-bin weight is zero. All 1,088 saved logit vectors differ. Null-definition and repeated-description strata contain the same 213 questions, explaining their identical results. No same-metric equality was found across eligible strata under the frozen diagnostics rule. Cross-model equality cannot be assessed from one cell.

Relative to the frozen uniform/first-maximum control, correct answers increase by 56/1088, while Brier and NLL worsen (0.8301 versus 0.7166; 1.6377 versus 1.3371). This is descriptive context, not a registered success criterion. The TEST schema-majority oracle uses labels and is not a deployable baseline or evidence of generalization. An unconstrained record lookup can optimize accuracy and both-correct discrimination without learning a transferable mechanism.

Host, runner and CPU EXIT markers all report zero and bind PLAN 0fd889b0a3f59f6a8725115926e5b80c1e5662c1db5ba0bcda28f23a3793ff2d. CPU summary SHA256 is fae9f4654a4633e9008db47fd63ccba95a7e40d4ab140d7b06f8194c22df3520. Claim, retained-container generation, release, production launch/publication receipt, CPU SERVICE/intent/config/command and summary lineage passed. CPU generation evidence is historical; the terminated process cannot be re-observed live. The accepted engineering package was reused unchanged, and no model weights were rehashed.

The frozen scorer exactly reproduced the report. A separate Torch 2.10.0+cpu float64 implementation, under the plan-pinned Python 3.12.13 environment, checked all per-item metrics; new aggregation checked overall, every stratum, ECE bins and pairs. The maximum row difference was 6.67e-15 and aggregate difference 2.28e-13. Integer counts and identities agree exactly. Numerical comparison tolerances do not amend scientific thresholds.

The observer digest is mutable and changed after the analysis. Its earlier flag totals are excluded from independently approved claims. The anomaly conclusions above come from the independent saved-output recomputation. No raw runtime log was read by this review.

Missing definitions (860 entries in 213 questions), unavailable exact training-data overlap checks, unknown pretraining contamination and the accepted unchanged-storage provenance assumption remain limitations: current_payload_byte_identity_proven=false; weights_rehashed=false. The fixed Base answer-token interface differs from trained Kev adapters and pointer heads. Historical Kev native-temperature and raw-T1 references remain separate; Kev 2B is absent. Same public questions allow contextual comparison only, with no own-training gain or native/calibration equivalence claim. All four Base cells remain mandatory, and the other three remain null pending their separate actual analyses.
