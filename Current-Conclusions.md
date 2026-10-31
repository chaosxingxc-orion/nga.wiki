# Current Jev experiment conclusions

Updated: 2026-10-31 22:59 UTC CPU evidence milestone; subsequent CPU milestones are dated below. This is the current remote collaboration authority; process evidence remains local/CephFS. Historical measurement definitions are unchanged.

## Current position

Commit `5d93622` further requires a real bounded reconstruction report with numerical pass fields and immutable input/plan hashes; preparation hand-offs cannot count as reconstruction evidence. The current state remains WAITING.

An adversarial review hardened the readiness audit in commit `3556bbc`: only a real `K0_PRECHECKS.json`, an exit-0 source `TRAIN_EXIT.json`, a successful CPU reconstruction, and a complete exact-plan Astra identity can establish readiness. Two negative tests cover false PASS cases; the current audit remains WAITING.

A 23:42 UTC CPU-only queue audit confirmed all three control post-train jobs (QO seed2, PT seeds2/3) have matching training-plan hashes and one-to-one report output mappings, with test reads disabled. They remain correctly waiting for training exits and need no manual queue repair.

The 23:40 UTC CPU regression covered readiness, K0 bundle, restart receipts, reconstruction, training evidence and formal launcher (40 tests, all passing). The bounded NPU digest still showed six training and two inference jobs with no failures/stalls; formal readiness remains WAITING.

Commit `7047dcd` adds negative tests for forged K0 PASS and bare exit-0 restart hand-offs; both remain blocked by the readiness audit. The full control/formal regression count is now 19, with no formal launch.

Commit `d723e33` hardens restart readiness to require the complete retained receipt chain and result files, so a bare exit-0 marker cannot establish a usable restart. The current restart source remains pending.

Commit `4451563` hardens the K0 readiness check to invoke the frozen bundle validator and verify all six checks and dependency hashes; a top-level PASS field alone cannot establish readiness. The current K0 worker remains waiting.

A CPU-only plan-input audit at 23:30 UTC confirmed the QO/PT v3 evidence packs match the registered formal control roles and are accepted by the formal validator. K0 and real restart evidence are still absent, so formal preparation remains fail-closed and no formal plan was launched.

At 23:29 UTC the bounded digest showed six training and two inference jobs with no failed/stalled flags. Engineering QO seed2 reached 127/3116 steps (612.24 trainer tokens/s/chip) and PT seed2 64/3116 (894.41 tokens/s/chip); PT seed3 remains queued. Formal readiness remains WAITING for K0, real restart, reconstruction and Astra evidence.

At the next directed event check, engineering QO seed2 reached 94/3116 steps and PT seed2 reached 35/3116, with no engineering issues; PT seed3 remains queued. Mature throughput is 614.49 and 897.58 trainer tokens/s/chip respectively. These are progress measurements only, not formal eligibility or task/test results.

A directed event check at 23:25 UTC confirmed the engineering K1-QO seed2 training container is running on chip0 with the frozen image and command (56/3116 steps, 603.45 trainer tokens/s/chip mature window). Its post-train queue correctly waits for exit. This is an engineering generation only; it is not formal eligibility, a scientific gain, or a test result.

The read-only formal-control readiness audit is now committed as `6fa6c4c`. It validates both QO/PT v3 packs as PASS and reports the remaining prerequisites separately: fresh K0 report, real restart source exit, CPU reconstruction, and independent exact-plan Astra review. It creates no approval and does not read test data.

A reproducible control-evidence pack builder is now committed as `be3f510`. It rebuilds QO/PT packs from retained CPU artifacts and invokes the formal validator before writing. QO v3 (`fde36197217c41b2f5720f1fd3d0d3b9a62ded0a1f16ff428752d790af68c209`) and PT v3 (`08a3a24808344a9e45efcbf36efb52a0b6fecd956e40ec3ae52d4affb287e712`) both pass. Fresh K0 prechecks and control source releases remain pending; no formal control training or test read has started.


CPU evidence milestone (23:04 UTC): independently bound QO and PT v2 training-evidence packs now pass the formal validator. QO binds Base/drop-input and the real input-removal contract; PT binds Instruct/full-input and the fixed-image CPU LoRA construction. SHA256 pins are recorded in the local status report. Fresh K0 prechecks remain `waiting_reports`, so no formal control plan has been launched and no test result or gain is claimed.


D1 retains its fixed 38-cell scope: 36 cells have results and Open-Jev-2B×JEVal / Open-Jev-9B×JEVal remain blocked/null. Both 0.8B K1 engineering seeds completed all 3,116 steps, development/calibration inference and source-rebuilt CPU reports. Their development seed means are 82.911% on decision-v7 (n=1,264) and 64.101% on transfer-v4 (n=656). Fresh same-base K0 comparison remains pending; these are not candidate test gains.

At 22:15 UTC host 175 had three training and five inference containers. The bounded digest reported no failed or stalled jobs. Row-K2 seeds were at 944/887 of 3,116 steps and 4B K1 seed 2 at 1,600 steps. 2B K1 and shared-K2 seeds completed training and continue inference. Device residency does not establish continuous saturation. Queued successors, controls, K0/R0 scoring and CPU analysis remain independent of model inspection, which shares a minimum 600-second interval across agents.

CPU control-evidence milestone (22:59 UTC): the real train-only QO contract passed on host175. It checked 20 decision-v7 training records over epochs 0 and 1, with 26 and 24 generated examples, and verified that dropping the input state preserves the question, options, task, gold label and response. The fixed-image CPU PT LoRA construction also passed for the Qwen3.5-0.8B instruct base: 186 pairs, 372 trainable tensors, 10,822,656 float32 parameters, frozen non-LoRA weights and read-only base inventory. These are preparation evidence only; no test data was read and no scientific acceptance is implied. Formal QO/PT training has not started because fresh K0, restart/reconstruction and exact-plan independent Astra review artifacts are still required.

The 0.8B final campaign contains seven required identities: candidate seeds 2/3, Base K0, instruct K0, QO seed 2 and PT seeds 2/3. Control training/evaluation, separate PT R0-configuration scoring and instruct K0 are queued. PT CPU consumer generation 2 fixes the actual frozen R0 API incompatibility. Final control identity, input mode, publication/recovery and vector bindings now have engineering tests; these do not prove whole-campaign source validity or formal eligibility. Engineering runs cannot be silently relabelled formal. Candidate test remains locked pending actual eligibility, selection, recovery evidence and independent review. No valid Astra acceptance or same-test training gain has been established.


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

All four 0.8B/2B K1 training terminals are exit 0 with exactly 3,116 steps. Their four subsequent real-model inference containers were verified running. The 2B seed-3 terminal is dated 15:13:05 UTC; its retained training container exited before guarded chip-5 release, and inference started at 15:13:52 UTC. At that historical 15:13 handoff no completed inference/report was observed; both 0.8B K1 inference/CPU reports have since completed. Shared-K2 seed 2/3 finished at 17:38:52/17:41:26 UTC; corresponding inference started at 17:39:29/17:42:08 on chips 0/2. Terminal markers, retained exited containers, guarded releases, seed/adapter identity and live successor containers were verified. The roughly 37/43-second handoffs establish automatic succession, not sustained compute saturation or model gain. K2 row step counts below use the 19:39 snapshot; throughput retains its 17:47 window, and other measurements retain their stated windows.

| Training recipe | Chips, seeds 2 / 3 | Completed / 3,116 steps, seeds 2 / 3 | Questions/s/chip, seeds 2 / 3 |
| --- | --- | --- | --- |
| Qwen3.5-0.8B K1 LoRA | 1 / 4 | 3,116 / 3,116 (completed) | 3.381 / 3.460 (13:23 historical window) |
| Qwen3.5-2B K1 LoRA | 3 / 5 | 3,116 / 3,116 (completed) | 3.173 / 3.118 |
| Qwen3.5-0.8B K2 shared prompt | 0 / 2 | 3,116 / 3,116 (completed) | 1.489 / 1.493 |
| Qwen3.5-0.8B K2 rows | 6 / 7 | 715 / 656 | 0.244 / 0.229 |

Rates are total recorded work divided by summed step time after excluding five warmup steps, one chip per run; startup/checkpoint overhead is excluded. Structured checks found contiguous steps and finite loss/gradient measurements. Shared-K2 logical tokens repeat prompt work per option and cannot be compared as physical forwarded tokens. Shared/row K2 are distinct recipes, not interchangeable seeds.

Eight resident NPU processes meet occupancy coverage, but sustained compute saturation remains unmet. The 15:18 watchdog reports AICore window means of 34.7%–51.5% on training chips and 86.9%–93.0% on inference chips. At 17:47 Docker confirmed two training and six inference containers running; the digest has no failure/stall flag. The new chip-2 inference has insufficient samples for a mature utilization window, so the historical utilization ranges are not restated as current measurements. Model inspections share approximately ten-minute intervals across the main session and subagents; explicit completion/failure signals permit targeted checks. Script scheduling continues automatically without model wake-ups per tick.

### Cumulative completed engineering evidence


- The earlier 0.8B K1 45-step probe measured 844.079 tokens/s/chip and 2.96681 questions/s/chip after five warmup steps, with 6.66211 GiB reserved memory. This uses total-work/total-time, correcting the earlier arithmetic average of rates.
- 2B, 4B and 9B 100-step probes completed with exit 0. Their 95-step post-warmup measurements are respectively 306.234 / 596.810 / 677.314 seconds, 828.098 / 446.090 / 393.069 tokens/s/chip and 3.10220 / 1.59180 / 1.40260 questions/s/chip. These are configuration-specific engineering measurements.
- The 9B probe released chip 5 and the finite successor automatically started full 2B seed 3. Legacy chips 3/5 were reclaimed using archived ownership/terminal/container evidence; successful historical runs remain retained.
- K1 step-200 checkpoints contain 372 finite LoRA tensors and corresponding optimizer states plus scheduler state. Serialization is verified; resumed-trajectory equivalence is not. An initial environment-import failure remains visible beside the successful retry.
- Shared K2 completed a 45-step probe; its 40 post-warmup steps took 278.910 seconds, 1.43415 questions/s/chip. Matched seed-2 steps 6–16 cover 110 questions in each implementation: rows 477.011 seconds versus shared 69.841 seconds, a 6.830× local timing ratio. Grouping, dropout correlations and trainer versions differ; this is not trajectory equivalence or task gain.
- Four shared-K2 numerical contract tests completed: fp32 score error at most 3.8e-5 nats; loss difference 3.7e-7; worst gradient relative L2 1.7e-5 and minimum cosine 0.9999998; wrong-state discrimination 35.57 nats; bf16 loss RMS 0.0585 shared versus 0.0586 rows. Dropout-mask behavior met the bounded contract. Row/shared K2 remain distinct recipes and cannot pool seeds.

### Asynchronous execution: deployed versus demonstrated

The first-wave queue has two completed 0.8B K1 reports, four running candidate scoring jobs (two 2B K1 and two shared-K2), and two row-K2 jobs waiting for training. Fresh 0.8B K0 is running; 2B K0 awaits seed-2 inference exit and release. 4B seed-2 full training has automatically started on chip 4 after 0.8B seed-3 inference; seed 3 and subsequent inference/K0/comparison remain queued. 9B has completed its 100-step probe; its full dual-seed training→inference→K0 chain is queued behind 4B dependencies, not started.

The current v10 CPU queue has seventeen reports, eight comparisons and one fresh-K0 precheck task in one serial lane, skipping unready work. Its live process identity and all NPU successor identities were checked. NPU successors do not wait for unrelated CPU analysis. Probe-to-training and full-training-to-inference handoffs have executed; completed real-inference→CPU-comparison remains unobserved.

Interface checks cover 11 Track K groups, 1,920 dev questions and 46,342 Track T records per role with synthetic scores. They passed without candidate-test reads or report-half metric output, but mocked provenance does not establish model results. Fixes for retry-terminal handling, selection-half aggregation, frozen-code bytecode contamination and size-specific K-align applicability passed targeted checks. Historical measurements retain their original definitions: builder hashes exclude JSON-line LF; closure hashes cover raw bytes. No baseline provenance was backfilled.

### Evidence still required before formal conclusions

| Prerequisite | Current evidence | Consequence |
| --- | --- | --- |
| Fresh same-base K0 | Queued, no current real-model report | Historical 146,246/146,246 rows lack current stamps; diagnostic dev 58.3861% (n=1,264) / 60.5183% (n=656) remains inadmissible as current baseline |
| Distinct R0 gating | Guarded full-population scoring is queued after restart v3 on chip 1; the separate CPU report is in the current queue v10 | No real R0 score/report yet; CPU v10 now resolves pinned frozen sources; real R0 execution remains pending |
| Independent exact-plan acceptance | Prior Astra attempts returned acknowledgements, not artifact reviews | No valid PASS; current engineering runs cannot be retroactively promoted to formal runs |
| Current-config restart | Trained-state step-2,200 source frozen; generation-3 bounded 20-step continuous versus 10+10 restart with controls queued after 0.8B K0 | CPU contract checks passed; NPU trajectory evidence absent |
| Current fast_ref optimization | Numerical loss/gradient contract then paired 45-step probes queued after 2B K0 | No current numerical or throughput result; probe config differs from full K1 |
| Three-day automatic archive | Daily persistent user timer active/enabled, Linger=yes, first execution exit 0; six filesystem tests pass | Protected current documents, preregistration, code and dependencies; no expired eligible files yet; actual reboot recovery not exercised |

K-align applies to registered 0.8B K1 only. Larger sizes retain actual same-base development deltas without importing the 0.8B decision line. Development comparisons remain diagnostic until the applicable gates and formal eligibility are complete; no FINAL or winner exists.

### Pending user decision and next milestones

The one pending experiment-scope choice is whether to continue both row-K2 runs or pause only after verified recovery and ready successors. At the 15:20 snapshot each still needs roughly 30.9–34.3 hours of step time, excluding checkpoint and other overhead. Checkpointed pause is recommended for experiment throughput, at the cost of deferring the original row-K2 dual-seed evidence. Until a decision, both continue. Shared K2 cannot substitute for that missing evidence.

1. Keep current NPU work and ready successors active; execute the queued distinct R0 scoring when its predecessors complete and obtain an effective independent review in parallel.
2. Observe the first full-training→real-scoring→CPU-report handoff and obtain fresh same-base K0.
3. Complete both seeds, gating and formal eligibility; freeze an eligible candidate or report failure/missing evidence. Any required formal rerun uses a separately frozen, pre-reviewed plan.
4. Evaluate the frozen candidate and K0 on the same test sets, independently recompute paired outcomes, and publish gains or negative results.
5. Continue ready scale/efficiency jobs asynchronously; then build frozen business-gap tasks and direct-readout baselines before learning-method and RL claims.

The public-task gain criterion remains ≥+1.0 percentage point over same-base K0 on at least one primary test suite, no more than −1.0 point on the other, paired 90% bootstrap intervals on both, and all seed/provenance/independent-scoring/test-ticket acceptance conditions. It is not a business KPI. Negative results remain reportable. Candidate test stays locked until selection and eligibility are complete.

This page consolidates the current state and cumulative validated conclusions. Detailed Chinese explanation, process evidence and superseded progress snapshots remain local/CephFS; historical values keep their timestamps and protocols. Archiving a pre-registration does not revoke it.

### Consolidated CPU and execution milestones

Both 0.8B K1 seeds completed 3,116 steps with exit 0 (seed 3 at 13:43:49 UTC; seed 2 at 13:47:03). Read permissions on exported adapter files were repaired with identical before/after hashes; a CPU-only repair service covers the ten explicitly queued full-training runs. Frozen running trainers were unchanged.

Generation-2 restart verification rejects nonfinite/negative distances, overflowed tolerance and missing corruption controls without changing the registered thresholds or 20-step design. Full instruct R0 scoring is frozen and queued after restart v3 on chip 1. CPU imports and frozen code checks passed; no R0 scores or report are yet available.

CPU v10 preserves seventeen reports, eight comparisons and one fresh-K0 precheck task in one serial lane. Five early diagnostics do not wait for R0; two additional K2 comparisons require the hash-bound R0 report. It uses new frozen consumer closures, an external R0 execution pin and report validation before publication. The exact live process was verified after safely superseding an idle v7 controller. Sixty-five targeted tests passed; source commit `df999e8`. NPU scoring code and statistical protocols were unchanged.

The full-population CPU contract executed the real provenance and R0 verifiers over 307,962 synthetic readouts (102,654 per role). Missing rows, wrong model stamps with rehashed manifests, and wrong report configuration were refused. Scores and producer identity were synthetic: this is consumer/verification evidence, not genuine model provenance or performance.

Old formal-v2 prechecks reference historical unstamped K0 scores and cannot establish an eligible baseline. A new CPU helper reconstructs the source-verified K0 report before producing six K0-dependent prechecks; two refusal-path tests passed, source `f476b57`. Its pinned command is now scheduled in CPU v10 after the verified K0 report; it has not executed yet. Train-code augmentation/LoRA, restart and independent exact-plan approval remain separate requirements.

Local three-day archival is now automated using a daily persistent user timer with lingering enabled. It moves only eligible untracked process documents and selected dated monitoring snapshots, preserves current authority and preregistration, and never overwrites collisions or traverses CephFS run directories. The initial execution succeeded with no eligible expired files; six filesystem tests passed. Source `f351b6f`.

Direct Astra review attempts still returned guideline acknowledgements only; no artifact verdict or formal PASS is claimed. No genuine completed R0 report, candidate test score or measured training gain is added by these engineering milestones.

CPU v10 adds the fresh K0 precheck to the existing serial lane while preserving all 21 prior tasks. The controller PID and exact command were verified after replacing idle v8; sixteen queue tests passed, including real-child execution. Code `97c8a26`. New formal preparation and launch now require an externally pinned fresh K0 precheck bundle and revalidate its dependencies; four precheck tests and seven launcher tests passed (`33037a5`). Old engineering generations remain unchanged. No formal approval or candidate test read is implied.

The fresh-K0 CPU contract now also passes with real source-verification interfaces: 14 files and 148,542 rows, actual model-content hashing, provenance verification, report reconstruction, all six prechecks and bundle revalidation. A changed score was refused against the original manifest hash. No verifier was mocked. Scores, producer stamps and scorer descriptors were synthetic, so this remains consumer evidence rather than genuine model provenance or task performance. The CPU-v9 generator functions are unchanged from those exercised; only the separate bundle-validation helper was added afterward. Formal-launch missing-binding refusal tests pass (`e267adf`).

### Current training prerequisites — 2026-10-31 14:54 UTC

The current frozen augmentation implementation matches Kev's original functions on the registered 20 training records, seeds 2/3 and epochs 0/1: 80 comparisons, zero mismatches, four augmentation branches and nine pair-generation cases. Input code/data hashes were unchanged across the check.

A retained CPU-only container using the fixed training image successfully constructed Qwen3.5-0.8B Base with 186 LoRA pairs, 372 fp32 trainable tensors and 10,822,656 trainable parameters. All non-LoRA parameters, embeddings and lm_head were frozen; gradient checkpointing was enabled. Both the terminal marker and retained-container exit were 0; no NPU devices were mounted. The model was mounted read-only and its 13 file hashes were recorded after execution. Three prior environment-startup failures remain preserved. This establishes construction behavior, not NPU throughput, restart equivalence or model-quality gain.

Fresh K0 evidence, the current NPU restart contract and valid independent exact-plan acceptance remain required. Another direct Astra task returned acknowledgement only, so no new review verdict is claimed.

### 2B K1 first full-training handoff — 2026-10-31 14:59 UTC

2B K1 seed 2 completed all 3,116 steps at 14:55:52 UTC with terminal exit 0 and no finite-value/step-continuity issues. Chip 3 was released with guarded exit evidence and the retained real-model inference container is now running. Adapter read-permission repair preserved byte hashes. At that earlier observation the host had five training jobs and three inference jobs; this is historical, superseded by the current position above. At that observation CPU v10 was waiting for inference/report dependencies; two 0.8B reports are now complete. No new candidate score or training gain is claimed.

Current augmentation and CPU LoRA evidence is now available as a shared CephFS package with 35 verified dependency hashes for future formal-plan binding. Fresh K0, current restart evidence and independent exact-plan acceptance remain outstanding.

### Pre-registered next engineering scale — 9B (2026-10-31)

After the 100-step 9B probe completed with exit 0 and finite, continuous training records, two 9B K1 engineering runs are frozen for seeds 2/3, each 3,116 steps, using the same reference kernel, LoRA recipe and train-only data. Seed 2 follows completed 4B K0 scoring/release on chip 4; seed 3 follows completed 4B seed-3 inference/release on chip 5. Each is followed by development/calibration Track K/T inference; a fresh same-base 9B K0 follows seed-2 inference. No test read or formal acceptance is authorized by this engineering queue. CPU comparison will report both seeds against that K0 with the same development population and statistics.

This is a prospective scale/stability and same-base comparison. A slower/larger model is not presumed better; failures and negative deltas remain reportable. Existing 4B evidence dependencies are preserved. Frozen preparation verification passed; actual 9B full training has not started.

The 9B full-chain successor services are now activated and their actual process identities verified; full training still waits for the 4B predecessors. A ten-minute script watchdog covers the new chain. CPU v10 preserves all 22 existing tasks and adds both 9B candidate reports, the 9B K0 report and their comparison (26 tasks total). Idle v9 was safely superseded only after verifying no active workers, children or launch intents. Actual 9B full training, evaluation results and scientific acceptance remain pending.

New formal preparation and launch now require an externally pinned augmentation/CPU-LoRA evidence package and verify that it matches the actual train code, prompt, train data, image and complete model inventory. The current package passed validation across 36 dependencies including the package itself. Three evidence tests, four fresh-precheck tests and seven launcher tests passed (`a5ff3ea`). Existing engineering and frozen scale queues are unchanged; restart evidence and independent exact-plan acceptance remain required.

Dated correction (2026-10-31 15:20 UTC): the current CPU controller is v10 on the management host, PID 2207331, with 17 reports, 8 comparisons and 1 fresh-K0 precheck. Its actual process command was verified. Earlier v9 PID 2190981 and 22-task descriptions are historical, not current v10 identities. Another direct Astra request returned only a guideline acknowledgement; it supplies no independent acceptance.

### Restart execution correction (2026-10-31)

The queued restart v2 contract expected an `arm` metadata field absent from its legacy source plan, although the exact training command declares K1. Generation 3 fixes that startup failure, accepts the command-declared arm and rejects conflicting metadata. Four CPU tests and the actual frozen source-plan validation passed (`675e4d0`). The trained step-2,200 checkpoint, 20-step/10+10 protocol, three replicas, two corruption controls and thresholds are unchanged. The idle successor controllers were safely replaced so R0 now follows restart v3; current training/inference was not interrupted. A 600-second watchdog covers v3. No NPU restart result or independent acceptance exists yet.

New formal preparation/launch also requires an externally pinned, successfully completed restart plan (`ede8eb3`). The consumer binds current code/model/data/image/environment/recipe, NPU launch devices and mounts, terminal/release receipts and all seven stages; it recomputes the three-replica tolerance and both corruption-control decisions. Nine new tests plus fourteen related tests passed, and the actual unfinished v3 directory was refused. This is an admission check, not a completed NPU restart result: independent tensor-distance recomputation, retained-container verification and actual Astra acceptance remain separate obligations. Existing engineering queues remain unchanged.

### CPU tokenizer/layout efficiency probe (2026-10-31)

A retained CPU-only container completed with exit 0 and no NPU devices. On the first 64 decision-v7 development records under full/blank/drop input modes, bounded tokenizer caching preserved every token and rightpad batch layout. Uncached/cold-cache/warm-cache encoding took 1.497/0.717/0.044 seconds; the cold saving is only 0.780 seconds, not an end-to-end or NPU speedup. All 64 records have 77 candidates, limiting representativeness. The reproduced layout has 867 forwards and 13,725,406 padded token positions: padding contributes 0.0552%, while repeated candidate prefixes account for 99.5843% of unpadded tokens. These are CPU layout counts, not executed model forwards. This motivates separately validated prefix-reuse research; no running or frozen scorer was changed. Twelve input/code/tokenizer hashes were verified (`c03b2b0`).

### Preregistered current-adapter prefix-reuse pilot (2026-10-31)

A separate engineering pilot is frozen for the completed Qwen3.5-0.8B K1 seed-2 unmerged adapter. Twelve development records are selected before scoring, six each from decision-v7 and transfer-v4, stratified across candidate counts (decision: 2/3/4/5/6/77; transfer: 2/3/4/6/2/3). It compares existing `rightpad` and `fast` implementations in fp32 with HF32 off and token budget 16,384, across full/blank/drop inputs, original/reversed order and first/warm calls. Admission for this pilot requires maximum raw-score difference ≤1e-3 nats and zero argmax disagreements outside reference gaps ≤1e-3; near ties are listed, duplicate candidates must agree, and a +0.01-per-candidate corruption control must fail. Per-chip timing and reserved memory are recorded; no model-quality metric or test access occurs.

The pilot will follow the already queued current fast_ref training-efficiency probe on chip 3, only after retained-container exit and guarded release. Four CPU tests and the frozen launcher/dependency/mount checks passed. It does not change the current scorer of record, validate the untuned base or larger models, or establish full scorer admissibility. Historical fp32 `fast` passed its then-frozen checks, while bf16 failed; neither history nor this prospective pilot authorizes replacing current baseline scoring.

The current-adapter prefix pilot successor and its 600-second watchdog are now activated, with actual process commands verified. Execution remains queued behind the existing fast_ref predecessor; no pilot NPU result exists. Code `21f7e5b`; formal scoring and current experiment plans are unchanged.

Dated correction (2026-10-31): an actual engineering subagent review found that equal truncation in both probe scorers could pass pairwise comparison. Generation 2 now validates every newly computed or reused case against the full encoded row/candidate population, finite values and duplicate-token equality. Five CPU tests include the shared-truncation counterexample (`a99422b`). Generation 1 was stopped before launch; its artifacts remain intact. The replacement successor and 600-second watchdog were activated with actual process identities verified. Samples, thresholds and the 24-case schedule are unchanged; memory peaks are explicitly process cumulative. This is engineering review, not independent Astra acceptance; no probe NPU result exists.

### Current fast_ref admission correction (2026-10-31)

An actual engineering review identified a nonfinite-value admission gap: the R3 reference gradient could enlarge the tolerance without being checked for finiteness. Generation 2 rejects nonfinite values in all five gradient/loss runs and derived tolerances, handles a zero noise floor without division, and binds successful-stage reuse to the command and frozen input identity. Both numerical and throughput stages now explicitly disable HF32. Seven CPU regression tests passed (`2dcaed4`), including nonfinite/overflow and wrong-identity counterexamples. Original samples and thresholds remain unchanged; numerical dropout/chunk settings still differ from throughput settings, so this is not full trajectory equivalence.

The replacement fast_ref successor and downstream prefix dependency were activated after verifying that the old controllers had not launched their experiments; current training/inference was not interrupted. The new probe remains queued after the fresh 2B K0 evaluation. No new NPU numerical result, task gain or independent Astra acceptance is claimed.

### Completed 0.8B dual-seed inference and CPU reports (2026-10-31 19:44 UTC)

Qwen3.5-0.8B K1 seed 3 completed development/calibration inference at 19:26:46 UTC with terminal and retained-container exit 0. Guarded chip-4 release was verified. CPU v10 automatically produced its selection report with exit 0, validating 32 files and 148,542 source-stamped records. The 4B seed-2 full-training successor is now an actual running container; CPU analysis and NPU succession remained asynchronous. The current wave has three training and five inference jobs.

Seed 2 also completed at 19:28:57 UTC with terminal and retained-container exit 0 and a completed CPU report. Its guarded chip-1 release preceded fresh K0 startup at 19:29:37 UTC, about 40.4 seconds after inference exit.

| Development observation | Questions | Seed 2 accuracy | Seed 3 accuracy | Ties, seeds 2 / 3 |
| --- | ---: | ---: | ---: | ---: |
| decision-v7/dev | 1,264 | 83.070% | 82.753% | 0 / 0 |
| transfer-v4/dev | 656 | 63.262% | 64.939% | 0 / 0 |

Kev-rule and R0-rule accuracy agree for each seed. Seeds are separate repeats, not additional independent questions.

These are development observations, not candidate test scores or training gains. Fresh same-base K0, paired comparison and independent Astra acceptance remain incomplete. Track T selection cells include fail/void states and small populations, requiring cell-level diagnosis; successful report generation does not establish gating success. Candidate tests remain locked.

Seed-3 measured scoring throughput was 11,680.422 padded tokens/s/chip and 7.316 scored records/s/chip on one chip, with peak reserved memory 6.3848 GiB. The 20,302.575 scoring seconds cover 148,542 records; scored records are not independent questions and this duration excludes some scheduling overhead. Full provenance and completion evidence are retained locally in `first-inference-completion-20261031.json` and the frozen run report.

### Selection-side ordinal abstention diagnosis

A bounded CPU recomputation of seed-3 openjev-synth ordinal primary distinguishes model argmax from the frozen operator. T1 original and T2 base each have 1,080 questions: argmax gets 403 correct (37.315%), while all 1,080 operator decisions abstain and operator accuracy is zero. Across all T1 variants, abstention is 4,304/4,320, not 100%; the random-name variant makes 16 decisions, four correct. T2 abstains on all 3,240 variant rows.

All rows use frozen tau=0.95. Three version fits choose the larger tau on a zero-utility plateau; the question-level fallback instead has a uniquely best, still negative utility of −10. Utility is +1 correct, −1 wrong, 0 abstain. T1 argmax paired flip is 76.698%; thresholded flip is 0.741%, heavily affected by abstention and not evidence of useful stability. No threshold was changed.

Checks bound frozen code inventory, data/readout hashes and exact populations, independently recompute ordinal decisions, and reproduce the cell denominators and utility-grid choices. This is a limited selection-cell diagnosis, not whole-report independent reproduction, a test result or a training-gain claim. Latest direct Astra review again produced only a guideline acknowledgement and remains NOT_REVIEWED. Detailed evidence stays local.

### Source-reverified development lines and stage-1 reference

At 19:47:28 UTC the additional CPU verification completed with exit 0: both saved selection reports exactly equal their reconstructions after weight, row-provenance and population verification. The two-seed means are 82.911% on decision-v7/dev and 64.101% on transfer-v4/dev. These engineering results numerically clear the pre-registered K-align line (80% and 60%); our measurements are fp32, while reference stage-1 measurement precision is unknown. They also clear the numeric K-floor line: every seed exceeds both constant and question-only controls by at least 5pp on both suites; the smallest observed margin is 21.646pp. This does not establish formal eligibility, adoption, K0 gain or independent Astra acceptance.

| Development accuracy, differing readout/training protocols | decision-v7 (n=1,264) | transfer-v4 (n=656) |
| --- | ---: | ---: |
| Our K1 seeds 2/3 mean | 82.911% | 64.101% |
| Kev stage-1 seed 0 | 81.725% | 62.195% |
| Kev stage-1 seed 1 | 81.962% | 63.415% |
| Kev stage-1 seed 2 | 82.911% | 64.329% |

Reference artifacts were matched byte-for-byte to committed files at Kev revision `2074cc44256200bb37540103fa4572901faa10f3`: [seed 0](https://github.com/jaredpalmer/kev/blob/2074cc44256200bb37540103fa4572901faa10f3/runs/q35-08b/00-trial-0/result.json), [seed 1](https://github.com/jaredpalmer/kev/blob/2074cc44256200bb37540103fa4572901faa10f3/runs/q35-08b/01-trial-1/result.json), [seed 2](https://github.com/jaredpalmer/kev/blob/2074cc44256200bb37540103fa4572901faa10f3/runs/q35-08b/02-trial-2/result.json). All three declare `test_evaluated=false`. Exact source values are retained locally; registered rounded constants are unchanged.

Declared differences remain: label-continuation readout versus Kev pointer head, different prompt format, question rather than record training/weighting and shuffling, full-vocabulary K1 loss, and a frozen existing LM head. These development references cannot replace released-model test scores or a same-base K0 gain comparison.

Seed-2 ordinal CPU diagnosis confirms the same failure pattern: original/base argmax is 392/1,080, while both operator floors entirely abstain; all T1 variants abstain on 4,319/4,320 rows, with the lone random-name decision wrong, and T2 abstains on 3,240/3,240. Thus the seed-3 observation is not isolated, but training causality and change versus K0 remain unmeasured.

Dated audit correction: the first additional verification selected the inference closure and was rejected by the report-half guard; its corrected successor uses the CPU queue-pinned selection closure and completed successfully. Neither saved report was changed. This is source reconstruction by the main session’s CPU process, not independent Astra acceptance.

### CPU reconstruction prepared for the pending restart contract

Commit `55ef2ef` adds a separate CPU reconstruction after existing receipt validation: it reads saved LoRA tensors and per-step loss, recomputes the three replica distances, resumed distance and both corruption controls, and checks exact steps, deterministic fields, scheduler, tensor inventories/shapes/dtypes and finiteness. Checkpoints use `weights_only=True`; evidence hashes are rechecked after reconstruction. Frozen numerical thresholds are unchanged.

Six CPU counterexample tests passed in the fixed image with no NPU devices; nine existing receipt-validation tests also passed. The initial CPU import failed because torch attempted to auto-load the NPU backend; disabling backend auto-loading for this CPU container resolved it. A detached 600-second script successor now waits for the pinned real restart experiment to terminate successfully and release resources before launching the CPU check. Actual restart and tensor reconstruction results remain pending; this neither grants formal admission nor supplies independent Astra acceptance.

### Queued prefix probe identity correction

Before any prefix experiment launched, generation 3 corrected the generation-2 plan’s stale generation-1 resource-ledger run label. Code, the 12 development samples, model/adapter, thresholds and 24-case schedule are byte-identical or unchanged. The validated replacement successor and 600-second watchdog are active; the old idle controller was stopped only after checking its actual command and absence of launch intent/receipts. No active NPU experiment was interrupted. Current chain: fast_ref probe v2 → prefix successor v4 → prefix probe v3. There is still no prefix NPU result.

A static audit of 12 explicit successor edges verified plan pins, chips and output paths. The already pinned resume-v3 plan also retains a historical v2 ledger label. Its claim/release consumers consistently compare that label, while downstream R0 and CPU reconstruction wait on the actual v3 directory; no old-v2 launch exists. This alias is recorded as traceability debt, without silently changing the frozen recovery plan. Actual completion and release verification remain required.

### Final-test execution readiness gap

A synthetic authorization counterexample found that the existing test lock can issue two tickets for the same model/suite/partition before either execution records completion. No real test data was opened. Commit `ed9bd3f` adds a separate durable execution reservation binding model, suite, output directory, exact execution plan and FINAL identity; seven CPU counterexample tests cover competing processes, process death, same-run recovery and completed-run refusal.

This component is not yet integrated into the final evaluator. End-to-end final launch must hold its lock across authorization, scoring and verified completion, and safely recover when one of the two suites is already logged without rereading that suite. These remain explicit release blockers alongside formal eligibility and actual independent review. Existing development/calibration jobs remain unchanged; no test ticket or FINAL was issued.

### Two-suite publication recovery component

Commit `9d1af68` connects the durable reservations to a two-suite publication transaction. Both locks precede admission/scoring; all source-verified results are staged before completion logs are committed. Recovery checks the same execution/FINAL/output identity and reconciles committed suites without invoking scoring again. Fifteen CPU tests passed, including killing a real child process after its first durable completion entry: recovery commits the second suite with only one total synthetic scoring invocation.

The score/provenance/log adapters in these tests are synthetic. The frozen evaluator currently obtains both tickets and writes completion logs before saving its full report, so actual integration still requires a changed final entry and real producer/legacy-log adapters. This component is not deployed for test scoring and does not authorize FINAL, test reads or scientific acceptance.

### Test completion-log compatibility and remaining integration

Commit `beb0eee` adds the original seven-column TEST-READS.log format to the recovery transaction, with a durable append intent bound to the full result hash. Twenty-two CPU tests passed, including actual SIGKILL after the first log entry: recovery completed the second entry with one total synthetic scoring call. The frozen legacy log parser also read the generated format successfully. Six-decimal log values do not replace full-precision result evidence.

Real scoring integration remains incomplete. The final entry must retain calibration fitting and operator secondary metrics; a test-only shortcut would omit them. Recovery also needs an explicitly verified same-owner evidence-validation path after a suite has already been logged, because ordinary test authorization then refuses another ticket. No candidate test scoring, FINAL issuance or independent review acceptance is implied by these component tests.

Model-side routine inspection is limited to one shared check per approximately ten minutes across agents, with targeted checks for explicit completion/failure/idle events. Background dispatch and CPU analysis remain independent of model polling; unchanged progress is not repeatedly reported.

### Deferred final-evaluator source prepared

Commit `6bac4c8` prepares a separate evaluator from the exact frozen source. The numerical Track K functions remain unchanged, including calibration fitting and operator secondary metrics. Ordinary test execution is refused; the explicit entry requires both live reservations and matching output, FINAL and model identities, then obtains tickets through the existing authorizer. It returns the full unpublished report for transaction handling instead of writing completion logs early. Six CPU checks passed using generated control-flow code and synthetic producer/model dependencies.

The prepared source remains explicitly not deployable. The update below adds transaction wiring and a recovery-verification interface; full closure/launcher integration, real provenance and independent metric verification, and independent review remain outstanding. Existing experiments were not changed; no real candidate test access occurred.

### Deferred entry connected to publication recovery

Commit `0503b13` connects live transaction reservations to the generated guarded evaluator, persists the full producer report and binds its hash to both staged suite results. The new testlock recovery method checks same-owner reservations, staged results, log intents, FINAL and model identity before invoking the original source-verification function. Its internal verification ticket never escapes to a scorer; ordinary authorization is unchanged.

Four new integration tests execute the generated guard/recovery control flow with synthetic producer, model and source-verification dependencies. Recovery after the first completion line does not reauthorize or rescore; changed FINAL/report or failed source verification is refused. All 32 relevant CPU tests passed. These checks do not establish real producer verification, secondary-metric reconstruction, scientific acceptance or candidate test performance. Full pinned final-launch integration and actual independent review remain required.

### Original source verification exercised on synthetic populations

Commit `766de3d` adds seven tests using the actual frozen model-identity, provenance, dataset-manifest, population and headline verification functions. Temporary synthetic populations preserve the 1200/656 denominators and include variant and degenerate-arm readouts. Partial-publication recovery succeeds without another scoring call. Wrong reported accuracy, changed dataset/weight bytes, stale producer hashes, same-count wrong question identities and stored decisions inconsistent with scores are refused. All 39 relevant CPU tests passed; no real candidate test data was accessed.

The producer remains synthetic, and calibration/operator plus other secondary metrics still need independent reconstruction. Final-launch admission must also hash the complete base checkpoint: the existing LoRA identity includes adapter bytes and base revision/path, not base weight bytes. An existing manifest-file ResourceWarning was observed and recorded; the frozen source was not modified. Real-model final evaluation, eligibility and independent acceptance remain pending.

### Complete Track K reconstruction component

Commit `28e8ddb` adds a CPU consumer that reconstructs every final Track K numerical field from stored readouts, including calibration fit, ties/near-ties, degenerate controls, permutation, NOTA and operator metrics. It checks dataset hashes against both the task manifest and producer header. Four tests compare it field by field with the original producer's Track K function on synthetic populations and reject altered secondary/calibration/control fields and unverified extra metrics. All 43 related CPU tests passed.

This is a separate reconstruction path sharing the frozen metric formulas, not an independently implemented formula reproduction. The update below makes reconstruction mandatory in both initial and recovery publication verification. The complete final-launch release gate remains unfinished. At 20:31 UTC the bounded runtime check still found three training and five inference jobs, with no failed/stalled runs reported and fresh K0 inference ongoing. No new candidate test or paired-gain result exists.

### Full reconstruction required before publication

Commit `0200faf` makes full Track K reconstruction mandatory after source verification on both initial publication and recovery. Three additional integration tests combine reports from the original Track K producer function, original source verification, full reconstruction and the real transaction/log code, all with temporary synthetic data. A wrong second-suite secondary metric prevents either completion entry; a self-consistently rehashed but wrong calibration report is still rejected on recovery. Valid partial-publication recovery scores once. All 46 relevant CPU tests passed.

Prepared generation 3 remains non-deployable pending the complete pinned code closure, an exact-plan launcher that hashes full base weights, real-scorer interruption/resume checks, formal eligibility and actual independent review. No new candidate test results or training-gain claims are established.

### Complete code closure and base checkpoint inventory prepared

Commit `456f4c4` builds a separate 34-file final-evaluator closure from the verified source manifest. Legacy public R0 imports now resolve to the sibling frozen R0 directory. Actual subprocess imports passed origin checks; tests reject changed/missing/extra files and preloaded modules from outside the closure. The source and running experiment closures were not modified.

A separate uncached inventory binds every base-checkpoint file, including weights, configuration and tokenizer files. The actual Qwen3.5-0.8B-Base snapshot contains 13 files totaling 1,769,913,810 bytes. Four inventory tests include same-size weight changes with restored modification times; three closure tests also passed. Final closure generation 2 remains non-deployable until an exact-plan launcher consumes these external pins, real-scorer recovery is validated, and formal eligibility plus independent review are established. No candidate test result or gain is implied.

### Exact-plan binding preflight prepared

Commit `ffea90b` verifies final-plan bindings to the image, host/chip, fixed scoring configuration, externally pinned review, eligibility decision, selection/R0/recovery/training evidence, FINAL, code closure and full base/adapter byte inventories. Five synthetic CPU tests and three closure regressions passed. Prepared closure generation 3 contains 35 files and passed actual runtime import checks.

This is artifact-binding preflight, not a complete final launcher or proof of scientific eligibility. Review authorship and the semantics of eligibility evidence still require actual independent assessment; a JSON PASS is insufficient. Container supervision/resource handling and real-scorer recovery validation remain outstanding. No real FINAL or approval was generated. The 20:41 UTC routine check still found three training and five inference jobs with no failures/stalls in the bounded digest; fresh K0 remains in progress and no new paired gain is established.

### Final in-container driver and commit-time checks

Commit `52546bb` adds a fixed-plan in-container driver connecting frozen imports, admission and full model-byte checks to the real scorer factory and publication transaction. Already staged recovery uses a scorer that refuses execution. Immediately before either completion log is appended, admission and model bytes are checked again; changed evidence blocks publication while preserving staged results.

The driver retains attempt-specific logs, scripted heartbeats, commands and terminal markers; it locks the output and refuses reuse of an attempt number. All 59 relevant final/transaction tests passed, with synthetic evaluation used for driver tests. Closure generation 4 contains 36 files and passed runtime import verification. A detached-container supervisor, actual device/image/mount/resource checks, SIGKILL terminal reconciliation, real-scorer recovery validation and independent eligibility/review remain required. No actual test launch occurred.

### Retained-container supervisor prepared

Commit `76c3106` adds the final container contract and host supervisor. It binds device/image/command/mount/environment identity, uses detached retained containers with no network, mounts only six required data files, and reuses guarded resource claim/release. Observation uncertainty retries the same container without restarting or releasing it. Actual exit is required before terminal reconciliation and release; exit zero without the driver marker is recorded as failure, not publication success.

Six container-contract tests, three supervisor observation/identity tests, nine resource-adapter regressions and three closure regressions passed. Closure generation 5 contains 39 files and passed runtime import checks. These are component checks: the complete supervisor has not yet been exercised against a real container, and real-scorer interruption/resume plus actual independent eligibility/review remain pending. No final test container was launched.

### Supervisor flow checks and actual container permission fix

Commit `cf74bed` adds five full supervisor-flow tests using simulated Docker/admission and the real temporary resource ledger. Claim, retained exit reconciliation, release, supervisor recovery, launch timeout and missing-container cases pass without duplicate launch or premature release.

An actual retained CPU container on host 175 exposed root-owned atomic evidence files with mode 0600, unreadable by host analysis. Driver and transaction evidence writers now set mode 0644. A second fixed-image CPU container, with no devices/model/test data, failed as intended on an invalid synthetic plan and retained a host-readable terminal marker and heartbeat. This validates real startup-failure evidence, not real evaluation. Original failed evidence remains preserved. Closure generation 6 contains the permission fixes; actual full-supervisor/NPU recovery validation and independent acceptance remain pending.


### Frozen scoring-store process-death checks

Commit `3b2ba35` exercises the original frozen scorer storage and provenance code with real SIGKILL and 70 synthetic scored records. Four CPU tests pass: committed records are reused without rescoring; an uncommitted tail is recomputed and matches an uninterrupted run; corruption of committed bytes is refused; and a truncated tail is discarded while preserving committed bytes. This establishes storage recovery behavior, not NPU scoring equivalence.

A dev-only real-scorer recovery experiment is being prepared using the completed 0.8B K1 seed-2 unmerged adapter, independently bound full base/adapter bytes, and eight fixed development records. It has not launched or established a result. Actual independent Astra review remains absent; another acknowledgment-only response is not acceptance. At the 21:03 UTC bounded inspection, three training and five inference jobs remained active, with no failed/stalled run in the digest. Fresh 0.8B K0 had recorded 25,088/148,542 scoring records; no paired training gain or new candidate test result is established.


### Real LoRA scorer recovery queued

Commit `8987ae9` prepares the actual completed 0.8B K1 seed-2 unmerged adapter for a fixed eight-record development recovery experiment. Base and adapter bytes are checked before and after scoring; complete key/option populations, finite scores, metadata, exact decisions and interrupted-prefix bindings are required. The descriptor explicitly records the engineering chunk size of two. Twenty-six CPU tests pass across storage process death, population/numerical counterexamples and launcher components. This is not yet a real three-container lifecycle result.

A retained fixed-image CPU preflight on host 175 exited zero with no devices, validating the actual mounts and pinned dependencies. The detached successor is activated and its actual process command verified. It waits after the existing chip-3 prefix pilot, following the already queued 2B K0 and fast_ref work. Reference, deliberate interruption and resume will execute as separate retained containers under one guarded resource claim. No active NPU task was interrupted; the recovery probe itself has not started. Actual NPU equivalence, formal test eligibility and valid independent Astra acceptance remain outstanding.


### Paired test vectors connected to verified publication

Commit `4778bc6` exports ordered 1,200/656-question correctness vectors only after the original source verifier, full metric reconstruction and two-suite publication transaction complete. Recovery reconstructs the same vectors without scoring. The training manifest is now pinned, mounted readonly and checked before scoring and publication, so seed/recipe identity comes from the trainer. The gain calculator averages seeds 2/3 per question before the original pinned 10,000-resample 90% bootstrap; a single K0 is never duplicated into pseudo-seeds. Exact count arithmetic handles inclusive +1pp/−1pp boundaries. Numerical threshold satisfaction remains separate from scientific acceptance.

Sixty-two final-path CPU tests and thirty scoring-recovery tests pass. Four new recovery-flow tests use the real temporary resource ledger and simulated Docker; they do not establish actual NPU recovery. Prepared final closure generation 8 has forty files and passed runtime import-origin verification; it remains non-deployable pending formal eligibility and actual independent review. No real candidate test data or new gain was produced.

### Formal protocol coverage gap identified

A source audit confirms R3 §8.4 also requires trained K1-QO and K1-PT controls in the 0.8B final test campaign. The current queue does not cover these controls, and final admission cannot yet represent PT's instruct base. Implementing these requirements or obtaining an explicit dated protocol amendment remains necessary; they cannot be silently omitted. Current engineering runs cannot acquire formal training provenance by changing report fields. The existing formal preparation path supports only 0.8B K1. This is an engineering audit, not independent Astra acceptance.


### Required QO/PT engineering controls queued

Commit `cfafc1d` implements explicit K1-QO and K1-PT identities through training plans, development inference and CPU reports. QO uses Base seed 2 with state removed during both training and scoring; PT uses the instruct checkpoint with seeds 2/3 and full input. All are controls, never pooled into candidate seed means. Sixteen control tests, thirty posttrain regressions and eight report tests pass.

Actual fixed-image CPU construction of PT exited zero with no NPU devices: 186 LoRA pairs, 372 trainable fp32 tensors and 10,822,656 trainable parameters; other parameters remain frozen. The QO data contract checks twenty training rows across two epochs (26/24 augmented examples), deterministic construction and removal of only the input section. These are engineering checks, not training quality results.

Detached training-successor, posttrain-inference and ordered control-report services are active, with actual command identities verified. Chip 0 follows shared-K2 inference with QO training/inference, then PT seed 3; chip 2 follows shared-K2 inference with PT seed 2. The controls have not started training and no running job was interrupted. Their formal eligibility, independent review and final-test admission remain incomplete. PT's B-4 comparison against R0 still requires separate R0-configuration scoring; the ordinary development report does not provide it.


### PT R0-configuration scoring queued; final membership checks added

Commit `f253c35` adds a separate K1-PT R0-configuration scoring profile for instruct seeds 2/3. A 28-file closure was copied and byte-verified from the pinned current R0 scoring plan. Its detached successor queue is active on host175; both jobs wait for their own training and ordinary development evaluation to finish and release the retained container. Actual process identity was verified at activation. This is queued engineering scoring, not a completed B-4 result.

The new CPU B-4 reconstruction library checks complete source populations, training identity and the full base-file inventory against both producer specifications. It preserves each model's reported denominator and the original B-1 admissibility rule. A guarded CPU execution consumer and independent verification of the completed R0 baseline still need integration before these diagnostics can become a result of record. Fourteen PT preparation/report tests, thirty-five posttrain tests, sixteen control tests and six campaign-structure tests pass.

The six-member 0.8B campaign validator requires the selected candidate seeds 2/3, one same-base K0, QO seed 2 and PT seeds 2/3. It checks caller-supplied identity structure only; it is not yet wired into final admission and grants no eligibility or test authorization. The latest Astra request again returned only a rules acknowledgment, so independent review remains **NOT_REVIEWED**. No candidate test metrics or confirmed same-base gains are added by this milestone.

PT's fixed-image CPU LoRA construction was also followed by a fresh full-byte comparison: all fourteen base-model files match the pre-run inventory. Model-side NPU inspection remains globally limited to approximately once per ten minutes; background dispatch is independent.


### Correction and milestone — 2026-10-31: seven 0.8B identities, CPU consumers deployed

The preceding six-member campaign description was incomplete. R3 §2.1 lists both Base and instruct checkpoints, §7.1 requires each K0 on both tracks, and §8.4 includes that size's K0 checkpoint(s). The required 0.8B campaign therefore has **seven** identities: candidate seeds 2/3, Base K0, instruct K0, QO seed 2, and PT seeds 2/3. Commit `7349e99` corrects the structural validator and binds PT's base inventory to instruct K0. This is existing protocol coverage, not an expansion of the D1 reference matrix. The validator still grants no formal eligibility or test authorization.

The previously missing instruct K0 development/calibration plus ordinary Track T evaluation is now frozen and queued after PT seed 2's R0-configuration scoring on chip 2. The retained-exit successor process was verified live at activation. It has not started scoring, and existing running experiments were not interrupted.

A separate ordered CPU service is active for both PT R0-configuration reports and instruct K0's development report. The PT consumer verifies recorded execution/release evidence, re-derives R0 from source readouts and compares the saved report exactly, checks PT/R0 scientific code and full base-byte bindings, and only then publishes B-4 diagnostics. Each scorer's model/adapter identity is validated separately before comparing all remaining scoring-protocol fields; this fixes a real incompatibility between PT's adapter descriptor and K0's null adapter. The installed 28-file scientific closures match, and CPU imports did not load torch. Twenty-two PT tests, twenty-one CPU-queue tests, seven campaign tests and three instruct-preparation tests pass. These checks are engineering evidence; actual reports still await inference and the R0 report. Independent Astra acceptance remains unavailable, and final admission/control support remains incomplete. No candidate test gain is claimed.


### CPU integration correction — 2026-10-31

A subsequent independent engineering review reproduced a startup blocker: the actual frozen R0 evidence module lacks `verify_task_manifest`, which the first PT consumer library called. Mocked tests had masked that incompatibility. Commit `e80e81a` implements the original builder byte/count check within the pinned PT CPU library and adds a clean-process contract test that imports the exact frozen R0 modules, checks every dependency attribute used by the library, and validates a synthetic population. Twenty-four PT-related tests now pass. This engineering review is not Astra acceptance.

The waiting CPU v1 controller was stopped after verifying its actual process and absence of any worker/start intent. Its process is gone; frozen v1 files are retained. CPU v2 was frozen, verified and activated, with actual command identity checked. Its three jobs still await inference. No NPU producer or inference queue was interrupted, and no completed B-4 report is claimed. The current authoritative consumer generation is `pt_r0_cpu_reports_20261031_v2`.


### Monitoring cadence clarification — 2026-10-31

Routine model-driven NPU inspection shares one persisted 600-second allowance across the main session and all subagents. Reaching the deadline permits a check but does not wake a model automatically; no model sleep/check loop should be used merely to wait for it. New completion, failure, stall or idle events permit targeted inspection of affected tasks. Background queue dispatch, safe resource release and ordered CPU analysis remain independent of model inspection. This clarification was verified against local policy and the locking inspection entry point without another live NPU query; it does not claim a new external notification service.


### Seven-member final-evaluation integration — 2026-10-31

Final admission now binds the exact seven-member 0.8B campaign to eligibility, FINAL and review artifacts and validates the current member's base bytes, seed, training manifest and recipe. Base/instruct K0 and QO/PT controls are supported. QO retains dropped-input scoring in both producer validation and exported vectors; PT retains full input. Neither control can enter candidate-gain arithmetic. Larger model sizes still require their own complete protocol contract.

Independent engineering review found a recovery digest mismatch: file-byte SHA was compared with canonical JSON SHA. The implementation now uses the existing canonical digest convention consistently. Eighty-six final-path CPU tests pass in the NumPy analysis environment, including synthetic source/metric reconstruction, interrupted publication and direct recovery rejection before source reads. New closure generation 9 contains 41 files and passes frozen import verification; it remains nondeployable and does not replace the queued NPU recovery probe.

These are engineering bindings, not proof of whole-campaign source validity, formal training eligibility, final selection or actual independent Astra acceptance. No candidate test dataset was read and no test gain is established. The latest available runtime snapshot remains 21:56 UTC; this milestone required no new NPU status inspection.


### Fresh formal training requires CPU restart reconstruction — 2026-10-31

Commit `8bd7d30` connects the independently reconstructed restart artifact to new formal K1 preparation and launch checks. The report and its original target plan are externally pinned; both the original reconstruction target and proposed training recipe must satisfy the actual receipt validator. Exact input inventories, code identities, numerical verdicts and post-validation hashes are checked. Eight dedicated reconstruction-binding tests pass, alongside nine receipt, five engineering-control and seven launcher tests. A further seven-test metric suite now exercises the actual frozen header builder. Existing engineering queues and immutable deployments are unchanged. Artifact binding does not authenticate execution authorship or replace independent review.

The formal-control audit confirms that QO's dropped-input recipe and PT's instruct base require their own matching evidence; Base/full-input restart evidence cannot be reused. Existing engineering controls remain queued, and preparers for their separate restart checks are under construction. A new whole-campaign development source tool is also under repair after review reproduced a cross-member snapshot race; it is not yet accepted as a complete source result.

The newly requested Astra v9 agent returned only an acknowledgement of repository rules, without an artifact review. Its status is **NOT_REVIEWED**, not PASS. No final candidate test read or same-test gain is reported.


### Campaign source snapshot repair and control restart preparation — 2026-10-31

The cross-member race identified above is repaired: each member's consumed files, directory membership and full model inventories are recorded, and all seven source snapshots are rechecked after reconstruction. Ten tests pass, including changes to the first member while the seventh is processed and raw-file additions/removals. This remains a replayable engineering snapshot, not an atomic filesystem snapshot or proof that all seven real reports are available. Frozen inputs and later pin validation remain required.

A QO/PT seed-2 restart preparer now binds the exact input mode/base/recipe and checkpoint identity while preserving the existing 20-step, 10+10, three-replica and corruption-control contract. Four tests pass. It deliberately emits a nondeployable draft: the general launcher still lacks control-recovery admission. No control recovery has been launched or added to a queue by this milestone; launcher integration and actual source checkpoints remain next.


### Control restart and independent CPU queues activated — 2026-10-31

Commit `da83062` completes the launcher and orchestration missing from the preceding draft milestone. QO and PT seed-2 restart plans preserve their exact source recipe, base/input mode and the unchanged bounded restart contract. The source step is preselected as **3000**: the trainer retains only its last two checkpoints, so step200 would be deleted by completion; 3000 leaves the required 20-step continuation before final3116. No checkpoint is selected using measured quality.

Both frozen waiting services passed host175 verification and actual process-command checks. The NPU successor waits for successful source training and for the existing tail of each chip's queue: QO on chip0 after PT seed3 R0 scoring, PT on chip2 after instruct K0. QO's future predecessor is bound to its immutable producer queue, job, scientific closure and generated execution; PT's predecessor execution is already pinned. The separate ordered CPU queue waits for actual restart exit/release and then launches a retained fixed-image CPU-only reconstruction container with read-only evidence. Both controllers use 600-second script ticks without model wake-ups. Existing NPU runs were not interrupted. Current states are waiting_source_release and waiting_restart; neither control restart has run yet.

Thirty-nine control-restart tests and twenty related regression tests pass. An actual retained fixed-image CPU container completed six synthetic tensor-reconstruction tests with exit0/terminal0 and no devices. Independent engineering re-review found no new blocking issue in the completed pipeline. These checks do not prove real control recovery, formal eligibility, independent Astra acceptance or same-test gains. Those remain pending. Latest general NPU snapshot remains 22:29 UTC: three training and five inference jobs, no failure/stall flags; residency does not establish saturation.
