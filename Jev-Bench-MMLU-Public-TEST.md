# MMLU released TEST with positioned candidate identity

Prospective registration, 2026-11-04; no MMLU TEST inference has started. Numerical implementation admission and behavioral diagnostics are separate, as specified below.

Scope: Qwen3.5 Base 0.8B/2B/4B/9B on all 1000 rows of Praveenrajus/jev-bench MMLU released TEST. Original upstream hidden-TEST lineage and endpoint equivalence remain unestablished. One question, physical ordinal396 / mmlu/test/4021, has identical descriptions for A and D, with gold D. Both candidates and all1000rows remain. A prediction of A is incorrect under the published label-index contract even though A/D share text; report this ambiguity explicitly and show this row separately without removing it from the primary denominator.

Protocol: local positioned-candidate v1, extending the existing fp32 single-forward full-label protocol. HF32 off, batch1, max8192, existing model loader/image. Preserve original candidate keys/order, description bytes, state, instructions and gold index. The source IDs enter the gold-free request identity; displayed labels remain positional A/B/C/D. Candidate descriptions are not probability-dictionary keys. The unchanged 999 unique-description prompts have been CPU compared byte-for-byte to prior rendering; the new duplicate-description input requires independent review and a separate non-TEST numerical probe before NPU TEST execution. No old result is reinterpreted as this new protocol.

Primary metric: hard argmax accuracy correct/1000; retain failure/full/valid counts. Report option-position accuracy and prediction counts as positional diagnostics, not semantic classes. Descriptive always-position constants and the one duplicate-description row diagnosis are reported separately. Do not select thresholds or rewrite labels on TEST outcomes. No cross-task average or training benefit.

Hypothesis: typed positional readout can execute the complete source question population without collapsing equal-text candidates. The unconstrained finite-set optimum is memorization; aggregate accuracy does not establish generalization. Synthetic non-TEST controls must distinguish positions with equal text, swapped source identities/gold, and unique descriptions; a constant-position output cannot pass all controls. This is a functional readout/identity claim, not an invariance claim. NGA defect17 mapping is a project construct. Ambiguous source semantics are not repaired by declaring the source gold infallible.

Preparation uses explicit module_overrides and nonactivatable resource policies. Independent source/render/scorer review, exact model/runtime numerical compatibility or new DEV probe, genuine current resource binding and exact execution review precede launch. Retained detached container, Ceph log/heartbeat/terminal, item resumability and exact relaunch required. Scoring runs on CPU after device release. Full saved-readout reconstruction precedes publication.

## Prospective clarification before any MMLU TEST inference

The separate synthetic numerical experiment has now actually completed72forwards across four models. Reference, repeat and adapter full-vocabulary values agree exactly; this accepts the checked numerical implementation only. Behavioral correct/6 is3/5/4/4 for0.8B/2B/4B/9B. In particular,0.8B/2B do not chooseD in the duplicate-description control asking for position4;4B/9B answerB in the controls asking for position1. Consequently no claim that these models reliably understand source IDs or positional instructions is supported. The source candidate IDs bind provenance, while the model sees positionalA/B/C/D labels.

The earlier draft's sentence that controls “must distinguish positions” cannot be presented as a model-quality pass. Functional preservation of distinct candidate probabilities and labels is supported by source review and injected-vector discrimination, and real-model instruction accuracy is a separate adverse diagnostic. This clarification does not change any TEST label, denominator, score formula or frozen synthetic tolerance. Parent disposition dated 2026-11-04: retain the failed behavioral hypothesis and unchanged numerical tolerances; authorize evaluation of the fixed models under the stated TEST protocol after actual independent numerical and exact execution checks. The frozen DEV plan explicitly states that failure does not silently alter the TEST protocol. No all-controls-correct quality criterion is claimed to have passed.

The new runtime also undergoes actual4097/5296/8192 long-context numerical validation for each model through the existing admission interface. Only genuine completed9forward/model evidence can back that compatibility receipt; the72short forwards cannot be relabeled.

## Accepted results, 2026-11-04

MMLU四规格共4000条完整独立复算通过，均1000/1000有效；本地positioned-candidate released TEST，不等于上游完整MMLU或发布者原生端点。待主验收后发布。

| 指标 | 0.8B | 2B | 4B | 9B |
| --- | ---: | ---: | ---: | ---: |
| Accuracy | 37.4% | 52.7% | 70.7% | 74.9% |
| A位置预测数/1000 | 682 | 512 | 224 | 190 |

重复描述A/D题保留，gold D，四模型都选A，按冻结指标计错。57个学科中52个n<30，全部极端0/1分组也属小样本，不作泛化结论。没有精确release train/validation请求重叠，但有1条validation同state异问题。无训练收益声明。

[Exact results and diagnostics](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-MMLU-INCREMENT-2026-11-04.json).
