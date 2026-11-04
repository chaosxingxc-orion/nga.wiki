# Jev-bench PAWS and BoolQ fixed-base public TEST

Status: preregistered before inference in Wiki commit 38e125b. Independent source review and exact execution review passed for the first six cells; their retained containers were verified running on server175 on 2026-11-04 at 12:34 UTC. All eight fixed-base cells now have accepted results. BoolQ4B/9B subsequently passed their own exact resource-bound reviews and were verified running at12:50 UTC; all eight cells have now actually launched.

Purpose: extend the existing Qwen3.5 Base 0.8B/2B/4B/9B common-model matrix to semantic discrimination and evidence-grounded binary questions. These are the released `Praveenrajus/jev-bench` TEST panels, 1,000 questions per source per model. TEST names refer to this derived release; original upstream split provenance has not been independently verified. In particular, this does not claim evaluation on the original BoolQ hidden TEST. They are not the full original PAWS/BoolQ populations, and the Jevify inference endpoint is not reproduced.

Hypothesis and optimum: an unconstrained lookup table can obtain perfect released-set accuracy; high accuracy alone therefore does not establish definition understanding or unseen-business generalization. PAWS includes both meaning-equivalent and meaning-changing high-overlap sentence pairs, providing a discrimination diagnostic against always answering Yes. BoolQ includes both Yes and No evidence questions. Always-Yes/always-No reference scores and per-gold-class accuracy must accompany aggregate accuracy. These are population diagnostics, not fitted held-out models. This experiment has no paired invariance claim and no claim that arbitrary positive and negative examples form valid pairs.

Project defect mapping: semantic distinction corresponds to defects 6/9/12/16; grounding corresponds to defect 14; these mappings are NGA's constructs. The public BoolQ task does not include a general missing-evidence/unknown option; PAWS is not a complete instruction-definition discrimination benchmark. Those business gaps remain open.

Frozen protocol: preserve source `state`, question `instructions`, and source item ID exactly. Both sources have `noul` questions without additional criteria. Original label string `1` becomes boolean true and Yes option index 0; `0` becomes false and No index 1. Preserve the full 1,000-row order and all rows. Source and derived Parquet hashes, within-release overlaps and runtime request pins reside in the preparation artifact closure. No threshold tuning or model selection uses these TEST scores.

Readout: existing Transformers full-label single-forward protocol, float32, batch size 1, HF32 disabled, maximum length 8192, fixed checkpoint. Restricted label logits and item commitments are saved; incomplete output populations cannot publish a complete score. Explicit unknown/abstention and adaptive reasoning are not evaluated. Existing deterministic CPU consumer runs after NPU release with four worker threads and bounded chunks, maintaining the existing ordering and receipt checks.

Primary metric: first-argmax hard accuracy = number of correct binary predictions / 1,000. Binary labels have no ordinal-distance interpretation. Publish separate per-source and per-model scores, no cross-dataset aggregate. Additional descriptive per-gold-class accuracy uses that class's count as denominator, with null for an empty class. No publisher F1/AUROC or endpoint-equivalence claim is made without a separately verified publisher formula and protocol.

Within this release, exact-state/request matches against its train and validation are zero for both panels; this does not prove cross-campaign/source disjointness or lack of pretraining exposure. The source manifest identifies PAWS `google-research-datasets/paws`, config `labeled_final`, license other/research-and-commercial-use, and BoolQ `google/boolq`, config `default`, license CC-BY-SA-3.0. These source declarations remain distinct from a separately audited upstream dataset release.

Acceptance: exact source mapping of all 2,000 rows, no exclusion or truncation; full model and runtime pins; each concrete package independently reviewed; physical resource claim inside the existing lock; detached retained container with logs/heartbeat/terminal/relaunch; complete saved-result CPU reconstruction. Fixed-base public TEST has no dependency on PT2 DEV or trained-candidate qualification. Results do not establish training gains.

| Panel | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | --- | --- | --- | --- |
| PAWS released TEST | Accepted: 684/1000, 68.4% | Accepted: 744/1000, 74.4% | Accepted: 826/1000, 82.6% | Accepted: 825/1000, 82.5% |
| BoolQ released TEST | Accepted: 676/1000, 67.6% | Accepted: 796/1000, 79.6% | Accepted: 827/1000, 82.7% | Accepted: 862/1000, 86.2% |

Six starts were verified against actual retained Docker identities and plan-bound launch receipts. Status reflects that observation window, not continuous utilization. Each run uses one chip; throughput and reserved memory will come from script heartbeats. CPU scoring follows NPU release asynchronously.

Accepted PAWS0.8B/2B results: Yes recall368/432 (85.185185%) versus201/432 (46.527778%); No recall316/568 (55.633803%) versus543/568 (95.598592%). Thus the2B overall gain is accompanied by lower Yes recall. Always-No56.8% is a descriptive TEST-population comparator, not a learned held-out predictor. Both complete populations passed independent saved-logit/source/lifecycle reconstruction and4,075-file hash verification. No training gain or named Astra review is claimed.

PAWS4B/9B Yes recall78.47%/82.87%, No recall85.74%/82.22%; their overall scores differ by one correct answer, without a statistical-equivalence claim. BoolQ0.8B/2B Yes recall95.38%/80.25%, No recall20.70%/78.49%. BoolQ0.8B total67.6% is4.8 percentage points above descriptive always-Yes62.8%; the class breakdown exposes its bias. Four additional populations passed full reconstruction and8,142-file hash verification.

BoolQ4B/9B Yes recall470/628 (74.84%)/503/628 (80.10%), No recall357/372 (95.97%)/359/372 (96.51%). Both complete populations passed independent saved-result reconstruction and4,076-file hash verification.9B improves both classes versus4B in this fixed comparison, without a statistical-significance or training-treatment claim.
