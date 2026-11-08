# Instruct 0.8B public TEST conclusions

Both fixed 0.8B Instruct cells are independently accepted for scoped descriptive publication: documents-v1 and devtools-v1. Other Instruct cells remain pending. These are fixed checkpoint/interface observations, not training gains, consistency evidence, gate passage or deployment qualification.

## Overall fixed-model results

Scores are candidate-token restricted softmax at T=1; exact NLL is in nats and ECE10 uses ten bins. Counts are decision occurrences; pair denominators are frozen observational changed-input/changed-label discrimination pairs. Aggregate accuracy is not consistency. A dash denotes unavailable or unapproved data.

| Model / task | Correct / n | Accuracy | Brier | Exact NLL | ECE10 | Changed / pairs | Both correct / pairs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Documents · Instruct 0.8B | 506/936 | 0.540598 | 0.636391 | 1.446390 | 0.087388 | 265/395 | 107/395 |
| Documents · Qwen3.5-0.8B-Base | 606/936 | 0.647436 | 0.552300 | 1.202589 | 0.162390 | 301/395 | 152/395 |
| Documents · Qwen3.5-2B-Base | 694/936 | 0.741453 | 0.364675 | 0.739405 | 0.087473 | 327/395 | 230/395 |
| Documents · Qwen3.5-4B-Base | 751/936 | 0.802350 | 0.318520 | 0.697178 | 0.106381 | 345/395 | 271/395 |
| Documents · Qwen3.5-9B-Base | 775/936 | 0.827991 | 0.273810 | 0.586923 | 0.082354 | 364/395 | 288/395 |
| Devtools full1073 · Qwen3.5-0.8B Instruct | 461/1073 | 0.429637 | 0.718785 | 1.327568 | 0.277239 | 12/454 | 3/454 |
| Devtools full1073 · Qwen3.5-0.8B-Base | 467/1073 | 0.435228 | 0.676047 | 1.178863 | 0.200511 | 12/454 | 1/454 |
| Devtools full1073 · Qwen3.5-2B-Base | 539/1073 | 0.502330 | 0.653780 | 1.217566 | 0.156596 | 204/454 | 112/454 |
| Devtools full1073 · Qwen3.5-4B-Base | 555/1073 | 0.517241 | 0.639603 | 1.215734 | 0.259194 | 119/454 | 51/454 |
| Devtools full1073 · Qwen3.5-9B-Base | 606/1073 | 0.564772 | 0.609417 | 1.112541 | 0.241345 | 135/454 | 68/454 |

In documents, Instruct has fewer correct decisions and both-correct pairs and worse Brier and exact NLL than every supplied Base reference. Strong class bias and supported zero-recall classes persist. In devtools, four tasks collapse to constant decisions with zero changed and zero both-correct pairs despite distinct logits; Brier and exact NLL are worse than uniform, and Brier, exact NLL and ECE are worse than 0.8B Base. Lower documents ECE than some Base rows does not establish better decisions.

## Population distinction: devtools release subset

The full population has 1,073 question occurrences and the frozen 454 pairs. The separate 1,071 release-ID subset excludes ordinals 682 and 744; no subset pair metric is supplied. Do not use full-population pairs with the subset.

| Model / task | Correct / n | Accuracy | Brier | Exact NLL | ECE10 | Changed / pairs | Both correct / pairs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Release1071 · Qwen3.5-0.8B Instruct | 459/1071 | 0.428571 | 0.719534 | 1.329098 | 0.278500 | — | — |
| Release1071 · Qwen3.5-0.8B-Base | 465/1071 | 0.434174 | 0.676943 | 1.180363 | 0.201471 | — | — |
| Release1071 · devtools_2b | 538/1071 | 0.502334 | 0.654057 | 1.218535 | 0.156873 | — | — |
| Release1071 · devtools_4b | 553/1071 | 0.516340 | 0.640572 | 1.217478 | 0.260137 | — | — |
| Release1071 · devtools_9b | 604/1071 | 0.563959 | 0.610425 | 1.114287 | 0.242088 | — | — |

## Native Kev context, separately

Native Kev uses trained LoRA/pointer heads and key-plus-description branches at the shipped temperature, while Instruct uses a checkpoint chat template and candidate-token scoring at T=1. Native training includes the documents-v1 and devtools-v1 training families. Native rows are publisher context, not matched endpoints or isolated training effects. Exact native release vectors and native pair scores are unavailable. No correct counts are inferred from rounded or reported accuracies.

| Native publisher row | n | Accuracy | Brier | ECE10 | Temperature | NLL / paired results |
|---|---:|---:|---:|---:|---:|---|
| Documents | 936 | 0.851496 | 0.243963 | 0.071048 | 2.3510958125672174 | unavailable |
| Devtools release1071 | 1071 | 0.636788 | 0.442331 | 0.084693 | 2.3510958125672174 | unavailable |

The devtools release1071 native table lacks NLL. A separate native full1073/T=1 report contains NLL, but is unrecomputed context and cannot supply the release NLL or matched vectors. Native confident-error statistics are unverified contextual reports.

## Task matrix

Task-level cells below are those present in the approved artifacts. Documents Base task rows and all native task-level matched rows are unavailable in these approved artifacts; they are not inferred.

| Model / task | Correct / n | Accuracy | Brier | Exact NLL | ECE10 | Changed / pairs | Both correct / pairs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Documents · Instruct · cfpb_issue_bank_account | 9/48 | 0.187500 | 1.136091 | 1.964140 | 0.542872 | 5/10 | 3/10 |
| Documents · Instruct · cfpb_issue_card | 27/33 | 0.818182 | 0.296932 | 0.627716 | 0.181045 | 11/13 | 7/13 |
| Documents · Instruct · cfpb_issue_credit_reporting | 30/43 | 0.697674 | 0.426466 | 0.808749 | 0.161152 | 4/16 | 3/16 |
| Documents · Instruct · cfpb_issue_debt_collection | 21/45 | 0.466667 | 0.719583 | 1.453171 | 0.182868 | 4/13 | 1/13 |
| Documents · Instruct · cfpb_issue_money_transfer | 20/39 | 0.512821 | 0.656824 | 1.303338 | 0.307779 | 2/16 | 2/16 |
| Documents · Instruct · cfpb_issue_mortgage | 29/50 | 0.580000 | 0.500970 | 0.888553 | 0.114838 | 8/17 | 5/17 |
| Documents · Instruct · cfpb_issue_personal_loan | 20/35 | 0.571429 | 0.595534 | 1.200066 | 0.147109 | 10/14 | 2/14 |
| Documents · Instruct · cfpb_issue_student_loan | 51/56 | 0.910714 | 0.203684 | 0.353083 | 0.164028 | 3/7 | 3/7 |
| Documents · Instruct · cfpb_issue_vehicle_loan | 23/43 | 0.534884 | 0.625174 | 1.235459 | 0.105334 | 15/20 | 5/20 |
| Documents · Instruct · cfpb_product | 276/544 | 0.507353 | 0.681644 | 1.706804 | 0.112949 | 203/269 | 76/269 |
| Devtools · Qwen3.5-0.8B Instruct · aegis_category | 9/25 | 0.360000 | 0.778942 | 1.993936 | 0.184012 | 6/12 | 0/12 |
| Devtools · Qwen3.5-0.8B-Base · aegis_category | 8/25 | 0.320000 | 0.770468 | 1.999105 | 0.124897 | 3/12 | 1/12 |
| Devtools · Qwen3.5-0.8B Instruct · aegis_unsafe | 74/150 | 0.493333 | 0.561007 | 0.761160 | 0.202897 | 1/75 | 0/75 |
| Devtools · Qwen3.5-0.8B-Base · aegis_unsafe | 75/150 | 0.500000 | 0.543466 | 0.739343 | 0.169845 | 0/75 | 0/75 |
| Devtools · Qwen3.5-0.8B Instruct · codereviewer_needs_comment | 75/150 | 0.500000 | 0.551248 | 0.749220 | 0.147999 | 0/75 | 0/75 |
| Devtools · Qwen3.5-0.8B-Base · codereviewer_needs_comment | 75/150 | 0.500000 | 0.581968 | 0.783506 | 0.195128 | 0/75 | 0/75 |
| Devtools · Qwen3.5-0.8B Instruct · commitpackft_message | 79/148 | 0.533784 | 0.496374 | 0.687808 | 0.201027 | 3/27 | 3/27 |
| Devtools · Qwen3.5-0.8B-Base · commitpackft_message | 74/148 | 0.500000 | 0.535784 | 0.731535 | 0.139325 | 0/27 | 0/27 |
| Devtools · Qwen3.5-0.8B Instruct · commitpackft_type | 24/150 | 0.160000 | 1.220639 | 3.314110 | 0.563629 | 2/65 | 0/65 |
| Devtools · Qwen3.5-0.8B-Base · commitpackft_type | 35/150 | 0.233333 | 0.909960 | 2.175222 | 0.135104 | 9/65 | 0/65 |
| Devtools · Qwen3.5-0.8B Instruct · flakeflagger_flaky | 75/150 | 0.500000 | 0.550929 | 0.747728 | 0.173703 | 0/75 | 0/75 |
| Devtools · Qwen3.5-0.8B-Base · flakeflagger_flaky | 75/150 | 0.500000 | 0.563827 | 0.761718 | 0.175295 | 0/75 | 0/75 |
| Devtools · Qwen3.5-0.8B Instruct · prompt_injection | 75/150 | 0.500000 | 0.543894 | 0.740866 | 0.168892 | 0/75 | 0/75 |
| Devtools · Qwen3.5-0.8B-Base · prompt_injection | 75/150 | 0.500000 | 0.522926 | 0.716416 | 0.194145 | 0/75 | 0/75 |
| Devtools · Qwen3.5-0.8B Instruct · when2call_action | 50/150 | 0.333333 | 1.094413 | 2.172491 | 0.517933 | 0/50 | 0/50 |
| Devtools · Qwen3.5-0.8B-Base · when2call_action | 50/150 | 0.333333 | 1.056790 | 2.201629 | 0.462536 | 0/50 | 0/50 |

## Interpretation and evidence

Candidate probabilities renormalize displayed candidate logits, not the full vocabulary; these results do not measure unconstrained public-chat generation, refusal, deployment confidence, or causal input use. Observational pair results do not establish invariance. No significance or confidence intervals are claimed.

The original generic CPU lifecycle completed. The historical Kev-specific CPU lifecycle receipt is absent; the later saved-output formula replay is a reconstruction, not the original completion receipt.

All accepted scientific limitations, adverse findings, controls, population details and exact values are retained in the byte-identical machine artifacts: [documents approved result](Instruct-08B-Results/documents/APPROVED-PUBLISHABLE.json), especially `limitations`, and [devtools approved result](Instruct-08B-Results/devtools/APPROVED-PUBLISHABLE.json), especially `mandatory_limitations` and `comparison.limitations`; see also the [approved devtools comparison](Instruct-08B-Results/devtools/APPROVED-COMPARISON.json). The [documents verdict](Instruct-08B-Results/documents/VERDICT.json) and [devtools verdict](Instruct-08B-Results/devtools/VERDICT.json) define the acceptance scope.
