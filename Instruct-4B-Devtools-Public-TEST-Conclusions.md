# Qwen3.5-4B Instruct: devtools TEST conclusions

The independent review accepts this fixed-checkpoint result for descriptive reporting only. On the full devtools-v1 TEST population, 667/1073 (62.16%) questions are correct. Of 454 frozen changed-label pairs, 200/454 (44.05%) changed prediction and 133/454 (29.30%) were correct on both members. The paired figures measure changed-label discrimination, not invariance; aggregate accuracy is not a consistency metric.

The source is a frozen FP32, HF32-off, T=1 candidate-token constrained readout, using the Qwen chat prompt and full-label restricted softmax. It does not measure unconstrained chat. The 1071-question release mask is separate: 666/1071 (62.18%) correct; no subset pair metric is defined. Full-population pairs have 908 distinct members. Source labels were not independently adjudicated.

| Fixed checkpoint, full TEST | Correct / questions | Brier | Exact NLL | ECE10 | Changed / pairs | Both correct / pairs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-4B Instruct | 667/1073 (62.16%) | 0.5112 | 1.0757 | 0.1787 | 200/454 (44.05%) | 133/454 (29.30%) |
| Qwen3.5-0.8B-Base | 467/1073 (43.52%) | 0.6760 | 1.1789 | 0.2005 | 12/454 (2.64%) | 1/454 (0.22%) |
| Qwen3.5-2B-Base | 539/1073 (50.23%) | 0.6538 | 1.2176 | 0.1566 | 204/454 (44.93%) | 112/454 (24.67%) |
| Qwen3.5-4B-Base | 555/1073 (51.72%) | 0.6396 | 1.2157 | 0.2592 | 119/454 (26.21%) | 51/454 (11.23%) |
| Qwen3.5-9B-Base | 606/1073 (56.48%) | 0.6094 | 1.1125 | 0.2413 | 135/454 (29.74%) | 68/454 (14.98%) |

Brier is unnormalized multiclass Brier, NLL uses full candidate logits, and ECE uses ten confidence bins; question metrics are micro-weighted. Relative to the previously accepted same-size fixed Base reference, Instruct has +112 correct questions and +82 both-correct pairs, but also +81 changed pairs. Checkpoint interfaces differ: these are descriptive differences and do not establish a causal training gain or causal consistency improvement. Base rows are previously accepted references, not new Base inference or a fresh raw audit.

Calibration has adverse findings: uniform candidate probabilities have lower exact NLL (1.0069) than Instruct (1.0757), despite worse Brier (0.5946 versus 0.5112). In the Instruct confidence ≥0.9 bin, 74 of 413 selected questions are errors; at ≥0.95, 40 of 293; at ≥0.99, 10 of 100. These are descriptive bins, not fitted deployment thresholds.

| Selected task strata | Correct / questions | Changed / pairs | Both correct / pairs |
| --- | ---: | ---: | ---: |
| codereviewer_needs_comment | 77/150 (51.33%) | 14/75 (18.67%) | 8/75 (10.67%) |
| flakeflagger_flaky | 76/150 (50.67%) | 5/75 (6.67%) | 3/75 (4.00%) |
| commitpackft_type | 56/150 (37.33%) | 34/65 (52.31%) | 1/65 (1.54%) |

Code review and flaky-test predictions are near constant, though no Instruct task is exactly constant. Commit-type docs recall is 0/22 (0.00%) and revert recall is 0/21 (0.00%). 8 task-qualified classes have zero gold support and undefined recall. Small strata, supported zero and perfect rates require care; a constant classifier trivially repeats, while random changes can raise the changed rate. A constant-first control has zero changed and zero both-correct pairs. Flaky-test and commit-type source labels have existing quality concerns.

Native trained Kev is separate interface context: LoRA/pointer-head weights, key-plus-description candidates, different branch rendering and candidate order. Its published 1071-question release summary uses T=2.3510958125672174 and has no exact NLL; the separate 1073-question T=1 report contains an NLL, which cannot fill that missing release value. Neither native population was independently rescored here; paired vectors were unavailable, and its reported zero confident-error rate cannot be validated without native rows.

The producer, host, original generic CPU scorer and Kev CPU scorer terminals are historical lifecycle evidence; the original scorer saved replays agree with their summaries. Earlier producer and generic-scorer acceptance fields remain historical, and this independent review provides the scoped acceptance. No selection, qualification, research gate or deployed error guarantee follows.

The complete [approved data and all limitations](Instruct-4B-Devtools-Approved-Publishable-20261108.json) and [independent verdict](Instruct-4B-Devtools-Independent-Verdict-20261108.json) are supplied as exact reviewed copies. The approved data also contains all negative findings, formulas, class and task details, and the separate release mask.
