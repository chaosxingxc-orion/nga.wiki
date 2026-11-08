# Instruct 4B: documents public TEST conclusions

The independent review accepted **descriptive fixed public TEST publication** for Qwen3.5-4B Instruct fixed checkpoint on documents-v1; lifecycle status is `COMPLETED_RELEASED_EXIT0`. This does not authorize candidate selection or TEST use for candidate decisions. The [approved data](Instruct-4B-Documents-Approved-Publishable.json) preserves every approved limitation, negative finding and suspicious-success flag verbatim; the [independent verdict](Instruct-4B-Documents-Independent-Verdict.json) records the acceptance.

The original full population comprises 936 question occurrences from 574 source records, with 395 frozen pairs. The independently evaluated clean/knowable population has the same ordered members; equality of counts does not establish matched native Kev vectors. The source is a frozen checkpoint evaluated in FP32 with HF32 off, using the original AnyJev public-chat rendering, description-only letter options and a single final-position candidate-token softmax at T=1. This is a candidate-normalized readout, not unconstrained chat reliability; noncandidate vocabulary mass is omitted.

| Fixed endpoint | Correct | Multiclass Brier | Exact NLL (nats) | ECE, 10 bins | Changed | Both correct |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-0.8B-Base | 606/936 | 0.552300 | 1.202589 | 0.162390 | 301/395 | 152/395 |
| Qwen3.5-2B-Base | 694/936 | 0.364675 | 0.739405 | 0.087473 | 327/395 | 230/395 |
| Qwen3.5-4B-Base | 751/936 | 0.318520 | 0.697178 | 0.106381 | 345/395 | 271/395 |
| Qwen3.5-9B-Base | 775/936 | 0.273810 | 0.586923 | 0.082354 | 364/395 | 288/395 |
| Qwen3.5-4B Instruct fixed checkpoint | 755/936 | 0.299155 | 0.619191 | 0.076162 | 359/395 | 278/395 |

The pairs are same-schema, different-input, different-gold observational discrimination pairs, involving 790 distinct occurrences; they are not invariance pairs or causal interventions. Changed and both-correct are distinct counts; neither accuracy nor change is a consistency metric. Base endpoints use adapted-label readout at T=1; differences between fixed checkpoints are descriptive, not causal instruction-training gains, superiority or paired significance. Relative to fixed 4B Base, Instruct has +4 correct and +7 both-correct pairs; relative to fixed 9B Base the differences are -20 and -10.

The original and alternate Kev formula evaluations were performed separately on populations with identical ordered members; the review accepts this cell's completed lifecycle and saved-data arithmetic. Native Kev is separate context: trained LoRA/pointer head, native branches, key-plus-description options, documents training exposure and shipped T=2.3510958125672174. Its published documents TEST accuracy 0.851496, Brier 0.243963 and ECE 0.071048 are context only. Exact native TEST NLL for that published population and temperature is absent; no matched native vectors were supplied, and it cannot be inferred from other rows.

Bank-account performance was 14/48 correct and 3/10 both correct; `charged_by_another_company` was predicted 36 times with 4 gold instances. Supported zero recalls include `cfpb_issue_bank_account/low_funds` (0/4), `cfpb_issue_debt_collection/false_statements` (0/1). Zero-support classes have undefined recall, not zero. At confidence at least 0.9, 59/605 predictions were errors; the corresponding figures at 0.95 and 0.99 were 39/521 and 14/368. These are descriptive bins, not fitted TEST deployment thresholds.

No task was constant in the saved decisions; all task logits were distinct. Card-issue was 33/33 correct and 13/13 both correct, with varying prompts and logits. Personal-loan and student-loan changed 14/14 and 7/7 pairs. These perfect observations and small strata do not establish a mechanism or population performance. The approved data retains all class-support flags, negative findings and limitations, including historical review and receipt limitations.
