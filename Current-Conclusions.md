# Current Jev experiment conclusions

Updated: 2026-11-01 UTC; runtime snapshot 03:14 UTC. Latest conclusions are maintained here; superseded chronology is archived locally. Historical metric values and definitions are unchanged. [Current status, decisions and next plan](https://github.com/chaosxingxc-orion/nga/blob/main/proposal/09-status-decisions-next-plan-2026-11-01.md).

## Current position

The fixed reference scope has 36 result-bearing units out of 38; Open-Jev-2B/9B × JEVal remain blocked/null. Coverage is not blanket acceptance. The [latest baseline file](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-BASELINE-LATEST.md) preserves protocol splits and historical audit limitations. No new candidate test gain is admitted.

The bounded 03:14 snapshot observed three training and five inference containers, with no watchdog failure/stall flags. Row-wise K2 seeds2/3 were at 1,356/1,298 of 3,116 steps; 4B K1 seed2 completed with exit0 and its inference followed, while seed3 reached 2,460 steps. Six first-wave candidate inference streams and 0.8B K0 each have 148,542 records; this is workload progress, not test sample size. 2B K0 reached 46,198 records (31.1%). Engineering QO seed2 completed at 01:46:46 UTC with exit0 and automatically handed off to inference; PT seed2 has also handed off to inference; PT seed3 status is maintained by its queue. Formal target plans and admission remain incomplete. Container residency does not prove sustained utilization.

Development comparisons remain: decision-v7 (n=1,264), K0 58.3861%, K1 82.9114%, shared K2 83.0696%; transfer-v4 (n=656), K0 60.5183%, K1 64.1006%, shared K2 62.9573%. K1−K0 paired 90% intervals are [22.1519, 26.9778] and [0.2287, 7.0122] pp. Shared K2−K1 intervals are [−0.5934, 0.9098] and [−2.5915, 0.2287] pp. Shared K2 does not establish superiority and its transfer point drop exceeds the registered 1 pp limit. Seeds2/3 are averaged per question; they do not double sample size. These are development findings, not test or business gains.

Efficiency remains incomplete: the02:32watchdog digest shows60-minute AICore means83.0%–94.7% on chips0–5, but58.7%/49.6% on row-wiseK2 chips6/7 (six samples per chip). At02:41, those K2 runs delivered0.241/0.232base questions/s/chip, one chip each. HBM usage14.5/14.4GiB is not reserved memory. Per-question forward/backward and scalar synchronization are a code-based bottleneck hypothesis, not a measured cause. A batching performance change requires same-sample loss/gradient equivalence within the registered noise floor before replacing frozen runtime code.

## Recovery and review boundary

The old Base step2200 CPU reconstruction failed after checkpoint pruning; its failure is preserved. A new registered step3000 restart retains the original 20-step/3-replica contract and is queued behind chip1 R0. Its fixed-image CPU structural check passed, and all 33 frozen dependencies rehashed consistently; actual restart and numerical reconstruction remain pending. Automatic CPU reconstruction handoff is now deployed: host175 PID `3076653` was verified against its actual command; `base_retained3000_cpu_queue_20261101_v4` is waiting_restart, checking every 600 seconds. It requires actual exit/release before fixed-image CPU-only reconstruction. Thirteen related tests passed. The fifth review found an additional pre-execution validation gap; repaired code now runs in a fresh generation, with source repairs subsequently passing the scoped v7 review below. Numerical reconstruction remains pending.

Second-round Astra verdict remains CHANGES_REQUIRED. Repairs now have 53 fixed-image CPU tests, a verified 124-file source snapshot, 30 related CPU tests, a real retained-container configuration check, and a fresh source-verified K0 generation/consumption with exit0 (95 inputs, six checks; dev/calibration only). K0 bundle SHA: `8f97ec9e559830cf62f9ec15e064cce959a42ee65b7ca66a56a3835efb8f7810`.

The fourth-round 108-file code-repair review completed through the disclosed read-only CLI fallback, exit0 with output hashes verified. Verdict **CHANGES_REQUIRED**, review SHA `94117950ad68821696e7337fc36021899ac0b0e5dd2f5357cd38213e57a2b2c9`. Original target-identity and scope counterexamples closed; five findings remain: outer helper bytecode bypass, subordinate forbidden reads, incomplete retained effective Docker configuration, weaker CPU handoff identity, and missing successor helper in the review bundle.

Repair `2a2035c` addresses source execution and nested read boundaries, including exact checkpoint location. Seventy fixed-image CPU tests passed, actual retained test container exit0, all294source hashes matched. A prior fixture-interface failure remains preserved. `388cbcc` adds shared CPU/NPU effective-container policy, healthcheck/resource/runtime/init/environment checks and actual daemon-default normalization. Real retained CPU and NPU positive smoke passed; 81 fixed-image tests passed with actual exit0 and matching source hashes. New Base v2 and control v4 CPU generations were deployed at02:17UTC after exact-process/no-worker checks; prior evidence was preserved. Independent acceptance remains required.

QO/PT CPU reconstruction queue v6 now uses the repaired pre-execution validator. The prior idle controller was checked to have no worker before replacement; new host175 PID `3077221` was verified, both jobs waiting_restart at 600-second cadence. Frozen old evidence and NPU execution were preserved.

Queues and CPU analysis stay asynchronous; model inspection uses a shared approximately 600-second window. Next work is completion and verification of automatic CPU recovery, substantive independent review, complete target plans, development selection, then admitted same-test reporting. No additional owner decision is currently required; existing scope, thresholds and out-of-production boundary remain in force.

The control development-report queue now uses the source-verified report generator (`6e44272fefd6fdab21540c39fd84f105386e54cfe9fd9c01a38f41fb46c3cd78`) in `control_cpu_reports_20261101_v2`. Old controller had no worker, launch intent or report before replacement; new local PID `2633925` was command-verified, all three jobs waiting for inference. Existing historical reports are unchanged; formal aggregation still requires independent source reconstruction.

PT/R0 report queue has also moved to `pt_r0_cpu_reports_20261101_v3`, manifest `19b6f3b022b3a32cfba2c0ec1203a2bdc9d6a9aeb08371f2d7c4fa077cdc14a5`, actual local PID2643074 verified. Three jobs wait for inference; seven PT-consumer and21report-queue tests passed. The report generator is the version that reproduced all seven historical development reports. Main CPU selection queue is now v11, pin `83cdee3edfdc0d5b565b3823055161063cf627a57a809874f468db55a52b714d`, actual local PID2649053 verified. Ten historical completions were inherited with hashes and provenance, not relabeled as newly validated; six jobs wait for reports and ten for inference. Pending report jobs use the latest generator; formal aggregation still requires source reconstruction.

PT formal-preparation automation now includes `fresh-instruct-k0-prechecks`: after the instruct K0 report succeeds and its hash is verified, the existing precheck tool rebuilds the six checks against that exact instruct base. New CPU queue `pt_r0_cpu_reports_20261101_v4`, pin `58e08d4b592830769007dc3fd725a165cbf71156d091935b71b47967ed9ade88`, actual local PID2678295 verified. The idle old controller had no worker, intent or output before replacement. Three original tasks wait for inference; the new task waits for the baseline report. No precheck result or formal approval is claimed. Dependency mapping confirms Base K1 still needs real CPU recovery reconstruction, QO needs its own recovery/reconstruction, and PT additionally needs instruct K0 checks. Existing engineering generations retain their original status.

## Final-evaluation source identity

A separate production-path probe found that the previous final-closure check accepted a preloaded `r3_final_metrics` object claiming the exact frozen path. Repair `e0f7277` compiles verified bytes and unifies local module identity across adapter/transaction/log/admission; fake modules and malicious unchecked-hash pyc are regression probes. Fifty related tests passed; a new 41-file closure imported 29 runtime modules on CPU without data/scoring. Manifest: `8bb413901b01cb389a658bdde3dcfce072382075aa3529d76c35e5e29355f1a9`. It remains non-deployable and independently unreviewed. The separate final-source review completed with CHANGES_REQUIRED (SHA `69d5ab37615d0a0d2a73d76f189f2023258f04b030dbc42195a140b716e3f98e`): driver bootstrap/export and supervisor admission still escaped to ordinary bytecode loading. `2f13906` repairs those paths;25related tests passed. Existing frozen closures are not relabeled. New v2 closure contains41files and imported29modules on CPU, manifest `90a3f779e4aaa49f4f095d148b42cb392f0f3f269aba143cd9ca01e6e25a8528`, still non-deployable. Real scorer recovery validation remains required. The previously queued probe used an older closure; new `dev_scoring_recovery_20261101_v2` now binds the current v2 closure, preserving8native dev records, chunk2, 1e-3nats tolerance and reference→SIGKILL→resume protocol. Commit162ef1d makes probe/launcher helper loading source-only;31related tests passed including hostile bytecode counterexamples. Actual host175 successor PID3054827 was verified, waiting for the same chip3 predecessor release. Old idle controller was safely replaced without altering historical evidence. Execution SHA `90b88f7e37cadc4d3e31294183cc9a8c10525f2dcc8b94163351fb4a414ee314`. This supplement is newer than the v6 bundle and was included in v7 and passed its scoped source review; real recovery remains pending.

The combined fifth review completed with **CHANGES_REQUIRED**; all 410 payload hashes matched. Review SHA `a5864dcd89400a4bac1f82f064d0dc8de7e739d55331cdb77b58c7e909a9719b`. Earlier bytecode, nested-read and final-bootstrap counterexamples closed in exercised paths. Three remaining findings concern execution of an unverified prepared CPU controller, symlink bypass in the launcher's separate review reader, and omitted CPU mount propagation. Current source now validates ownership/inventory/current hashes before executing the checked bytes, rejects unsafe content paths, and enforces rprivate mounts. Fourteen CPU handoff tests, 12 formal tests and four read-boundary tests passed; expanded fixed-image regression exited0: 108 collected, 96 passed and 12 skipped because their source fixture was not mounted. Skips are not counted as passes. All294frozen/current source hashes match and actual retained container exited0. The first generation failed due to a wrong test filename and remains preserved. At02:32UTC, Base v3/control v5 replaced idle old controllers after exact-process/no-worker checks; actual new commands and waiting_restart digests were verified. Independent code review and numerical acceptance remain pending.

Independent source reconstruction completed all seven development reports with exit0 and identical full JSON/hashes. Original report and historical-terminal hashes were independently rechecked unchanged. Historical outputs are preserved, and no candidate test data is read. Three managed handoffs returned acknowledgements only, so they are not reported as completed work; necessary repairs and synchronization continue in the main session.

The 12 fixed-image skips were separately executed on the host: four final-closure and eight final-admission tests passed. Sixth independent review completed: all417payloads verified, review SHA `c14b5f5f700e46049e8501c8280a87ab42403fff24ea96f26d0a7cd4ade6652b`, CHANGES_REQUIRED. All three original v5 counterexamples closed; one launcher source-reader boundary still omitted the shared path guard. Existing production call chains reject those paths, so this was not a demonstrated launch bypass. Commit1892efc applies the shared guard and updates the CPU policy pin;61related host tests passed with zero skips. The latest reader repair now runs in Base v4/control v6 after exact-process/no-worker checks; actual host175 PIDs3076653/3077221 were verified, both waiting_restart. Seventh review combines it with162ef1d over422frozen files, manifest `6276edd8bb3142200541b336717503e5bb4f09612ea54a0facce108612000306`; v7 completed with exit0 and **PASS_WITH_SCOPE**, review SHA `fb18607bdfdcaa81bc73e3cac9d9aeff0eb8e41dfcb617fb5ef25e637642ceea`, no blocking defect in bundled source scope. Independent probes covered reader boundaries,11prepared-controller mutations,28propagation mutations and source-only recovery helpers. Parent independently verified reviewed hashes against current source and both deployed CPU queue closures; the review’s undeployed wording refers to its earlier snapshot. This does not approve real numerical recovery, formal plans or candidate test gains. This uses the disclosed monitored CLI fallback because managed handoffs did not execute.

K2 efficiency candidate f756f52 defers per-question loss scalar transfer until step end while preserving forward/backward and dropout order. Three fixed-image synthetic CPU tests passed (no skips), with exact loss/gradient/RNG/call-order equality and unchanged K1 path. A real paired NPU benchmark is frozen at `k2_deferred_sync_benchmark_20261101_v2`, pin `691269c4964fdb9ad51dda470e015789fdc0df92ed8ecd53b3bbe55373a8e0d6`:3warmup+10measured pairs, ≥60seconds, exact gradients/loss, per-chip throughput/reserved memory, ≥1.05×speedup required to retain the candidate. It performs no optimizer updates and covers initial-LoRA fixed training steps only. No speedup is claimed. Commit0601db4 adds retained detached resource execution, exact-container observation and marker-required success; four lifecycle tests passed. Full execution generation `k2_deferred_sync_benchmark_20261101_v3` has SHA `52648b63e63d352b01ef57d5519ef87951919f85353aa4b956aca45275636bb9`; successor pin `e0484cb9709940686292293536aed46213426325534597c07c785428bde20434` is prepared behind the chip3 scorer recovery but not activated. The 23-file independent review completed exit0 with verified output hashes: CHANGES_REQUIRED, review SHA `17d77a3f9a25c62de7a85638ed16ef56c565fa40e84b870c5519daeea64054c6`. It reproduced unbound container identity at release, incomplete shm/ulimits/device validation, and conflation of supervisor failure125 with container exit0. Further fixed-image CPU orchestration completed11tests with zero skips, matching frozen hashes and actual retained exit0 (`k2_benchmark_orchestration_cpu_20261101_v2`). Tests exercise28reference/candidate calls, warmup exclusion, per-chip metrics, gradient-mismatch rejection and terminal/release validation; timing/model are synthetic, not NPU performance evidence. First generation correctly rejected its `/test` mount; preserved failure, reran under `/validation` without weakening production guards. These added tests postdate the current review bundle.


Repair milestone `13b3855`: all three K2 execution findings are addressed in source; 29 host CPU regression tests passed, including release crashes on either side of the ledger write and forged recovery identities. The repaired fixed-image suite subsequently passed all34tests, zero skips, with13frozen file hashes verified and actual retained container exit0 (`k2_benchmark_repair_cpu_20261101_v2`). Its first attempt omitted the original trainer fixture and failed3tests; preserved, then rerun with the exact pinned fixture and unchanged production code. This supplemental run postdates the v2 review bundle. Actual fixed-image training-input preflight exited0 (retained Docker also0):13steps,130base questions,160augmented examples,max length1,036tokens,21frozen dependencies; no model weights or NPU. New immutable execution v4 SHA `bb1dbfef4584d53f88d71e5f53fea4159714762ff1a9339888970751f909bc0d` and successor v2 SHA `0a18f3f865c94058483d32e16f19b0dcfbb9e9e38de596790cd44ce94b6ba2dd` verified, not activated. The29-file v2 review completed exit0 with verified outputs, CHANGES_REQUIRED (SHA `b75809f6ca1dde7a5d785d6417e2475da6fe0cb7ab74f8edac3679659b68af51`): a same-name running replacement observed after entry validation escaped the inventory scan. Other configuration/recovery/exit-code repairs passed its probes. Existing NPU queues continue. No real NPU speedup or trained-trajectory equivalence is claimed.


Follow-up `176c666` removes the name exemption during release and revalidates identity, terminal state and device holders under the ledger lock and before writes. Actual supervisor→release regression rejects the reported interleaving without releasing ownership or recording completion. Fixed-image37tests passed, zero skips,13file hashes verified and retained Docker exited0. New benchmark v5 execution SHA `1ae7944ec5d07d1f1c6a94384b364e348ce500ebf297e2876623115f40393147`, successor v3 SHA `309f5634a49cbb330d1c9fe8666ad928dd29dcbacd383d18b1ce98387501dfbd`: verified; activation followed the review below. Independent v3 review completed exit0 with all output hashes verified: **PASS_WITH_SCOPE**, review SHA `fe2c68253dcfc881d5ca75d59a7a0ef90d8a0c036765290a9b8559f5c209775d`,27-file manifest `7ad10eeffba29778b8241c5787f4ae79c1e3c22619c494cf61f8db62c554c55e`. Fresh actual-function probes rejected same-name replacement, commit-boundary identity replacement and a new live holder with no ledger/proof mutation. Its sandbox lacked a usable temporary directory, so unittest setup failed; it did not independently reproduce the37-test image run. Current/frozen/reviewed tools were hash-matched before activation. Successor v3 is now live on host175, actual PID3250629/command verified, waiting_previous_release behind chip3 scorer recovery. The benchmark container has not started; released-resource handoff is script-driven. Stale preparation evidence was replaced; old input preflight is explicitly historical. Serialization assumes cooperating resource-lock users; this is not an OS-atomic transaction against unrestricted external Docker administrators. No NPU performance or scientific acceptance is established.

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
