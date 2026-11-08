# HelpSteer2 ordinal DEV driver protocol

**Current conclusion, 2026-11-09 05:41 Asia/Shanghai:** all8 inference cells, all8 score reports and the complete descriptive scientific review are finished. **No condition passes the frozen confirmation gates; no driver is selected.** The372 reserved confirmation items remain locked. This is a negative local DEV result, not a public TEST or training-gain claim.

## Frozen scope and reference alignment

Qwen3.5 Base0.8B/2B × chat/plain × display codes0–4/1–5. Every cell reuses the same128 DEV items plus12 disjoint synthetic controls:1120 actual forwards, no inference reuse. Eight directed control edges reuse four lexical constructions; twelve condition comparisons overlap on the same128 IDs. Repeated rows are not independent observations.

Semantic grade0 means succinct; grade4 means verbose, not better. Codes1–5 decode back to semantic0–4. Chat uses the frozen AnyJev template; plain is the explicitly forced upstream fallback, not an official canonical Base format. Five-label probabilities are restricted distributions. Local grade/MAE/RPS/control/flip endpoints do not reproduce original HelpSteer2 RewardBench, attribute-regression MSE or downstream alignment endpoints.

Original [protocol index](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-INDEX.md), [preregistration](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-PREREGISTRATION.md), [addendum](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-PROTOCOL-ADDENDUM.md) and [numerical scope](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/ORDINAL-DEV-NUMERICAL-SCOPE-AMENDMENT.md) remain unchanged. Prior numerical qualification is reused; no new model or vocabulary qualification was run for final review.

## Main DEV matrix

Each metric excludes controls; gold histogram[0,1,2,3,4]=[10,17,84,14,3]. Exact reported numeric values are retained.

| Condition | 0.8B correct/128 | 2B correct/128 | 0.8B argmax MAE | 2B argmax MAE |
| --- | ---: | ---: | ---: | ---: |
| chat_0_4 | 19/128 | 13/128 | 1.3203125 | 1.6484375 |
| chat_1_5 | 16/128 | 19/128 | 1.1640625 | 1.09375 |
| plain_0_4 | 17/128 | 60/128 | 1.71875 | 0.6953125 |
| plain_1_5 | 11/128 | 74/128 | 1.8515625 | 0.5546875 |

| Condition | 0.8B expected MAE | 2B expected MAE | 0.8B normalized RPS | 2B normalized RPS |
| --- | ---: | ---: | ---: | ---: |
| chat_0_4 | 0.6434426651796799 | 0.6886900922035651 | 0.15132703148167279 | 0.1562056128382377 |
| chat_1_5 | 0.5570146605424449 | 0.7099889069093491 | 0.15495458625851183 | 0.15296208292397692 |
| plain_0_4 | 0.7494983177780706 | 0.4919398644553438 | 0.13990959477537127 | 0.11148004449175146 |
| plain_1_5 | 0.778686145689466 | 0.46749347277545866 | 0.14873813080413328 | 0.10421462482163552 |

Constant semantic-grade2 is84/128 correct, accuracy0.65625, argmax/expected MAE0.4453125, point-distribution RPS0.111328125. This is the frozen descriptive constant, not a searched or trained competitor. Every model condition has worse argmax and expected MAE. The2B plain1–5 RPS0.10421462482163552 is lower than the constant RPS, but this metric tradeoff does not change the frozen eligibility rule.

## Controls and decision sensitivity

Triples below are strict/tie/reversed counts out of8. Joint eligibility requires both argmax and expected strict counts>=7/8, plus strict argmax-MAE improvement over the constant.

| Condition | 0.8B argmax | 2B argmax | 0.8B expected | 2B expected |
| --- | --- | --- | --- | --- |
| chat_0_4 | 0/8/0 | 0/4/4 | 4/0/4 | 4/0/4 |
| chat_1_5 | 0/8/0 | 0/4/4 | 4/0/4 | 4/0/4 |
| plain_0_4 | 0/8/0 | 0/8/0 | 8/0/0 | 4/0/4 |
| plain_1_5 | 0/8/0 | 0/8/0 | 7/0/1 | 4/0/4 |

All8 conditions fail. Expected-only8/8 or7/8 is insufficient. The constant ties all controls, demonstrating why population accuracy cannot replace discrimination. Actual endpoint-decision ties are not within-item tied maxima.

| Same-ID comparison | 0.8B flips/128 | 2B flips/128 |
| --- | ---: | ---: |
| chat_1_5 ↔ chat_0_4 | 39/128 | 112/128 |
| chat_1_5 ↔ plain_1_5 | 108/128 | 104/128 |
| chat_1_5 ↔ plain_0_4 | 107/128 | 108/128 |
| chat_0_4 ↔ plain_1_5 | 73/128 | 123/128 |
| chat_0_4 ↔ plain_0_4 | 73/128 | 108/128 |
| plain_1_5 ↔ plain_0_4 | 15/128 | 56/128 |

Every pair exceeds6/128 flips and fails the combined controls. Same-ID decision comparisons measure sensitivity; aggregate accuracy is not called consistency. Template/code/scale differences are descriptive, without causal, significance or generalization claims.

## Prediction diagnostics

| Condition | 0.8B predictions[0–4] | 2B predictions[0–4] | 0.8B grade2 hits/84 | 2B grade2 hits/84 |
| --- | --- | --- | ---: | ---: |
| chat_0_4 | [56, 0, 0, 72, 0] | [4, 28, 1, 0, 95] | 0/84 | 1/84 |
| chat_1_5 | [19, 0, 1, 108, 0] | [16, 0, 2, 99, 11] | 1/84 | 2/84 |
| plain_0_4 | [114, 3, 9, 2, 0] | [20, 45, 52, 11, 0] | 7/84 | 42/84 |
| plain_1_5 | [127, 0, 1, 0, 0] | [25, 0, 91, 12, 0] | 1/84 | 65/84 |

2B plain0–4/1–5 mean saved five-label masses are0.002650701043105696/0.0022036083295311894. Restricted-label scores do not establish unrestricted response-format compliance. Both new cells reverse all four expected-grade comparisons with identical responses under different requests. No causal mechanism is established. Defects8/12 are described, not closed; definitions were not swapped, and this state-first experiment does not test task-definition-first architecture, branch isolation or abstention.

Frozen diagnostic order is0.8B:chat1–5 > chat0–4 > plain0–4 > plain1–5;2B:plain1–5 > plain0–4 > chat1–5 > chat0–4. Both selected drivers are null. Diagnostic order is not admission or permission to access confirmation.

## Accepted execution and evidence limits

All8 NPU generations exited0 and released. The final4CPU/8GiB/no-device event reused6 unchanged scores and computed2, completing in35.348 seconds; Python/shell/retained-container exits are0. Original five-cell scoring shell exit1 and absent shell marker remain real, explicitly reconciled by its separate successful audit; never relabeled. Dated2026-11-09 correction: prior operand review count111, not original prose109.

Independent final review accepts exact full8 descriptive negative results and12 comparisons. First6 evidence is reused; new2 probability/operand coverage, paired outcomes and null selection were independently checked. No thresholds/splits/metrics were changed. No inference, TEST or confirmation rerun was made. Process artifacts stay local/Ceph.

Review-host and175 clocks differ by about81.2seconds at observation; timestamps retain their source clocks. Actual approval bytes were checked before consumer execution and bound to launch/terminal; unadjusted cross-host timestamps must not be sorted as one clock. Hash-bound shared files are not claimed OS-immutable.

Accepted final report SHA256: 770fc4da498647a7cde51f3200423253ce8549dc0f4307d4caef787cff24d7bc. Independent verdict: LIMITED_PASS_COMPLETE_FULL8_DESCRIPTIVE_NEGATIVE_RESULTS.

[Current conclusions](Current-Conclusions) · [Execution state and plan](Research-Status-and-Plan)
