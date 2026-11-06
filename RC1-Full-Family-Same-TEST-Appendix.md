# RC1 full-family same-TEST: registered numerical appendix

[Summary](RC1-Full-Family-Same-TEST) · [Accepted comparison JSON](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-Full-Family-Same-TEST-comparison.json) · [Numerical analysis JSON](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-Full-Family-Same-TEST-analysis.json) · [Findings JSON](https://raw.githubusercontent.com/wiki/chaosxingxc-orion/nga/RC1-Full-Family-Same-TEST-findings.json)

The tables below reproduce the accepted numerical tables and formatted registered panels. JSON pointers in the latter refer to the accepted comparison JSON. Earlier package status flags predate the independent final acceptance; the source JSON is preserved unchanged.

All values below are computed by scripts from the complete fixed roster. Accuracy is a fraction; effects/intervals are percentage points. All current clean raw and R0 counts agree; exact ties are zero. Accuracy is not consistency.

| Role | Suite | n | Raw correct | R0 correct | Raw accuracy | Ties |
| --- | --- | --- | --- | --- | --- | --- |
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

Paired two-seed effects; each seed and all discordants/signs are in analysis JSON.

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

T=1 continuation probability panels; per-role calibration probability and ECE bins retained in analysis JSON.

| Role | Suite | n | NLL | Summed Brier | ECE10 | Probability argmax mismatches |
| --- | --- | --- | --- | --- | --- | --- |
| q0p8b-s2 | decision-v7 | 1200 | 0.557682887051708 | 0.2515885759294919 | 0.0842603696237527 | 0 |
| q0p8b-s2 | transfer-v4 | 656 | 0.9651704791823417 | 0.48678237946020464 | 0.17203768943174672 | 0 |
| q0p8b-s3 | decision-v7 | 1200 | 0.533042762906718 | 0.2448404736284814 | 0.07209002015846114 | 0 |
| q0p8b-s3 | transfer-v4 | 656 | 0.9401300572557668 | 0.48366766907747827 | 0.16312470141366262 | 0 |
| q2b-s2 | decision-v7 | 1200 | 0.5198267755271638 | 0.2337179358777349 | 0.0781621250354703 | 0 |
| q2b-s2 | transfer-v4 | 656 | 0.8403292798199639 | 0.38715691361031873 | 0.14090139065658 | 0 |
| q2b-s3 | decision-v7 | 1200 | 0.5122180902402172 | 0.23841601142447597 | 0.07682143979226154 | 0 |
| q2b-s3 | transfer-v4 | 656 | 0.8360201118821825 | 0.40043280099798095 | 0.14642094908121558 | 0 |
| q4b-s2 | decision-v7 | 1200 | 0.4454932816007783 | 0.20349969315431282 | 0.06833888779191702 | 0 |
| q4b-s2 | transfer-v4 | 656 | 0.5399189622538656 | 0.2588279223247535 | 0.10436346765782087 | 0 |
| q4b-s3 | decision-v7 | 1200 | 0.4001119414069576 | 0.19424151235250092 | 0.05768652915878977 | 0 |
| q4b-s3 | transfer-v4 | 656 | 0.7273978909057913 | 0.3457067245679868 | 0.14348751827582007 | 0 |
| q9b-s2 | decision-v7 | 1200 | 0.40787093521197526 | 0.19107272878873655 | 0.06171394263658296 | 0 |
| q9b-s2 | transfer-v4 | 656 | 0.478837780079609 | 0.2256947932501645 | 0.08644714625055591 | 0 |
| q9b-s3 | decision-v7 | 1200 | 0.3949069961895851 | 0.19362965498220036 | 0.05731690155848812 | 0 |
| q9b-s3 | transfer-v4 | 656 | 0.4424539640368961 | 0.21010173381349787 | 0.06568338399613718 | 0 |
| q0p8b-base | decision-v7 | 1200 | 1.2800506340016993 | 0.5866313956700948 | 0.16620559475029067 | 0 |
| q0p8b-base | transfer-v4 | 656 | 0.9719721668658721 | 0.5266640394504013 | 0.11578158949952919 | 0 |
| q2b-base | decision-v7 | 1200 | 1.0247726513268416 | 0.4763074153829815 | 0.11145464222291797 | 0 |
| q2b-base | transfer-v4 | 656 | 0.8758312115309662 | 0.4468926400708698 | 0.14675170999224488 | 0 |
| q4b-base | decision-v7 | 1200 | 0.7390657373806505 | 0.3530672358292131 | 0.09391805573099848 | 0 |
| q4b-base | transfer-v4 | 656 | 0.6431676216617906 | 0.3479973262666931 | 0.09495257485911349 | 0 |
| q9b-base | decision-v7 | 1200 | 0.6427974625497013 | 0.30738665901207574 | 0.07877090351484799 | 0 |
| q9b-base | transfer-v4 | 656 | 0.5461408686627954 | 0.30656933051550156 | 0.0873848399276282 | 0 |

Controls, raw first-argmax accuracy. R0 uniform is zero because all multi-option scores tie; this expected degeneration is retained. Source/type/gold-position counts for every control are in analysis JSON.

| Role | Suite | Clean | Constant | Uniform raw | Drop input | Blank input |
| --- | --- | --- | --- | --- | --- | --- |
| q0p8b-s2 | decision-v7 | 0.8316666666666667 | 0.36666666666666664 | 0.33916666666666667 | 0.3675 | 0.3675 |
| q0p8b-s2 | transfer-v4 | 0.6859756097560976 | 0.4344512195121951 | 0.4192073170731707 | 0.42073170731707316 | 0.4253048780487805 |
| q0p8b-s3 | decision-v7 | 0.8366666666666667 | 0.36666666666666664 | 0.33916666666666667 | 0.33166666666666667 | 0.33416666666666667 |
| q0p8b-s3 | transfer-v4 | 0.6661585365853658 | 0.4344512195121951 | 0.4192073170731707 | 0.41615853658536583 | 0.4298780487804878 |
| q2b-s2 | decision-v7 | 0.8441666666666666 | 0.36666666666666664 | 0.33916666666666667 | 0.37333333333333335 | 0.37416666666666665 |
| q2b-s2 | transfer-v4 | 0.7484756097560976 | 0.4344512195121951 | 0.4192073170731707 | 0.45884146341463417 | 0.45426829268292684 |
| q2b-s3 | decision-v7 | 0.845 | 0.36666666666666664 | 0.33916666666666667 | 0.38333333333333336 | 0.3825 |
| q2b-s3 | transfer-v4 | 0.7484756097560976 | 0.4344512195121951 | 0.4192073170731707 | 0.4634146341463415 | 0.48628048780487804 |
| q4b-s2 | decision-v7 | 0.8641666666666666 | 0.36666666666666664 | 0.33916666666666667 | 0.36333333333333334 | 0.36333333333333334 |
| q4b-s2 | transfer-v4 | 0.823170731707317 | 0.4344512195121951 | 0.4192073170731707 | 0.4801829268292683 | 0.4817073170731707 |
| q4b-s3 | decision-v7 | 0.87 | 0.36666666666666664 | 0.33916666666666667 | 0.3575 | 0.36083333333333334 |
| q4b-s3 | transfer-v4 | 0.7835365853658537 | 0.4344512195121951 | 0.4192073170731707 | 0.4893292682926829 | 0.4817073170731707 |
| q9b-s2 | decision-v7 | 0.8725 | 0.36666666666666664 | 0.33916666666666667 | 0.37166666666666665 | 0.3725 |
| q9b-s2 | transfer-v4 | 0.8445121951219512 | 0.4344512195121951 | 0.4192073170731707 | 0.4954268292682927 | 0.49085365853658536 |
| q9b-s3 | decision-v7 | 0.8683333333333333 | 0.36666666666666664 | 0.33916666666666667 | 0.36 | 0.36083333333333334 |
| q9b-s3 | transfer-v4 | 0.8536585365853658 | 0.4344512195121951 | 0.4192073170731707 | 0.49085365853658536 | 0.4893292682926829 |
| q0p8b-base | decision-v7 | 0.5483333333333333 | 0.36666666666666664 | 0.33916666666666667 | 0.29333333333333333 | 0.305 |
| q0p8b-base | transfer-v4 | 0.6280487804878049 | 0.4344512195121951 | 0.4192073170731707 | 0.3932926829268293 | 0.4573170731707317 |
| q2b-base | decision-v7 | 0.6308333333333334 | 0.36666666666666664 | 0.33916666666666667 | 0.36333333333333334 | 0.35083333333333333 |
| q2b-base | transfer-v4 | 0.6432926829268293 | 0.4344512195121951 | 0.4192073170731707 | 0.4771341463414634 | 0.48323170731707316 |
| q4b-base | decision-v7 | 0.7616666666666667 | 0.36666666666666664 | 0.33916666666666667 | 0.36 | 0.33916666666666667 |
| q4b-base | transfer-v4 | 0.7576219512195121 | 0.4344512195121951 | 0.4192073170731707 | 0.49085365853658536 | 0.4634146341463415 |
| q9b-base | decision-v7 | 0.7933333333333333 | 0.36666666666666664 | 0.33916666666666667 | 0.3825 | 0.38333333333333336 |
| q9b-base | transfer-v4 | 0.788109756097561 | 0.4344512195121951 | 0.4192073170731707 | 0.5091463414634146 | 0.4893292682926829 |

Permutation: same-order pairs excluded, tied pairs dropped; both-correct share uses the flip denominator; permuted accuracy uses every permuted row. Trained arms are sanity metrics, Base arms untrained invariance context. NOTA shows both-sides-right to discriminate always/never-NOTA degeneration. Both tie rules and integer counts are archived.

| Role | Suite | All permuted | Same order | Tied drop | Flip n | Flips | Both correct | All permuted accuracy | NOTA n | Absent NOTA | Present accuracy | False NOTA | Both right |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q0p8b-s2 | decision-v7 | 96 | 30 | 0 | 66 | 2 | 60 | 0.9166666666666666 | 72 | 0.9722222222222222 | 0.875 | 0.1111111111111111 | 0.8472222222222222 |
| q0p8b-s2 | transfer-v4 | 36 | 1 | 0 | 35 | 7 | 20 | 0.6944444444444444 | 36 | 0.6666666666666666 | 0.5 | 0.2777777777777778 | 0.3333333333333333 |
| q0p8b-s3 | decision-v7 | 96 | 30 | 0 | 66 | 1 | 61 | 0.9375 | 72 | 0.9305555555555556 | 0.875 | 0.125 | 0.8194444444444444 |
| q0p8b-s3 | transfer-v4 | 36 | 1 | 0 | 35 | 5 | 19 | 0.6111111111111112 | 36 | 0.5555555555555556 | 0.4722222222222222 | 0.2777777777777778 | 0.25 |
| q2b-s2 | decision-v7 | 96 | 30 | 0 | 66 | 2 | 61 | 0.9583333333333334 | 72 | 1.0 | 0.9027777777777778 | 0.08333333333333333 | 0.9027777777777778 |
| q2b-s2 | transfer-v4 | 36 | 1 | 0 | 35 | 6 | 21 | 0.6944444444444444 | 36 | 0.75 | 0.5277777777777778 | 0.2222222222222222 | 0.4444444444444444 |
| q2b-s3 | decision-v7 | 96 | 30 | 0 | 66 | 2 | 61 | 0.9479166666666666 | 72 | 1.0 | 0.8888888888888888 | 0.1111111111111111 | 0.8888888888888888 |
| q2b-s3 | transfer-v4 | 36 | 1 | 0 | 35 | 4 | 21 | 0.6666666666666666 | 36 | 0.7222222222222222 | 0.5277777777777778 | 0.25 | 0.3888888888888889 |
| q4b-s2 | decision-v7 | 96 | 30 | 0 | 66 | 1 | 63 | 0.96875 | 72 | 0.9583333333333334 | 0.9027777777777778 | 0.09722222222222222 | 0.875 |
| q4b-s2 | transfer-v4 | 36 | 1 | 0 | 35 | 2 | 28 | 0.8333333333333334 | 36 | 0.6666666666666666 | 0.7222222222222222 | 0.16666666666666666 | 0.5 |
| q4b-s3 | decision-v7 | 96 | 30 | 0 | 66 | 1 | 62 | 0.96875 | 72 | 0.9722222222222222 | 0.9166666666666666 | 0.06944444444444445 | 0.9027777777777778 |
| q4b-s3 | transfer-v4 | 36 | 1 | 0 | 35 | 2 | 27 | 0.7777777777777778 | 36 | 0.5833333333333334 | 0.6944444444444444 | 0.16666666666666666 | 0.3888888888888889 |
| q9b-s2 | decision-v7 | 96 | 30 | 0 | 66 | 4 | 61 | 0.96875 | 72 | 0.9722222222222222 | 0.9444444444444444 | 0.041666666666666664 | 0.9305555555555556 |
| q9b-s2 | transfer-v4 | 36 | 1 | 0 | 35 | 1 | 29 | 0.8333333333333334 | 36 | 0.6388888888888888 | 0.6944444444444444 | 0.19444444444444445 | 0.4444444444444444 |
| q9b-s3 | decision-v7 | 96 | 30 | 0 | 66 | 2 | 61 | 0.9479166666666666 | 72 | 0.9861111111111112 | 0.9166666666666666 | 0.05555555555555555 | 0.9027777777777778 |
| q9b-s3 | transfer-v4 | 36 | 1 | 0 | 35 | 4 | 25 | 0.75 | 36 | 0.6388888888888888 | 0.7222222222222222 | 0.1388888888888889 | 0.4722222222222222 |
| q0p8b-base | decision-v7 | 96 | 30 | 0 | 66 | 26 | 29 | 0.625 | 72 | 0.3055555555555556 | 0.5277777777777778 | 0.05555555555555555 | 0.2222222222222222 |
| q0p8b-base | transfer-v4 | 36 | 1 | 0 | 35 | 9 | 13 | 0.4444444444444444 | 36 | 0.05555555555555555 | 0.5833333333333334 | 0.05555555555555555 | 0.05555555555555555 |
| q2b-base | decision-v7 | 96 | 30 | 0 | 66 | 15 | 38 | 0.6770833333333334 | 72 | 0.7361111111111112 | 0.4583333333333333 | 0.4027777777777778 | 0.3194444444444444 |
| q2b-base | transfer-v4 | 36 | 1 | 0 | 35 | 7 | 21 | 0.6388888888888888 | 36 | 0.3611111111111111 | 0.6111111111111112 | 0.2222222222222222 | 0.16666666666666666 |
| q4b-base | decision-v7 | 96 | 30 | 0 | 66 | 13 | 45 | 0.78125 | 72 | 0.2777777777777778 | 0.7638888888888888 | 0.0 | 0.2638888888888889 |
| q4b-base | transfer-v4 | 36 | 1 | 0 | 35 | 4 | 27 | 0.8055555555555556 | 36 | 0.3333333333333333 | 0.7222222222222222 | 0.1111111111111111 | 0.2222222222222222 |
| q9b-base | decision-v7 | 96 | 30 | 0 | 66 | 6 | 53 | 0.8333333333333334 | 72 | 0.2916666666666667 | 0.8472222222222222 | 0.0 | 0.2916666666666667 |
| q9b-base | transfer-v4 | 36 | 1 | 0 | 35 | 2 | 28 | 0.8611111111111112 | 36 | 0.05555555555555555 | 0.8055555555555556 | 0.0 | 0.05555555555555555 |

Operator harness columns; tau is not temperature. Full fit tables, per-tier diagnostics and utility grid retained for all12 roles. Transfer defaults0.5 for all656 rows in every role.

| Role | Suite | n | Operator accuracy | C rate | Rows by tau | Rows by tier |
| --- | --- | --- | --- | --- | --- | --- |
| q0p8b-s2 | decision-v7 | 1200 | 0.77 | 0.12416666666666666 | {"0.5": 320, "0.6": 280, "0.65": 80, "0.7": 80, "0.85": 80, "0.9": 99, "0.95": 261} | {"default": 160, "question": 240, "version": 800} |
| q0p8b-s2 | transfer-v4 | 656 | 0.6692073170731707 | 0.051829268292682924 | {"0.5": 656} | {"default": 656} |
| q0p8b-s3 | decision-v7 | 1200 | 0.785 | 0.10166666666666667 | {"0.5": 320, "0.55": 160, "0.6": 80, "0.65": 61, "0.85": 99, "0.9": 280, "0.95": 200} | {"default": 160, "question": 240, "version": 800} |
| q0p8b-s3 | transfer-v4 | 656 | 0.6463414634146342 | 0.057926829268292686 | {"0.5": 656} | {"default": 656} |
| q2b-s2 | decision-v7 | 1200 | 0.7941666666666667 | 0.1075 | {"0.5": 160, "0.55": 120, "0.65": 59, "0.7": 240, "0.75": 160, "0.8": 160, "0.9": 119, "0.95": 182} | {"default": 160, "question": 240, "version": 800} |
| q2b-s2 | transfer-v4 | 656 | 0.7332317073170732 | 0.03353658536585366 | {"0.5": 656} | {"default": 656} |
| q2b-s3 | decision-v7 | 1200 | 0.7916666666666666 | 0.105 | {"0.5": 240, "0.55": 80, "0.65": 80, "0.7": 80, "0.75": 59, "0.8": 80, "0.85": 341, "0.9": 160, "0.95": 80} | {"default": 160, "question": 240, "version": 800} |
| q2b-s3 | transfer-v4 | 656 | 0.7408536585365854 | 0.03201219512195122 | {"0.5": 656} | {"default": 656} |
| q4b-s2 | decision-v7 | 1200 | 0.83 | 0.07 | {"0.5": 240, "0.55": 80, "0.6": 80, "0.7": 160, "0.8": 80, "0.85": 19, "0.9": 319, "0.95": 222} | {"default": 160, "question": 240, "version": 800} |
| q4b-s2 | transfer-v4 | 656 | 0.8201219512195121 | 0.022865853658536585 | {"0.5": 656} | {"default": 656} |
| q4b-s3 | decision-v7 | 1200 | 0.8316666666666667 | 0.075 | {"0.5": 240, "0.55": 160, "0.7": 80, "0.8": 19, "0.85": 80, "0.9": 240, "0.95": 381} | {"default": 160, "question": 240, "version": 800} |
| q4b-s3 | transfer-v4 | 656 | 0.774390243902439 | 0.025914634146341462 | {"0.5": 656} | {"default": 656} |
| q9b-s2 | decision-v7 | 1200 | 0.8391666666666666 | 0.075 | {"0.5": 160, "0.55": 160, "0.6": 80, "0.65": 80, "0.7": 80, "0.75": 221, "0.8": 80, "0.85": 40, "0.9": 19, "0.95": 280} | {"default": 160, "question": 240, "version": 800} |
| q9b-s2 | transfer-v4 | 656 | 0.8384146341463414 | 0.022865853658536585 | {"0.5": 656} | {"default": 656} |
| q9b-s3 | decision-v7 | 1200 | 0.83 | 0.07833333333333334 | {"0.5": 240, "0.55": 240, "0.6": 80, "0.7": 200, "0.9": 159, "0.95": 281} | {"default": 160, "question": 240, "version": 800} |
| q9b-s3 | transfer-v4 | 656 | 0.8429878048780488 | 0.03201219512195122 | {"0.5": 656} | {"default": 656} |
| q0p8b-base | decision-v7 | 1200 | 0.41333333333333333 | 0.3958333333333333 | {"0.5": 340, "0.55": 160, "0.6": 119, "0.65": 61, "0.75": 80, "0.8": 80, "0.85": 80, "0.95": 280} | {"default": 160, "question": 240, "version": 800} |
| q0p8b-base | transfer-v4 | 656 | 0.6051829268292683 | 0.08079268292682927 | {"0.5": 656} | {"default": 656} |
| q2b-base | decision-v7 | 1200 | 0.5108333333333334 | 0.3225 | {"0.5": 218, "0.55": 320, "0.7": 221, "0.8": 240, "0.85": 161, "0.9": 40} | {"default": 160, "question": 240, "version": 800} |
| q2b-base | transfer-v4 | 656 | 0.6265243902439024 | 0.06097560975609756 | {"0.5": 656} | {"default": 656} |
| q4b-base | decision-v7 | 1200 | 0.6933333333333334 | 0.135 | {"0.5": 279, "0.55": 80, "0.6": 160, "0.65": 160, "0.7": 181, "0.75": 40, "0.8": 99, "0.85": 80, "0.9": 121} | {"default": 160, "question": 240, "version": 800} |
| q4b-base | transfer-v4 | 656 | 0.7530487804878049 | 0.019817073170731708 | {"0.5": 656} | {"default": 656} |
| q9b-base | decision-v7 | 1200 | 0.74 | 0.1075 | {"0.5": 400, "0.55": 240, "0.6": 80, "0.65": 199, "0.7": 80, "0.8": 80, "0.9": 121} | {"default": 160, "question": 240, "version": 800} |
| q9b-base | transfer-v4 | 656 | 0.7820121951219512 | 0.019817073170731708 | {"0.5": 656} | {"default": 656} |

Near-tie and vacuity census, all rows retained. Each listed item/gap/exposure remains in analysis JSON.

| Role | Suite | n | Exact ties | gap≤.001 | gap≤.01 | gap≤.1 | Singletons | Min gap |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q0p8b-s2 | decision-v7 | 1200 | 0 | 0 | 1 | 18 | 0 | 0.007582242818898521 |
| q0p8b-s2 | transfer-v4 | 656 | 0 | 0 | 3 | 16 | 0 | 0.0024662017822265625 |
| q0p8b-s3 | decision-v7 | 1200 | 0 | 0 | 3 | 19 | 0 | 0.006795106858589861 |
| q0p8b-s3 | transfer-v4 | 656 | 0 | 0 | 2 | 18 | 0 | 0.0023746490478515625 |
| q2b-s2 | decision-v7 | 1200 | 0 | 0 | 1 | 19 | 0 | 0.004558563232421875 |
| q2b-s2 | transfer-v4 | 656 | 0 | 0 | 0 | 16 | 0 | 0.019308090209960938 |
| q2b-s3 | decision-v7 | 1200 | 0 | 0 | 1 | 16 | 0 | 0.003922939368180778 |
| q2b-s3 | transfer-v4 | 656 | 0 | 0 | 3 | 9 | 0 | 0.00360107421875 |
| q4b-s2 | decision-v7 | 1200 | 0 | 0 | 2 | 17 | 0 | 0.0028057098388671875 |
| q4b-s2 | transfer-v4 | 656 | 0 | 0 | 1 | 7 | 0 | 0.00306779146194458 |
| q4b-s3 | decision-v7 | 1200 | 0 | 0 | 1 | 6 | 0 | 0.0026840507897816224 |
| q4b-s3 | transfer-v4 | 656 | 0 | 0 | 1 | 7 | 0 | 0.0074748992919921875 |
| q9b-s2 | decision-v7 | 1200 | 0 | 0 | 1 | 10 | 0 | 0.008243560799677141 |
| q9b-s2 | transfer-v4 | 656 | 0 | 0 | 1 | 7 | 0 | 0.008502006530761719 |
| q9b-s3 | decision-v7 | 1200 | 0 | 0 | 1 | 20 | 0 | 0.0068264007568359375 |
| q9b-s3 | transfer-v4 | 656 | 0 | 0 | 1 | 8 | 0 | 0.004404187204045229 |
| q0p8b-base | decision-v7 | 1200 | 0 | 0 | 10 | 73 | 0 | 0.001056860972312279 |
| q0p8b-base | transfer-v4 | 656 | 0 | 0 | 5 | 36 | 0 | 0.0020694732666015625 |
| q2b-base | decision-v7 | 1200 | 0 | 0 | 8 | 51 | 0 | 0.003051148261874914 |
| q2b-base | transfer-v4 | 656 | 0 | 0 | 2 | 22 | 0 | 0.0055561065673828125 |
| q4b-base | decision-v7 | 1200 | 0 | 0 | 5 | 33 | 0 | 0.002401139121502638 |
| q4b-base | transfer-v4 | 656 | 0 | 0 | 0 | 13 | 0 | 0.013118743896484375 |
| q9b-base | decision-v7 | 1200 | 0 | 0 | 1 | 24 | 0 | 0.008453516857116483 |
| q9b-base | transfer-v4 | 656 | 0 | 1 | 4 | 13 | 0 | 0.0008144378662109375 |

Aggregate adverse controls (including equality), both raw/R0 rules; full source-level adverse and endpoint/small-n census in findings JSON.

| Role | Suite | Rule | Control | n | Clean | Control | Control−clean pp |
| --- | --- | --- | --- | --- | --- | --- | --- |

Probability metrics worse than own Base; all improvements remain alongside them in analysis JSON.

| Cell | Seed | Metric | Candidate | Base | Difference |
| --- | --- | --- | --- | --- | --- |
| q0p8b/transfer-v4 | 2 | ece10 | 0.17203768943174672 | 0.11578158949952919 | 0.05625609993221753 |
| q0p8b/transfer-v4 | 3 | ece10 | 0.16312470141366262 | 0.11578158949952919 | 0.04734311191413343 |
| q4b/transfer-v4 | 2 | ece10 | 0.10436346765782087 | 0.09495257485911349 | 0.009410892798707382 |
| q4b/transfer-v4 | 3 | ece10 | 0.14348751827582007 | 0.09495257485911349 | 0.04853494341670658 |
| q4b/transfer-v4 | 3 | nll | 0.7273978909057913 | 0.6431676216617906 | 0.08423026924400068 |

Historical local Kev-0.8B pointer context only. Native T=2.3510958125672174 and T1 are separate. Accuracy/ECE use binary64-probability first argmax; current continuation uses raw-score first argmax. No matched item-prediction agreement or paired reference loss claim.

| Suite/mask | Convention | T | n | Accuracy | NLL | Brier | ECE |
| --- | --- | --- | --- | --- | --- | --- | --- |
| decision-v7/clean | native | 2.3510958125672174 | 1200 | 0.8375 | 0.43202451889127286 | 0.23050123613282825 | 0.018980717373571886 |
| decision-v7/clean | raw_temperature_one | 1.0 | 1200 | 0.8375 | 0.6084585343338815 | 0.26103740233187667 | 0.1003310759238902 |
| transfer-v4/clean | native | 2.3510958125672174 | 656 | 0.6966463414634146 | 0.673408793906059 | 0.39663805885216114 | 0.04637503071810191 |
| transfer-v4/clean | raw_temperature_one | 1.0 | 656 | 0.6966463414634146 | 0.7375290161798219 | 0.41644491122294164 | 0.09926405234615995 |

Historical accepted T=1 continuation panels, separate from current twelve roles.

| Member | Suite | n | Accuracy | NLL | Summed Brier | ECE10 |
| --- | --- | --- | --- | --- | --- | --- |
| k0_base | decision-v7 | 1200 | 0.5483333333333333 | 1.2800506340016993 | 0.5866313956700948 | 0.16620559475029067 |
| k0_base | transfer-v4 | 656 | 0.6280487804878049 | 0.9719721668658721 | 0.5266640394504013 | 0.11578158949952919 |
| k0_instruct | decision-v7 | 1200 | 0.4166666666666667 | 1.4362819341044177 | 0.7037416133078289 | 0.19331923256395125 |
| k0_instruct | transfer-v4 | 656 | 0.4847560975609756 | 1.188008698996202 | 0.6833613306352836 | 0.20024855684164833 |
| primary_s2 | decision-v7 | 1200 | 0.8291666666666667 | 0.5562490677110694 | 0.2540736789441188 | 0.08572086505066008 |
| primary_s2 | transfer-v4 | 656 | 0.6753048780487805 | 0.9489682980248156 | 0.4876814473974099 | 0.16651293859166533 |
| primary_s3 | decision-v7 | 1200 | 0.8375 | 0.5208144432896477 | 0.24255211575152458 | 0.06915704381610989 |
| primary_s3 | transfer-v4 | 656 | 0.6753048780487805 | 0.9695533612621481 | 0.48944512931443934 | 0.1623954725102152 |
| pt_s2 | decision-v7 | 1200 | 0.8325 | 0.5598104811708162 | 0.2547739863797039 | 0.08492785733644269 |
| pt_s2 | transfer-v4 | 656 | 0.6920731707317073 | 0.8466408146615502 | 0.45251908004669034 | 0.14855401467687412 |
| pt_s3 | decision-v7 | 1200 | 0.835 | 0.5545706942447989 | 0.2524398114359716 | 0.07970055702228039 |
| pt_s3 | transfer-v4 | 656 | 0.6722560975609756 | 0.9041238457330364 | 0.47123338604152193 | 0.1663899978464187 |
| qo_s2 | decision-v7 | 1200 | 0.38333333333333336 | 1.4117259911765758 | 0.658677546500938 | 0.053099998510015615 |
| qo_s2 | transfer-v4 | 656 | 0.45121951219512196 | 1.033602002950785 | 0.6212959557869554 | 0.09865270870301925 |

Actual clean count/hash/ordered-identity agreement with accepted reference mapping.

| Suite | n | Converted data hash | Ordered identity hash |
| --- | --- | --- | --- |
| decision-v7 | 1200 | 55e21d63b93550ff2e1c98b32c2be558af02bde31c0633f8448d8f38d23fe1b2 | 8cd95f8d537fcbe688f64de16501093fa7486af4f63e0f980dab4215a7bbe2a2 |
| transfer-v4 | 656 | 43de4b7d6efb2d4b6b78b670ba82b98fefa324076fdda1b0462f5902ac02f7fc | 10bcfca6f7933bdfdd0372b4b99b7b6aad81f97b51d2ef47dd750f2f90531ee2 |

Limitations

- Conditional question-level descriptive intervals; not training-seed, cluster, multiplicity or universal-success inference.
- Aggregate accuracy is not consistency. No G1/G2/G3, adoption or selection claim.
- T=1 continuation panels differ from native/reference interfaces and their historical temperatures.
- No actual results may be published before independent numerical and final evidence review.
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
- Independent Astra scientific review remains required; this is a private computational analysis, not publication authorization.


## Additional registered panels and JSON pointers

## decision-v7 / TEST — continuation readout

Raw = first argmax; R0 = ties treated as incorrect. Accuracy is a fraction (0–1); counts are stored correct counts; effects and 90% intervals are in percentage points versus own Base.

| Size | Model | Status | n | Raw correct | Raw accuracy (fraction) | R0 correct | R0 accuracy (fraction) | Raw Δ pp | Raw 90% CI pp | R0 Δ pp | R0 90% CI pp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q0p8b | Base | reconstructed | 1200 | 658 | 0.548333 | 658 | 0.548333 | unavailable (missing) | unavailable (missing) | unavailable (missing) | unavailable (missing) |
| q0p8b | seed 2 | reconstructed | 1200 | 998 | 0.831667 | 998 | 0.831667 | 28.3333 | [25.666666666666664,31.0] | 28.3333 | [25.666666666666664,31.0] |
| q0p8b | seed 3 | reconstructed | 1200 | 1004 | 0.836667 | 1004 | 0.836667 | 28.8333 | [26.166666666666664,31.5] | 28.8333 | [26.166666666666664,31.5] |
| q0p8b | two-seed effect (raw) | complete | 1200 | — | — | — | — | 28.5833 | [26.0,31.166666666666664] | — | — |
| q0p8b | two-seed effect (r0) | complete | 1200 | — | — | — | — | — | — | 28.5833 | [26.0,31.166666666666664] |
| q2b | Base | reconstructed | 1200 | 757 | 0.630833 | 757 | 0.630833 | unavailable (missing) | unavailable (missing) | unavailable (missing) | unavailable (missing) |
| q2b | seed 2 | reconstructed | 1200 | 1013 | 0.844167 | 1013 | 0.844167 | 21.3333 | [18.916666666666668,23.75] | 21.3333 | [18.916666666666668,23.75] |
| q2b | seed 3 | reconstructed | 1200 | 1014 | 0.845 | 1014 | 0.845 | 21.4167 | [18.916666666666668,23.833333333333336] | 21.4167 | [18.916666666666668,23.833333333333336] |
| q2b | two-seed effect (raw) | complete | 1200 | — | — | — | — | 21.375 | [19.0,23.75] | — | — |
| q2b | two-seed effect (r0) | complete | 1200 | — | — | — | — | — | — | 21.375 | [19.0,23.75] |
| q4b | Base | reconstructed | 1200 | 914 | 0.761667 | 914 | 0.761667 | unavailable (missing) | unavailable (missing) | unavailable (missing) | unavailable (missing) |
| q4b | seed 2 | reconstructed | 1200 | 1037 | 0.864167 | 1037 | 0.864167 | 10.25 | [8.25,12.333333333333334] | 10.25 | [8.25,12.333333333333334] |
| q4b | seed 3 | reconstructed | 1200 | 1044 | 0.87 | 1044 | 0.87 | 10.8333 | [8.916666666666668,12.833333333333332] | 10.8333 | [8.916666666666668,12.833333333333332] |
| q4b | two-seed effect (raw) | complete | 1200 | — | — | — | — | 10.5417 | [8.625,12.5] | — | — |
| q4b | two-seed effect (r0) | complete | 1200 | — | — | — | — | — | — | 10.5417 | [8.625,12.5] |
| q9b | Base | reconstructed | 1200 | 952 | 0.793333 | 952 | 0.793333 | unavailable (missing) | unavailable (missing) | unavailable (missing) | unavailable (missing) |
| q9b | seed 2 | reconstructed | 1200 | 1047 | 0.8725 | 1047 | 0.8725 | 7.91667 | [6.0,9.833333333333332] | 7.91667 | [6.0,9.833333333333332] |
| q9b | seed 3 | reconstructed | 1200 | 1042 | 0.868333 | 1042 | 0.868333 | 7.5 | [5.583333333333333,9.5] | 7.5 | [5.583333333333333,9.5] |
| q9b | two-seed effect (raw) | complete | 1200 | — | — | — | — | 7.70833 | [5.875,9.583333333333334] | — | — |
| q9b | two-seed effect (r0) | complete | 1200 | — | — | — | — | — | — | 7.70833 | [5.875,9.583333333333334] |

### Per-source breakdown

| Size | Model | Source / task | n | Raw accuracy (fraction) | R0 accuracy (fraction) | Ties |
| --- | --- | --- | --- | --- | --- | --- |
| q0p8b | Base | kev-agnews | 240 | 0.691667 | 0.691667 | 0 |
| q0p8b | Base | kev-amazon | 80 | 0.175 | 0.175 | 0 |
| q0p8b | Base | kev-banking77 | 80 | 0.1875 | 0.1875 | 0 |
| q0p8b | Base | kev-boolq | 80 | 0.7125 | 0.7125 | 0 |
| q0p8b | Base | kev-contrastive | 160 | 0.4125 | 0.4125 | 0 |
| q0p8b | Base | kev-dbpedia14 | 80 | 0.8875 | 0.8875 | 0 |
| q0p8b | Base | kev-imdb | 80 | 0.775 | 0.775 | 0 |
| q0p8b | Base | kev-mnli | 80 | 0.475 | 0.475 | 0 |
| q0p8b | Base | kev-sst5 | 80 | 0.4 | 0.4 | 0 |
| q0p8b | Base | kev-trec | 80 | 0.625 | 0.625 | 0 |
| q0p8b | Base | kev-yelp | 160 | 0.54375 | 0.54375 | 0 |
| q0p8b | seed 2 | kev-agnews | 240 | 0.9125 | 0.9125 | 0 |
| q0p8b | seed 2 | kev-amazon | 80 | 0.525 | 0.525 | 0 |
| q0p8b | seed 2 | kev-banking77 | 80 | 0.7625 | 0.7625 | 0 |
| q0p8b | seed 2 | kev-boolq | 80 | 0.7375 | 0.7375 | 0 |
| q0p8b | seed 2 | kev-contrastive | 160 | 0.93125 | 0.93125 | 0 |
| q0p8b | seed 2 | kev-dbpedia14 | 80 | 1 | 1 | 0 |
| q0p8b | seed 2 | kev-imdb | 80 | 0.9125 | 0.9125 | 0 |
| q0p8b | seed 2 | kev-mnli | 80 | 0.9 | 0.9 | 0 |
| q0p8b | seed 2 | kev-sst5 | 80 | 0.5625 | 0.5625 | 0 |
| q0p8b | seed 2 | kev-trec | 80 | 0.9625 | 0.9625 | 0 |
| q0p8b | seed 2 | kev-yelp | 160 | 0.75625 | 0.75625 | 0 |
| q0p8b | seed 3 | kev-agnews | 240 | 0.925 | 0.925 | 0 |
| q0p8b | seed 3 | kev-amazon | 80 | 0.5 | 0.5 | 0 |
| q0p8b | seed 3 | kev-banking77 | 80 | 0.775 | 0.775 | 0 |
| q0p8b | seed 3 | kev-boolq | 80 | 0.7375 | 0.7375 | 0 |
| q0p8b | seed 3 | kev-contrastive | 160 | 0.925 | 0.925 | 0 |
| q0p8b | seed 3 | kev-dbpedia14 | 80 | 1 | 1 | 0 |
| q0p8b | seed 3 | kev-imdb | 80 | 0.9125 | 0.9125 | 0 |
| q0p8b | seed 3 | kev-mnli | 80 | 0.9125 | 0.9125 | 0 |
| q0p8b | seed 3 | kev-sst5 | 80 | 0.5625 | 0.5625 | 0 |
| q0p8b | seed 3 | kev-trec | 80 | 0.975 | 0.975 | 0 |
| q0p8b | seed 3 | kev-yelp | 160 | 0.775 | 0.775 | 0 |
| q2b | Base | kev-agnews | 240 | 0.804167 | 0.804167 | 0 |
| q2b | Base | kev-amazon | 80 | 0.3125 | 0.3125 | 0 |
| q2b | Base | kev-banking77 | 80 | 0.2625 | 0.2625 | 0 |
| q2b | Base | kev-boolq | 80 | 0.8375 | 0.8375 | 0 |
| q2b | Base | kev-contrastive | 160 | 0.58125 | 0.58125 | 0 |
| q2b | Base | kev-dbpedia14 | 80 | 0.8875 | 0.8875 | 0 |
| q2b | Base | kev-imdb | 80 | 0.8625 | 0.8625 | 0 |
| q2b | Base | kev-mnli | 80 | 0.3875 | 0.3875 | 0 |
| q2b | Base | kev-sst5 | 80 | 0.325 | 0.325 | 0 |
| q2b | Base | kev-trec | 80 | 0.7375 | 0.7375 | 0 |
| q2b | Base | kev-yelp | 160 | 0.6375 | 0.6375 | 0 |
| q2b | seed 2 | kev-agnews | 240 | 0.916667 | 0.916667 | 0 |
| q2b | seed 2 | kev-amazon | 80 | 0.525 | 0.525 | 0 |
| q2b | seed 2 | kev-banking77 | 80 | 0.8 | 0.8 | 0 |
| q2b | seed 2 | kev-boolq | 80 | 0.825 | 0.825 | 0 |
| q2b | seed 2 | kev-contrastive | 160 | 0.94375 | 0.94375 | 0 |
| q2b | seed 2 | kev-dbpedia14 | 80 | 0.9875 | 0.9875 | 0 |
| q2b | seed 2 | kev-imdb | 80 | 0.9125 | 0.9125 | 0 |
| q2b | seed 2 | kev-mnli | 80 | 0.9 | 0.9 | 0 |
| q2b | seed 2 | kev-sst5 | 80 | 0.5875 | 0.5875 | 0 |
| q2b | seed 2 | kev-trec | 80 | 0.9625 | 0.9625 | 0 |
| q2b | seed 2 | kev-yelp | 160 | 0.7625 | 0.7625 | 0 |
| q2b | seed 3 | kev-agnews | 240 | 0.9125 | 0.9125 | 0 |
| q2b | seed 3 | kev-amazon | 80 | 0.5625 | 0.5625 | 0 |
| q2b | seed 3 | kev-banking77 | 80 | 0.7875 | 0.7875 | 0 |
| q2b | seed 3 | kev-boolq | 80 | 0.825 | 0.825 | 0 |
| q2b | seed 3 | kev-contrastive | 160 | 0.95625 | 0.95625 | 0 |
| q2b | seed 3 | kev-dbpedia14 | 80 | 1 | 1 | 0 |
| q2b | seed 3 | kev-imdb | 80 | 0.925 | 0.925 | 0 |
| q2b | seed 3 | kev-mnli | 80 | 0.8625 | 0.8625 | 0 |
| q2b | seed 3 | kev-sst5 | 80 | 0.6125 | 0.6125 | 0 |
| q2b | seed 3 | kev-trec | 80 | 0.9625 | 0.9625 | 0 |
| q2b | seed 3 | kev-yelp | 160 | 0.74375 | 0.74375 | 0 |
| q4b | Base | kev-agnews | 240 | 0.8 | 0.8 | 0 |
| q4b | Base | kev-amazon | 80 | 0.4875 | 0.4875 | 0 |
| q4b | Base | kev-banking77 | 80 | 0.6 | 0.6 | 0 |
| q4b | Base | kev-boolq | 80 | 0.8875 | 0.8875 | 0 |
| q4b | Base | kev-contrastive | 160 | 0.83125 | 0.83125 | 0 |
| q4b | Base | kev-dbpedia14 | 80 | 0.95 | 0.95 | 0 |
| q4b | Base | kev-imdb | 80 | 0.925 | 0.925 | 0 |
| q4b | Base | kev-mnli | 80 | 0.725 | 0.725 | 0 |
| q4b | Base | kev-sst5 | 80 | 0.55 | 0.55 | 0 |
| q4b | Base | kev-trec | 80 | 0.825 | 0.825 | 0 |
| q4b | Base | kev-yelp | 160 | 0.70625 | 0.70625 | 0 |
| q4b | seed 2 | kev-agnews | 240 | 0.929167 | 0.929167 | 0 |
| q4b | seed 2 | kev-amazon | 80 | 0.5875 | 0.5875 | 0 |
| q4b | seed 2 | kev-banking77 | 80 | 0.825 | 0.825 | 0 |
| q4b | seed 2 | kev-boolq | 80 | 0.875 | 0.875 | 0 |
| q4b | seed 2 | kev-contrastive | 160 | 0.9625 | 0.9625 | 0 |
| q4b | seed 2 | kev-dbpedia14 | 80 | 0.9875 | 0.9875 | 0 |
| q4b | seed 2 | kev-imdb | 80 | 0.95 | 0.95 | 0 |
| q4b | seed 2 | kev-mnli | 80 | 0.925 | 0.925 | 0 |
| q4b | seed 2 | kev-sst5 | 80 | 0.575 | 0.575 | 0 |
| q4b | seed 2 | kev-trec | 80 | 0.9625 | 0.9625 | 0 |
| q4b | seed 2 | kev-yelp | 160 | 0.78125 | 0.78125 | 0 |
| q4b | seed 3 | kev-agnews | 240 | 0.933333 | 0.933333 | 0 |
| q4b | seed 3 | kev-amazon | 80 | 0.55 | 0.55 | 0 |
| q4b | seed 3 | kev-banking77 | 80 | 0.875 | 0.875 | 0 |
| q4b | seed 3 | kev-boolq | 80 | 0.875 | 0.875 | 0 |
| q4b | seed 3 | kev-contrastive | 160 | 0.94375 | 0.94375 | 0 |
| q4b | seed 3 | kev-dbpedia14 | 80 | 1 | 1 | 0 |
| q4b | seed 3 | kev-imdb | 80 | 0.95 | 0.95 | 0 |
| q4b | seed 3 | kev-mnli | 80 | 0.925 | 0.925 | 0 |
| q4b | seed 3 | kev-sst5 | 80 | 0.6125 | 0.6125 | 0 |
| q4b | seed 3 | kev-trec | 80 | 0.975 | 0.975 | 0 |
| q4b | seed 3 | kev-yelp | 160 | 0.8 | 0.8 | 0 |
| q9b | Base | kev-agnews | 240 | 0.795833 | 0.795833 | 0 |
| q9b | Base | kev-amazon | 80 | 0.5625 | 0.5625 | 0 |
| q9b | Base | kev-banking77 | 80 | 0.675 | 0.675 | 0 |
| q9b | Base | kev-boolq | 80 | 0.9 | 0.9 | 0 |
| q9b | Base | kev-contrastive | 160 | 0.85 | 0.85 | 0 |
| q9b | Base | kev-dbpedia14 | 80 | 0.975 | 0.975 | 0 |
| q9b | Base | kev-imdb | 80 | 0.95 | 0.95 | 0 |
| q9b | Base | kev-mnli | 80 | 0.8125 | 0.8125 | 0 |
| q9b | Base | kev-sst5 | 80 | 0.575 | 0.575 | 0 |
| q9b | Base | kev-trec | 80 | 0.8625 | 0.8625 | 0 |
| q9b | Base | kev-yelp | 160 | 0.75 | 0.75 | 0 |
| q9b | seed 2 | kev-agnews | 240 | 0.925 | 0.925 | 0 |
| q9b | seed 2 | kev-amazon | 80 | 0.5625 | 0.5625 | 0 |
| q9b | seed 2 | kev-banking77 | 80 | 0.85 | 0.85 | 0 |
| q9b | seed 2 | kev-boolq | 80 | 0.8375 | 0.8375 | 0 |
| q9b | seed 2 | kev-contrastive | 160 | 0.975 | 0.975 | 0 |
| q9b | seed 2 | kev-dbpedia14 | 80 | 1 | 1 | 0 |
| q9b | seed 2 | kev-imdb | 80 | 0.975 | 0.975 | 0 |
| q9b | seed 2 | kev-mnli | 80 | 0.95 | 0.95 | 0 |
| q9b | seed 2 | kev-sst5 | 80 | 0.6125 | 0.6125 | 0 |
| q9b | seed 2 | kev-trec | 80 | 0.9625 | 0.9625 | 0 |
| q9b | seed 2 | kev-yelp | 160 | 0.80625 | 0.80625 | 0 |
| q9b | seed 3 | kev-agnews | 240 | 0.929167 | 0.929167 | 0 |
| q9b | seed 3 | kev-amazon | 80 | 0.6125 | 0.6125 | 0 |
| q9b | seed 3 | kev-banking77 | 80 | 0.8125 | 0.8125 | 0 |
| q9b | seed 3 | kev-boolq | 80 | 0.8375 | 0.8375 | 0 |
| q9b | seed 3 | kev-contrastive | 160 | 0.9625 | 0.9625 | 0 |
| q9b | seed 3 | kev-dbpedia14 | 80 | 1 | 1 | 0 |
| q9b | seed 3 | kev-imdb | 80 | 0.975 | 0.975 | 0 |
| q9b | seed 3 | kev-mnli | 80 | 0.925 | 0.925 | 0 |
| q9b | seed 3 | kev-sst5 | 80 | 0.6375 | 0.6375 | 0 |
| q9b | seed 3 | kev-trec | 80 | 0.975 | 0.975 | 0 |
| q9b | seed 3 | kev-yelp | 160 | 0.76875 | 0.76875 | 0 |

### T=1 continuation probability panels

Each model has its own probability panel. These are separate from reference pointer-head panels. Accuracy and ECE10 correctness use first argmax of raw scores.

| Size | Model | n | Accuracy (fraction) | NLL | Brier sum | ECE10 |
| --- | --- | --- | --- | --- | --- | --- |
| q0p8b | Base | 1200 | 0.548333 | 1.28005 | 0.586631 | 0.166206 |
| q0p8b | seed 2 | 1200 | 0.831667 | 0.557683 | 0.251589 | 0.0842604 |
| q0p8b | seed 3 | 1200 | 0.836667 | 0.533043 | 0.24484 | 0.07209 |
| q2b | Base | 1200 | 0.630833 | 1.02477 | 0.476307 | 0.111455 |
| q2b | seed 2 | 1200 | 0.844167 | 0.519827 | 0.233718 | 0.0781621 |
| q2b | seed 3 | 1200 | 0.845 | 0.512218 | 0.238416 | 0.0768214 |
| q4b | Base | 1200 | 0.761667 | 0.739066 | 0.353067 | 0.0939181 |
| q4b | seed 2 | 1200 | 0.864167 | 0.445493 | 0.2035 | 0.0683389 |
| q4b | seed 3 | 1200 | 0.87 | 0.400112 | 0.194242 | 0.0576865 |
| q9b | Base | 1200 | 0.793333 | 0.642797 | 0.307387 | 0.0787709 |
| q9b | seed 2 | 1200 | 0.8725 | 0.407871 | 0.191073 | 0.0617139 |
| q9b | seed 3 | 1200 | 0.868333 | 0.394907 | 0.19363 | 0.0573169 |

### Detailed registered evidence

The pinned input contains the original values and denominators at these paths; no arrays or derived values are recreated here.

- q0p8b comparison status, per-seed discordants, both effect intervals and positive/negative/zero counts: `/comparisons/q0p8b~1decision-v7`.
  - q0p8b-base: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q0p8b-base/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q0p8b-base/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q0p8b-base/panels/token_duplicate_audit`.
  - q0p8b-s2: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q0p8b-s2/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q0p8b-s2/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q0p8b-s2/panels/token_duplicate_audit`.
  - q0p8b-s3: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q0p8b-s3/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q0p8b-s3/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q0p8b-s3/panels/token_duplicate_audit`.
- q2b comparison status, per-seed discordants, both effect intervals and positive/negative/zero counts: `/comparisons/q2b~1decision-v7`.
  - q2b-base: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q2b-base/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q2b-base/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q2b-base/panels/token_duplicate_audit`.
  - q2b-s2: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q2b-s2/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q2b-s2/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q2b-s2/panels/token_duplicate_audit`.
  - q2b-s3: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q2b-s3/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q2b-s3/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q2b-s3/panels/token_duplicate_audit`.
- q4b comparison status, per-seed discordants, both effect intervals and positive/negative/zero counts: `/comparisons/q4b~1decision-v7`.
  - q4b-base: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q4b-base/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q4b-base/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q4b-base/panels/token_duplicate_audit`.
  - q4b-s2: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q4b-s2/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q4b-s2/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q4b-s2/panels/token_duplicate_audit`.
  - q4b-s3: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q4b-s3/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q4b-s3/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q4b-s3/panels/token_duplicate_audit`.
- q9b comparison status, per-seed discordants, both effect intervals and positive/negative/zero counts: `/comparisons/q9b~1decision-v7`.
  - q9b-base: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q9b-base/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q9b-base/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q9b-base/panels/token_duplicate_audit`.
  - q9b-s2: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q9b-s2/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q9b-s2/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q9b-s2/panels/token_duplicate_audit`.
  - q9b-s3: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q9b-s3/panels/partitions/decision-v7~1test`; T=1 calibration bins, mismatches and ties: `/roster/q9b-s3/panels/probability_panels/decision-v7~1test~1clean`; token duplicate audit: `/roster/q9b-s3/panels/token_duplicate_audit`.

## transfer-v4 / TEST — continuation readout

Raw = first argmax; R0 = ties treated as incorrect. Accuracy is a fraction (0–1); counts are stored correct counts; effects and 90% intervals are in percentage points versus own Base.

| Size | Model | Status | n | Raw correct | Raw accuracy (fraction) | R0 correct | R0 accuracy (fraction) | Raw Δ pp | Raw 90% CI pp | R0 Δ pp | R0 90% CI pp |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q0p8b | Base | reconstructed | 656 | 412 | 0.628049 | 412 | 0.628049 | unavailable (missing) | unavailable (missing) | unavailable (missing) | unavailable (missing) |
| q0p8b | seed 2 | reconstructed | 656 | 450 | 0.685976 | 450 | 0.685976 | 5.79268 | [2.4390243902439024,9.146341463414634] | 5.79268 | [2.4390243902439024,9.146341463414634] |
| q0p8b | seed 3 | reconstructed | 656 | 437 | 0.666159 | 437 | 0.666159 | 3.81098 | [0.1524390243902439,7.317073170731707] | 3.81098 | [0.1524390243902439,7.317073170731707] |
| q0p8b | two-seed effect (raw) | complete | 656 | — | — | — | — | 4.80183 | [1.524390243902439,8.003048780487806] | — | — |
| q0p8b | two-seed effect (r0) | complete | 656 | — | — | — | — | — | — | 4.80183 | [1.524390243902439,8.003048780487806] |
| q2b | Base | reconstructed | 656 | 422 | 0.643293 | 422 | 0.643293 | unavailable (missing) | unavailable (missing) | unavailable (missing) | unavailable (missing) |
| q2b | seed 2 | reconstructed | 656 | 491 | 0.748476 | 491 | 0.748476 | 10.5183 | [7.164634146341463,13.871951219512196] | 10.5183 | [7.164634146341463,13.871951219512196] |
| q2b | seed 3 | reconstructed | 656 | 491 | 0.748476 | 491 | 0.748476 | 10.5183 | [7.164634146341463,13.871951219512196] | 10.5183 | [7.164634146341463,13.871951219512196] |
| q2b | two-seed effect (raw) | complete | 656 | — | — | — | — | 10.5183 | [7.240853658536585,13.795731707317074] | — | — |
| q2b | two-seed effect (r0) | complete | 656 | — | — | — | — | — | — | 10.5183 | [7.240853658536585,13.795731707317074] |
| q4b | Base | reconstructed | 656 | 497 | 0.757622 | 497 | 0.757622 | unavailable (missing) | unavailable (missing) | unavailable (missing) | unavailable (missing) |
| q4b | seed 2 | reconstructed | 656 | 540 | 0.823171 | 540 | 0.823171 | 6.55488 | [3.9634146341463414,9.146341463414634] | 6.55488 | [3.9634146341463414,9.146341463414634] |
| q4b | seed 3 | reconstructed | 656 | 514 | 0.783537 | 514 | 0.783537 | 2.59146 | [-0.1524390243902439,5.335365853658536] | 2.59146 | [-0.1524390243902439,5.335365853658536] |
| q4b | two-seed effect (raw) | complete | 656 | — | — | — | — | 4.57317 | [2.1341463414634148,7.088414634146341] | — | — |
| q4b | two-seed effect (r0) | complete | 656 | — | — | — | — | — | — | 4.57317 | [2.1341463414634148,7.088414634146341] |
| q9b | Base | reconstructed | 656 | 517 | 0.78811 | 517 | 0.78811 | unavailable (missing) | unavailable (missing) | unavailable (missing) | unavailable (missing) |
| q9b | seed 2 | reconstructed | 656 | 554 | 0.844512 | 554 | 0.844512 | 5.64024 | [3.353658536585366,7.926829268292683] | 5.64024 | [3.353658536585366,7.926829268292683] |
| q9b | seed 3 | reconstructed | 656 | 560 | 0.853659 | 560 | 0.853659 | 6.55488 | [4.2682926829268295,8.841463414634147] | 6.55488 | [4.2682926829268295,8.841463414634147] |
| q9b | two-seed effect (raw) | complete | 656 | — | — | — | — | 6.09756 | [3.8871951219512195,8.307926829268293] | — | — |
| q9b | two-seed effect (r0) | complete | 656 | — | — | — | — | — | — | 6.09756 | [3.8871951219512195,8.307926829268293] |

### Per-source breakdown

| Size | Model | Source / task | n | Raw accuracy (fraction) | R0 accuracy (fraction) | Ties |
| --- | --- | --- | --- | --- | --- | --- |
| q0p8b | Base | kev-composition_holdout | 96 | 0.59375 | 0.59375 | 0 |
| q0p8b | Base | kev-contrastive | 80 | 0.375 | 0.375 | 0 |
| q0p8b | Base | kev-emotion | 80 | 0.675 | 0.675 | 0 |
| q0p8b | Base | kev-mmlu | 80 | 0.375 | 0.375 | 0 |
| q0p8b | Base | kev-paws | 80 | 0.7625 | 0.7625 | 0 |
| q0p8b | Base | kev-qnli | 80 | 0.7375 | 0.7375 | 0 |
| q0p8b | Base | kev-sciq | 80 | 0.8875 | 0.8875 | 0 |
| q0p8b | Base | kev-tweet_offensive | 80 | 0.625 | 0.625 | 0 |
| q0p8b | seed 2 | kev-composition_holdout | 96 | 0.6875 | 0.6875 | 0 |
| q0p8b | seed 2 | kev-contrastive | 80 | 0.65 | 0.65 | 0 |
| q0p8b | seed 2 | kev-emotion | 80 | 0.5875 | 0.5875 | 0 |
| q0p8b | seed 2 | kev-mmlu | 80 | 0.45 | 0.45 | 0 |
| q0p8b | seed 2 | kev-paws | 80 | 0.6625 | 0.6625 | 0 |
| q0p8b | seed 2 | kev-qnli | 80 | 0.775 | 0.775 | 0 |
| q0p8b | seed 2 | kev-sciq | 80 | 0.95 | 0.95 | 0 |
| q0p8b | seed 2 | kev-tweet_offensive | 80 | 0.725 | 0.725 | 0 |
| q0p8b | seed 3 | kev-composition_holdout | 96 | 0.604167 | 0.604167 | 0 |
| q0p8b | seed 3 | kev-contrastive | 80 | 0.6125 | 0.6125 | 0 |
| q0p8b | seed 3 | kev-emotion | 80 | 0.6 | 0.6 | 0 |
| q0p8b | seed 3 | kev-mmlu | 80 | 0.4375 | 0.4375 | 0 |
| q0p8b | seed 3 | kev-paws | 80 | 0.5875 | 0.5875 | 0 |
| q0p8b | seed 3 | kev-qnli | 80 | 0.775 | 0.775 | 0 |
| q0p8b | seed 3 | kev-sciq | 80 | 0.95 | 0.95 | 0 |
| q0p8b | seed 3 | kev-tweet_offensive | 80 | 0.775 | 0.775 | 0 |
| q2b | Base | kev-composition_holdout | 96 | 0.458333 | 0.458333 | 0 |
| q2b | Base | kev-contrastive | 80 | 0.375 | 0.375 | 0 |
| q2b | Base | kev-emotion | 80 | 0.6875 | 0.6875 | 0 |
| q2b | Base | kev-mmlu | 80 | 0.55 | 0.55 | 0 |
| q2b | Base | kev-paws | 80 | 0.6125 | 0.6125 | 0 |
| q2b | Base | kev-qnli | 80 | 0.7125 | 0.7125 | 0 |
| q2b | Base | kev-sciq | 80 | 0.975 | 0.975 | 0 |
| q2b | Base | kev-tweet_offensive | 80 | 0.8125 | 0.8125 | 0 |
| q2b | seed 2 | kev-composition_holdout | 96 | 0.708333 | 0.708333 | 0 |
| q2b | seed 2 | kev-contrastive | 80 | 0.7 | 0.7 | 0 |
| q2b | seed 2 | kev-emotion | 80 | 0.7 | 0.7 | 0 |
| q2b | seed 2 | kev-mmlu | 80 | 0.5625 | 0.5625 | 0 |
| q2b | seed 2 | kev-paws | 80 | 0.7875 | 0.7875 | 0 |
| q2b | seed 2 | kev-qnli | 80 | 0.7875 | 0.7875 | 0 |
| q2b | seed 2 | kev-sciq | 80 | 0.95 | 0.95 | 0 |
| q2b | seed 2 | kev-tweet_offensive | 80 | 0.8 | 0.8 | 0 |
| q2b | seed 3 | kev-composition_holdout | 96 | 0.729167 | 0.729167 | 0 |
| q2b | seed 3 | kev-contrastive | 80 | 0.725 | 0.725 | 0 |
| q2b | seed 3 | kev-emotion | 80 | 0.6625 | 0.6625 | 0 |
| q2b | seed 3 | kev-mmlu | 80 | 0.5125 | 0.5125 | 0 |
| q2b | seed 3 | kev-paws | 80 | 0.75 | 0.75 | 0 |
| q2b | seed 3 | kev-qnli | 80 | 0.85 | 0.85 | 0 |
| q2b | seed 3 | kev-sciq | 80 | 0.975 | 0.975 | 0 |
| q2b | seed 3 | kev-tweet_offensive | 80 | 0.7875 | 0.7875 | 0 |
| q4b | Base | kev-composition_holdout | 96 | 0.6875 | 0.6875 | 0 |
| q4b | Base | kev-contrastive | 80 | 0.6875 | 0.6875 | 0 |
| q4b | Base | kev-emotion | 80 | 0.6625 | 0.6625 | 0 |
| q4b | Base | kev-mmlu | 80 | 0.675 | 0.675 | 0 |
| q4b | Base | kev-paws | 80 | 0.8375 | 0.8375 | 0 |
| q4b | Base | kev-qnli | 80 | 0.7625 | 0.7625 | 0 |
| q4b | Base | kev-sciq | 80 | 1 | 1 | 0 |
| q4b | Base | kev-tweet_offensive | 80 | 0.7625 | 0.7625 | 0 |
| q4b | seed 2 | kev-composition_holdout | 96 | 0.833333 | 0.833333 | 0 |
| q4b | seed 2 | kev-contrastive | 80 | 0.8125 | 0.8125 | 0 |
| q4b | seed 2 | kev-emotion | 80 | 0.6625 | 0.6625 | 0 |
| q4b | seed 2 | kev-mmlu | 80 | 0.65 | 0.65 | 0 |
| q4b | seed 2 | kev-paws | 80 | 0.85 | 0.85 | 0 |
| q4b | seed 2 | kev-qnli | 80 | 0.925 | 0.925 | 0 |
| q4b | seed 2 | kev-sciq | 80 | 1 | 1 | 0 |
| q4b | seed 2 | kev-tweet_offensive | 80 | 0.85 | 0.85 | 0 |
| q4b | seed 3 | kev-composition_holdout | 96 | 0.583333 | 0.583333 | 0 |
| q4b | seed 3 | kev-contrastive | 80 | 0.8125 | 0.8125 | 0 |
| q4b | seed 3 | kev-emotion | 80 | 0.6625 | 0.6625 | 0 |
| q4b | seed 3 | kev-mmlu | 80 | 0.6125 | 0.6125 | 0 |
| q4b | seed 3 | kev-paws | 80 | 0.8125 | 0.8125 | 0 |
| q4b | seed 3 | kev-qnli | 80 | 0.9625 | 0.9625 | 0 |
| q4b | seed 3 | kev-sciq | 80 | 1 | 1 | 0 |
| q4b | seed 3 | kev-tweet_offensive | 80 | 0.8625 | 0.8625 | 0 |
| q9b | Base | kev-composition_holdout | 96 | 0.5625 | 0.5625 | 0 |
| q9b | Base | kev-contrastive | 80 | 0.75 | 0.75 | 0 |
| q9b | Base | kev-emotion | 80 | 0.7 | 0.7 | 0 |
| q9b | Base | kev-mmlu | 80 | 0.7 | 0.7 | 0 |
| q9b | Base | kev-paws | 80 | 0.8875 | 0.8875 | 0 |
| q9b | Base | kev-qnli | 80 | 0.9125 | 0.9125 | 0 |
| q9b | Base | kev-sciq | 80 | 1 | 1 | 0 |
| q9b | Base | kev-tweet_offensive | 80 | 0.8375 | 0.8375 | 0 |
| q9b | seed 2 | kev-composition_holdout | 96 | 0.885417 | 0.885417 | 0 |
| q9b | seed 2 | kev-contrastive | 80 | 0.85 | 0.85 | 0 |
| q9b | seed 2 | kev-emotion | 80 | 0.65 | 0.65 | 0 |
| q9b | seed 2 | kev-mmlu | 80 | 0.7125 | 0.7125 | 0 |
| q9b | seed 2 | kev-paws | 80 | 0.8875 | 0.8875 | 0 |
| q9b | seed 2 | kev-qnli | 80 | 0.9375 | 0.9375 | 0 |
| q9b | seed 2 | kev-sciq | 80 | 1 | 1 | 0 |
| q9b | seed 2 | kev-tweet_offensive | 80 | 0.825 | 0.825 | 0 |
| q9b | seed 3 | kev-composition_holdout | 96 | 0.90625 | 0.90625 | 0 |
| q9b | seed 3 | kev-contrastive | 80 | 0.8875 | 0.8875 | 0 |
| q9b | seed 3 | kev-emotion | 80 | 0.6375 | 0.6375 | 0 |
| q9b | seed 3 | kev-mmlu | 80 | 0.725 | 0.725 | 0 |
| q9b | seed 3 | kev-paws | 80 | 0.8625 | 0.8625 | 0 |
| q9b | seed 3 | kev-qnli | 80 | 0.9625 | 0.9625 | 0 |
| q9b | seed 3 | kev-sciq | 80 | 1 | 1 | 0 |
| q9b | seed 3 | kev-tweet_offensive | 80 | 0.8375 | 0.8375 | 0 |

### T=1 continuation probability panels

Each model has its own probability panel. These are separate from reference pointer-head panels. Accuracy and ECE10 correctness use first argmax of raw scores.

| Size | Model | n | Accuracy (fraction) | NLL | Brier sum | ECE10 |
| --- | --- | --- | --- | --- | --- | --- |
| q0p8b | Base | 656 | 0.628049 | 0.971972 | 0.526664 | 0.115782 |
| q0p8b | seed 2 | 656 | 0.685976 | 0.96517 | 0.486782 | 0.172038 |
| q0p8b | seed 3 | 656 | 0.666159 | 0.94013 | 0.483668 | 0.163125 |
| q2b | Base | 656 | 0.643293 | 0.875831 | 0.446893 | 0.146752 |
| q2b | seed 2 | 656 | 0.748476 | 0.840329 | 0.387157 | 0.140901 |
| q2b | seed 3 | 656 | 0.748476 | 0.83602 | 0.400433 | 0.146421 |
| q4b | Base | 656 | 0.757622 | 0.643168 | 0.347997 | 0.0949526 |
| q4b | seed 2 | 656 | 0.823171 | 0.539919 | 0.258828 | 0.104363 |
| q4b | seed 3 | 656 | 0.783537 | 0.727398 | 0.345707 | 0.143488 |
| q9b | Base | 656 | 0.78811 | 0.546141 | 0.306569 | 0.0873848 |
| q9b | seed 2 | 656 | 0.844512 | 0.478838 | 0.225695 | 0.0864471 |
| q9b | seed 3 | 656 | 0.853659 | 0.442454 | 0.210102 | 0.0656834 |

### Detailed registered evidence

The pinned input contains the original values and denominators at these paths; no arrays or derived values are recreated here.

- q0p8b comparison status, per-seed discordants, both effect intervals and positive/negative/zero counts: `/comparisons/q0p8b~1transfer-v4`.
  - q0p8b-base: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q0p8b-base/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q0p8b-base/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q0p8b-base/panels/token_duplicate_audit`.
  - q0p8b-s2: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q0p8b-s2/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q0p8b-s2/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q0p8b-s2/panels/token_duplicate_audit`.
  - q0p8b-s3: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q0p8b-s3/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q0p8b-s3/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q0p8b-s3/panels/token_duplicate_audit`.
- q2b comparison status, per-seed discordants, both effect intervals and positive/negative/zero counts: `/comparisons/q2b~1transfer-v4`.
  - q2b-base: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q2b-base/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q2b-base/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q2b-base/panels/token_duplicate_audit`.
  - q2b-s2: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q2b-s2/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q2b-s2/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q2b-s2/panels/token_duplicate_audit`.
  - q2b-s3: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q2b-s3/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q2b-s3/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q2b-s3/panels/token_duplicate_audit`.
- q4b comparison status, per-seed discordants, both effect intervals and positive/negative/zero counts: `/comparisons/q4b~1transfer-v4`.
  - q4b-base: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q4b-base/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q4b-base/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q4b-base/panels/token_duplicate_audit`.
  - q4b-s2: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q4b-s2/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q4b-s2/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q4b-s2/panels/token_duplicate_audit`.
  - q4b-s3: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q4b-s3/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q4b-s3/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q4b-s3/panels/token_duplicate_audit`.
- q9b comparison status, per-seed discordants, both effect intervals and positive/negative/zero counts: `/comparisons/q9b~1transfer-v4`.
  - q9b-base: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q9b-base/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q9b-base/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q9b-base/panels/token_duplicate_audit`.
  - q9b-s2: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q9b-s2/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q9b-s2/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q9b-s2/panels/token_duplicate_audit`.
  - q9b-s3: headline, source/type strata, tie census, duplicate options, gold positions, controls, permutation, NOTA and operator: `/roster/q9b-s3/panels/partitions/transfer-v4~1test`; T=1 calibration bins, mismatches and ties: `/roster/q9b-s3/panels/probability_panels/transfer-v4~1test~1clean`; token duplicate audit: `/roster/q9b-s3/panels/token_duplicate_audit`.

## Calibration and controls

Each lane’s decision-v7 calibration population, operator fit and T=1 calibration panel are retained at the following paths. TEST controls and variant denominators are in the per-lane partition paths above.

- q0p8b-base: `/roster/q0p8b-base/panels/partitions/decision-v7~1calibration`, `/roster/q0p8b-base/panels/operator_fit`, `/roster/q0p8b-base/panels/probability_panels/decision-v7~1calibration~1clean`.
- q0p8b-s2: `/roster/q0p8b-s2/panels/partitions/decision-v7~1calibration`, `/roster/q0p8b-s2/panels/operator_fit`, `/roster/q0p8b-s2/panels/probability_panels/decision-v7~1calibration~1clean`.
- q0p8b-s3: `/roster/q0p8b-s3/panels/partitions/decision-v7~1calibration`, `/roster/q0p8b-s3/panels/operator_fit`, `/roster/q0p8b-s3/panels/probability_panels/decision-v7~1calibration~1clean`.
- q2b-base: `/roster/q2b-base/panels/partitions/decision-v7~1calibration`, `/roster/q2b-base/panels/operator_fit`, `/roster/q2b-base/panels/probability_panels/decision-v7~1calibration~1clean`.
- q2b-s2: `/roster/q2b-s2/panels/partitions/decision-v7~1calibration`, `/roster/q2b-s2/panels/operator_fit`, `/roster/q2b-s2/panels/probability_panels/decision-v7~1calibration~1clean`.
- q2b-s3: `/roster/q2b-s3/panels/partitions/decision-v7~1calibration`, `/roster/q2b-s3/panels/operator_fit`, `/roster/q2b-s3/panels/probability_panels/decision-v7~1calibration~1clean`.
- q4b-base: `/roster/q4b-base/panels/partitions/decision-v7~1calibration`, `/roster/q4b-base/panels/operator_fit`, `/roster/q4b-base/panels/probability_panels/decision-v7~1calibration~1clean`.
- q4b-s2: `/roster/q4b-s2/panels/partitions/decision-v7~1calibration`, `/roster/q4b-s2/panels/operator_fit`, `/roster/q4b-s2/panels/probability_panels/decision-v7~1calibration~1clean`.
- q4b-s3: `/roster/q4b-s3/panels/partitions/decision-v7~1calibration`, `/roster/q4b-s3/panels/operator_fit`, `/roster/q4b-s3/panels/probability_panels/decision-v7~1calibration~1clean`.
- q9b-base: `/roster/q9b-base/panels/partitions/decision-v7~1calibration`, `/roster/q9b-base/panels/operator_fit`, `/roster/q9b-base/panels/probability_panels/decision-v7~1calibration~1clean`.
- q9b-s2: `/roster/q9b-s2/panels/partitions/decision-v7~1calibration`, `/roster/q9b-s2/panels/operator_fit`, `/roster/q9b-s2/panels/probability_panels/decision-v7~1calibration~1clean`.
- q9b-s3: `/roster/q9b-s3/panels/partitions/decision-v7~1calibration`, `/roster/q9b-s3/panels/operator_fit`, `/roster/q9b-s3/panels/probability_panels/decision-v7~1calibration~1clean`.

## Historical reference pointer panels — separate interface

Reference status: complete; mapping: complete; performance: complete historical context.
Reference accuracy and ECE correctness use first argmax of binary64 probabilities. These conventions are not interchangeable without matched item-prediction agreement; this formatter does not establish that agreement.

| Population | Model | Protocol | Temperature | n | Accuracy (fraction) | NLL | Brier | ECE | JSON path |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| decision-v7/clean | Kev-0.8B | native | 2.3511 | 1200 | 0.8375 | 0.432025 | 0.230501 | 0.0189807 | /reference_context/performance/local_pointer_panels/0 |
| decision-v7/clean | Kev-0.8B | raw_temperature_one | 1 | 1200 | 0.8375 | 0.608459 | 0.261037 | 0.100331 | /reference_context/performance/local_pointer_panels/1 |
| transfer-v4/clean | Kev-0.8B | native | 2.3511 | 656 | 0.696646 | 0.673409 | 0.396638 | 0.046375 | /reference_context/performance/local_pointer_panels/2 |
| transfer-v4/clean | Kev-0.8B | raw_temperature_one | 1 | 656 | 0.696646 | 0.737529 | 0.416445 | 0.0992641 | /reference_context/performance/local_pointer_panels/3 |

Historical continuation panels and aggregate-only context: `/reference_context/performance`. Population pins and alignment: `/reference_context/population_bindings` and `/reference_context/actual_population_bindings`. Historical criterion indicators: `/descriptive_historical_criterion_indicator`. Missing paths indicate unavailable evidence.
