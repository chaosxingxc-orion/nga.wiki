# Kev documents/devtools 公共 TEST 基线

更新：2026-11-07。四规格 Base × 两个公共 TEST 共8格均已有相应范围的接受结论；本次新增的六格已经独立复算与Astra审查，先前0.8B读数保持不变。下表是实际正确数，不是推理进度。Instruct八格属于另外的未完成队列。

[本次精确结果与17项限制](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/KEV-FIXED-BASE-TEST-2026-11-07.json) · [独立审查结论](Kev-Six-Cell-Review.json) · [原0.8B结果及原有限制](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/KEV-FIXED-BASE-TEST-2026-11-05.json)。机器文件按审查交付字节复制；其中publication_performed=false记录审查者未亲自发布，本页由主协调者发布，不改变该历史字段。

此前0.8B devtools的748个布尔预测全部为false，完整1073题正确467，release1071子集正确465；454对中仅1对两边均正确。此负面结果及原先验收范围继续保留。2026-11-05曾更正早期未完成审查被写成放行的状态；旧失败过程由Git和本地/Ceph证据保留，不沿用到现表。


Independent Astra review accepts the following six actual saved public TEST cells for scoped descriptive publication. Prior0.8B references remain unchanged. This acceptance does not qualify models, pass a gate, select on TEST, or establish training superiority.

| Public TEST / metric | 0.8B prior accepted | 2B accepted scoped | 4B accepted scoped | 9B accepted scoped |
|---|---:|---:|---:|---:|
| documents / correct/n | 606/936 | 694/936 | 751/936 | 775/936 |
| documents / accuracy | 0.6474358974358975 | 0.7414529914529915 | 0.8023504273504274 | 0.8279914529914529 |
| documents / brier | 0.5523004123476688 | 0.3646749654819944 | 0.3185198794374972 | 0.27380981148452505 |
| documents / exact_nll | 1.2025893622906914 | 0.7394050531250804 | 0.6971775930915054 | 0.586922901603745 |
| documents / ece10 | 0.16238988145931485 | 0.08747255201890727 | 0.1063809605424314 | 0.08235398512082037 |
| documents / changed / pairs | 301/395 | 327/395 | 345/395 | 364/395 |
| documents / both-correct / pairs | 152/395 | 230/395 | 271/395 | 288/395 |
| devtools / correct/n | 467/1073 | 539/1073 | 555/1073 | 606/1073 |
| devtools / accuracy | 0.43522833178005593 | 0.5023299161230196 | 0.5172413793103449 | 0.5647716682199441 |
| devtools / brier | 0.6760468289650478 | 0.6537799300687993 | 0.6396027499146111 | 0.6094172079397701 |
| devtools / exact_nll | 1.178862903562845 | 1.2175664258821857 | 1.2157341942772883 | 1.1125409407119489 |
| devtools / ece10 | 0.20051144800402956 | 0.1565962530060289 | 0.2591936438284761 | 0.24134496378239248 |
| devtools / changed / pairs | 12/454 | 204/454 | 119/454 | 135/454 |
| devtools / both-correct / pairs | 1/454 | 112/454 | 51/454 | 68/454 |

Primary devtools uses1073; the following subset uses1071. The454 frozen pairs remain attached only to full1073.

| Devtools release-ID subset1071 / metric | 2B | 4B | 9B |
|---|---:|---:|---:|
| correct/n | 538/1071 | 553/1071 | 604/1071 |
| accuracy | 0.5023342670401494 | 0.5163398692810458 | 0.5639589169000934 |
| brier | 0.6540567570437849 | 0.6405716356068074 | 0.6104253302269754 |
| exact_nll | 1.2185353869253885 | 1.2174778806576974 | 1.1142871936381968 |
| ece10 | 0.15687342644144037 | 0.26013651615502503 | 0.24208779413774612 |

Only zero-based682/744 are excluded; both are retained in primary pairs28/29 under earliest-unused ordinal mapping. A shared1071 denominator does not make the native endpoint equivalent.

| Publisher native trained Kev-0.8B context | documents docs1_test | devtools devtools_test |
|---|---:|---:|
| n | 936 | 1071 |
| acc | 0.8514957264957265 | 0.6367880485527544 |
| brier | 0.24396285379541005 | 0.44233104950881036 |
| ece | 0.07104812104520286 | 0.08469318585511698 |
| exact NLL | unavailable / not published | unavailable / not published |

Native numbers are published context at T=2.3510958125672174, with trained LoRA/pointer head, key-plus-description interface and false/no-first order. Local Base uses adapted labels and T=1. No matched subtraction, training-gain conclusion or significance claim is approved.

| Descriptive control | Documents: correct/n; Brier; exact NLL; clipped NLL; ECE10 | Devtools: correct/n; Brier; exact NLL; clipped NLL; ECE10 |
|---|---|---|
| constant_first | 296/936; 1.3675213675213675; +infinity (640 zero-gold probabilities); 14.169754418424896; 0.6837606837606838 | 451/1073; 1.1593662628145387; +infinity (622 zero-gold probabilities); 12.012927633346383; 0.5796831314072693 |
| uniform | 296/936; 0.8389304368471036; 1.8992775862683873; 1.8992775862683873; 0.15516975308641975 | 451/1073; 0.5945834997559136; 1.006922119133103; 1.006922119133103; 0.014900368348644211 |
| TEST_majority_oracle_by_schema | 302/936; 1.3547008547008548; +infinity (634 zero-gold probabilities); 14.036912970752162; 0.6773504273504274 | 500/1073; 1.0680335507921714; +infinity (573 zero-gold probabilities); 11.066571597921987; 0.5340167753960857 |

All three deterministic hard controls have changed0/395 and both-correct0/395 for documents; changed0/454 and both-correct0/454 for devtools. TEST-majority is label-informed and nondeployable. One-hot exact NLL is infinite; the finite diagnostic uses probability floor1e-9.
Uniform independent random-draw expectations for documents: accuracy=0.1610695631528965, changed=0.8539943741209565, both_correct=0.024307001093920925.
Uniform independent random-draw expectations for devtools: accuracy=0.40541650024408643, changed=0.5896790434235368, both_correct=0.19005476639995206.

| Required adverse result | 2B | 4B | 9B |
|---|---:|---:|---:|
| Documents bank-account issue correct/n | 15/48 | 12/48 | 16/48 |
| Devtools changed /454 | 204 | 119 | 135 |
| Devtools both-correct /454 | 112 | 51 | 68 |
| Devtools errors / accepted at confidence>=0.99 | 0/1 | 1/26 | 3/111 |
| Documents errors / accepted at confidence>=0.99 | 7/213 | 23/401 | 12/459 |

Devtools4B/9B each predict false on150/150 code-review and150/150 flaky-test questions; each task has150 distinct logit vectors and changed0/75, both-correct0/75. Every shown devtools Base size has Brier and exact NLL worse than uniform. The0/1 selective error result is not calibration evidence. Zero-support recall remains null for3 document and8 devtools task-qualified classes. Full zero/perfect/small-n/support operands accompany the machine supplement.

| Devtools descriptive both-correct transition | Lost | Gained | Retained correct | Retained incorrect |
|---|---:|---:|---:|---:|
| 2b to 4b | 89 | 28 | 23 | 314 |
| 4b to 9b | 10 | 27 | 41 | 376 |
| 2b to 9b | 88 | 44 | 24 | 298 |

Transitions are descriptive frozen-pair counts; no independence assumption, p-value, confidence interval, causal claim or monotonic scaling claim follows.

## Mandatory limitations

L01. **Acceptance scope.** Accepted only for descriptive publication of these six actual saved Qwen3.5-2B/4B/9B-Base public TEST cells. This does not qualify a model, approve deployment, pass a research gate, establish generalization, amend a protocol, or authorize additional inference. Prior accepted 0.8B reference values and their limitations remain unchanged.

L02. **Fixed protocol and no TEST selection.** Local readout is adapted letter logits for choice and Yes/No logits for noul, at T=1, float32, HF32 off, batch 1, max_length 8192, with no truncation. No training, temperature fitting, recipe/model/seed selection on TEST, or significance test occurred in this review. Readout and model sizes are fixed by the original plans.

L03. **Populations and dependent observations.** Documents: 574 raw records, 936 questions, 395 changed-input/changed-gold observational pairs. Devtools: 900 raw records, 1073 questions, 454 such pairs. Multiple questions share records and pair memberships do not create independent samples; do not pool the two suites or present their questions/pairs as independent trials.

L04. **1073 primary and 1071 subset.** Devtools full1073 is the primary result. The separately labeled release-ID subset1071 excludes only zero-based question positions682 and744, both source ID codereviewer/cls-test/19245, raw rows570 and622. The release spec also names codereviewer/cls-test/13657, which contributes no TEST question here. Do not replace primary1073 with1071 or silently change the denominator.

L05. **Duplicate and pair mapping.** Keep both duplicate-ID occurrences. Their different requests map by the frozen earliest-unused source ordinal rule to zero-based pair indices28 and29. The454 primary pairs are evaluated on full1073 and remain unchanged. Never attach454 pairs to the1071 masked population or recompute a replacement pair set; ID-only records cannot reveal unrecorded pairing intent.

L06. **Discrimination, not causal consistency.** The pairs share a schema while both input and gold change. They are observational discrimination counterparts, not equivalence classes or minimal interventions. Changed-prediction and both-correct counts are descriptive; neither is an invariance or causal input-use result. Aggregate accuracy is not a consistency metric. Cross-size transitions do not warrant independent-pair significance or a monotonic scaling law.

L07. **Native endpoint and training differences.** Native trained Kev-0.8B reference uses LoRA and a pointer head, key-plus-description options, false/no before true/yes, a native branch interface, and shipped T=2.3510958125672174. Its training includes documents-v1/devtools-v1 training splits. Local fixed Base uses chat rendering, description-only letter options or Yes/No, true before false, and T=1. Population masking cannot establish endpoint equivalence, isolate a training effect, or support training superiority, direct matched subtraction, or paired native significance.

L08. **Native numbers are published context.** Native candidate.docs1_test and candidate.devtools_test in runs/release/kev-08b-r15.json have n936 and1071. Exact native TEST rows.json files are absent at the two release-spec paths checked; absence is path-specific. Native NLL is omitted from the release summaries and remains unavailable. Do not infer it or substitute development vectors, another checkpoint, or the publisher's parent-versus-candidate confidence intervals.

L09. **Control and NLL conventions.** Constant-first and schema-majority controls are one-hot; uniform ties choose first, as do majority ties. Exact mathematical one-hot NLL is +infinity when gold probability is zero, represented as JSON null with positive infinite_nll_count. The probability-only floor1e-9 produces a separately labeled finite clipped diagnostic. Model exact logit NLL is unfloored. Uniform deterministic hard predictions and independent random-draw expectations must remain distinct.

L10. **Oracle and descriptive additions.** TEST_majority_oracle_by_schema uses all TEST labels and is nondeployable. Schema means type/instructions/ordered keys/ordered descriptions; documents has10 groups and devtools108, including66 devtools singletons. Control conventions, schema grouping, token-length bins and n<30 flags are descriptive additions, not retroactive preregistration or new thresholds. A finite lookup table can memorize labels, schema constants can exploit priors, and random output can change often without understanding; controls and discrimination pairs expose these alternatives without proving mechanism.

L11. **Adverse collapse and calibration findings.** Publish the adverse results with the headline rows. Devtools4B and9B predict false on150/150 code-review and150/150 flaky-test questions, with150 distinct logit vectors per task and changed0/75, both-correct0/75 per task. Their overall both-correct counts51/454 and68/454 are below2B112/454 despite higher aggregate accuracy. Every devtools Base size shown, including the prior0.8B reference, has Brier and exact NLL worse than uniform. Documents bank-account issue correctness is15/48,12/48,16/48 for2B/4B/9B, versus prior0.8B17/48.

L12. **Small samples and unsupported recall.** Devtools2B confidence>=0.99 gives0 errors out of1 accepted question, not reliable calibration. Documents4B has23/401 errors at>=0.99, versus2B7/213 and9B12/459. Preserve operands for all perfect/zero, conditional, small-n and constant rates in the machine supplement. Documents3 and devtools8 task-qualified classes have zero gold support: recall is undefined/null, never0. Supported zero recall is a separate adverse result. n<30 is descriptive only.

L13. **Original completion versus reconstruction.** All six original NPU, host, generic CPU and Kev CPU terminals bind their frozen plans and exit0; original CPU summaries and service/config/parent-intent receipts are present. None of these six cells required replacement of a missing original CPU result. The analysis attempt3 and this independent review are separate later reconstructions; their terminals cannot substitute for missing historical CPU completion in another cell. Earlier failed verifier attempts are retained and do not invalidate the separately verified final per-cell artifacts.

L14. **Saved data and weights boundary.** Only candidate logits and saved request representations persist. Full-vocabulary arrays and actual historical input tensors are unavailable for independent replay. Weights were not rehashed; model identity uses the accepted PLAN weight manifest plus CONFIG, protocol, completion and every compact record. Accessed nonweight operands and tokenizer/metadata were rehashed. This verifies saved-data arithmetic and receipt binding, not hardware arithmetic, source-label validity, uncontaminated pretraining, or future performance.

L15. **Allocation and process receipts.** Concurrent jobs legitimately change the global allocation ledger. Verification uses producer-serialized embedded hashes, continuity of this run/chip claim, claim removal and the exact release/free-entry pointer, not equality of the entire before/after ledger. Fresh read-only Docker inspection confirmed all six retained containers exited0 with their image/argv/mounts. Historical PIDs/start ticks remain historical receipts, not new liveness claims.

L16. **Preregistration and source meaning.** Original frozen plans, metrics and pair lists remain normative and unchanged. Prior audit could not certify prospective devtools Wiki commit335b212; the current pinned Wiki snapshot is not preregistration. Source labels were not independently adjudicated; the native model card flags flaky-test and commit-change-type labels as problematic. Planning links documents to registry defects1,6,12,17 and devtools to1,5,9,17; these links and constructs are report-owned, not literature conclusions.

L17. **Monitoring and publication limits.** No raw experiment log was consumed or new watcher false-positive diagnosis asserted. Canonical terminals, receipts, saved records and arithmetic establish completion. The review performs no source, Git, Wiki, allocation, NPU, training or original claim-state changes. Parent may publish only the exact approved rows and limitations; the analysis draft's pending-review language is superseded only for these six pinned cells.

## Publication operands

Machine rows and exact provenance: [approved publication artifact](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/KEV-FIXED-BASE-TEST-2026-11-07.json). Independent per-cell sums/metrics: <cell>.json. Per-pair actual transitions: cells/<cell>/TRANSITIONS.json. Adverse/support/control operands: cells/<cell>/ADVERSE.json and BOUNDARY-RATE-EVIDENCE.json. Source hashes: SOURCEPINS.json. All original claims and protocols stay unchanged.

Detailed per-cell operand files remain in the review directory on the maintainer workspace and Ceph, rather than the remote wiki process history.
