# RC1 9B matched DEV conclusions

Accepted on 2026-11-06 after independent Astra numerical and evidence review, reproduced by main. Scope: descriptive fixed-seed DEV comparison of Qwen3.5-9B Base and unmerged terminal3116 adapters, seeds2/3, in the same image4726 FP32/rightpad/HF32-off runtime. This is not the running same-TEST result or a stage-gate/scaling claim.

| Population / protocol | Model | Correct / n | Accuracy | Own-Base difference |
| --- | --- | --- | --- | --- |
| decision DEV / raw and R0 | 9B Base | 1003/1264 | 79.3513% | — |
| decision DEV / raw and R0 | 9B seed2 | 1109/1264 | 87.7373% | +8.386076 pp |
| decision DEV / raw and R0 | 9B seed3 | 1100/1264 | 87.0253% | +7.674051 pp |
| decision DEV / raw and R0 | Fixed two-seed mean | 1104.5/1264 | 87.3813% | +8.030063 pp |
| transfer DEV / raw and R0 | 9B Base | 485/656 | 73.9329% | — |
| transfer DEV / raw and R0 | 9B seed2 | 536/656 | 81.7073% | +7.774390 pp |
| transfer DEV / raw and R0 | 9B seed3 | 536/656 | 81.7073% | +7.774390 pp |
| transfer DEV / raw and R0 | Fixed two-seed mean | 536/656 | 81.7073% | +7.774390 pp |

The fractional mean count averages correctness on the same questions across two fixed seeds; it is not an ensemble or a doubled sample size. All nine clean/calibration panels have zero exact top ties, so raw/R0 agree. Calibration1148 is fit-only: Base862, seed2 1023, seed3 1019 correct; it never augments the DEV denominators. No DEV bootstrap, confidence interval or new success threshold is claimed.

Decision paired wins/losses are149/43 and148/51; transfer73/22 and74/23. Mean adapter-minus-Base T=1 NLL/Brier/ECE differences are−0.183980713/−0.114428698/−0.025678608 for decision and−0.081657441/−0.079743908/−0.020857067 for transfer. Brier sums over candidates then averages questions; ECE10 retains fixed bins. Per-seed panels remain separate, with no pooled probabilities or ensemble metric.

Adverse source results remain visible: both emotion48/80 versus Base50/80; PAWS64/80 and62/80 versus66/80; seed3 MMLU61/80 versus62/80. Seed2 SST5, MMLU and SciQ tie Base; seed3 transfer boolean237/280 ties Base with13 wins and13 losses. Equal536/656 transfer totals conceal30 correctness disagreements and34 predicted-ID disagreements between seeds, so equal accuracy does not prove robustness.

Both decision permutation panels have0/55 flips but51/55 both-correct. Transfer has0/34 flips and27/34 both-correct for seed2,2/34 and28/34 for seed3. Decision excludes29 unchanged-order pairs from84, transfer2 from36; tied exclusions are zero. Perfect AGNews36/36 and SciQ12/12 each contain only11 eligible reordered pairs. NOTA both-sides-right is55/60 and53/60 decision,21/36 and22/36 transfer; transfer false-NOTA is7/36 and4/36. These discrimination denominators prevent treating zero flips as general invariance.

Input-drop/blank correct counts: decision467/464 for seed2 and456/458 for seed3 out of1264; transfer306/313 and306/305 out of656. Uniform raw counts442/1264 and294/656, with R0 zero because of ties; inherited constant counts505/1264 and259/656. These are inference controls, not trained question-only models. The matched Base acquisition has clean/calibration only, so no matched Base control effect is asserted.

Independent finite review passed78,635 assertions, including9 probability panels/90 ECE bins,104 source/type rows,224 paired control rows,14 zero/perfect cells and92 repeated-accuracy groups. Main reproduced the review and its pins. Six retained inference/score containers exited0 and exact runtime/model/adapter/publication bindings agree. The owner DEV report contains all12 validated operands; that does not complete TEST.

Decision-operator version-tier lookup, duplicate-string audit, original asset acceptance and constant TRAIN fitting remain inherited from accepted receipts and code. The finite archive lacks level definitions/tau_lsv for an independent decision-operator replay; transfer default-tau arithmetic was independently reproduced. Do not describe inherited diagnostics as independently refitted.

Local process evidence is retained under `.local/releases/engineering-base-rc1/tasks/science/9b-matched-dev-effects/` and `9b-matched-dev-review/`. Accepted analysis SHA256: `bef39c2018815bdc507a64a9631fcb0923a2c6f38025cb56077233d487e3de07`. [Current conclusions](Current-Conclusions) · [Training and frozen TEST setup](Functional-Training) · [Status and next work](Research-Status-and-Plan).
