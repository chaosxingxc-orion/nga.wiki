# FEVER evidence: fixed-base released TEST

Status: all four results independently reconstructed and parent accepted 2026-11-04; 4,000 rows and 8,504 evidence fingerprints checked. No training-gain or official FEVER-score claim.

Purpose: fill four registered Jev-bench matrix cells for Qwen3.5 Base 0.8B/2B/4B/9B. The complete 1,000-row released TEST is the Jev-bench derived subset of copenlu/fever_gold_evidence. The source release excludes NOT ENOUGH INFO. This is binary support/refutation with supplied gold evidence, not the original FEVER retrieval pipeline, three-class task or official FEVER score.

Keep every source ID, state and both explicit true/false definitions. Label 1 maps to Yes/index 0 and label 0 to No/index 1. Versioned explicit_noul_protocol_v1 appends the source definitions using the already-used Typed single-question format; it does not replace source false with generic lack of support. Native full-label runtime, Yes/No label tokens and argmax arithmetic are unchanged. No gold appears in model inputs. Original data and all derived requests are pinned before launch; no truncation, deduplication or TEST tuning.

Primary metric is complete-population hard argmax accuracy, with valid/full counts, per-class recall and confusion counts. Constant Yes and No accuracies are descriptive discrimination controls. Undefined statistics are null. Existing four-thread CPU scoring runs after NPU release; independent saved-readout reconstruction precedes published acceptance. Native/source paper metrics remain separately listed when population or formula differs.

Hypothesis: fixed-base readout may distinguish support from refutation under explicit definitions and gold evidence. Unconstrained finite-set optimum is lookup memorization, so TEST accuracy alone does not establish generalization. Both classes are retained for discrimination against constant answers. This is not an invariance target. NGA defect 1/14/17 links are project constructs about definition, evidence and interpretation; this experiment does not establish unknown handling, retrieval quality, system consistency or business gain.

The derived TEST has zero exact request/state overlaps with the release train/validation and zero internal request duplicates. Upstream original split lineage and pretraining disjointness are unestablished. License cc-by-sa-3.0 is the manifest's declaration.

Execution: Transformers fp32, HF32 off, batch 1, maximum 8192 tokens, one forward/no reasoning, original candidate logits and resumable item receipts. Source/mapping review, existing model-specific unchanged-runtime numerical compatibility, prospective publication, exact-plan review and current physical-resource binding are needed before launch. Use retained detached containers, Ceph log/heartbeat/integer terminal and exact relaunch. PT2 and unrelated result analysis are not dependencies.

## Accepted results

FEVER evidence四规格完整独立复算通过，均1000/1000有效；本地gold-evidence二分类，非official FEVER三分类/检索分数，非训练收益。

| 指标 | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | ---: | ---: | ---: | ---: |
| Accuracy | 52.8% | 85.9% | 93.2% | 94.5% |
| Support correct/502 | 500 | 490 | 456 | 468 |
| Refute correct/498 | 28 | 369 | 476 | 477 |

0.8B有970/1000个support预测，refute召回仅28/498；映射及保存logits已核验，保留为能力负结果。常量support为50.2%描述性对照。源发布TEST与其train/validation无精确重叠，但原始上游split与预训练不重叠尚未证实。NEI未覆盖。

[Exact metrics and limitations](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-FEVER-INCREMENT-2026-11-04.json).
