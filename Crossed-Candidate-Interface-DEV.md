# Crossed candidate interface: synthetic DEV v1

**Registered protocol; 9B exploration completed, confirmation remains a separate diagnostic.** This protocol tests whether decisions change when candidate position and output-code assignment vary independently. The existing local TEST codebook couples candidate identity, position and code, so its observed concentration cannot identify the cause. This diagnostic addresses survey defect 1 (reading definitions versus names) and defect 6 (position sensitivity); code-mapping sensitivity is this report's diagnostic extension. It does not establish business competence, publisher-native equivalence or training gains.

The unconstrained optimum is a deterministic parser with a synonym dictionary and table lookup, achieving 100% on these synthetic semantic fixtures; direct name/code lookup solves both direct controls. A constant classifier can be perfectly invariant while wrong. Therefore every invariance comparison has a paired target-change discrimination counterpart. Randomized meanings across groups prevent a single fixed name-to-definition table from solving all groups, but generator-grammar shortcuts remain possible.

## Frozen population and interventions

Seed 20261104; candidate counts K = 28, 77, 151. Each count has eight independently sampled groups with randomized meanings and two distinct targets. Groups 0–3 are exploration DEV and 4–7 confirmation DEV; all requests for a group stay in its split. The split holds out groups, not rule families. Freeze the exploration recommendation before seeing confirmation outcomes.

Each group has semantic, direct-name and direct-code tasks × two targets × two position conditions × two code conditions (24 scored requests), plus four null-input requests. This gives **672 requests per model** (576 scored, 96 null), or **2,688 behavioral forwards** across Qwen3.5 Base 0.8B, 2B, 4B and 9B. Numerical admission forwards are additional.

Position 0 is canonical name order; position 1 rotates by floor(K/3). Code 0 maps code j to candidate j; code 1 maps code (j+floor(K/2)) mod K. Codes are the first K uppercase strings that round-trip as one common token across all four actual tokenizers; both transformations are bijections without fixed points. Semantic and direct-name inputs remain unchanged across the grid. Direct-code input changes with reassignment and is a copying control, excluded from semantic causal claims. Null input has no unique correct answer; it measures preference for this menu and prompt, not error or OOS performance.

## Registered measures and decision rules

Report pooled numerators and denominators separately by model × K × split × task and each position/code condition. Map output codes back to semantic candidate IDs. Position agreement compares (p0,c) with (p1,c), pooled over code conditions, targets and groups; code agreement compares (p,c0) with (p,c1), pooled over positions. For each edge also report **paired joint correctness**, the fraction of pairs with both outputs equal to their gold candidate. Aggregate accuracy is not consistency.

For target discrimination at fixed position and code, report both the fraction of changed predictions and **target-change joint correctness**: both target outputs correct. The latter is the primary discrimination endpoint. Report null and scored concentration separately: modal semantic-ID, code and displayed-position fractions, with numerators and denominators, per condition and pooled. Concentration alone cannot identify a causal mechanism. Also report descriptive accuracy interaction in percentage points: accuracy(p1,c1) − accuracy(p1,c0) − accuracy(p0,c1) + accuracy(p0,c0).

Per K/split/task there are 32 scored requests, 16 position edges, 16 code edges and 16 target-change pairs; null has 16 requests per K/split. Optional descriptive cluster bootstrap uses groups, seed 20261104 and 2,000 draws. Four groups per split is very small; report counts and label findings exploratory. No significance testing or aggregate model ranking is registered.

A provisional interface is eligible for a larger DEV investigation only if **every confirmation K cell** meets all of these prospective screens:

- Semantic accuracy ≥ 0.75 (≥ 24/32).
- Semantic position and code paired joint correctness each ≥ 0.75 (≥ 12/16).
- Semantic target-change joint correctness ≥ 0.75 (≥ 12/16).
- Direct-name and direct-code accuracy each ≥ 0.875 (≥ 28/32).

Failure calls for inspection of the implicated control, not threshold relaxation. Exactly 0 or 1 rates, identical cell metrics and missing samples require bounded evidence review. These screens do not establish business performance or authorize TEST or training.

## Numerical status and limits

Independent CPU reconstruction and parent acceptance passed persisted numerical equality: 576 saved forward arrays across four models and 48 synthetic DEV inputs per model matched exactly over the full vocabulary, including candidate reconstruction. This checks saved operands; it does not independently rerun model forwards or prove device provenance. It establishes no behavioral result, generalization, training gain, endpoint equivalence or TEST admission. 9B behavior completed 672/672 with runtime and host EXIT 0 and chip 7 release. CPU reconstruction passed for retained restricted logits, softmax, argmax and receipts; it does not independently rerun forwards. Exploration semantic accuracy at K=28/77/151 was 18/32, 8/32 and 8/32; no K passed the full screen. The frozen exploratory decision is negative for the unchanged interface and permits registered confirmation as an independent diagnostic under the unchanged protocol. No confirmation result is claimed. 0.8B started on chip 7; 2B/4B are queued, with automatic continuation in preparation only.

The frozen execution contract is batch size 1, float32, HF32 off, maximum length 8192 without truncation, full-candidate joint softmax, first-index ties, one final-position forward and zero reasoning tokens. Any changed prompt, threshold, generator or adapter requires a new version and fresh confirmation groups; no TEST re-ranking or tuning. Definition-order and all lexical effects are not isolated. The separate existing `nga-full-candidate-codebook-v1` TEST protocol and its metrics remain unchanged.

Source of the prospective protocol: `large-candidate-interface-dev-20261104-v1/PREREGISTRATION.md` (frozen local preparation). Numerical acceptance: `numerical-npz-sol-20261105-v1/RESULT.json` and `PARENT-ACCEPTANCE.json` (local review).

Status sources (2026-11-05 02:42 UTC): Ceph `interface_cpu_continuation_20261105_v1/digest.md` and `FROZEN-EXPLORATION-DECISION.json`; local `interface9b-exploration-sol-20261105-v1/ANALYSIS.md`. The frozen decision binds exploration and reconstruction SHA-256 hashes; process artifacts remain local or on CephFS.
