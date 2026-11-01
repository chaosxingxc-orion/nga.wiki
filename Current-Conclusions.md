# Current Jev experiment conclusions

Updated: 2026-11-01 01:06 UTC. This page is the current collaboration summary. Superseded process chronology is archived locally; metric definitions and historical measured values below are unchanged.

## Current position

D1 remains fixed at 38 reference cells: 36 carry results; Open-Jev-2B×JEVal and Open-Jev-9B×JEVal remain blocked/null. Engineering training and development/calibration inference are real and ongoing, but no new candidate test gain has been admitted for publication.

At the 00:58 UTC bounded check, host175 had five training and two inference containers. 4B K1 seed2 completed 3,116 steps with exit 0; seed3 reached 1,153 steps. Row-wise K2 seeds reached 1,169/1,131 steps (these are not shared-K2 training counters). The six first-wave candidate inference jobs and 0.8B K0 each had 148,542/148,542 records. 2B K0 was at 26,432/148,542. CPU selection queue: ten done, six waiting for reports, ten waiting for inference. Record counts are not sample denominators, scores, or scientific acceptance.

**Correction:** watchdog text `unused chips 4` denotes chip ID 4, not four idle chips. Its one running/zero queued count covers that watchdog's inference scope, not the whole host. The 4B seed2 successor hit `invalid container name`; repaired generation `scale4b_dispatch_20261101_v2` started the actual chip4 inference container at 01:03 UTC, independently confirmed running. Queue/launcher regressions: 33 passed. Sustained all-chip saturation is not established. Queue continuation is already authorized and does not require further user approval.

## Development comparison milestone — not test results

The completed 0.8B development comparisons have exit-0 receipts and matching report/input hashes. K0 is one deterministic checkpoint; K1 and shared K2 use seeds 2 and 3, averaged per question. Accuracy and paired 90% bootstrap differences use the same dev population: decision-v7 n=1,264 and transfer-v4 n=656. Bootstrap: 10,000 resamples, RNG seed 20261030, linear percentiles. These are our registered development diagnostics, not literature test-set scores or decision-consistency metrics.

| Development suite | K0 accuracy | K1 seed-mean accuracy | K1 − K0 (pp; paired 90% CI) | Shared K2 seed-mean accuracy | Shared K2 − K1 (pp; paired 90% CI) |
| --- | ---: | ---: | ---: | ---: | ---: |
| decision-v7 | 58.3861% | 82.9114% | +24.5253 [22.1519, 26.9778] | 83.0696% | +0.1582 [−0.5934, 0.9098] |
| transfer-v4 | 60.5183% | 64.1006% | +3.5823 [0.2287, 7.0122] | 62.9573% | −1.1433 [−2.5915, 0.2287] |

K1 meets the registered development K-align and K-floor checks. Both arms meet K-floor. Shared K2 fails the registered maximum 1.0-point suite degradation limit relative to K1 on transfer-v4, and its R0-dependent condition c remains blocked. The paired difference does not establish that shared K2 outperforms K1. Keep K1 as the development comparison reference; do not promote shared K2 or tune thresholds after observing this result. Candidate locking, formal eligibility, independent review and same-test gain verification remain outstanding. Seed averaging and unequal suite sizes must not be confused with independent extra samples.

## Independent review and current release gate

The actual requested `gpt-6-astra` CLI produced `CHANGES_REQUIRED` on the ten-file readiness bundle (manifest `56fdd8faf97bc449695e2a347213b340be158f0480e84932f5a119dc9846a052`). Review scope: readiness and evidence-binding code, not model scores. The process has exited and its report is retained; that generation lacks a recorded runner EXIT/COMPLETE chain. It is not an approval.

Eight findings cover false readiness from hand-off status, missing canonical receipt hashes, insufficient reconstruction validation, unrelated-plan review acceptance, incomplete K0 provenance, merged QO/PT evidence, incomplete Docker identity, and unenforced formal scope flags. Earlier claims that all such paths were already closed were too strong. Commits `efc3e70`/`a7f4a76` are partial repairs only. `51475db` adds full restart-command equality, retained configuration checks for all training runs and false scientific/test scope enforcement; 29 targeted checks passed. `dc9b9c9` adds per-control/seed strong readiness validation (14 fixture tests); `26ee084` rebuilds K0 provenance, scores and checks at consumption (6 fixture tests). Actual completed 0.8B K0 v2 generation and consumption reconstruction exited 0: six checks, 95 inputs; bundle `bf52cbe391b619f6ec5dc1f993ad89a5cf4feb3ebdb1338aa88ac1daf39571eb`. Parent independently rehashed all bound inputs/checks with no mismatch. This is dev/calibration engineering evidence only. Managed Astra agent `/root/astra_repairs_v2` was assigned a new 25-file code bundle (both managed responses only acknowledged rules: NOT_REVIEWED; detached CLI fallback launched at 01:14 UTC with actual child PID 2582149, heartbeat and terminal writer), manifest `5702e521e94229b191a8ec01a973d81e970b93355f6e685f70c2ddba747bf334`. The CLI fallback completed with exit 0 and verified output hashes; substantive verdict remains **CHANGES_REQUIRED** (review SHA `ddf12104921ccb7aa96972290a11bf768c40082ec52c89607ca53e5240fe40d0`). Original F1/F2/F4/F8 bypasses are closed; six remaining findings concern actual tensor reconstruction, Python import identity, retained effective Docker config, target identity, source/terminal scope and forbidden-file read order. Repairs are in progress; no independent PASS exists.

Formal release still requires actual restart receipts and CPU reconstruction, per-model K0 evidence, exact control/seed plans and independent review; candidate selection remains development-only and test access requires separate admission. Negative outcomes will be reported without changing registered thresholds.

## Recovery evidence blocker

The Base K1 restart completed on NPU with exit/release/supervisor code 0 and its full Docker command matches the strengthened validator. Its old CPU reconstruction exited 1: training checkpoint retention (`keep=2`) removed the original step2200 path. The prelaunch-pinned `SOURCE.pt` copy remains present with matching SHA256 `9310631fda3c4efb209136b0d114002278e0657dc6b494c2cc0936604cbea57b`. Numerical CPU reconstruction is therefore not accepted yet. The original path will not be backfilled. A source-retention validation contract is being prepared for independent review, or a new restart experiment will be required. Base evidence cannot stand in for QO/PT evidence. R0 inference has already followed the released restart asynchronously.

Future control CPU preparation now pins the strengthened validator (`225e1c2`; 8 entry and 4 queue tests passed). New CPU control queue `control_resume_cpu_queue_20261101_v2` is active on host175 (PID 2683421 verified), both jobs waiting for restart, interval 600 seconds. Old idle controller was safely superseded; frozen old evidence is retained. The retention proposal is not integrated into either validator or queue.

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

The repository now also provides the stable [latest reference-baseline file](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md): all 58 original protocol panels plus the six accepted incremental units, upstream comparisons, JEVal full/valid denominators and Open-Jev OOD results. Its restoration on 2026-11-01 changes no measured values; the fixed scope remains 36 result-bearing units and two blocked Open-Jev×JEVal units.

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

## Execution priorities and decisions

1. Chip4 successor restored in a new verified controller generation; continue its queued successors and preserve ownership evidence.
2. Complete substantive F1–F8 repairs with adversarial production-path tests; freeze a complete new source/validator bundle for independent review.
3. Continue the existing Qwen3.5 <10B queues and asynchronous ordered CPU reconstruction and comparisons. Do not serialize NPU execution behind reporting.
4. Once eligibility and selection are complete, compare the candidate and same-backbone baseline on the exact registered test population, with literature-specific formulas/denominators separated. Publish only independently verified results.

No new owner decision is required now. Scope expansion, business-goal changes or preregistered metric changes would require a decision. There is no compute budget cap and no production-business integration in scope. Model inspections share one persisted 600-second window across agents; background dispatch operates independently. Milestone summaries refresh this page; process documents stay local and are archived every three days.
