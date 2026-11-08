# HelpSteer2 ordinal DEV driver protocol

**Current status, 2026-11-09 05:33 Asia/Shanghai:** all eight real DEV inference cells completed,1120 fresh forwards,zero reused,all runtime/host terminals exit0 and actual releases. Independently approved continuation service exited0 at04:50:28. CPU scoring is also complete for all eight cells: six cached scores reused, two newly computed, four CPU workers, zero NPUs, 35.348 seconds. Container, Python and shell all exited0; independent operational review passed. Six per-cell descriptive negative results are independently accepted. Whole-eight analysis is delivered and final independent scientific review is running; the two later 2B plain results remain outside the accepted scope until that review completes. Confirmation remains locked.

The frozen design is Qwen3.5 Base **0.8B and 2B**, each with four template/display-code conditions: **8 cells × 140 forwards = 1,120**. Each cell uses the same frozen **128 DEV items and 12 synthetic controls**. The remaining **372 confirmation items are locked**; their inputs, labels, rendering and predictions are not authorized for access. TEST access or selection is not authorized; prior public TEST exposure remains acknowledged. The prospective protocol selects an eligible driver only from DEV, under its frozen criteria; no driver has been selected.

The original preregistration and addendum jointly govern; the latter corrects the draft's interpretation without changing data, splits, controls, labels, metrics or thresholds. The [main-repository protocol index](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-INDEX.md) maps original paths and names to unchanged published files and their hashes. Read the [preregistration](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-PREREGISTRATION.md), [prospective addendum](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-PROTOCOL-ADDENDUM.md), [admissible scope](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-ADMISSIBLE-SCOPE.json), and [admission verdict](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-VERDICT.json) together.

For each cell, both strict argmax and expected-grade control ordering counts must reach 7/8; ties fail. Four same-response comparisons necessarily tie for a deterministic response-only predictor, including response-length-only, but a response-length/prompt-length ratio heuristic can order all eight pairs correctly. These repeated synthetic constructions do not prove definition reading or semantic generalization. Digits are ordered codes; the factorial does not swap definitions or their semantic order. The local DEV grade metrics are not the original HelpSteer2 paper's RewardBench chosen-versus-rejected publication endpoint, nor an endpoint replication. See the addendum for the exact scoring, selection, tie and claim limits.

The [numerical scope](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-NUMERICAL-SCOPE-AMENDMENT.md) has now been executed and independently accepted within its defined scope: six actual forwards, eighteen retained full-vector comparisons totaling4,469,760 coordinates, exact agreement, and72 negative controls rejected. Reuse this evidence; it does not establish semantic quality and is not repeated for each cell.

| DEV condition | 0.8B Base | 2B Base |
| --- | --- | --- |
| chat / 0–4 |140 actual forwards, released; descriptive negative result accepted|140 actual forwards, released; descriptive negative result accepted|
| chat / 1–5 |140 actual forwards, released; descriptive negative result accepted|140 actual forwards, released; descriptive negative result accepted|
| plain / 0–4 |140 actual forwards, released; descriptive negative result accepted|140 actual forwards, released; scored, science review pending|
| plain / 1–5 |140 actual forwards, released; descriptive negative result accepted|140 actual forwards, released; scored, science review pending|

### Independently accepted partial negative result

Scope:0.8B/chat/0–4,128 DEV items plus12 synthetic endpoints/eight directed control edges. Accuracy19/128=14.84375%;argmax MAE1.3203125;expected MAE0.643442665179680;normalized RPS0.151327031481673. The descriptive constant-grade2 population control is84/128=65.625%,MAE0.4453125. Gold counts10/17/84/14/3;prediction counts56/0/0/72/0;grade2 recall0/84. Saved mappings, selected logits, actual operands and receipts were independently checked.

Argmax controls:0 strict,8 ties,0 reversed. Expected-grade controls:4 strict,0 ties,4 reversed. Both prespecified>=7/8 gates fail, and argmax MAE does not beat the constant;confirmation_eligible=false. No candidate ranking, template/code causal conclusion, model-quality acceptance, or full-factorial acceptance follows. Local DEV grade scores are not original HelpSteer2/RewardBench endpoints. Confirmation and TEST remain unopened by this experiment.

The exact first-cell scientific verdict remains LIMITED_PASS_PARTIAL_DEV_RESULT__CONSUMER_CHANGES_REQUIRED. Its historical consumer findings were resolved in the subsequent independently reviewed finite repair: exact host-generation/closure binding; cached item/operand/receipt and final-result dependency validation; and approved consumer/launcher/protocol pins. The fixed launcher also passed its separate argument-position correction review. One actual CPU event now completes all eight scores, with six reused and two computed; this is operational completion, not whole-eight scientific acceptance. The accepted first result remains valid because its actual chain was separately verified. The original five-cell wrapper exit1 and separate successful audit remain explicitly reconciled; neither the failure nor the existing score bytes were rewritten. NPU continuation does not depend on those CPU fixes; no extra numerical qualification or inference rerun is required.

Observed first-cell CPU scoring used four workers and10.4537 seconds;cached replay0.0725 seconds. These are event-specific observations, not general throughput. Hash-frozen shared-storage reports are not claimed to be permanently OS-immutable. Sources, exact execution hashes and detailed review evidence remain local/Ceph; current conclusions are published here.

### Additional independently accepted five-cell negative results

Each main score uses the same128 DEV IDs, excluding12 control endpoints. Counts are not pooled across repeated IDs.

| Cell | Correct/128 | Argmax MAE | Expected MAE | Normalized RPS | Argmax strict/tie/reverse | Expected strict/tie/reverse |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| 08b-chat_1_5 | 16 | 1.1640625 | 0.5570146605424449 | 0.15495458625851183 | 0/8/0 | 4/0/4 |
| 08b-plain_0_4 | 17 | 1.71875 | 0.7494983177780706 | 0.13990959477537127 | 0/8/0 | 8/0/0 |
| 08b-plain_1_5 | 11 | 1.8515625 | 0.778686145689466 | 0.14873813080413328 | 0/8/0 | 7/0/1 |
| 2b-chat_0_4 | 13 | 1.6484375 | 0.6886900922035651 | 0.1562056128382377 | 0/4/4 | 4/0/4 |
| 2b-chat_1_5 | 19 | 1.09375 | 0.7099889069093491 | 0.15296208292397692 | 0/4/4 | 4/0/4 |

Every cell fails strict argmax ordering >=7/8 and improvement over constant-grade2 argmax MAE0.4453125. Expected-only7/8 or8/8 does not override these failures. No full-factorial ranking or driver acceptance follows from this partial review.

Dated correction2026-11-09: the independently verified operand count is111, not109 in the original analysis handoff. Original scoring shell exit1 and separate successful CPU audit remain explicitly reconciled; existing scores are unchanged. These exact five unchanged reports are accepted for descriptive reuse, with their original source/terminal references.

[Current conclusions](Current-Conclusions) · [Execution state and plan](Research-Status-and-Plan)
