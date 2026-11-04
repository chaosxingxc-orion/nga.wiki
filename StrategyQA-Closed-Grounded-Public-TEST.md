# StrategyQA closed and grounded fixed-base released TEST

Status: prospective draft. No NPU launch or independent acceptance is granted by this document.

Purpose: extend common Qwen3.5 Base 0.8B/2B/4B/9B coverage to two views of the same StrategyQA source family. Each view contains 687 released TEST rows from Praveenrajus/jev-bench, sourced by its manifest from ChilleD/StrategyQA. These are two panels, not two independent datasets. Original upstream split lineage and native leaderboard equivalence remain unverified.

Inputs retain the complete state string, item ID and instruction. Noul source labels 1/0 map to Yes index0 / No index1; no explicit source criteria are discarded. Preserve all rows, with no deduplication or truncation. The model receives no gold. Sources, model/runtime, rendered requests and labels are pinned in the static packages under reasoning_text_wave_20261104_v2.

Protocol: unchanged Transformers single-forward fp32 full-label runtime, HF32 off, batch1, max8192. Persist selected label logits and per-item receipts. Existing four-thread CPU consumer runs asynchronously after NPU release. New batching or numeric precision is not authorized by this registration.

Primary metric: hard argmax accuracy over all687 rows per model and panel. Report valid/full counts and failures. Independently reconstruct class counts and Yes/No recall; report each constant classifier as a descriptive TEST-population diagnostic, not a trained baseline. Undefined metrics are null. Do not pool both panels or infer a training gain. Report native/published metrics separately where their populations or formulas differ.

Hypothesis: supplying supporting facts may improve correctness, but a difference between aggregate accuracies alone does not identify a causal mechanism or establish paired consistency. The unconstrained finite-set optimum is memorized lookup. Therefore high accuracy alone cannot establish generalization. Yes/No class-conditioned accuracy provides a discrimination check against constant answers. The two views are not an invariance target, and no pair-level claim is pre-registered here. NGA defect mappings are project constructs: definition/evidence and interpretation distinctions relate to defects1/14/17. These panels do not establish unknown/abstain handling, rule-version consistency or system-level business benefit.

Population caveats: each panel has zero duplicate TEST requests, one TEST state/request also present in release train, and zero matches to validation. Keep the overlapping row and disclose it; no clean held-out training-gain or pretraining-disjoint claim is made. Source manifest declares MIT for ChilleD/StrategyQA; this reproduces the release declaration, not an independent legal audit.

Acceptance requires complete source mapping for1374 source rows and5496 model requests, frozen populations, no truncation or gold leakage, model-specific existing numerical admission for this unchanged runtime, independent exact-plan review and real resource-generation binding. Use retained detached NPU containers, Ceph log/heartbeat/terminal, exact relaunch and item resumability. Complete saved-result reconstruction and class diagnostics precede publication. PT2 DEV selection is unrelated to these fixed-base panels and must not block them.
