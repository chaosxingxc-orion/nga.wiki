# Instruct 2B: devtools public TEST conclusions

The independently reviewed result is accepted for **scoped descriptive publication**. The fixed Qwen3.5-2B Instruct cell uses devtools-v1 public TEST; it does not authorize selection, a gate pass, or a training-gain claim. The [approved data and all mandatory limitations](./Instruct-2B-Devtools-Approved-Publishable.json) and the [independent verdict](./Instruct-2B-Devtools-Independent-Verdict.json) are byte copies of the reviewed files.

The frozen source readout uses checkpoint chat rendering with thinking disabled and candidate-token softmax at T=1; FP32, HF32 off, one forward, no generated reasoning. It scores candidate tokens, not unconstrained chat generation. Full population: 1073 question occurrences from 900 original records. The release subset is separate; no subset pair metric is available.

| Population and checkpoint | Correct | Brier | Exact NLL (nats) | ECE, 10 bins | Changed pairs | Both correct pairs |
|---|---:|---:|---:|---:|---:|---:|
| Instruct, full | 575/1073 (53.59%) | 0.590958 | 1.137702 | 0.132319 | 186/454 | 102/454 |
| Base, full | 539/1073 (50.23%) | 0.653780 | 1.217566 | 0.156596 | 204/454 | 112/454 |
| Instruct, release subset | 575/1071 (53.69%) | 0.590933 | 1.138336 | 0.131540 | — | — |

Metrics are micro over question occurrences; Brier is summed one-hot, NLL uses exact log-sum-exp, and ECE uses equal-width confidence bins. The frozen pairs are dependent changed-input/changed-gold discrimination counterparts. Changed and both correct are separate descriptive outcomes, neither proof of input use nor a consistency metric.

Against fixed Base 2B, Instruct has +36 correct, -18 changed pairs and -10 both-correct pairs. Checkpoints and interfaces differ, so these differences do not isolate training effects. Prompt-injection correct falls from 103/150 to 81/150; aegis-category falls from 19/25 to 17/25. In when2call, 26/50 pairs change but 0/50 are both correct: every pair includes a cannot_answer gold and the model never predicts it. Supported zero recall also occurs for revert (0/21); 8 classes have zero support and undefined recall.

The uniform control has Brier 0.594583 and exact NLL 1.006922: Instruct's Brier is lower but NLL is higher. Constant-per-schema controls yield 0/454 changed and 0/454 both correct; the TEST-majority control is a label-informed nondeployable oracle. No task has a constant hard decision, but skews remain and distinct logits do not establish semantic input use. At confidence at least 0.99, 0/24 errors is a small descriptive stratum, not a guarantee; perfect and zero outcomes require their operands and context in the approved data.

Native trained Kev is separate context: its LoRA/pointer head, trained suite splits, option presentation, branch readout and label order differ. Its release subset of 1071 uses T=2.3510958125672174 and omits exact NLL; the release rows path was absent, so the published zero confident-error statistic is unverified. A different full 1073/T=1 report gives NLL 0.799635; it cannot supply the missing release NLL. Neither native table provides matched vectors or pair metrics.

The original producer, retained container, host/release, generic CPU and Kev CPU completed successfully with reviewed bindings. Later replay artifacts do not replace original terminals. No threshold was fitted on TEST. The [approved data](./Instruct-2B-Devtools-Approved-Publishable.json) contains the complete verbatim mandatory limitations, including source identity, label provenance, boundary cases, and review scope.
