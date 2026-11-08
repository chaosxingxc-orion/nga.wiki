# Instruct 9B documents: public TEST conclusions

The independent review accepted **scoped descriptive observations** for Qwen3.5-9B fixed Instruct on documents-v1 public TEST. The frozen original population is 936 question occurrences from 574 records, with 395 observational discrimination pairs. Sibling questions share records. These results do not establish consistency, causal training gain, gate passage, candidate selection, or deployment readiness.

| Model | Correct | Brier | Exact NLL | ECE10 | Changed prediction | Both correct |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Fixed Instruct | 782/936 (83.55%) | 0.260861 | 0.642314 | 0.082671 | 369/395 | 294/395 |
| Fixed Base | 775/936 (82.80%) | 0.273810 | 0.586923 | 0.082354 | 364/395 | 288/395 |

Both models use a frozen, local chat-rendered, description-only candidate-token letter readout at T=1, float32 with HF32 off; this is not unconstrained chat. Exact request and pair bytes agree for these two checkpoints. Relative to fixed 9B Base, Instruct has 7 more correct, 5 more changed pairs and 6 more both-correct pairs; Brier is lower, while exact NLL and ECE10 are higher. Different checkpoints do not isolate a post-training intervention. Changed and both-correct describe pairs whose input and gold change; neither is a consistency metric.

Bank-account issues are weak: 11/48 correct and 38/48 predictions of `charged_by_another_company`. At confidence ≥0.99, 25 of 477 questions are wrong. Supported zero recall: cfpb_issue_bank_account / opening: 0/2; cfpb_issue_bank_account / low_funds: 0/4; cfpb_issue_debt_collection / false_statements: 0/1. Unsupported classes have null recall, not zero.

The constant-first control scores 296/936 correct, 0/395 changed and 0/395 both correct; its exact NLL is infinite on 640 wrong rows. Perfect observed strata are cfpb_issue_card: 33/33 (both correct 13/13); cfpb_issue_credit_reporting: 43/43 (both correct 16/16). Distinct logits and source rejoins were checked, but perfect scores and small strata do not establish generalization. The complete controls and strata appear in the approved data.

Native Kev is a separate context: a trained LoRA/pointer head, native branch interface, key-plus-description options, and shipped T=2.3510958125672174. Its published documents result covers 936 questions; exact native documents NLL and matched native pair results are unavailable. The cited missing vector observation is path-specific, not a fresh global absence finding. No native endpoint equivalence or matched subtraction is established.

The original producer, host, generic CPU and Kev CPU terminals succeeded for this actual 9B plan; the generic and Kev scorers replayed exactly. The independent review accepts the saved observations, with no new inference, training, TEST calibration fit or threshold selection. The complete approved limitations are provided verbatim in the `limitations` array of the [approved JSON](Instruct-9B-Documents-Approved-Publishable-20261108.json); they include source, measurement, lifecycle and resource-binding qualifications. The [independent verdict](Instruct-9B-Documents-Independent-Verdict-20261108.json) pins that JSON by SHA-256.
