# Kev hard-v1 fixed Base TEST

**CPU prepared; protocol scientifically accepted within scope; execution packages and runtime admission pending.** No Base TEST results are available. See the [normative prospective protocol](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/KEV-HARD-FIXED-BASE-TEST.md) and its [accepted identity and source pins](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/KEV-HARD-FIXED-BASE-TEST-ACCEPTED.json).

The public hard-v1 TEST contains 700 source records and 1,088 questions: 826 choice, 226 Noul and 36 score. It is separate from BEV hard14479. All four Qwen3.5 Base models receive the same frozen population. There are 860 null definition entries in 213 questions; exact candidate names are retained and missing definitions remain missing. The 134 frozen different-input/different-gold pairs include 43 candidate-order changes, so scoring compares semantic identities. A lookup can solve this finite panel; the pair results do not establish generalization or causal input use. Training-split overlap and pretrained-weight contamination are unknown.

| Metric | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | --- | --- | --- | --- |
| Hard accuracy / 1,088 | pending | pending | pending | pending |
| Categorical Brier / NLL / ECE10 | pending | pending | pending | pending |
| Noul scalar Brier / 226 | pending | pending | pending | pending |
| Score MAE / RPS / 36 | pending | pending | pending | pending |
| Pairs changed / both correct, / 134 | pending | pending | pending | pending |

The numerical scope is now independently accepted: reuse existing implementation/protocol and perform the existing three-length, three-path DEV comparison on each exact Base checkpoint in fixed RC1 (9 forwards/model, 36 total). Old-image Base and RC1 Instruct receipts cannot substitute. No extra label-specific NPU probes are needed. The saved-record CPU scorer fixes are independently accepted and parent checks pass; actual four-model packages and post-release provenance integration remain pending. All four actual PLANs are now independently accepted as a configuration component: four reuse CLI rebuilds reproduce their bytes, four fresh-data builds pass, and 28 negative CLI cases reject. The reuse path avoids reopening or tokenizing the accepted payloads, under the disclosed unchanged-storage assumption; it does not establish new byte-identity evidence. These component acceptances are not launch admission or TEST results. See the [bounded numerical scope](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/KEV-HARD-BASE-RC1-NUMERICAL-SCOPE.json). Historical Kev 0.8B/4B/9B trained pointer-head native-T and raw-T1 results are separate contextual references; they are not equivalent to the local Base LM-label interface. There is no Kev 2B reference. See also [当前实验结论](Current-Conclusions).

Existing Base assets may be operationally reused under the [explicit unchanged-storage policy](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/KEV-HARD-BASE-ASSET-REUSE-POLICY.json). Missing historical file metadata alone no longer blocks these four exact models; this is not new weight-byte verification or proof of immutable storage. Observed identity drift still rejects. The same-Base RC1 numerical work and final executable-package review remain pending; no new TEST result or launch follows.
