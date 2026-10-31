# Current Jev experiment conclusions

Updated: 2026-10-31  
Authority: this file is the current remote collaboration entry. Detailed run procedures, receipts, container logs and intermediate reviews remain local under `experiments/` and CephFS. The remote wiki keeps only conclusions and the information needed for coordination.

## Current position

D1 reference reporting is closed for the registered test matrix: 36 of 38 model-by-dataset combinations have results; Open-Jev-2B×JEVal and Open-Jev-9B×JEVal remain `blocked/null`. Test metrics are preserved by task formula, temperature, hard/soft target and effective denominator. Eight engineering training containers are now running on host 175: six 0.8B runs and two full 2B runs. The 9B probe has completed and handed its chip to 2B seed 3. Six use Qwen3.5-0.8B: K1 on chips 1/4, row-based K2 on 6/7, and shared-prompt K2 on 0/2, each with seeds 2/3 and 3,116 planned steps. At the 12:00 UTC structured-record snapshot, K1 had reached 968/997 steps; row-based K2 35/25; shared-prompt K2 100/61. All six checks found contiguous steps and finite measured losses/gradient norms. These are progress observations, not task-quality evidence or synchronized throughput comparisons. Chips 3/5 were subsequently reclaimed with exact retained-container and terminal evidence. At the latest observation, K1 0.8B seeds 2/3 reached 1,480/1,523 steps and K1 2B seeds 2/3 reached 281/9 steps. The 9B 100-step probe exited successfully and released chip 5, which the queued 2B seed 3 then claimed. These are user-authorized engineering runs; formal scientific acceptance and candidate test evaluation remain pending. The earlier 45-step engineering run completed; its corrected total-work throughput is 844.079 tokens/s/chip.

The engineering constraints are fixed: ready NPU work should consume per-chip queues while CPU scoring, independent checks, baseline locking, Astra review and report refresh proceed asynchronously. Finite training handoffs and post-training execution queues are deployed. The general FIFO/ordered-CPU scheduler is still incomplete, and sustained full utilization must not be inferred from active container counts.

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

## Engineering-base milestone (2026-10-31)

The dated subsections below preserve milestone measurements and their then-current state. The Current position section above governs live coordination; subsequent completed milestones supersede earlier pending/running statements.

The Qwen3.5-0.8B K1 reference-path engineering run v12 completed 45 steps on one chip, with a successful terminal marker and guarded resource release. Excluding five warmup steps leaves 40 steps totaling 134.825 s. The previously quoted 865.703 tokens/s/chip and 3.3306 questions/s/chip are arithmetic means of per-step rates, not total-work throughput. Rounded peak reserved memory was 6.7 GiB.

Correction: the original acceptance file was produced by an ad hoc script after the frozen verifier rejected its default ten-step window and failed to parse space-separated memory fields. This is not independent Astra acceptance. The corrected CPU verifier now reproduces the result without altering the frozen run. Total-work throughput is 844.079 tokens/s/chip and 2.96681 questions/s/chip; exact peak reserved memory is 6.66211 GiB. The historical arithmetic means above remain labeled separately. The enlarged measurement window is retrospective engineering analysis, not a new scientific result.

Engineering generation `engineering_k1_08b_20261031_v2` runs seeds 2/3 on chips 1/4, with 3,116 steps each, reference kernel, gradient checkpointing and checkpoints every 200 steps. Both retained containers are running and the trainer has emitted step progress. Container mounts expose train data only; candidate test data is unavailable and network is disabled. A detached watchdog refreshes every 60 seconds; each run has its own detached supervisor and guarded release after exit.

The first launch generation failed before claiming a chip because Docker's lowercase “no such object” response was misclassified. The next generation fixes this and has six passing launcher tests. Existing resource-adapter tests number six. CPU data/augmentation/dev checks remain passing. Actual Astra artifact review is still missing: direct reviewer agents returned acknowledgements without a verdict. Engineering execution proceeds under the user's explicit instruction; it is not labeled independent acceptance and does not promote results to a formal baseline.

Eight engineering containers are now running: 1/4 run 0.8B K1, 6/7 run row-based K2, 0/2 run shared-prompt K2, 3/5 run full 2B K1 seeds 2/3 after the 9B probe completed. Sustained AICore saturation is not established; eight active assignments do not prove optimal utilization. Reclaim requires actual retained-container exit and guarded ownership transition. The general FIFO controller is tested but its production adapters/ready manifest are still pending. No test metrics or training gains are claimed for these new runs.

### Evaluation preparation and next-generation fixes (2026-10-31)

The modern installed evaluator is now frozen as a 26-module Python closure with seven train/dev/calibration data-file hashes. Its entry point loaded in the pinned target image; a retained CPU container completed a three-partition × four-row mock scoring contract with exit 0, durable terminal evidence and readout receipts. This proves import/data/receipt plumbing only, not real-model scoring or scientific correctness. Planned scoring uses rightpad, float32, HF32 disabled and token budget 16,384. Completed adapter identity, exact launch plan, independent review and full selection reporting remain pending. No candidate test file was mounted.

A next-generation resource-adapter fix now refuses Docker daemon failures and disappearing inventory entries instead of treating them as absent devices; eight adapter tests pass. Running frozen generations retain their original code. Resource reconciliation confirmed that chips 3 and 5 have legacy containers in `created` state, so zero observed utilization is insufficient for release. The ownership ledger has not been rewritten from those samples.

### Checkpoint and model-ladder milestone (2026-10-31)

Both 0.8B seeds wrote step-200 checkpoints. A CPU check loaded each with `weights_only=True`, verified step 200, 372 finite LoRA tensors and 372 optimizer states plus scheduler state. This establishes readable checkpoint contents, not resume-trajectory equivalence. The first CPU check failed because the image auto-loaded the NPU backend without the driver; a separate retry with backend auto-loading disabled passed.

Chips 6/7 were reclaimed through an evidence-pinned legacy adapter after verifying successful durable terminal markers, exact retained exited containers, device bindings, unchanged ownership entries and absence of other nonterminal device holders. No historical claim receipt was fabricated. Nine resource-adapter tests and six launcher tests pass.

Qwen3.5-2B (seed 2, chip 6) and 4B (seed 3, chip 7) engineering probes are running, each bounded to **100 optimizer steps on the 3,116-step learning-rate schedule**. Watchdog progress still shows the schedule denominator 3,116; it is not the probe's stopping bound. Both have emitted training steps. Measured LoRA pair counts are 186 for 2B and 248 for 4B. Their purpose is memory/throughput/checkpoint characterization, not a task-quality gain claim. Running code snapshots remain frozen; follow-up jobs and production FIFO integration are still pending.

### First automatic engineering handoff (2026-10-31)

The 2B probe completed all 100 requested optimizer steps with exit 0 and guarded release. Across 95 post-warmup steps, total work divided by summed step time is **828.098 tokens/s/chip**, **3.10220 questions/s/chip**, on one chip; measured step time is 306.234 s. This excludes model loading and checkpoint I/O. The structured-record check found contiguous steps and finite losses/gradient norms; this is not a task-quality verdict.

A detached, finite engineering controller now waits for each predecessor's terminal, exact retained container and release evidence before handing the chip to the next frozen plan. **The chip-6 handoff was observed end to end:** 2B exited/released, then the controller launched 0.8B K2 seed 2. The chip-7 K2 seed-3 task waits for the ongoing 4B probe. CPU analysis is outside this handoff and does not gate it. K2 uses the option-restricted loss, the same 0.8B base/data and 3,116-step schedule; formal acceptance/test remain locked.

This is a deployed two-entry engineering handoff, not completion of the general ordered-CPU/FIFO scheduler. Two handoff tests, two structured-summary tests and six launcher tests pass. Unknown Docker observations are retried without declaring completion or restarting a run. Independent Astra artifact review still has no valid verdict.

### Second handoff and K2 efficiency investigation (2026-10-31)

The 4B probe completed 100 steps with exit 0 and no finite-value/step-sequence issues in structured records. Excluding five warmup steps gives 95 steps over 596.810 s: **446.090 tokens/s/chip** and **1.59180 questions/s/chip** on one chip (trainer step time; startup/checkpoint overhead excluded). Its guarded release triggered K2 seed 3 automatically. Both entries of the finite engineering handoff now have observed retained target containers; the controller wrote its completion record. This establishes handoff execution, not training completion or scientific acceptance.

The reference K2 path repeatedly forwards the prompt for each option and is substantially slower per question than K1. A separate shared-prompt validation was prepared from the modern installed trainer. Seven sampled step-unit hashes across both epochs match the reference data path for seed 2. Historical preregistration records shared-path loss/gradient/dropout checks, but they do not independently accept this new snapshot. Shared prompt dropout is per question; equivalence must not be claimed solely from throughput.

Chip 0 was reclaimed from the successfully exited legacy Kev-0.8B inference container using pinned terminal/ownership evidence. Shared K2 generation v1 exhausted memory before one complete optimizer step with micro-token budget 12,000 and 96 candidate rows; its container exited and chip was released. Generation v2 is running with the historically measured reference-kernel grouping of 3,000 micro-tokens and 48 candidate rows, bounded to 45 steps. No speedup or numerical-equivalence claim is yet made. Current live engineering slots are 0/1/4/6/7; chips 2/3/5 remain under historical ownership.

### Asynchronous evaluation preparation (2026-10-31)

A detached CPU watcher now waits on the four full K1/K2 engineering training outputs. After a successful terminal and a 3,116-step final manifest, it verifies the adapter files, base-weight hashes, frozen evaluator and non-test data, then writes a dev/calibration evaluation specification. It rejects bounded probes as completed training and refuses changed base weights. Two positive/negative contract tests pass. It does not yet launch inference: resource assignment and execution review remain pending, and full variants/Track T reporting is still required for selection. Candidate test data stays locked.

Shared K2 generation v2 has passed 27 optimizer steps without a finite-value issue. Its first mature engineering window (22 post-warmup steps, 161.551 s) yielded 1.36180 questions/s/chip. The reference path was about 0.25362 questions/s/chip in an eight-step window; these unequal windows are preliminary, not a formal speedup comparison. Shared-path token counts are **logical prompt-plus-option tokens**, counting repeated prompts per option, and must not be described as physically forwarded tokens. The summary tool now labels this distinction and whether a window reaches ten steps/60 s.

A fresh direct Astra conceptual-review request also returned only repository-guideline acknowledgement. No actual findings or exact-artifact verdict were produced; formal acceptance remains unproven.

### Shared K2 completed measurement and current-code validation (2026-10-31)

Shared K2 generation v2 completed 45 optimizer steps with exit 0, contiguous records and finite loss/gradient measurements. Its 40 post-warmup steps took 278.910 s: **1.43415 questions/s/chip** on one chip. Logical token rate is 11,500.500/s/chip (repeated prompt tokens per candidate counted; not physical forward work). A matched seed-2 window covering steps 6–16 contains 110 base questions in both implementations: reference 477.011 s versus shared 69.841 s, a **6.830× timing ratio**. Different grouping/dropout correlations and trainer versions prevent treating that ratio as evidence of trajectory equivalence or task-quality improvement.

After guarded release, a separate NPU job now runs the four existing reference-kernel shared-K2 contract tests: fp32 score/loss/gradient comparison, wrong-state discrimination, bf16 error bounds and dropout-mask semantics. The trainer, data builder, augmentation, kernel, shared-path and prompt files match the successful probe byte-for-byte. Test thresholds remain unchanged. Completion and findings are pending; independent Astra review is separate and still absent.

The first test-job preparation was correctly blocked from launch by an overly broad path guard that matched Python `test_*.py` filenames. A new generation distinguishes unit-test source files from test datasets while preserving data isolation. It has an observed running retained container; historical blocked artifacts remain local.

### Shared K2 numerical contract and full engineering candidate (2026-10-31)

All four current-code reference-kernel shared-K2 tests completed with exit 0. On 15 real questions, fp32 per-option score error was at most 3.8e-5 nats; on the 14 gradient-test questions, loss difference was 3.7e-7, worst per-LoRA gradient relative L2 1.7e-5 and minimum cosine 0.9999998. Wrong-state discrimination differed by 35.57 nats. bf16 loss RMS against fp32 was 0.0585 for shared versus 0.0586 for rows, within the existing tolerance. The dropout test confirmed one prompt mask per question, stable for a fixed seed/step and changing across steps. These bounded tests do not establish equal dropout-on training trajectories, task gains or independent Astra acceptance.

Fresh 3,116-step shared-K2 engineering candidates, seeds 2 and 3, now run on chips 0 and 2 with code matching those tests. It is a distinct training variant from the row-based K2 runs; probe weights were not reused. The full shared candidate pins the numerical-contract evidence. The second shared seed has started and emitted progress. Neither seed has completed; formal two-seed eligibility remains pending. Chip 2 was reclaimed only after evidence-pinned validation of the successful exited legacy container and guarded ownership transition.

Evaluation preparation now includes all 11 Track K dev/calibration readout groups: clean, applicable option variants, question-only and empty-input. A new target-image CPU mock contract produced all 11 groups with exit 0. Detached preparation watchers cover all six full training runs and stamp implementation identity; row/shared outputs must never be pooled as seeds of one candidate. Track T selection-half/report-half handling remains a separate open evaluation task, and only the selection half may inform choices.

### Current execution gaps and next decisions (2026-10-31 12:00 UTC)

A new engineering post-training launcher has six passing contract tests; the preparation service has two. It fixes Track K scoring to 11 dev/calibration groups, freezes dependencies and uses guarded claim/release with retained containers. It is **not deployed** and the preparation watchers do not yet call it automatically; actual NPU scoring remains unverified. Track T and full selection reporting are separate remaining work.

The selection consumer now distinguishes seed-independent training recipes and rejects mixed row/shared K2 seed pairs. Its 29 evidence tests pass; actual K1 and shared-K2 seed-2/3 manifests each produce matching within-variant identities. This source change has not yet replaced the deployed frozen evaluator.

Chips 3/5 remain historically allocated. Read-only reconciliation found successful exited inference containers and two never-started `created` duplicates blocking resource reclamation. Evidence archival, precise duplicate cleanup and guarded reclaim remain pending; no chip is considered available from utilization alone.

Row-based K2 currently processes approximately 0.20 questions/s/chip; a full run could require about 40 more hours. Shared K2 is approximately 1.3–1.5 questions/s/chip, but complete training-trajectory equivalence is unproven. A user preference is pending on retaining full row-based dual-seed runs versus pausing at recoverable checkpoints to increase experiment coverage. Until answered, all six runs continue.

### Eight active slots and deployed post-training execution (2026-10-31)

Chips 3/5 were safely reclaimed after archival and precise non-force removal of two never-started created containers; successful historical inference containers and all CephFS data remain intact. Guarded legacy-reclaim receipts bind the original ownership, successful terminal and retained container identities. Full 2B K1 seed 2 now executes on chip 3. A 100-step 9B K1 engineering probe executes on chip 5; both emitted training progress. A detached finite handoff waits for the 9B probe's actual exit/release, then launches fresh full 2B K1 seed 3. This advances the sub-10B ladder; no 2B/9B task-quality gain is yet available.

Post-training execution queues are deployed for the six 0.8B runs and both 2B full runs (the second 2B run is queued behind the 9B probe). The detached controller verifies training completion, prepares/binds the frozen dev specification, and invokes a retained inference supervisor that waits for the original chip to become explicitly free. Actual service PIDs and command identities were checked. Eight queue tests and six launcher tests pass. The old specification-only watchers were superseded after checking process identity. End-to-end training-to-inference execution remains unobserved until a full training run finishes.

A new 26-module evaluator generation includes the recipe-identity fix. Its target-image CPU mock completed with a durable exit-0 marker. This validates preparation plumbing, not model scoring. Readout heartbeats now include file byte counts. The first monitor launch for the new scale runs used a management-host path absent on host 175; the confirmed-exited services were replaced with a shared-storage script, without touching training containers.

A further direct gpt-6-astra subagent again returned only a guideline acknowledgement. It produced no artifact findings or valid verdict. Independent Astra acceptance remains missing and is not inferred from the engineering tests.

### Completed 9B probe, recovery fixes and baseline provenance (2026-10-31)

The 9B engineering probe completed all 100 steps, wrote exit 0 and released chip 5. Its 95 post-warmup steps took 677.314 s: **393.069 trainer-recorded tokens/s/chip**, **1.40260 questions/s/chip**. Step continuity and finite-value checks passed. The finite handoff then started full 2B seed 3; nine actual steps were observed. These remain engineering measurements, not quality gains.

Read-only engineering review reproduced two inference control bugs missed by earlier tests: driver exceptions could record exit 125 while the process exited 1, blocking guarded release; the queue only tracked attempt 1 after a manual retry. Both are fixed, with real subprocess failure/signal/cleanup tests and attempt-2 tracking tests. Launcher tests now total 10 and queue tests 11. A new eight-job frozen queue replaces the two earlier waiting queues after verifying that no inference execution had begun. Training containers were not changed. The new scorer entry saves the producer's own header for later CPU verification without computing report-half metrics.

Track T preparation initially rejected all seven files because its validator used raw-file SHA256 whereas `build_tasks.py` hashes each serialized JSON line without its final LF. All seven builder hashes and record counts matched. The validator and selection consumer now follow that exact builder definition; execution closures separately retain raw-byte hashes. Data and normative manifest were not changed. Five preparation tests, 30 selection-evidence tests and eight selection-math tests pass. A target-image limited mock produced 21 Track T readout files and a producer receipt, with exit 0; actual Track T execution and selection-only report assembly remain pending.

**Historical K0 is not yet admissible under the current provenance contract.** The 0.8B K0 base weight identity matched, but all **146,246/146,246** historical readout rows lack the current model stamp, so the provenance verifier refuses them. Diagnostic-only dev recomputation yielded 58.3861% on decision-v7 (1,264 questions) and 60.5183% on transfer-v4 (656); these are not accepted baseline numbers. No historical stamps were backfilled. A fresh current-scorer K0 run is required before formal comparison; candidate test remains locked.

Direct Astra review at a lower reasoning setting again returned only a guideline acknowledgement, not an artifact review. Formal independent acceptance remains absent.

### Combined scoring, fresh K0 queue and asynchronous CPU reporting (2026-10-31)

The current post-training queue covers all eight full training runs with combined Track K/Track T raw scoring: 15 exact data dependencies, 27 frozen Python modules, fixed float32/rightpad/HF32-off scorer, and no test partitions. Its target-image limited mock exited 0, produced 11 Track K and 21 Track T files, and listed all 32 in one producer manifest. A production-header receipt supports later verified CPU reconstruction. This is plumbing evidence, not real-model scores.

Fresh model-only K0 rescores for 0.8B and 2B are bound to the same combined evaluator and data. A deployed successor queue waits for the corresponding K1 seed-2 inference's exact terminal, retained container and guarded release before starting K0 on chips 1/3. K0 does not impersonate completed training or reuse unstamped historical rows. Both jobs are currently waiting; no new baseline number exists. Seven successor tests and 16 inference-launcher tests pass.

A separate ten-job CPU queue now waits for the eight candidate and two K0 inference outputs. It processes ready reports in declared order, one CPU worker at a time, verifies provenance/weights/data/populations, and publishes `selection_report.json`. CPU reporting never claims chips or gates successor NPU execution. Worker receipts, durable terminals and PID-command checks prevent duplicate processing after uncertainty. Six queue tests and six report-consumer tests pass; the deployed service was verified live.

A selection-only boundary defect was fixed: tau-fitting GROUP70 training rows can also belong to akhilaaa3 QUESTION70 report-half populations. Retaining them for threshold fitting previously allowed report-half metric aggregation. The CPU aggregator now keeps the registered fitting view but excludes every non-selection group before metric aggregation and computes only selection decision lines. Two numerical regression tests show identical fitted thresholds and identical selection metrics to the corresponding full-aggregation selection cells, with no report-half metric calls. Thirty evidence-consumer tests remain passing. A separate immutable CPU closure carries this fix; NPU scoring snapshots are unchanged.

Most recent step observations: K1 0.8B seeds 2/3 at 1,660/1,717; shared K2 at 412/384; K1 2B at 462/183. All were finite and contiguous at observation. Complete training, real combined inference, fresh K0 scoring, exact Astra acceptance and final same-test gains remain unproven.

## Coordination status and next milestone

- **Done:** D1 reference matrix and latest cumulative report; E39 legacy Kev CPU re-audit; bounded E40/E41 Open-Jev engineering diagnostics and guarded release; Q-host CPU contract; R3 three-step training preflight; asynchronous queue CPU regression tests.
- **Open:** Open-Jev×JEVal numeric/memory admission; production FIFO adapter, ready manifest and watchdog deployment; formal K1 seed 2/3 training; post-training test-lock evaluation; business-gap datasets; RL baseline.
- **Next order:** keep all six engineering runs executing while CPU analysis and independent review proceed → reconcile idle resource ownership and deploy FIFO adapters → verify checkpoints and terminal evidence → establish formal eligibility → score dev and select → write `FINAL.json` → read test once → refresh this cumulative conclusion page. Nonblocking engineering findings are applied to the next generation.

Remote collaboration should use this file. Historical experiment entries, raw reviews and milestone reports are local archival lookup only; they are intentionally absent from the remote wiki.
