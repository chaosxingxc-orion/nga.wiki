# Current Jev experiment conclusions

Updated: 2026-10-31 CPU v8 deployment milestone (NPU observation remains 14:17 UTC); training progress tables retain their explicitly older timestamps. This is the current remote collaboration authority. Process logs, receipts, historical milestone narratives and detailed reports are local/CephFS lookup only. This refresh consolidates superseded status statements without changing historical measurement definitions.

## Current position

D1 retains its fixed 38-cell scope: 36 cells have results and Open-Jev-2B×JEVal / Open-Jev-9B×JEVal remain blocked/null. The two 0.8B K1 engineering runs completed all 3,116 steps with exit 0; their real-model development/calibration inference containers have started. Six other full training runs remain active on host 175. No new candidate test score or training-quality gain is established.

Post-training inference, fresh model-only K0 rescoring and independent CPU reporting queues are deployed and their actual PID/command identities have been checked. The 0.8B K1 jobs have advanced to real scoring; K0 and CPU comparisons still wait for their dependencies. The full training→completed scoring→comparison chain remains unobserved. Candidate test stays locked. Valid independent Astra acceptance is still absent.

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

Both 0.8B K1 training terminals are exit 0 with exactly 3,116 steps. Both subsequent real-model inference containers were verified running. No completed inference/report exists yet. Other rows below retain the 13:23 snapshot; these are progress measurements, not task-quality results.

| Training recipe | Chips, seeds 2 / 3 | Completed / 3,116 steps, seeds 2 / 3 | Questions/s/chip, seeds 2 / 3 |
| --- | --- | --- | --- |
| Qwen3.5-0.8B K1 LoRA | 1 / 4 | 3,116 / 3,116 (completed) | 3.381 / 3.460 (13:23 historical window) |
| Qwen3.5-2B K1 LoRA | 3 / 5 | 1,361 / 1,087 | 3.179 / 3.170 |
| Qwen3.5-0.8B K2 shared prompt | 0 / 2 | 831 / 817 | 1.481 / 1.509 |
| Qwen3.5-0.8B K2 rows | 6 / 7 | 158 / 140 | 0.240 / 0.225 |

Rates are total recorded work divided by summed step time after excluding five warmup steps, one chip per run; startup/checkpoint overhead is excluded. Structured checks found contiguous steps and finite loss/gradient measurements. Shared-K2 logical tokens repeat prompt work per option and cannot be compared as physical forwarded tokens. Shared/row K2 are distinct recipes, not interchangeable seeds.

Eight resident NPU processes meet current occupancy coverage, but sustained compute saturation remains unmet. The 60-minute watchdog window (48 samples/chip) reports AICore means of 36.1%–66.3%. This is sampled activity, not profiler-integrated utilization or a controlled recipe comparison. At the older 13:23 snapshot, rough remaining step-time estimates were 20–24 minutes for 0.8B K1 (now completed), 1.5–1.8 hours for 2B K1, 4.2–4.3 hours for shared K2 and 34–37 hours for row K2; loading, checkpoints and inference are additional.

### Cumulative completed engineering evidence


- The earlier 0.8B K1 45-step probe measured 844.079 tokens/s/chip and 2.96681 questions/s/chip after five warmup steps, with 6.66211 GiB reserved memory. This uses total-work/total-time, correcting the earlier arithmetic average of rates.
- 2B, 4B and 9B 100-step probes completed with exit 0. Their 95-step post-warmup measurements are respectively 306.234 / 596.810 / 677.314 seconds, 828.098 / 446.090 / 393.069 tokens/s/chip and 3.10220 / 1.59180 / 1.40260 questions/s/chip. These are configuration-specific engineering measurements.
- The 9B probe released chip 5 and the finite successor automatically started full 2B seed 3. Legacy chips 3/5 were reclaimed using archived ownership/terminal/container evidence; successful historical runs remain retained.
- K1 step-200 checkpoints contain 372 finite LoRA tensors and corresponding optimizer states plus scheduler state. Serialization is verified; resumed-trajectory equivalence is not. An initial environment-import failure remains visible beside the successful retry.
- Shared K2 completed a 45-step probe; its 40 post-warmup steps took 278.910 seconds, 1.43415 questions/s/chip. Matched seed-2 steps 6–16 cover 110 questions in each implementation: rows 477.011 seconds versus shared 69.841 seconds, a 6.830× local timing ratio. Grouping, dropout correlations and trainer versions differ; this is not trajectory equivalence or task gain.
- Four shared-K2 numerical contract tests completed: fp32 score error at most 3.8e-5 nats; loss difference 3.7e-7; worst gradient relative L2 1.7e-5 and minimum cosine 0.9999998; wrong-state discrimination 35.57 nats; bf16 loss RMS 0.0585 shared versus 0.0586 rows. Dropout-mask behavior met the bounded contract. Row/shared K2 remain distinct recipes and cannot pool seeds.

### Asynchronous execution: deployed versus demonstrated

The first-wave queue has two running 0.8B K1 candidate Track K/T scoring jobs and six waiting for training. Fresh 0.8B/2B K0 scoring waits for the corresponding seed-2 inference to exit and release its chip. Full 4B dual-seed training, its inference, fresh 4B K0 and CPU comparison are queued but not started. 9B has completed its 100-step probe only.

The current v7 CPU queue has fourteen reports and seven comparisons in one serial lane, skipping unready work. Its live process identity and all NPU successor identities were checked. NPU successors do not wait for unrelated CPU analysis. Probe-to-training and full-training-to-inference handoffs have executed; completed real-inference→CPU-comparison remains unobserved.

Interface checks cover 11 Track K groups, 1,920 dev questions and 46,342 Track T records per role with synthetic scores. They passed without candidate-test reads or report-half metric output, but mocked provenance does not establish model results. Fixes for retry-terminal handling, selection-half aggregation, frozen-code bytecode contamination and size-specific K-align applicability passed targeted checks. Historical measurements retain their original definitions: builder hashes exclude JSON-line LF; closure hashes cover raw bytes. No baseline provenance was backfilled.

### Evidence still required before formal conclusions

| Prerequisite | Current evidence | Consequence |
| --- | --- | --- |
| Fresh same-base K0 | Queued, no current real-model report | Historical 146,246/146,246 rows lack current stamps; diagnostic dev 58.3861% (n=1,264) / 60.5183% (n=656) remains inadmissible as current baseline |
| Distinct R0 gating | Guarded full-population scoring is queued after restart v2 on chip 1; the separate CPU report is in queue v8 | No real R0 score/report yet; CPU v8 now resolves pinned frozen sources; real R0 execution remains pending |
| Independent exact-plan acceptance | Prior Astra attempts returned acknowledgements, not artifact reviews | No valid PASS; current engineering runs cannot be retroactively promoted to formal runs |
| Current-config restart | Trained-state step-2,200 source frozen; generation-2 bounded 20-step continuous versus 10+10 restart with controls queued after 0.8B K0 | CPU contract checks passed; NPU trajectory evidence absent |
| Current fast_ref optimization | Numerical loss/gradient contract then paired 45-step probes queued after 2B K0 | No current numerical or throughput result; probe config differs from full K1 |
| Three-day automatic archive | Script exists; management-host user timer list empty; crontab inspection unavailable | Continuous automation unverified; protect active dependencies before deployment |

K-align applies to registered 0.8B K1 only. Larger sizes retain actual same-base development deltas without importing the 0.8B decision line. Development comparisons remain diagnostic until the applicable gates and formal eligibility are complete; no FINAL or winner exists.

### Pending user decision and next milestones

The one pending experiment-scope choice is whether to continue both row-K2 runs or pause only after verified recovery and ready successors. At current rates each still needs roughly 34–37 hours. Checkpointed pause is recommended for experiment throughput, at the cost of deferring the original row-K2 dual-seed evidence. Until a decision, both continue. Shared K2 cannot substitute for that missing evidence.

1. Keep current NPU work and ready successors active; prepare the distinct R0 execution and an effective independent review in parallel.
2. Observe the first full-training→real-scoring→CPU-report handoff and obtain fresh same-base K0.
3. Complete both seeds, gating and formal eligibility; freeze an eligible candidate or report failure/missing evidence. Any required formal rerun uses a separately frozen, pre-reviewed plan.
4. Evaluate the frozen candidate and K0 on the same test sets, independently recompute paired outcomes, and publish gains or negative results.
5. Continue ready scale/efficiency jobs asynchronously; then build frozen business-gap tasks and direct-readout baselines before learning-method and RL claims.

The public-task gain criterion remains ≥+1.0 percentage point over same-base K0 on at least one primary test suite, no more than −1.0 point on the other, paired 90% bootstrap intervals on both, and all seed/provenance/independent-scoring/test-ticket acceptance conditions. It is not a business KPI. Negative results remain reportable. Candidate test stays locked until selection and eligibility are complete.

This page consolidates the current state and cumulative validated conclusions. Detailed Chinese explanation, process evidence and superseded progress snapshots remain local/CephFS; historical values keep their timestamps and protocols. Archiving a pre-registration does not revoke it.

### Pre-execution verification milestone — 2026-10-31 13:40 UTC

Restart contract generation 2 now rejects nonfinite/negative distances, overflowed tolerances and missing registered corruption controls, and verifies configuration fields against its fixed implementation. Three CPU tests pass; thresholds and the 20-step experiment design are unchanged. Its replacement successor and watchdog were verified live after the old waiting controller was stopped with exact process identity and no worker/start-intent evidence. No NPU restart result exists. Code: `ee4bedc`.

The fresh R0 preparation pins the instruct model, seven task files and the original full R0 population/split; five CPU preparation tests pass. It remains explicitly not ready to launch. The legacy worker releases allocation from inside a still-running container, so that launch path will not be reused. Scoring and CPU final verification are being separated. Direct Astra attempts again returned guideline acknowledgements only; independent acceptance is still absent.

### First full-training handoff — 2026-10-31 13:48 UTC

Both 0.8B K1 seeds completed 3,116 steps with exit 0 (terminal timestamps seed 3: 13:43:49 UTC; seed 2: 13:47:03 UTC). Both real-model inference containers are running. The first handoff exposed root-only safetensors export permissions; read access was repaired with identical before/after content hashes. A retained CPU-only repair service covers the ten explicitly queued full-training runs, and future driver exports set read permissions. Frozen running trainers were not edited.

Full R0 scoring is now bound to the guarded execution adapter and queued after the generation-2 restart check on chip 1. Target-image CPU imports and code-record checks exited 0; seventeen launcher tests and nine successor tests pass. It scores one full shard under CONFIG_R0 and leaves report/verification to CPU. No R0 scores or adoption evidence exist yet; its CPU report integration remains in progress. Code: `49f58cf`.

The full R0 CPU report consumer is implemented and frozen with seven targeted tests passing, including missing/duplicate populations, provenance, execution release, and code-record coverage. It has not consumed real R0 scores. It is now attached to the serial CPU queue. Code: `163362e`. Seed-3 inference has begun writing nonempty raw readout data; this is progress, not a completed metric report.

### R0 CPU automation milestone — 2026-10-31 13:58 UTC

CPU controller v7 is verified live with fourteen reports and seven comparisons in one serial lane. Five early development comparisons remain independent of R0 availability; two additional K2 comparisons wait for the successful, hash-bound full R0 report. Comparisons retain R0 marker/report/code-record hashes. Fifteen queue tests and six comparison tests pass in the persistent NumPy environment. Code: `fcc4627` plus a real-child queue regression test.

A full-population R0 CPU contract completed with exit 0: 102,654 actual records per role, three roles, real population checks, threshold fitting, constant/uniform controls and Track T mathematics; no torch import or NPU use. Scores, producer identity and provenance verification were explicitly simulated. This validates the interface at full data size, not model quality or real provenance. Both current 0.8B inference jobs continue writing nonempty readouts; no completed report or candidate test result exists yet.

A subsequent read-only review found a remaining stability issue: the legacy full R0 verifier still checks live absolute r0/r1 source paths even though scoring and CPU imports use frozen copies. They currently match, but a later live-source change can refuse otherwise valid frozen output; failure after report publication requires explicit repair. The verifier and downstream gating consumer need consistent frozen source resolution. This review is not Astra acceptance.

### Full-population provenance contract — 2026-10-31 14:18 UTC

The second CPU contract completed with exit 0 using the actual provenance and full R0 verifiers, covering 102,654 records for each of three roles (307,962 total). Missing-row, wrong-model-stamp (even with a rehashed manifest), and wrong-report-configuration controls were refused. Scores and producer identity were explicitly synthetic. This establishes consumer/verification behavior at full population size, not genuine model provenance or model quality. Frozen-source verification has six targeted tests passing; seven report-consumer tests also pass. CPU queue v8 integration and a direct Astra code review are still in progress; neither is treated as completed acceptance.

Formal preparation must regenerate the K0-dependent prechecks against the new source-verified K0 outputs. The old formal-v2 argmax checks reference historical unstamped K0 rows and establish only internal argmax consistency. Their PASS cannot establish a valid current baseline or authorize formal execution. Engineering runs keep their original scope.

One batched inspection at 14:17 UTC confirmed six training and two inference containers running, with no failure/stall flag in the 14:15 watchdog digest. Inference chip 1/4 AICore window means were 90.1%/90.5%; training chip 0/2/3/5/6/7 means were 36.3%/38.9%/67.3%/66.7%/44.3%/48.1%. Active work on all chips is confirmed, sustained full utilization is not. Model inspections now prefer explicit events or an approximately ten-minute shared interval; script-only scheduling remains automatic. No new candidate test score or training gain is reported.

### Frozen-verifier repair deployed — 2026-10-31

CPU queue v8 is deployed and its live PID/command verified. It preserves all fourteen reports and seven comparisons. The old controller was replaced only after identity checking, stopping scheduling and confirming no workers, children or launch intents. New consumer closures bind the external R0 execution identity, verify the frozen scoring sources, and validate the in-memory report before publishing it. The actual R0 execution package passes frozen-code verification. Sixty-five targeted tests pass; source commit `df999e8`. NPU scoring code and mathematical protocols were unchanged. The queue currently waits for fourteen inference inputs and seven report dependencies.

Two direct Astra review replies again contained guideline acknowledgements only, so neither code review nor formal independent acceptance is claimed. The full-population synthetic contract remains consumer evidence only. No genuine completed R0 report, candidate test result or measured training gain is added by this deployment.
