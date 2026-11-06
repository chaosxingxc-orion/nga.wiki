# Qwen3.8-27B first-update fixture

**Accepted: actual four-chip first-update engineering evidence.** Independent Astra review passed; main reproduced190 independent checks and four verifier replay/rejection cases. This establishes one actual forward/backward/LoRA update and checkpoint, not quality improvement, ordinary training performance or resume equivalence.

| Evidence | Accepted result |
| --- | --- |
| Runtime | Server175, physical0–3, image8190; FSDP2 compute bf16, LoRA r8/alpha16, batch4/micro1/length256, lr1e-5 |
| Actual update | Finite losses and participating-gradient guards; globally nonzero text LoRA gradients;992 changed local adapter shards per rank,3968 summed local shards |
| Frozen parameters | Exact before/after frozen-byte equality supported by source-bound runtime comparison receipts |
| Sharding | Each rank94 FSDP units; checkpoint DTensors sharded over fsdp=4; frozen base bf16, adapter/master storage fp32 |
| Checkpoint | Each rank has model/optimizer/extra/data files at step1, scheduler and RNG metadata; controlled stop at1 with horizon2, resume disabled |
| Lifecycle | Retained container exit0 at21:49:42 UTC; exact phase/controller terminals agree; guarded four-chip release at21:50:20 UTC |

Run: `qwen38-first-update-fsdp-set-retry-20261106`; retained container `7a998b18fa53f83166138389ce776fdd2a6720471f40fae51efc9db90bfd5328`. The historical4096-row engineering SFT fixture differs from decision-v7 TRAIN. Sampler seed0 and engine seed42, reference prompt truncation and all frozen workload mechanics remain as preregistered. This is not a27B benchmark result.

| Rank | Loss | Instrumented input tokens/s/chip | Reserved / peak GiB |
| --- | ---: | ---: | ---: |
| 0 | 1.775000 | 5.026901 | 24.017578 |
| 1 | 3.276172 | 3.955643 | 25.603516 |
| 2 | 1.577211 | 5.128334 | 25.603516 |
| 3 | 1.711458 | 5.047366 | 25.603516 |

Chip count4. Batch timers include one-time parameter comparisons and validation, exclude checkpoint serialization; ordinary training speed and speedup remain unknown. Norm15.070361 is pre-clipping; no separate post-clipping norm was recorded. Identical distributed norm/global counts are expected collective results. Each rank has220 unused vision adapters.3968 counts local changed shards, not distinct global adapter tensors.

Gradient and frozen-equality predicates are accepted runtime receipts bound to reviewed source, not independently replayed tensor snapshots. Checkpoint file/structure completeness is not tensor-integrity or restored-state verification. No second update, bf16-noise equivalence, resume equivalence, DEV/TEST benefit, new release or current allocation authority is claimed.

The first attempt failed before sharding because VERL indexed a set of wrap-class names; its failure/release evidence remains preserved. A candidate-local assertion correction, five focused tests and independent source review preceded this separately named retry. Existing model/data/image receipts were reused.

[Preregistered protocol and dated correction](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-QWEN38-FIRST-UPDATE.md) · [Accepted source inventory](https://github.com/chaosxingxc-orion/nga/tree/main/tools/qwen38_first_update) · [27B inference findings](Qwen38-27B-Engineering-Forward) · [Current conclusions](Current-Conclusions)

Independent verdict SHA256 `503366286335af0e2feea17a483f8dde128164f2e4eff8c48fa116a7a14dbfc1`; finite evidence snapshot `05a7b9adfb220a4b4993d92f460e05defb34804a0e4aa0bdffd57f10724b5faf`. Process evidence and replay scripts remain local under the fixed release's `science/qwen38-retry-result-analysis` and `science/qwen38-retry-result-review` tasks.
