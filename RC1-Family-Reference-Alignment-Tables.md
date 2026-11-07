# Reference alignment: numerical appendix

Accepted scope: descriptive aggregate context only. Parent page: [conclusions](RC1-Family-Reference-Alignment). Original source readings are preserved.

## Publishable aggregate table

Each row has one equally weighted clean-question population. Both fixed seeds are shown separately. The primary comparison has 12 current rows and 8 historical local rows. Four optional publisher rows are separately marked. Historical correct counts are exact integer implications of reported n and accuracy, not an independent item recount. Metrics here are rounded to six decimals for reading; CHECKS.json retains exact binary64-decimal values and full path/SHA256/JSON-pointer citations. No paired cross-interface interval accompanies this table.

| Model / role | Task | Interface / protocol | T | Correct / n | Accuracy | NLL | Brier sum | ECE10 | Source |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Qwen3.5-4B base | decision-v7 | label-continuation T=1 | 1 | 914/1200 | 0.761667 | 0.739066 | 0.353067 | 0.093918 | R1 |
| Qwen3.5-4B s2 | decision-v7 | label-continuation T=1 | 1 | 1037/1200 | 0.864167 | 0.445493 | 0.203500 | 0.068339 | R2 |
| Qwen3.5-4B s3 | decision-v7 | label-continuation T=1 | 1 | 1044/1200 | 0.870000 | 0.400112 | 0.194242 | 0.057687 | R3 |
| Kev-4B historical local | decision-v7 | native | 2.406050072164233 | 1038/1200 | 0.865000 | 0.349845 | 0.186240 | 0.019310 | R4 |
| Kev-4B historical local | decision-v7 | raw_temperature_one | 1.0 | 1038/1200 | 0.865000 | 0.486820 | 0.210427 | 0.080424 | R5 |
| Kev-4B publisher aggregate | decision-v7 | publisher native | 2.406050072164233 | 1038/1200 | 0.865000 | unreported | 0.186253 | 0.019285 | R6 |
| Qwen3.5-4B base | transfer-v4 | label-continuation T=1 | 1 | 497/656 | 0.757622 | 0.643168 | 0.347997 | 0.094953 | R7 |
| Qwen3.5-4B s2 | transfer-v4 | label-continuation T=1 | 1 | 540/656 | 0.823171 | 0.539919 | 0.258828 | 0.104363 | R8 |
| Qwen3.5-4B s3 | transfer-v4 | label-continuation T=1 | 1 | 514/656 | 0.783537 | 0.727398 | 0.345707 | 0.143488 | R9 |
| Kev-4B historical local | transfer-v4 | native | 2.406050072164233 | 550/656 | 0.838415 | 0.416391 | 0.224157 | 0.016704 | R10 |
| Kev-4B historical local | transfer-v4 | raw_temperature_one | 1.0 | 550/656 | 0.838415 | 0.565516 | 0.241839 | 0.085532 | R11 |
| Kev-4B publisher aggregate | transfer-v4 | publisher native | 2.406050072164233 | 550/656 | 0.838415 | unreported | 0.224210 | 0.016767 | R12 |
| Qwen3.5-9B base | decision-v7 | label-continuation T=1 | 1 | 952/1200 | 0.793333 | 0.642797 | 0.307387 | 0.078771 | R13 |
| Qwen3.5-9B s2 | decision-v7 | label-continuation T=1 | 1 | 1047/1200 | 0.872500 | 0.407871 | 0.191073 | 0.061714 | R14 |
| Qwen3.5-9B s3 | decision-v7 | label-continuation T=1 | 1 | 1042/1200 | 0.868333 | 0.394907 | 0.193630 | 0.057317 | R15 |
| Kev-9B historical local | decision-v7 | native | 2.193649959389252 | 1047/1200 | 0.872500 | 0.339478 | 0.177666 | 0.027078 | R16 |
| Kev-9B historical local | decision-v7 | raw_temperature_one | 1.0 | 1047/1200 | 0.872500 | 0.467006 | 0.202317 | 0.075008 | R17 |
| Kev-9B publisher aggregate | decision-v7 | publisher native | 2.193649959389252 | 1047/1200 | 0.872500 | unreported | 0.177667 | 0.027405 | R18 |
| Qwen3.5-9B base | transfer-v4 | label-continuation T=1 | 1 | 517/656 | 0.788110 | 0.546141 | 0.306569 | 0.087385 | R19 |
| Qwen3.5-9B s2 | transfer-v4 | label-continuation T=1 | 1 | 554/656 | 0.844512 | 0.478838 | 0.225695 | 0.086447 | R20 |
| Qwen3.5-9B s3 | transfer-v4 | label-continuation T=1 | 1 | 560/656 | 0.853659 | 0.442454 | 0.210102 | 0.065683 | R21 |
| Kev-9B historical local | transfer-v4 | native | 2.193649959389252 | 559/656 | 0.852134 | 0.370416 | 0.198949 | 0.036219 | R22 |
| Kev-9B historical local | transfer-v4 | raw_temperature_one | 1.0 | 559/656 | 0.852134 | 0.464311 | 0.216394 | 0.082492 | R23 |
| Kev-9B publisher aggregate | transfer-v4 | publisher native | 2.193649959389252 | 559/656 | 0.852134 | unreported | 0.199036 | 0.034421 | R24 |

Publisher native rows are release aggregates. NLL is genuinely absent and publisher T=1 rows are absent. Three of four larger-model publisher/local comparison receipts say upstream rows missing. Kev9 transfer alone reports 764 total / 656 clean aligned keys and metadata, zero local/publisher argmax disagreements, two confidence-bin changes and maximum probability difference 0.004895507442622238. This describes historical local versus publisher only; it supplies no current-reference pairing and does not fill the other three gaps.

## What the observations support

- Decision accuracy: 4B seed2 1037/1200 and seed3 1044/1200 versus Kev4B 1038/1200; 9B seed2 1047/1200 and seed3 1042/1200 versus Kev9B 1047/1200. One equal count is not prediction agreement.
- Transfer accuracy: 4B seeds 540/656 and 514/656 versus Kev4B 550/656; 9B seeds 554/656 and 560/656 versus Kev9B 559/656. Across all eight seed/task comparisons, accuracy is higher in two, equal in one and lower in five.
- Every one of the eight current seed/task cells has higher NLL, Brier sum and ECE10 than its local native-temperature reference. This adverse observation must accompany any highlighted accuracy improvement.
- Against pointer T=1, both sizes’ decision cells have lower NLL/Brier/ECE despite mixed accuracy. Transfer remains mixed: 4B seed2 has lower NLL but higher Brier/ECE; 4B seed3 and 9B seed2 have all three higher; 9B seed3 has all three lower. Showing only the favorable temperature protocol would misstate the context.

These are arithmetic comparisons of retained observed summaries. They are publishable as such; they do not isolate training effects from architecture, output head, prompt/interface, precision or calibration. Even matched question operands alone would not make training attribution valid. No new inferential claim or selection decision is accepted.

## Methods and non-equivalences

- Current continuation uses summed label-continuation log scores with binary64 softmax at T=1; accuracy/ECE correctness uses first raw-score argmax. Its accepted clean summaries export zero probability/raw argmax mismatches and tie counts. R0’s tie-incorrect rule is a separately preserved own-Base convention, not silently substituted here.
- Native pointer accuracy and ECE use first argmax of normalized returned probabilities in original candidate order. Pointer T=1 multiplies recorded native-scaled logits by the saved native temperature before softmax. The retained 4B/9B summaries do not export raw/probability disagreement or tie counts. Positive scaling or equal aggregate accuracies cannot supply those facts.
- NLL averages stable log-sum-exp minus the gold logit, using continuation scores or reference logits at the stated scale. The historical policy allows a 1e-9 probability fallback generally; the selected audited panels use recorded logits. Tiny retained audit/report binary64 differences were checked and preserved, not used to overwrite source values or assert bit equality.
- Brier sums squared errors across candidates before averaging questions; no division by candidate count. ECE10 uses top confidence and hard correctness, binary64 edges i*0.1 with final edge exactly 1, lower-inclusive bins and final upper inclusion. ECE is an aggregate calibration functional, not an itemwise loss. Matching formula names do not make the probability interfaces equivalent.
- Clean inclusion masks concern which questions enter a metric. Attention masks concern computation and are unestablished. The accepted converter adds a task definition, renders structured inputs, duplicates fallback text, renames clean to original and flattens questions. Final prompt stripping changes 36 decision inputs, one transfer input and eight transfer option definitions. Prompt-byte identity is explicitly false as an unqualified claim.
- The historical report states local Ascend fp32 reproduction and no cross-hardware bit-equivalence. It also states reference TEST was disclosed to training design. Preserve these limitations; this review does not assert a newly blind test or repair potential historical exposure.

## Preserve own-Base acceptance and adverse evidence

The existing 12-role, eight-cell own-Base acceptance remains in force. Its descriptive effects average the two fixed correctness bits within each source question before the registered 90% question bootstrap. These are conditional question-level intervals, not training-seed, record-cluster or multiplicity-adjusted inference. This review copies their accepted bounds and independently verifies the count arithmetic; it does not rerun the bootstrap.

| Own-Base cell | Two-seed mean accuracy difference (pp) | Accepted conditional 90% interval (pp) |
| --- | ---: | --- |
| q0p8b/decision-v7 | 28.583333 | [26.000000, 31.166667] |
| q0p8b/transfer-v4 | 4.801829 | [1.524390, 8.003049] |
| q2b/decision-v7 | 21.375000 | [19.000000, 23.750000] |
| q2b/transfer-v4 | 10.518293 | [7.240854, 13.795732] |
| q4b/decision-v7 | 10.541667 | [8.625000, 12.500000] |
| q4b/transfer-v4 | 4.573171 | [2.134146, 7.088415] |
| q9b/decision-v7 | 7.708333 | [5.875000, 9.583333] |
| q9b/transfer-v4 | 6.097561 | [3.887195, 8.307927] |

All five accepted probability regressions must remain visible:

| Cell | Seed | Metric | Own Base | Candidate | Candidate minus Base |
| --- | ---: | --- | ---: | ---: | ---: |
| q0p8b/transfer-v4 | 2 | ece10 | 0.115781589500 | 0.172037689432 | +0.056256099932 |
| q0p8b/transfer-v4 | 3 | ece10 | 0.115781589500 | 0.163124701414 | +0.047343111914 |
| q4b/transfer-v4 | 2 | ece10 | 0.094952574859 | 0.104363467658 | +0.009410892799 |
| q4b/transfer-v4 | 3 | nll | 0.643167621662 | 0.727397890906 | +0.084230269244 |
| q4b/transfer-v4 | 3 | ece10 | 0.094952574859 | 0.143487518276 | +0.048534943417 |

In particular, 4B transfer seed3’s own-Base accuracy interval is [-0.152439, 5.335366] pp, crossing zero even though the fixed two-seed mean interval is positive. Preserve all 43 adverse source-control cells, 258 small-n disclosures and 516 rate endpoints from the accepted report. No zero/one rate or aggregate accuracy is treated as consistency evidence. This scoped attachment does not replace those tables or their discrimination controls.


**Own 4B/9B audit chains and population commitments:**

- Kev-4B / decision-v7: original TEST `cd7d129a84232e0c7a4e92b4840a6dfe14c8bb93c5d1904b526fa8c085325d2d`; historical row commitment `6bd51b138ba2a043aeae6add082e2914833f8cbb090093ab454ed28a3b2a3b71`; converted `55e21d63b93550ff2e1c98b32c2be558af02bde31c0633f8448d8f38d23fe1b2`; accepted converted ordered identity `8cd95f8d537fcbe688f64de16501093fa7486af4f63e0f980dab4215a7bbe2a2`. Original/row/converted payloads were not reopened.
  config: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/config.json` SHA256 `49feee0bb22ca6c26487e1f6a1af4d9e2a9415382bd1db0d72badfb508f5c27a`, pointer ``.
  terminal: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/REFERENCE_COMPLETE.json` SHA256 `3ce4d85adf9b5d1b020e430e40f0f81ae4e4e6c88ea59726c6fad65d23d3a6ef`, pointer ``.
  finisher: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030_finish/FINISH_COMPLETE.json` SHA256 `f5569b019590eb09318515d3cec4095c7f05de9fd89cd63f694b2ca7b85ad2df`, pointer ``.
  audit: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030_finish/INDEPENDENT_AUDIT.json` SHA256 `2827d181d730c521476cd63e5628fa5efc8d9f87e3de2297a4fc2be6f9aff839`, pointer `/suites/decision-v7`.
  verifier: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030_finish/verify_reference_kev.py` SHA256 `5f7470e50227a08574cf9b0d41846305ab269a14c356cc4a0ff1235f0a6bbbee`, pointer ``.
- Kev-4B / transfer-v4: original TEST `c30a91274f9b483aac9e4f02ada5dea953b3f1a2829456e0bc07806c4e73b517`; historical row commitment `d6ce686a6c0919dd2b58ebda7cbf9ae138b25a2f1bbc80b5570faa44ff598950`; converted `43de4b7d6efb2d4b6b78b670ba82b98fefa324076fdda1b0462f5902ac02f7fc`; accepted converted ordered identity `10bcfca6f7933bdfdd0372b4b99b7b6aad81f97b51d2ef47dd750f2f90531ee2`. Original/row/converted payloads were not reopened.
  config: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/config.json` SHA256 `49feee0bb22ca6c26487e1f6a1af4d9e2a9415382bd1db0d72badfb508f5c27a`, pointer ``.
  terminal: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/REFERENCE_COMPLETE.json` SHA256 `3ce4d85adf9b5d1b020e430e40f0f81ae4e4e6c88ea59726c6fad65d23d3a6ef`, pointer ``.
  finisher: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030_finish/FINISH_COMPLETE.json` SHA256 `f5569b019590eb09318515d3cec4095c7f05de9fd89cd63f694b2ca7b85ad2df`, pointer ``.
  audit: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030_finish/INDEPENDENT_AUDIT.json` SHA256 `2827d181d730c521476cd63e5628fa5efc8d9f87e3de2297a4fc2be6f9aff839`, pointer `/suites/transfer-v4`.
  verifier: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030_finish/verify_reference_kev.py` SHA256 `5f7470e50227a08574cf9b0d41846305ab269a14c356cc4a0ff1235f0a6bbbee`, pointer ``.
- Kev-9B / decision-v7: original TEST `cd7d129a84232e0c7a4e92b4840a6dfe14c8bb93c5d1904b526fa8c085325d2d`; historical row commitment `a80734446f098892bf44e300f6eef7d5a3a30af2a9ce041ca3bd115384f53655`; converted `55e21d63b93550ff2e1c98b32c2be558af02bde31c0633f8448d8f38d23fe1b2`; accepted converted ordered identity `8cd95f8d537fcbe688f64de16501093fa7486af4f63e0f980dab4215a7bbe2a2`. Original/row/converted payloads were not reopened.
  config: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/config.json` SHA256 `fb92f039d9203380c33063e6f3cfd9677eb8305e6994e900bcbfb87c45c8e98b`, pointer ``.
  terminal: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/REFERENCE_COMPLETE.json` SHA256 `7c4db1bb3986fa9d9831ecd4d3d94547177fe1f82d0e33a1e354052d7323f2a8`, pointer ``.
  finisher: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030_finish/FINISH_COMPLETE.json` SHA256 `43ad92bc2089c9a3cd76e6d50ea332992cca1df504892b0bb8486b771dd4ec16`, pointer ``.
  audit: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030_finish/INDEPENDENT_AUDIT.json` SHA256 `edf4e74c66ae7b57d11730e270a0e397aea8ff81843c88f26df8d3dfbab483c1`, pointer `/suites/decision-v7`.
  verifier: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030_finish/verify_reference_kev.py` SHA256 `5f7470e50227a08574cf9b0d41846305ab269a14c356cc4a0ff1235f0a6bbbee`, pointer ``.
- Kev-9B / transfer-v4: original TEST `c30a91274f9b483aac9e4f02ada5dea953b3f1a2829456e0bc07806c4e73b517`; historical row commitment `b89af144b0f638e5713e2e39b9a369cc6844be6b48d99327646f33f215153b38`; converted `43de4b7d6efb2d4b6b78b670ba82b98fefa324076fdda1b0462f5902ac02f7fc`; accepted converted ordered identity `10bcfca6f7933bdfdd0372b4b99b7b6aad81f97b51d2ef47dd750f2f90531ee2`. Original/row/converted payloads were not reopened.
  config: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/config.json` SHA256 `fb92f039d9203380c33063e6f3cfd9677eb8305e6994e900bcbfb87c45c8e98b`, pointer ``.
  terminal: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/REFERENCE_COMPLETE.json` SHA256 `7c4db1bb3986fa9d9831ecd4d3d94547177fe1f82d0e33a1e354052d7323f2a8`, pointer ``.
  finisher: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030_finish/FINISH_COMPLETE.json` SHA256 `43ad92bc2089c9a3cd76e6d50ea332992cca1df504892b0bb8486b771dd4ec16`, pointer ``.
  audit: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030_finish/INDEPENDENT_AUDIT.json` SHA256 `edf4e74c66ae7b57d11730e270a0e397aea8ff81843c88f26df8d3dfbab483c1`, pointer `/suites/transfer-v4`.
  verifier: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030_finish/verify_reference_kev.py` SHA256 `5f7470e50227a08574cf9b0d41846305ab269a14c356cc4a0ff1235f0a6bbbee`, pointer ``.


Source citations (full SHA256; RFC6901 JSON pointers; an empty pointer denotes the document)

- S1: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-s2/probability_panels/decision-v7~1test~1clean`
- S2: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-s2/counts/decision-v7~1test/clean/total`
- S3: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-s3/probability_panels/decision-v7~1test~1clean`
- S4: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-s3/counts/decision-v7~1test/clean/total`
- S5: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-base/probability_panels/decision-v7~1test~1clean`
- S6: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-base/counts/decision-v7~1test/clean/total`
- S7: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev08_test_20261030/decision-v7/report.json` SHA256 `feef081d053c5b63f32d11ffd10cff01c0d82ad17d6fd040b9b5ecfb41ca6aa2` pointer `/native/clean`
- S8: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-08b-r15.json` SHA256 `4b5c23de39bf59e073f6b42d1deadb3f76a1748c88ec4a372bb886f59e5b0d81` pointer `/candidate/locked_decision`
- S9: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev08_test_20261030/decision-v7/report.json` SHA256 `feef081d053c5b63f32d11ffd10cff01c0d82ad17d6fd040b9b5ecfb41ca6aa2` pointer `/raw_temperature_one/clean`
- S10: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-s2/probability_panels/transfer-v4~1test~1clean`
- S11: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-s2/counts/transfer-v4~1test/clean/total`
- S12: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-s3/probability_panels/transfer-v4~1test~1clean`
- S13: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-s3/counts/transfer-v4~1test/clean/total`
- S14: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-base/probability_panels/transfer-v4~1test~1clean`
- S15: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q0p8b-base/counts/transfer-v4~1test/clean/total`
- S16: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev08_test_20261030/transfer-v4/report.json` SHA256 `d26c15d32e6b532644f08328c19d529cfb64046bbd35e4064842af97c78ea786` pointer `/native/clean`
- S17: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-08b-r15.json` SHA256 `4b5c23de39bf59e073f6b42d1deadb3f76a1748c88ec4a372bb886f59e5b0d81` pointer `/candidate/locked_transfer`
- S18: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev08_test_20261030/transfer-v4/report.json` SHA256 `d26c15d32e6b532644f08328c19d529cfb64046bbd35e4064842af97c78ea786` pointer `/raw_temperature_one/clean`
- S19: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-s2/probability_panels/decision-v7~1test~1clean`
- S20: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-s2/counts/decision-v7~1test/clean/total`
- S21: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-s3/probability_panels/decision-v7~1test~1clean`
- S22: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-s3/counts/decision-v7~1test/clean/total`
- S23: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-base/probability_panels/decision-v7~1test~1clean`
- S24: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-base/counts/decision-v7~1test/clean/total`
- S25: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-s2/probability_panels/transfer-v4~1test~1clean`
- S26: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-s2/counts/transfer-v4~1test/clean/total`
- S27: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-s3/probability_panels/transfer-v4~1test~1clean`
- S28: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-s3/counts/transfer-v4~1test/clean/total`
- S29: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-base/probability_panels/transfer-v4~1test~1clean`
- S30: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q2b-base/counts/transfer-v4~1test/clean/total`
- S31: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-s2/probability_panels/decision-v7~1test~1clean`
- S32: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-s2/counts/decision-v7~1test/clean/total`
- S33: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-s3/probability_panels/decision-v7~1test~1clean`
- S34: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-s3/counts/decision-v7~1test/clean/total`
- S35: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-base/probability_panels/decision-v7~1test~1clean`
- S36: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-base/counts/decision-v7~1test/clean/total`
- S37: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/decision-v7/report.json` SHA256 `e723d9b05eb3cd8d5816ddf1cbbb0be2c41daa91f470c44028c864c70cd5d336` pointer `/native/clean`
- S38: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-4b-r10.json` SHA256 `2c30e7eaf19fb8b25b57c18b57907c146e37215b9f3499bfb541928e18a93984` pointer `/candidate/locked_decision`
- S39: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/decision-v7/report.json` SHA256 `e723d9b05eb3cd8d5816ddf1cbbb0be2c41daa91f470c44028c864c70cd5d336` pointer `/raw_temperature_one/clean`
- S40: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-s2/probability_panels/transfer-v4~1test~1clean`
- S41: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-s2/counts/transfer-v4~1test/clean/total`
- S42: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-s3/probability_panels/transfer-v4~1test~1clean`
- S43: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-s3/counts/transfer-v4~1test/clean/total`
- S44: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-base/probability_panels/transfer-v4~1test~1clean`
- S45: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q4b-base/counts/transfer-v4~1test/clean/total`
- S46: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/transfer-v4/report.json` SHA256 `f3f0ba4c7daae3c79caaae7fe2876adea8677d9fa282c6d329fc4009e1cdcdc7` pointer `/native/clean`
- S47: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-4b-r10.json` SHA256 `2c30e7eaf19fb8b25b57c18b57907c146e37215b9f3499bfb541928e18a93984` pointer `/candidate/locked_transfer`
- S48: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/transfer-v4/report.json` SHA256 `f3f0ba4c7daae3c79caaae7fe2876adea8677d9fa282c6d329fc4009e1cdcdc7` pointer `/raw_temperature_one/clean`
- S49: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-s2/probability_panels/decision-v7~1test~1clean`
- S50: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-s2/counts/decision-v7~1test/clean/total`
- S51: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-s3/probability_panels/decision-v7~1test~1clean`
- S52: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-s3/counts/decision-v7~1test/clean/total`
- S53: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-base/probability_panels/decision-v7~1test~1clean`
- S54: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-base/counts/decision-v7~1test/clean/total`
- S55: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/decision-v7/report.json` SHA256 `22e3b0ed7176457e0ff75b4d21c8d23a9193dc0cb6572a98717c986fce4f1042` pointer `/native/clean`
- S56: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-9b-r27.json` SHA256 `122f5d22e859d810b5798e230370b2acbd5f3b915fc8463c9af2cf48c0d664ad` pointer `/candidate/locked_decision`
- S57: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/decision-v7/report.json` SHA256 `22e3b0ed7176457e0ff75b4d21c8d23a9193dc0cb6572a98717c986fce4f1042` pointer `/raw_temperature_one/clean`
- S58: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-s2/probability_panels/transfer-v4~1test~1clean`
- S59: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-s2/counts/transfer-v4~1test/clean/total`
- S60: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-s3/probability_panels/transfer-v4~1test~1clean`
- S61: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-s3/counts/transfer-v4~1test/clean/total`
- S62: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-base/probability_panels/transfer-v4~1test~1clean`
- S63: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c` pointer `/roster/q9b-base/counts/transfer-v4~1test/clean/total`
- S64: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/transfer-v4/report.json` SHA256 `2f208a85734c10b4c7da3ecfaf610fb3c45a05849686c46230396fe3bfdbc908` pointer `/native/clean`
- S65: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-9b-r27.json` SHA256 `122f5d22e859d810b5798e230370b2acbd5f3b915fc8463c9af2cf48c0d664ad` pointer `/candidate/locked_transfer`
- S66: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/transfer-v4/report.json` SHA256 `2f208a85734c10b4c7da3ecfaf610fb3c45a05849686c46230396fe3bfdbc908` pointer `/raw_temperature_one/clean`
- S67: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/0`
- S68: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/1`
- S69: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/2`
- S70: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/3`
- S71: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/4`
- S72: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/5`
- S73: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/6`
- S74: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/7`
- S75: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/8`
- S76: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/9`
- S77: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/10`
- S78: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/11`
- S79: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/12`
- S80: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-comparison.json` SHA256 `f9cbafa221f577fd74d6dd57cf2907165bb15c04b71007d0b4c602dc89395d04` pointer `/reference_context/performance/accepted_historical_continuation_panels/13`
- S81: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev08_test_20261030/config.json` SHA256 `7d9164c998aad0b883af40be01d27ec131ab5262c8dddc481e6f48c34f99316e` pointer `/files/~1mnt~1cephfs~1xingchao~1datasets~1jev~1jaredpalmer__kev-suites~1v7~1decision-v7~1test.jsonl`
- S82: `/home/xingchao/workspace/nga/.local/reviews/reference-semantic-sol-20261105-v1/RESULT.json` SHA256 `a01adf065164ccce77bcc9650facfbcd1e36d2a957d521dce1302a045898fa34` pointer `/suites/decision-v7`
- S83: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev08_test_20261030/INDEPENDENT_AUDIT_V2.json` SHA256 `8a70d445757a077a13f7eadfb6116d32ae1d5e913646f99e51d793f72179f683` pointer `/suites/decision-v7`
- S84: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev08_test_20261030/config.json` SHA256 `7d9164c998aad0b883af40be01d27ec131ab5262c8dddc481e6f48c34f99316e` pointer `/files/~1mnt~1cephfs~1xingchao~1datasets~1jev~1jaredpalmer__kev-suites~1v4~1transfer-v4~1test.jsonl`
- S85: `/home/xingchao/workspace/nga/.local/reviews/reference-semantic-sol-20261105-v1/RESULT.json` SHA256 `a01adf065164ccce77bcc9650facfbcd1e36d2a957d521dce1302a045898fa34` pointer `/suites/transfer-v4`
- S86: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev08_test_20261030/INDEPENDENT_AUDIT_V2.json` SHA256 `8a70d445757a077a13f7eadfb6116d32ae1d5e913646f99e51d793f72179f683` pointer `/suites/transfer-v4`
- S87: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/config.json` SHA256 `49feee0bb22ca6c26487e1f6a1af4d9e2a9415382bd1db0d72badfb508f5c27a` pointer `/files/~1mnt~1cephfs~1xingchao~1datasets~1jev~1jaredpalmer__kev-suites~1v7~1decision-v7~1test.jsonl`
- S88: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030_finish/INDEPENDENT_AUDIT.json` SHA256 `2827d181d730c521476cd63e5628fa5efc8d9f87e3de2297a4fc2be6f9aff839` pointer `/suites/decision-v7`
- S89: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030_finish/FINISH_COMPLETE.json` SHA256 `f5569b019590eb09318515d3cec4095c7f05de9fd89cd63f694b2ca7b85ad2df` pointer ``
- S90: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/config.json` SHA256 `49feee0bb22ca6c26487e1f6a1af4d9e2a9415382bd1db0d72badfb508f5c27a` pointer `/files/~1mnt~1cephfs~1xingchao~1datasets~1jev~1jaredpalmer__kev-suites~1v4~1transfer-v4~1test.jsonl`
- S91: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030_finish/INDEPENDENT_AUDIT.json` SHA256 `2827d181d730c521476cd63e5628fa5efc8d9f87e3de2297a4fc2be6f9aff839` pointer `/suites/transfer-v4`
- S92: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/config.json` SHA256 `fb92f039d9203380c33063e6f3cfd9677eb8305e6994e900bcbfb87c45c8e98b` pointer `/files/~1mnt~1cephfs~1xingchao~1datasets~1jev~1jaredpalmer__kev-suites~1v7~1decision-v7~1test.jsonl`
- S93: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030_finish/INDEPENDENT_AUDIT.json` SHA256 `edf4e74c66ae7b57d11730e270a0e397aea8ff81843c88f26df8d3dfbab483c1` pointer `/suites/decision-v7`
- S94: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030_finish/FINISH_COMPLETE.json` SHA256 `43ad92bc2089c9a3cd76e6d50ea332992cca1df504892b0bb8486b771dd4ec16` pointer ``
- S95: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/config.json` SHA256 `fb92f039d9203380c33063e6f3cfd9677eb8305e6994e900bcbfb87c45c8e98b` pointer `/files/~1mnt~1cephfs~1xingchao~1datasets~1jev~1jaredpalmer__kev-suites~1v4~1transfer-v4~1test.jsonl`
- S96: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030_finish/INDEPENDENT_AUDIT.json` SHA256 `edf4e74c66ae7b57d11730e270a0e397aea8ff81843c88f26df8d3dfbab483c1` pointer `/suites/transfer-v4`

## Numerical table source keys

- R1: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q4b-base/probability_panels/decision-v7~1test~1clean`.
- R2: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q4b-s2/probability_panels/decision-v7~1test~1clean`.
- R3: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q4b-s3/probability_panels/decision-v7~1test~1clean`.
- R4: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/decision-v7/report.json` SHA256 `e723d9b05eb3cd8d5816ddf1cbbb0be2c41daa91f470c44028c864c70cd5d336`, pointer `/native/clean`.
- R5: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/decision-v7/report.json` SHA256 `e723d9b05eb3cd8d5816ddf1cbbb0be2c41daa91f470c44028c864c70cd5d336`, pointer `/raw_temperature_one/clean`.
- R6: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-4b-r10.json` SHA256 `2c30e7eaf19fb8b25b57c18b57907c146e37215b9f3499bfb541928e18a93984`, pointer `/candidate/locked_decision`.
- R7: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q4b-base/probability_panels/transfer-v4~1test~1clean`.
- R8: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q4b-s2/probability_panels/transfer-v4~1test~1clean`.
- R9: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q4b-s3/probability_panels/transfer-v4~1test~1clean`.
- R10: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/transfer-v4/report.json` SHA256 `f3f0ba4c7daae3c79caaae7fe2876adea8677d9fa282c6d329fc4009e1cdcdc7`, pointer `/native/clean`.
- R11: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev4_test_20261030/transfer-v4/report.json` SHA256 `f3f0ba4c7daae3c79caaae7fe2876adea8677d9fa282c6d329fc4009e1cdcdc7`, pointer `/raw_temperature_one/clean`.
- R12: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-4b-r10.json` SHA256 `2c30e7eaf19fb8b25b57c18b57907c146e37215b9f3499bfb541928e18a93984`, pointer `/candidate/locked_transfer`.
- R13: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q9b-base/probability_panels/decision-v7~1test~1clean`.
- R14: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q9b-s2/probability_panels/decision-v7~1test~1clean`.
- R15: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q9b-s3/probability_panels/decision-v7~1test~1clean`.
- R16: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/decision-v7/report.json` SHA256 `22e3b0ed7176457e0ff75b4d21c8d23a9193dc0cb6572a98717c986fce4f1042`, pointer `/native/clean`.
- R17: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/decision-v7/report.json` SHA256 `22e3b0ed7176457e0ff75b4d21c8d23a9193dc0cb6572a98717c986fce4f1042`, pointer `/raw_temperature_one/clean`.
- R18: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-9b-r27.json` SHA256 `122f5d22e859d810b5798e230370b2acbd5f3b915fc8463c9af2cf48c0d664ad`, pointer `/candidate/locked_decision`.
- R19: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q9b-base/probability_panels/transfer-v4~1test~1clean`.
- R20: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q9b-s2/probability_panels/transfer-v4~1test~1clean`.
- R21: `/home/xingchao/workspace/nga/.local/wiki-publish/RC1-Full-Family-Same-TEST-analysis.json` SHA256 `facb0e719044a181ac518ea63fa11d47408a1b0c76b2b385d80baeb33f4f6f2c`, pointer `/roster/q9b-s3/probability_panels/transfer-v4~1test~1clean`.
- R22: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/transfer-v4/report.json` SHA256 `2f208a85734c10b4c7da3ecfaf610fb3c45a05849686c46230396fe3bfdbc908`, pointer `/native/clean`.
- R23: `/mnt/cephfs/xingchao/experiments/jev/reference_inference/kev9_test_20261030/transfer-v4/report.json` SHA256 `2f208a85734c10b4c7da3ecfaf610fb3c45a05849686c46230396fe3bfdbc908`, pointer `/raw_temperature_one/clean`.
- R24: `/mnt/cephfs/xingchao/repos/jev/jaredpalmer__kev/runs/release/kev-9b-r27.json` SHA256 `122f5d22e859d810b5798e230370b2acbd5f3b915fc8463c9af2cf48c0d664ad`, pointer `/candidate/locked_transfer`.
