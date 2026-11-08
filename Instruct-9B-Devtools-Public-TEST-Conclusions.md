# Instruct 9B devtools: public TEST conclusions

The independent review accepts this fixed saved-output result for scoped descriptive publication. It is not a stage-gate acceptance or deployment qualification. [Approved data and detailed diagnostics](Instruct-9B-Devtools-Approved-20261108.json) · [Independent verdict](Instruct-9B-Devtools-Verdict-20261108.json).

The cell is Qwen3.5-9B fixed Instruct on devtools-v1, with 900 records and 1073 original question occurrences. It uses a frozen FP32, HF32-off, temperature 1 restricted candidate-token readout; this is forced-choice scoring, not unconstrained chat. Choice candidates use description-only letter logits; boolean logits place true before false. No truncation was used. Brier is summed multiclass Brier, exact NLL is natural-log logit NLL, and ECE uses ten equal-width confidence bins.

| Population | Correct / questions | Accuracy | Brier | Exact NLL | ECE10 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Original full TEST | 698/1073 | 0.6505 | 0.4931 | 1.0176 | 0.1889 |
| Release compatibility subset | 696/1071 | 0.6499 | 0.4938 | 1.0190 | 0.1897 |

The release subset excludes two specified occurrences and has no redefined or scored pair metric. On the original frozen 454 different-input, different-gold, same-schema observational pairs, predictions changed on 204/454 (0.4493) and both predictions were correct on 135/454 (0.2974). These are distinct discrimination outcomes, not invariance or consistency; aggregate accuracy is not a consistency metric.

| Same full population | Correct | Brier | Exact NLL | ECE10 | Changed pairs | Both-correct pairs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Fixed Instruct 9B | 698/1073 | 0.4931 | 1.0176 | 0.1889 | 204/454 | 135/454 |
| Fixed Base 9B | 606/1073 | 0.6094 | 1.1125 | 0.2413 | 135/454 | 68/454 |

The Base difference is descriptive across fixed checkpoints, not an isolated causal training gain. Uniform probabilities yield lower exact NLL (1.0069) and ECE10 (0.0149); first-candidate tie breaking yields 451/1073 correct and 0/454 both-correct pairs. Independent random uniform draws have expected changed rate 0.5897 and both-correct rate 0.1901; changing predictions alone is insufficient evidence of useful discrimination. The TEST-majority-by-schema control is label-informed and nondeployable; a lookup table is the unconstrained public TEST optimum.

| Task | Correct / questions | Changed pairs | Both-correct pairs |
| --- | ---: | ---: | ---: |
| aegis_category | 22/25 | 11/12 | 10/12 |
| aegis_unsafe | 124/150 | 51/75 | 50/75 |
| codereviewer_needs_comment | 74/150 | 3/75 | 1/75 |
| commitpackft_message | 137/148 | 22/27 | 22/27 |
| commitpackft_type | 73/150 | 49/65 | 9/65 |
| flakeflagger_flaky | 77/150 | 2/75 | 2/75 |
| prompt_injection | 105/150 | 30/75 | 30/75 |
| when2call_action | 86/150 | 36/50 | 11/50 |

No task is strictly constant, but near-collapse, zero and perfect rates, and small strata require scrutiny; the approved data includes confidence bins, all flagged strata, class support, and pair counts. Eight absent-gold classes have null recall. These finite observations do not establish generalization. Confidence errors are shown below, not fitted deployment thresholds.

| Confidence at least | Errors / questions |
| --- | ---: |
| 0.9 | 110/543 |
| 0.95 | 72/423 |
| 0.99 | 11/168 |

Native Kev is separate context: trained LoRA/pointer weights, a native pointer interface, key-plus-description choices, and reversed boolean ordering. The original publisher aggregate has 1071 questions at temperature 2.3510958125672174; its exact NLL and pair metrics are missing, and saved vectors are unavailable in the reviewed evidence. Historical local native full-population temperature-one rows have NLL but cannot fill that missing original release NLL; their historical audit-terminal binding is absent, and this review verified source identity and recorded numbers only. No endpoint-equivalence claim follows.

The original producer, host, generic CPU and Kev CPU terminals were verified for the actual 9B plan, including retained runtime and service bindings. The earlier 0.8B history is context only. The independent review accepted the saved-output result; it did not rehash weights or rerun inference.

## Approved limitations

The following limitations are reproduced verbatim from the approved JSON; its detailed diagnostics and negative findings remain part of this result.

- One fixed public devtools-v1 TEST cell: 900 records, 1073 question occurrences, eight tasks and 454 frozen observational discrimination pairs covering908 distinct question occurrences. Sibling questions and duplicate source IDs are dependent; no significance, confidence interval, or independent sampling claim is made.
- Primary full1073 and frozen454 pairs remain normative. The release1071 compatibility subset excludes only zero-based question indices682/744, source rows570/622, both occurrences of codereviewer/cls-test/19245. These occur in frozen pairs28/29. No subset pairs were invented, filtered, or scored; subset paired metrics are null.
- Pairs share question/options but change input and gold. Prediction-change and both-correct are separate descriptive discrimination outcomes. Neither is invariance, causal input use, equivalence-class consistency or a mechanism claim. Aggregate accuracy is not consistency.
- Fixed Instruct and fixed Base use local chat rendering, description-only choice letter logits and Yes/No boolean logits with true before false, restricted candidate softmax at T1, float32, HF32 off, batch1, max8192, no truncation. Exact9B request bytes and frozen pair bytes match Base. Different fixed weights do not isolate a training intervention; no training gain follows.
- Native Kev uses trained LoRA/pointer weights, a native branch/pointer interface, key-plus-description choices and false/no before true/yes. The original Kev0.8B publisher release1071 at T2.3510958125672174 omits NLL. Its reported confident-error rate0 is an aggregate with no saved vectors in that reviewed evidence, so this task cannot diagnose individual native predictions or native pairs.
- Separately published historical local native full1073 T1 rows have NLL for Kev0.8B/4B/9B. They remain context from REFERENCE-BASELINE-MATRIX-2026-10-31.json and pinned source report pointers, not a replacement for the original release1071 T2.351 NLL. The snapshot says absent_legacy_inline_audit for its audit-terminal binding; this task verifies source report identity/recorded numbers only and does not repair or requalify that history.
- Saved candidate softmax measures forced candidate readout, not unconstrained generation. Compact outputs omit full-vocabulary arrays; exact saved arithmetic and provenance cannot independently reproduce the historical model forward, validate labels, or exclude pretraining contamination.
- No training, inference, NPU allocation/replay, weight rehash, TEST tuning, temperature fitting, threshold selection or original source/output modification occurred. Model identity inherits the accepted manifest and stat continuity; independent weight content identity was not re-established.
- A lookup table is the unconstrained public TEST optimum; schema constants and a random sampler can exploit label frequencies or change predictions without understanding input. Constant-first, uniform and TEST-majority-by-schema controls and454 discrimination pairs expose these alternatives descriptively. The108 schemas include differing message instructions and are not merely eight tasks. TEST-majority is a label-informed nondeployable oracle.
- Uniform hard ties choose first; independent random uniform expectations are separate. Exact one-hot NLL is infinite on wrong rows, represented as null with an infinite count; the probability-clipped1e-9 diagnostic remains distinct. The model has no ties or exact0/1 candidate probabilities.
- No task is strictly constant, but code-review predicts false147/150 and flaky-test false148/150, with only1/75 and2/75 both-correct pairs respectively. Distinct vectors do not eliminate hard-decision collapse. Revert recall is0/21. Eight absent-gold classes have null recall, not zero. Small and perfect class/stratum rates remain finite observations, with no generalization guarantee.
- Confidence>=.9 includes110 errors/543 questions; >=.95 has72/423; >=.99 has11/168. Confidence bins, supported/unsupported class operands, near-collapse counts, all flagged strata and paired task counts must accompany the headline. n<30 flags are descriptive, not new admission thresholds.
- Producer, host, generic CPU and Kev CPU original terminals all exit0 and bind the actual9B final plan. Actual retained container, image, entrypoint, command, mounts, physical5/logical0, claim, release and both CPU services are verified. Historical0.8B entrypoint review and activation handoff are context only and do not authorize or prove9B completion.
- The first task-local audit failed on an erroneous expected schema count8; direct counting established108 question schemas. Failed receipts and original audit script are preserved under failed-audit-attempt1. Only the analysis assertion changed; source population, formulas, pairs and original outputs did not. The corrected audit passes; no original scorer failed.
- Independent adversarial result review accepts only the scoped descriptive saved-output scientific result. Publication remains with the main session. This is not G1/G2/G3 acceptance, deployment qualification, scaling/generalization evidence, checkpoint selection, a preregistration amendment or execution authorization.
- Uniform probabilities have lower full1073 NLL (1.006922119133103) and ECE10 (0.01490036834864421) than Instruct9B. Low ECE alone is not decision quality; hard uniform ties choose the first candidate and achieve 451/1073 correct and 0/454 both-correct pairs.
- Independent uniform random draws have expected changed rate 0.5896790434235368, above the observed 0.44933920704845814, while expected both-correct rate 0.19005476639995206 is below observed 0.2973568281938326. Prediction-change alone does not establish useful input discrimination.
- Summed one-hot multiclass Brier is normative here. For two-candidate questions it equals twice binary Brier; averaging over candidates or mixing formula families would change the score. Exact logit NLL and probability-floor NLL are separately labeled; they coincide for these saved model rows, but not for wrong one-hot controls.
- The historical reference matrix also contains reconstructed native-temperature full/release views, including reconstructed1071 NLL. Those are distinct artifacts and do not fill the original publisher1071 missing NLL. Only the explicitly labeled historical full1073 T1 rows are included as reference context here.
