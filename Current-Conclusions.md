# Current Jev experiment conclusions

Updated: 2026-10-31 12:43 UTC status snapshot; subsequent CPU contract findings included. This is the current remote collaboration authority. Process logs, receipts, historical milestone narratives and detailed reports are local/CephFS lookup only. This refresh consolidates superseded status statements without changing historical measurement definitions.

## Current position

D1 retains its fixed 38-cell scope: 36 cells have results and Open-Jev-2B×JEVal / Open-Jev-9B×JEVal remain blocked/null. Eight engineering training runs are active on host 175, covering three distinct 0.8B recipes and 2B K1, each with seeds 2/3. None has completed full training. No new candidate test score or training-quality gain is established.

Post-training inference, fresh model-only K0 rescoring and independent CPU reporting queues are deployed and their actual PID/command identities have been checked. All are currently waiting for their predecessors. Finite training handoffs have executed; the first complete training→real scoring→comparison chain remains unobserved. Candidate test stays locked. Valid independent Astra acceptance is still absent.

## Dimension 1 — how Jev-class gains are obtained

This is our literature grouping, not a claim that each paper established a causal mechanism. A work can belong to more than one group.

| Group | Examples | Change | What we can conclude |
| --- | --- | --- | --- |
| Frozen parameters, changed driving/readout | LLM-as-Jev, Mapika decider, AnyJev, Runoff, JevCascade, RSAJEV, parts of Releasing the Inner Jev | Candidate presentation, logit/probability normalization, temperature, rotation debiasing, menu restriction, multiple readouts or prototype memory | Readout and harness changes can produce gains; they are not model-training gains |
| Structural model changes | Block-causal readout, Prism-1, SanSi, LEV, NumericJev, NIOCIS, and proposed branch/recurrence variants | Branch isolation, position independence, recurrence depth, candidate trees or node conditioning | A structural gain needs a same-task, same-parameter direct-readout control; branch isolation on the Qwen3.5 hybrid backbone is still an engineering blocker |
| Task and training-data design | Kev, Tev1, Nimble, SecJev, Chinese Decision, DKnown-Jev, Open-Jev | Decision format, candidate sets, domain tasks, contrast pairs or scenario weighting, followed by SFT/LoRA | Data distribution can improve in-task performance; it does not establish general reasoning or business benefit |
| Learning-method design | Nimble one-fact contrast, PACT paired calibration, ordinal/proper-scoring terms, reasoning-to-readout distillation, RLCD, SHIFT-JEV KL plus temperature, scheduling RL | Supervision, loss, distillation or policy optimization | Compare each method with a same-data, same-backbone CE/LoRA baseline; isolated paper numbers do not establish the mechanism |

The most stable evidence is that frozen readout and post-processing can yield engineering gains, task data can improve in-domain accuracy, and evidence for changing the learning objective is less consistent. The survey also finds that untuned readout reaches roughly 76%–97% of tuned accuracy across the cited scale range. Our first training question is therefore whether task training improves and stabilizes readout on held-out task families.

## Dimension 2 — tasks, published metrics and reference results

The numbers below come from the frozen test matrix `experiments/REFERENCE-BASELINE-MATRIX-2026-10-31.json`, SHA256 `03459facf6f86a919e10d9a0acef413b89c5a5d4ffd232352260722b05d0266e`. Percentages are accuracy; other values retain their native scale.

### Kev native test sets

| Dataset (n) | Kev-0.8B | Kev-4B | Kev-9B |
| --- | ---: | ---: | ---: |
| decision-v7 clean (1200) | 83.750% | 86.500% | 87.250% |
| transfer-v4 clean (656) | 69.665% | 83.841% | 85.213% |
| hard-v1 clean (1088) | 66.636% | 80.331% | 83.456% |
| documents-v1 clean (936) | 85.150% | 90.278% | 89.957% |
| devtools-v1 full (1073) | 63.653% | 75.582% | 79.124% |
| devtools-v1 release (1071) | 63.679% | 75.630% | 79.178% |

Published/alignment metrics are question-weighted hard accuracy, summed one-hot multiclass Brier, top-confidence ECE10 and NLL. Native temperatures are 2.3510958126, 2.4060500722 and 2.1936499594 for 0.8B, 4B and 9B. Raw T=1 is a separate protocol; its probability metrics are not pooled with native-temperature values.

### Nimble native test sets

Nimble has 1,884 test items across seven original subsets and uses native T=1. It has no single Kev-equivalent task definition, so no cross-subset total is reported.

| Subset (n) | Accuracy | Native additional metrics |
| --- | ---: | --- |
| MASSIVE en-US (350) | 86.857% | Brier 0.215612; ECE10 0.069903; NLL 0.566445 |
| MASSIVE de-DE (350) | 84.000% | Brier 0.256619; ECE10 0.081899; NLL 0.664881 |
| PAWS (250) | 82.800% | Brier 0.279648; binary Brier 0.139824; ECE10 0.100160 |
| Civil Comments (300) | 70.000% | Brier 0.413404; binary Brier 0.206702; ECE10 0.135851 |
| Aegis2 (250) | 81.600% | Brier 0.289384; binary Brier 0.144692; ECE10 0.098642 |
| SummEval relevance (240) | 48.750% | Brier 0.676895; score MAE 0.695520; ECE10 0.090175 |
| SummEval consistency (144) | 75.000% | Brier 0.419423; score MAE 0.567382; ECE10 0.171725 |

One-hot multiclass Brier, Noul binary Brier, expected-score MAE, JSD and TV remain separate because their targets and denominators differ.

### Typed Decisions common test

The common test contains 400 states and 2,000 questions. It compares readouts across models and is not a reproduction of each model's own test suite.

| Model | Serving accuracy | Serving KL | Serving Brier | Serving ECE10 | Raw T=1 accuracy |
| --- | ---: | ---: | ---: | ---: | ---: |
| Kev-0.8B | 45.950% | 0.349523 | 0.195493 | 0.045770 | 45.950% |
| Kev-4B | 66.450% | 0.223109 | 0.124565 | 0.089534 | 66.450% |
| Kev-9B | 68.050% | 0.213790 | 0.116321 | 0.064928 | 68.050% |
| Nimble-9B (T=1) | 65.100% | 0.706028 | 0.254995 | 0.172864 | 65.100% |
| Open-Jev-2B | 58.250% | 0.410911 | 0.193817 | 0.081003 | 58.250% |
| Open-Jev-9B | 67.800% | 0.369436 | 0.147618 | 0.058202 | 67.800% |

### Open-Jev original release-v2 test

The test has 10,532 rows: 10,046 one-hot hard rows and 486 soft rows. Hard accuracy uses only one-hot rows; expected accuracy, NLL, Brier, expected Brier and ECE15 use all rows.

| Model | Serving hard accuracy | Serving expected accuracy | Serving NLL | Serving Brier | Raw T=1 hard accuracy |
| --- | ---: | ---: | ---: | ---: | ---: |
| Open-Jev-2B | 94.635% | 91.877% | 0.195622 | 0.076288 | 94.635% |
| Open-Jev-9B | 97.511% | 94.687% | 0.130801 | 0.039047 | 97.511% |

### Why published statistics are listed separately

- Native temperature and raw T=1 are different readout protocols. Accuracy can match while probability metrics change.
- Hard accuracy uses one-hot targets; expected/soft accuracy uses a target distribution.
- Kev Brier, Nimble Noul binary Brier and score MAE, Typed `KL(q||p)`, and Open-Jev expected Brier are different formulas.
- JEVal keeps valid, overlength, unsupported, classification and score denominators separate. Open-Jev×JEVal remains `blocked/null` and is not zero-filled.
- A model's own test, Typed common test, JEVal and original Open-Jev test are different tasks. Comparisons require the same data and protocol.

## Dimension 3 — business requirements and coverage

These are capability requirements, not production claims. Existing public tasks carry only part of them.

| Requirement | Existing carrier | Gap |
| --- | --- | --- |
| Candidate membership and type correctness | Kev, Nimble, Typed, Open-Jev | Type-correct semantic errors need paired tests |
| Calibration and risk ranking | Typed, Kev, Nimble, Open-Jev, JEVal, Sys1Cal | Broad coverage, but ECE/KL/Brier formulas differ |
| Invariance under equivalent wording | Typed paraphrase/common tasks, ordering and adversarial tests | No unified business-equivalence class or primary metric |
| Fallback, abstain and unknown | JEVal, PFR, arithmetic refusal, Sys1Cal | Partial coverage; unknown is not a common structural output |
| Selective escalation and self-knowledge | JEVal and selective-prediction studies | No cross-domain test of error-source identification |
| Probability axioms and repeated judgments | Probability axiom battery and Probability Contracts | Small scale; no n-way decomposition protocol |
| Rules written by business staff | No qualifying public task; moderation rule/precedent studies are closest | Author identity, editable versions and definition quality are absent |
| Auditability | No public benchmark gives a model-level verdict | Needs task graph, evidence state, receipt and harness definitions |
| Cost/latency per correct result | Scattered latency, caching and cascade reports | No common cost-per-correct protocol |
| Chinese business rules and numeric/date decisions | Existing Chinese tasks and Kev date supplement only partially apply | No business-rule Chinese set or matched numeric-route comparison |

The main missing artifacts are business-authored rules, equivalence classes, unknown/fallback, auditable intermediate state, joint cost/correctness evaluation, and Chinese business/numeric tasks. These must become frozen datasets and metrics before training claims are made.

## Dimension 4 — our experiment route

### NxM direct-readout baseline

D1 remains the current 38-cell reference scope; it is not expanded. Internal experiments will build a separate NxM product: N model sizes (first Qwen3.5-0.8B, then 2B, 4B and 9B) × M frozen tasks (Kev decision/transfer, Typed, JEVal and later gap datasets). Every cell uses the same harness, test lock, paired decision-level metrics and resource evidence; missing cells are `blocked`, never zero.

Start with Qwen3.5-0.8B K0 untuned readout, then K1 LoRA. Seeds 2 and 3 are registered before any result is read. K1 dev gates and test lock are in `R3 training preregistration (local archive)`. K2 option-restricted loss is the fixed challenger. K4/RL and real-business integration are not started early.

### Open learning/optimization methods and engineering base

Use same-backbone, same-data, same-test-lock CE/LoRA as the first baseline. Then add one factor at a time: one-fact contrast data, option-restricted loss, ordinal/proper-scoring terms, temperature/prior calibration, distillation and menu optimization. Record per-chip throughput, memory, recovery, paired test gain and calibration change. The frozen code snapshot, guarded claim/release adapter, retained detached containers, checkpoint support and 45-step efficiency measurement are in place. Sustained engineering training is running; checkpoint recovery, completed-run validation and independent acceptance remain to be established for this generation.

### Business-gap datasets

Turn the gaps into frozen tasks: business-authored rules, equivalent rewrites, unknown/fallback, evidence state and audit receipts, Chinese business rules, numeric/date intervals, and cost/escalation decisions. Each set needs train/dev/test, rule-family holdout, paired equivalence, typed candidates and explicit denominators. First report direct-readout test performance, then decide whether training is warranted. Real business samples and production integration remain out of scope.

### Reinforcement learning and usable baselines

RL is conditional. First establish SFT/LoRA, proper scoring, calibration and gap-dataset baselines. Start RL only when the reward depends on an auditable intermediate object or a scheduling decision:

1. readout-side RL against CE/proper-scoring to test whether a single-pass readout gains anything;
2. scheduling RL against a model-free deterministic controller, reporting cost, coverage and correctness together;
3. decomposition RL only after intermediate-state tasks pass, with a KL anchor, a gold holdout and reward-gaming checks.

Every RL result uses the same test split, decision-level paired protocol and cost definition as its baseline. A higher reward is not a business benefit claim.

## Current engineering results and limitations

| Training recipe | Chips, seeds 2 / 3 | Completed / 3,116 steps, seeds 2 / 3 | Questions/s/chip, seeds 2 / 3 |
| --- | --- | --- | --- |
| Qwen3.5-0.8B K1 LoRA | 1 / 4 | 1,800 / 1,856 | 3.361 / 3.464 |
| Qwen3.5-0.8B K2 shared prompt | 0 / 2 | 477 / 445 | 1.502 / 1.496 |
| Qwen3.5-0.8B K2 rows | 6 / 7 | 100 / 76 | 0.241 / 0.200 |
| Qwen3.5-2B K1 LoRA | 3 / 5 | 597 / 313 | 3.229 / 3.141 |

Throughput is total recorded work divided by summed step time after excluding the first five steps, one chip per run; startup and checkpoint overhead are excluded. Structured checks found contiguous steps and finite loss/gradient measurements. Those checks do not establish task quality. Shared-K2 logical tokens count repeated prompt-plus-option work and are not physical forwarded tokens.

All eight chips have active work, but sustained compute saturation is not achieved. One 12:43 watchdog sampling window reports AICore means of approximately 31%/37% for shared K2, 63%/61% for 0.8B K1, 63%/64% for 2B K1, and 46%/50% for row K2. Windows are at most 60 minutes and shorter for newer jobs. These are monitoring samples, not profiler-integrated utilization. CPU waits, data preparation, synchronization and small-operator overhead still require investigation.

### Cumulative completed engineering evidence

- The earlier 0.8B K1 45-step probe measured 844.079 tokens/s/chip and 2.96681 questions/s/chip after five warmup steps, with 6.66211 GiB reserved memory. This uses total-work/total-time, correcting the earlier arithmetic average of rates.
- 2B, 4B and 9B 100-step probes completed with exit 0. Their 95-step post-warmup measurements are respectively 306.234 / 596.810 / 677.314 seconds, 828.098 / 446.090 / 393.069 tokens/s/chip and 3.10220 / 1.59180 / 1.40260 questions/s/chip. These are configuration-specific engineering measurements.
- The 9B probe released chip 5 and the finite successor automatically started full 2B seed 3. Legacy chips 3/5 were reclaimed using archived ownership/terminal/container evidence; successful historical runs remain retained.
- K1 step-200 checkpoints contain 372 finite LoRA tensors and corresponding optimizer states plus scheduler state. Serialization is verified; resumed-trajectory equivalence is not. An initial environment-import failure remains visible beside the successful retry.
- Shared K2 completed a 45-step probe; its 40 post-warmup steps took 278.910 seconds, 1.43415 questions/s/chip. Matched seed-2 steps 6–16 cover 110 questions in each implementation: rows 477.011 seconds versus shared 69.841 seconds, a 6.830× local timing ratio. Grouping, dropout correlations and trainer versions differ; this is not trajectory equivalence or task gain.
- Four shared-K2 numerical contract tests completed: fp32 score error at most 3.8e-5 nats; loss difference 3.7e-7; worst gradient relative L2 1.7e-5 and minimum cosine 0.9999998; wrong-state discrimination 35.57 nats; bf16 loss RMS 0.0585 shared versus 0.0586 rows. Dropout-mask behavior met the bounded contract. Row/shared K2 remain distinct recipes and cannot pool seeds.

### Evaluation and asynchronous execution

The eight-job post-training queue freezes 15 data dependencies and 27 Python modules for Track K/T raw scoring, with float32/rightpad/HF32-off, no test partitions and no report-half metrics. A limited target-image mock produced all 11 Track K and 21 Track T files in one producer manifest and exited 0. It is not real-model scoring.

Fresh 0.8B/2B K0 model-only rescoring follows the exact successful terminal/container/release of the corresponding K1 seed-2 inference. Historical K0 is inadmissible under the present provenance contract: all 146,246/146,246 readout rows lack the current model stamp. No stamps were backfilled. Diagnostic-only historical dev accuracy is 58.3861% on decision (n=1,264) and 60.5183% on transfer (n=656); these are not accepted baseline results.

The current v5 CPU analysis queue contains thirteen report jobs and five dependent comparison jobs in one serial CPU lane. It skips unready jobs, processes ready work independently of NPU successors, and verifies model/data/population identities. The controller runs in a persistent CephFS Python environment with NumPy; its actual PID/command and its waiting states were checked. Twelve queue tests pass, including dependency terminal/hash checks and shared-lane serialization. A real-data contract check completed with exit 0 using synthetic scores: 11 Track K groups, 1,920 dev questions and 46,342 Track T records per role. Real metric code executed without Kev-test reads or report-half metric output. Model provenance was mocked, so this validates interfaces only.

A bounded review reproduced a CPU retry defect: an old failed inference terminal can be treated as final while a newer supervisor attempt is active, causing premature CPU queue completion. The correction is now deployed in CPU controller generation v2 after 10 targeted tests passed. It validates prior/current attempt terminals and release identities, waits for newer attempts, and continues observing failed inference for subsequent retries. The previous controller was superseded only after verifying no report worker had started; the new PID/command identity and ten waiting jobs were checked. All inference jobs in this wave still wait for training, so the affected retry path has not occurred in this wave. A frozen development-comparison consumer is implemented with five passing tests. It rebuilds saved reports from provenance-verified readouts, rejects mixed recipes/duplicate seeds/foreign base checkpoints/changed metrics/report-half leakage, and reuses the registered paired-bootstrap and K-floor mathematics. K0 remains a single checkpoint, never a fabricated two-seed arm. Missing R0 gating or formal eligibility stays explicit; no FINAL or winner is emitted. Its frozen imports and NumPy computation were verified. Automatic comparison scheduling is deployed: separate 0.8B K1, 2B K1, shared-K2 and row-K2 comparisons wait for their own two candidate reports and same-base K0; K2 comparisons also wait for the actual K1 seed pair. They require successful CPU report terminals and unchanged output hashes. Prompt format/version, input mode, dtype and metric-reading definitions must also match. Real-model inputs remain pending.

Track T builder hashes intentionally exclude each JSON line's LF; all seven task files match the builder hashes/counts. Validators now follow that definition, while execution closures retain raw-byte hashes. Threshold fitting retains its registered training view, while selection aggregation excludes report-half groups; numerical regression checks preserve fitted thresholds and selection metrics. Original data and normative manifests were not rewritten.

### Acceptance, decision and next milestones

Direct Astra attempts have returned acknowledgements rather than artifact reviews; none counts as PASS. Formal launch requires exact-plan independent acceptance in advance. Current engineering runs cannot be silently promoted retroactively; formal eligibility and any required rerun remain to be resolved under the registered protocol. No other agent or mock test substitutes for Astra acceptance.

The pending user preference is whether to retain both slow row-K2 full runs or pause at verified recoverable checkpoints and reassign their chips to ready baseline/scale work. At current rates, row K2 has roughly 35–42 hours of step work remaining, excluding overhead and variability. The recommendation is checkpointed pause to improve experiment throughput. Until a reply, both continue; other authorized work proceeds independently.

Next milestones: observe the first training→real inference handoff; obtain fresh K0 and valid development comparisons; resolve independent acceptance and recovery equivalence; lock the eligible candidate and then evaluate the same test sets. Fresh 4B full dual-seed training is now queued after the exact prior inference releases on chips 4/5. Its own combined post-training inference, fresh 4B K0 after seed-2 inference, CPU reports and comparison are also queued. These services have verified process identities; no 4B full training has started yet. 9B full training, business-gap datasets and RL remain later work.

The public-task gain criterion remains ≥+1.0 percentage point over same-base K0 on at least one primary test suite, no more than −1.0 point on the other, paired 90% bootstrap intervals on both, and all seed/provenance/independent-scoring/test-ticket acceptance conditions. It is not a business KPI. Negative results remain reportable.

Remote readers should use this cumulative page. Detailed status and superseded narratives remain local; process records follow the three-day archival policy. The archive script exists, but continuous timer coverage was not verified in this status check.

### Closure hygiene and queued 4B milestone

A 4B K0 preparation check exposed generated Python bytecode inside frozen evaluator code directories. Strict closure inventory correctly refused the extra files. Thirty generated `.pyc` files were archived with hashes; every pinned source hash remained unchanged. CPU report imports now disable bytecode writes. Frozen-import validation produces no bytecode, six report tests pass, and the existing 0.8B/2B K0 execution specifications reverify successfully. CPU controller v4 carries this fix and the 4B dependencies; prior waiting controllers were superseded only after proving no worker had started.

The 4B engineering queue pins the successful prior 100-step probe and fresh seeds 2/3, each targeting 3,116 steps. Training follows the successful-release evidence chain through retained containers and guarded allocation; CPU analysis is not a dependency. Eight successor tests pass, including canonical training-plan identity and refusal of formal plans through the engineering successor path. A detached 4B watchdog is deployed ahead of launch. Independent Astra acceptance and same-test quality gains remain absent.

### Current-configuration restart check queued

The running 0.8B K1 seed-2 step-2,200 checkpoint has been copied and content-hashed before normal checkpoint rotation. A new bounded restart contract retains the exact current trainer and recipe (gradient checkpointing, micro_tokens=12,000, full 3,116-step schedule). Three uninterrupted 20-step replicas establish pairwise loss/adapter floors; a 10+10-step split run must remain within 1.5× the measured floors plus fixed numerical slack. Zeroed optimizer moments and skipped optimizer updates must each be rejected by at least one bound. Deterministic counters and scheduler state are also checked. The limits and controls were frozen before execution.

The detached successor waits for fresh 0.8B K0's exact retained-container exit and guarded release on chip 1; its process identity was verified and a watchdog is running. No NPU contract result exists yet. Two CPU contract tests validate the decision rule and preservation of the full schedule; they do not establish resume equivalence. Successful execution would establish only the tested 20-step restart from this trained state, not arbitrary-horizon equivalence. A further direct Astra follow-up again returned guidelines without artifact review, so independent acceptance remains missing.

### Performance verification queued after 2B K0

A current-code fast-reference engineering probe is queued on chip 3 after the fresh 2B K0 inference's exact exit/release. It first runs the existing real-model loss/LoRA-gradient contract against reference, rebatching noise and fp32 gold with unchanged thresholds. Only a successful contract permits the paired fresh seed-2 ref/fast_ref 45-step throughput probes (same micro_tokens=3,000, full 3,116-step schedule, no gradient checkpointing). Reports exclude five warmup steps and require at least 40 steps/60 measured seconds; finite measurements and per-chip work/time/memory are retained. This probe recipe is distinct from current full K1 and cannot establish its whole-trajectory equivalence.

The successor service identity is verified and a detached watchdog is deployed. No numerical or throughput result exists yet. Two real-subprocess control tests pass: failed contracts stop the sequence, successful stages are retained, and ambiguous launch intent cannot duplicate execution. Current training snapshots remain unchanged.

### Decision-line scope and remaining R0 prerequisite

K-align is registered for K1 at 0.8B only. The comparison consumer now marks it not applicable for larger sizes, while retaining their actual development metrics and paired K0 deltas. Six comparison tests pass; CPU controller v5 carries the fix and was verified live before any report worker started. A central detached inference watchdog now covers candidate and K0 inference roots.

The existing `r0_rescore_fp32` directory contains plans/rate analysis only: no instruct readouts, report or successful R0RESCORE_COMPLETE marker. Fresh same-base K0 does not discharge this distinct R0 gating prerequisite. Arm adoption diagnostics remain blocked without verified R0 gating. A target-image CPU subprocess confirmed that the restart contract's no-update control is compatible with the actual OneCycleLR optimizer wrapping; this is an instrumentation check, not NPU recovery evidence.
