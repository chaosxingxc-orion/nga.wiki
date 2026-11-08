Actual Qwen3.5-4B-Base hard-v1 TEST attempt 1 is accepted for descriptive publication after independent scientific review. Frozen saved-output arithmetic and production lineage passed all 36 review checks. This establishes result integrity; no performance gate or family completion is claimed.

| Mandatory Base cell | Correct/questions | NLL nats | Categorical Brier | ECE10 | Semantic changed/pairs | Both correct/pairs | Status |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0.8B | — | — | — | — | — | — | Pending separate accepted evidence in this candidate |
| 2B | — | — | — | — | — | — | Pending separate accepted evidence in this candidate |
| 4B | 571/1088 | 1.2101406599 | 0.6224593700 | 0.1128418774 | 73/134 | 47/134 | Accepted descriptive actual TEST |
| 9B | — | — | — | — | — | — | Pending separate accepted evidence in this candidate |

| Type | Correct/questions | NLL | Brier | ECE10 | Semantic changed/pairs | Both correct/pairs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| choice | 390/826 | 1.3706697925 | 0.6872200190 | 0.1251797632 | 36/51 | 17/51 |
| noul | 169/226 | 0.5223543235 | 0.3532613013 | 0.0640924963 | 35/72 | 30/72 |
| score | 12/36 | 1.8446586722 | 0.8265279106 | 0.2268994279 | 2/11 | 0/11 |

NLL sum 1316.6330379470171 and categorical Brier sum 677.2357946088856 are each divided by 1,088. Infinite NLL count 0, top ties 0, native/first disagreements 0. Native indices checked against NumPy argsort; first maximum checked separately.

noul_brier: sum 39.9185270509068 / 226 = 0.1766306507. score_mode_mae_first: sum 50.0000000000000 / 36 = 1.3888888889. score_mode_mae_native: sum 50.0000000000000 / 36 = 1.3888888889. score_expected_mae: sum 38.7227756031263 / 36 = 1.0756326556. score_rps: sum 5.4963550859111 / 36 = 0.1526765302. Score errors use source ordinal indices; RPS averages cumulative squared errors over K−1 boundaries. Noul scalar Brier uses the true-label probability; categorical Brier sums over all candidates.

All 66 strata across seven frozen dimensions, exact counts/sums and ten-bin ECE are in RECOMPUTED-METRICS.json. The unchanged pinned scorer reproduces the complete report exactly. Independent review used Torch 2.10.0+cpu float64 rows and separate Python aggregation under PLAN-pinned Python 3.12.13/NumPy 1.26.4. Maximum row difference was 6.22e-15; maximum aggregate difference was 1.14e-13. Integer counts and identities match exactly. Numerical tolerances (abs 1e-10, rel 1e-12; saved logprob abs 1e-9) only check arithmetic and change no scientific threshold.

There are 517/1088 hard errors; only 47/134 discrimination pairs are both correct. Semantic change is 73/134; raw positions count 71/134 and disagree with semantic change judgments on 18 pairs. For 43 order permutations, semantic changes=32, both correct=15; for 91 same-order pairs those counts are 41 and 32. These are descriptive discrimination outcomes, not consistency, invariance, generalization or causal sensitivity.

Frozen uniform control: correct 299/1088, NLL 1.3370926132, Brier 0.7165747549, ECE10 0.0100796569. Actual accuracy numerator difference 272; NLL difference -0.1269519533, Brier difference -0.0941153849. The frozen controls retained in CONTROL-CONTEXT.json include first-option constant and TEST schema-majority oracle, including infinite-NLL counts as null NLL rather than finite replacements. Oracle uses TEST labels and is not a deployable comparator. No tuning or new control.

Small and extreme cases are descriptive rather than automatic invalidations: 30 strata below 30; 252 empty ECE bins and 337 nonempty bins below 30 across overall and 66 strata (first variant; native duplicates because predictions agree). Eligible identical same-metric results=0; unique saved logit vectors=1088. Null-definition and repeated-description membership equality=True. ANOMALIES.json lists every flagged semantic stratum; per-item MAE 0/1 and ECE bin numbers are structural. Zero both-correct and zero-accuracy outcomes remain recorded. Observer snapshot flags are diagnostic only; mutable historical totals are not publication evidence.

Concrete semantic extremes (overlapping dimensions retained):

- K=5: correct 240/551; semantic changed 3/4; both correct 0/4.
- K=6: correct 19/49; semantic changed 2/11; both correct 0/11.
- family="long_policy": correct 81/200; semantic changed 0/1; both correct 0/1.
- family="probability": correct 81/158; semantic changed 3/13; both correct 0/13.
- family="temporal_numeric": correct 36/117; semantic changed 0/6; both correct 0/6.
- null_definitions=true: correct 114/213; semantic changed 11/11; both correct 4/11.
- repeated_descriptions=true: correct 114/213; semantic changed 11/11; both correct 4/11.
- source="hard_long_policy": correct 81/200; semantic changed 0/1; both correct 0/1.
- source="hard_probability": correct 81/158; semantic changed 3/13; both correct 0/13.
- source="hard_temporal_numeric": correct 36/117; semantic changed 0/6; both correct 0/6.
- subtype="bayes": correct 27/44; semantic changed 1/6; both correct 0/6.
- subtype="diff": correct 11/34; semantic changed 0/6; both correct 0/6.
- subtype="ev": correct 13/26; semantic changed 1/1; both correct 0/1.
- subtype="home": correct 22/50; semantic changed 0/1; both correct 0/1.
- subtype="independent": correct 25/46; semantic changed 1/6; both correct 0/6.
- subtype="price_match": correct 6/14; semantic changed 4/5; both correct 0/5.
- subtype="recurring_business_days": correct 0/4; semantic changed 0/0; both correct 0/0.
- subtype="recurring_monthly_rollback": correct 0/4; semantic changed 0/0; both correct 0/0.
- subtype="shipping": correct 7/14; semantic changed 3/6; both correct 0/6.
- subtype="tco": correct 14/22; semantic changed 1/1; both correct 1/1.
- subtype="tenure": correct 9/16; semantic changed 6/6; both correct 3/6.
- subtype="weighted": correct 53/70; semantic changed 3/3; both correct 2/3.
- type="score": correct 12/36; semantic changed 2/11; both correct 0/11.

Strata with pair denominator zero have no paired observation; zero counts there are not measured zero rates. Overlapping null/repeated strata are not independent evidence.

Production PLAN 972784843e213694623061705a6293422f1a8e65deb2578ac953a97205dda7c5; CPU summary 00445ca56a546b15c632236130477f93866321a317ed61a02b080b0b33b74961. Host/runner/CPU EXIT=0. All 1,088 committed records and one-forward provenance, genuine 700 source records, 826 choice/226 Noul/36 score questions, 134 pair maps and 43 order permutations pass. Claim/release/container on host 175/k8s-node1, exact RC1 image and retained container dbcd6e705280d211d3ce05193e287b00ba0cc9efc52f4fe9a44903161022a53f match; inference mounts exclude CPU-only gold/scoring sources. Exact publication 3711c787197f68986e45930adf9f7b0e7f6f6839 and prospective amendment 78d8446a64a0fdc115a67826bc13200baf60a3e6 precede actual START_INTENT. Approved numeric/source/binder evidence reused; no new engineering admission or data rendering. CPU SERVICE/intent/config match the reviewed command and environment; historical PID 35378 is not claimed live. The analyst supplied a bounded warning diagnosis; this review did not read raw runtime logs and does not claim independent warning-log verification.

Historical trained Kev pointer-head rows, native-T and raw-T1 are separately retained with source JSON pointers and hashes in HISTORICAL-CONTEXT.json; missing Kev 2B stays absent.

Limitations retained:

- Public source-selected descriptive TEST, no frozen scientific performance pass threshold; accuracy is not consistency.
- The 134 different-input/different-gold discrimination pairs are not invariance equivalence classes or minimal causal counterfactuals.
- 860 missing candidate definitions across 213 questions remain missing. Source names preserved; expert-defined-level requirement is not established.
- Exact hard training data unavailable for independent train-overlap checks. Training overlap and pretraining contamination unknown; inherited screening is not a clean-training proof.
- Accepted numeric/source/binder and unchanged engineering asset evidence reused; current_payload_byte_identity_proven=false and weights_rehashed=false. No weights, DEV rerun, or template/dataset re-render.
- CPU process generation is historical pinned-bootstrap/SERVICE/intent/command evidence; terminated process cannot be observed live again.
- Base final-position answer-token readout differs from trained Kev adapter/pointer-head interface; native temperatures and raw T=1 remain separate; Kev 2B absent.
- No own-training gain, native equivalence, calibration equivalence, architecture adoption, stage-gate pass or full-family completion follows.
- Observer diagnostics are snapshotted non-authoritative pointers; all scientific anomalies recomputed independently.
- Native argsort and first maximum agreement on this population does not prove general tie-rule equivalence.
- Other mandatory model rows and cross-model identical-metric analysis need separately accepted evidence; CPU analysis does not gate following NPU cell.

Publication scope: exact approved artifact paths, byte sizes and SHA256 hashes are in APPROVED-ARTIFACTS.json. Other mandatory cells remain null in this artifact until separate accepted evidence is imported; no sibling result is revoked and asynchronous analyses proceed independently. An unconstrained lookup can optimize accuracy and both-correct discrimination without generalization. No post-result tuning or threshold change occurred.
