# RC1 full-family same-TEST

Independently accepted 2026-11-06: the fixed twelve-role roster covers Qwen3.5 0.8B, 2B, 4B and 9B, each with its own Base and fixed seed 2 and seed 3 adapters. All eight size/task own-Base comparisons are complete. This is a descriptive frozen-protocol result; it does not establish consistency, gate passage, model selection or business readiness. The earlier [seven-member same-TEST report](Qwen35-Final-Same-TEST) remains a separate historical result.

[2026-11-07 scoped 4B/9B reference attachment](RC1-Family-Reference-Alignment): historical local Kev native/T1 and publisher aggregates are separated from current continuation scores. Accuracy is mixed and all eight current seed/task probability panels are worse than native-temperature references; this does not amend the own-Base acceptance or establish paired reference/training superiority.

## Current task / model matrix

Clean decision-v7 TEST has 1,200 questions; transfer-v4 TEST has 656. Counts and fractions below are reproduced from the accepted tables. Raw and R0 counts agree for all current clean panels; exact top ties and probability-argmax mismatches are zero. Accuracy is not a decision-level consistency metric.

| Role | Task | n | Raw correct | R0 correct | Raw accuracy | Ties |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| q0p8b-s2 | decision-v7 | 1200 | 998 | 998 | 0.8316666666666667 | 0 |
| q0p8b-s2 | transfer-v4 | 656 | 450 | 450 | 0.6859756097560976 | 0 |
| q0p8b-s3 | decision-v7 | 1200 | 1004 | 1004 | 0.8366666666666667 | 0 |
| q0p8b-s3 | transfer-v4 | 656 | 437 | 437 | 0.6661585365853658 | 0 |
| q2b-s2 | decision-v7 | 1200 | 1013 | 1013 | 0.8441666666666666 | 0 |
| q2b-s2 | transfer-v4 | 656 | 491 | 491 | 0.7484756097560976 | 0 |
| q2b-s3 | decision-v7 | 1200 | 1014 | 1014 | 0.845 | 0 |
| q2b-s3 | transfer-v4 | 656 | 491 | 491 | 0.7484756097560976 | 0 |
| q4b-s2 | decision-v7 | 1200 | 1037 | 1037 | 0.8641666666666666 | 0 |
| q4b-s2 | transfer-v4 | 656 | 540 | 540 | 0.823170731707317 | 0 |
| q4b-s3 | decision-v7 | 1200 | 1044 | 1044 | 0.87 | 0 |
| q4b-s3 | transfer-v4 | 656 | 514 | 514 | 0.7835365853658537 | 0 |
| q9b-s2 | decision-v7 | 1200 | 1047 | 1047 | 0.8725 | 0 |
| q9b-s2 | transfer-v4 | 656 | 554 | 554 | 0.8445121951219512 | 0 |
| q9b-s3 | decision-v7 | 1200 | 1042 | 1042 | 0.8683333333333333 | 0 |
| q9b-s3 | transfer-v4 | 656 | 560 | 560 | 0.8536585365853658 | 0 |
| q0p8b-base | decision-v7 | 1200 | 658 | 658 | 0.5483333333333333 | 0 |
| q0p8b-base | transfer-v4 | 656 | 412 | 412 | 0.6280487804878049 | 0 |
| q2b-base | decision-v7 | 1200 | 757 | 757 | 0.6308333333333334 | 0 |
| q2b-base | transfer-v4 | 656 | 422 | 422 | 0.6432926829268293 | 0 |
| q4b-base | decision-v7 | 1200 | 914 | 914 | 0.7616666666666667 | 0 |
| q4b-base | transfer-v4 | 656 | 497 | 497 | 0.7576219512195121 | 0 |
| q9b-base | decision-v7 | 1200 | 952 | 952 | 0.7933333333333333 | 0 |
| q9b-base | transfer-v4 | 656 | 517 | 517 | 0.788109756097561 | 0 |

## Own-Base paired effects

The two fixed seeds are averaged within each question before the paired question bootstrap: 10,000 draws, 90% interval. Effects and intervals are percentage points, conditional on these questions and seeds.

| Size | Suite | n | Seed2 Δpp | Seed3 Δpp | Two-seed Δpp | 90% interval pp | Positive/negative/zero |
| --- | --- | --- | --- | --- | --- | --- | --- |
| q0p8b | decision-v7 | 1200 | 28.333333333333332 | 28.833333333333332 | 28.583333333333332 | [26.0, 31.166666666666664] | 434/81/685 |
| q0p8b | transfer-v4 | 656 | 5.7926829268292686 | 3.8109756097560976 | 4.801829268292683 | [1.524390243902439, 8.003048780487806] | 134/100/422 |
| q2b | decision-v7 | 1200 | 21.333333333333332 | 21.416666666666668 | 21.375 | [19.0, 23.75] | 340/72/788 |
| q2b | transfer-v4 | 656 | 10.518292682926829 | 10.518292682926829 | 10.518292682926829 | [7.240853658536585, 13.795731707317074] | 141/71/444 |
| q4b | decision-v7 | 1200 | 10.25 | 10.833333333333334 | 10.541666666666666 | [8.625, 12.5] | 186/60/954 |
| q4b | transfer-v4 | 656 | 6.554878048780488 | 2.591463414634146 | 4.573170731707317 | [2.1341463414634148, 7.088414634146341] | 84/56/516 |
| q9b | decision-v7 | 1200 | 7.916666666666667 | 7.5 | 7.708333333333333 | [5.875, 9.583333333333334] | 155/68/977 |
| q9b | transfer-v4 | 656 | 5.640243902439025 | 6.554878048780488 | 6.097560975609756 | [3.8871951219512195, 8.307926829268293] | 70/28/558 |

All eight two-seed intervals are positive in this conditional analysis; this does not establish seed-population significance or a scaling law. All 48 seed/two-seed raw/R0 effects and discordants are retained in the appendix and JSON.

## Negative findings and interpretation

No aggregate control equals or exceeds clean accuracy, but 43 source/control raw comparisons do, including equality. For example, 0.8B seed2 transfer kev-tweet_offensive clean is 58/80, versus 65/80 for constant/uniform/drop/blank. Transfer ECE10 worsens relative to own Base for both 0.8B seeds and both 4B seeds; 4B seed3 transfer NLL also worsens. The full census retains 516 rate endpoints and 258 panels/bins below 20, including empty bins; these are audit flags, not new filters. T=1 NLL, Brier, ECE, all controls, source/type/position strata, permutation, NOTA, near ties, duplicates and tau appear in the registered panels. ECE differences are aggregate calibration functionals, not per-item losses.

[Full registered numerical appendix](RC1-Full-Family-Same-TEST-Appendix) · [Accepted comparison JSON](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-Full-Family-Same-TEST-comparison.json) · [Numerical analysis JSON](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-Full-Family-Same-TEST-analysis.json) · [Findings JSON](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-Full-Family-Same-TEST-findings.json)

The source JSONs are byte-for-byte copies of the accepted package. Their original pre-review `scientific_acceptance` and `publication_authorized` flags remain false; the later independent final verdict authorizes this scoped publication. Comparison SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04`; analysis SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`. Independent review verified 12 roles, 8 own-Base cells, 36 probability panels and 48 bootstrap effects; the main session replayed closure (183), artifacts (325 files) and analysis verification (911), all PASS. Accepted receipts were reused, without reopening model or dataset payloads.

## Scope and limitations

- Conditional question-level descriptive intervals; not training-seed, cluster, multiplicity or universal-success inference.
- Aggregate accuracy is not consistency. No G1/G2/G3, adoption or selection claim.
- T=1 continuation panels differ from native/reference interfaces and their historical temperatures.
- Native Kev-0.8B pointer head T=2.3510958125672174 and T1 are separate; continuation scores use T1.
- Pointer versus label-continuation interfaces; no prompt-byte, tokenization, architecture, mathematical or cross-runtime equivalence.
- Final prompt strips outer whitespace on 36 decision inputs, one transfer input and eight transfer definition options.
- Historical reference audit has no audit-SHA terminal binding; present hashes cannot create historical authentication.
- Historical accepted continuation panels are separate from the current four-size roster.
- No current paired reference correctness or probability-loss inference: matched item operands are not consumed here.
- Upstream release is aggregate-only context, not local prediction operands; no synthetic Kev-2B.
- Frozen pure Track K functions replay controls/strata/near-ties/duplicates/tau/permutation/NOTA; independent implementations separately verify correctness, probability metrics, variant integer counts and bootstrap. Shared formulas cannot detect a common scientific specification defect.
- Current NLL/Brier/ECE use raw continuation scores at T=1. Own-Base ECE differences compare aggregate calibration functionals, not item losses; per-item loss diagnostics apply only to NLL/Brier.
- All source/type/position strata, small cells, empty bins, endpoints and adverse input controls are retained. The display census threshold20 is not a new scientific eligibility criterion.
- Accepted completion/model/data/runtime metadata receipts are reused; model weights, tokenizer payloads and raw datasets are not reopened or rehashed.
- Token duplicate counts cover newly scored rows only, as stated by the accepted ready receipt. No tokenizer replay is performed.
- Reference local native and T1 values are historical accepted aggregate copies. Actual converted population order/count/hash is independently verified, but reference probabilities/item losses are not replayed.
- All eight positive conditional intervals do not establish seed-level significance, a scaling law, semantic transfer, business readiness, gate passage, or robustness to input neglect.
- This review independently implements current numerical formulas without importing producer/consumer metric modules. Accepted source, model, data, tokenizer, launch, completion, and runtime receipts are reused, not independently recertified here.
- The four historical reference reconstruction records and formula mapping are accepted context, not new reference-vector computation. Current/reference matched item probability losses remain unavailable. No reference pairing or gain inference is authorized.
