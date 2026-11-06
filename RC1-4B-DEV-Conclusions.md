# RC1 4B matched DEV conclusions

Accepted 2026-11-06 after independent Astra numerical review and main replay. This is descriptive DEV evidence for Qwen3.5-4B Base plus fixed LoRA seeds 2/3, terminal step 3116, against its own untrained Base in the same image/runtime. It is not current TEST performance, a model-selection rule, a scaling result or a causal training-mechanism claim. The [9B comparison](RC1-9B-DEV-Conclusions) has also been independently accepted.

## Matched accuracy

| Population / rule | n per seed | Own Base | Seed 2 | Seed 3 | Fixed two-seed mean | Mean gain, percentage points |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| decision DEV, raw and R0 | 1264 | 987/1264 (78.0854%) | 1104/1264 (87.3418%) | 1094/1264 (86.5506%) | 1099/1264 (86.9462%) | +8.860759 |
| transfer DEV, raw and R0 | 656 | 460/656 (70.1220%) | 528/656 (80.4878%) | 528/656 (80.4878%) | 528/656 (80.4878%) | +10.365854 |

Raw first-argmax and R0 tie-as-incorrect agree: clean panels have zero exact top ties. Means average the two fixed seed outcomes on the same questions; they are neither an ensemble nor independent samples of size 2n. Calibration 1148 is separate. No DEV confidence interval or new success threshold was introduced.

| Population | Seed | Base-wrong / adapter-right | Base-right / adapter-wrong | Both right | Both wrong |
| --- | ---: | ---: | ---: | ---: | ---: |
| decision DEV | 2 | 166 | 49 | 938 | 111 |
| decision DEV | 3 | 157 | 50 | 937 | 120 |
| transfer DEV | 2 | 102 | 34 | 426 | 94 |
| transfer DEV | 3 | 99 | 31 | 429 | 97 |

The equal transfer totals hide 36 correctness disagreements (18 in each direction) and 39 predicted-ID disagreements; they do not establish seed robustness.

## Probability diagnostics

Fixed T=1, binary64 softmax, candidate-sum Brier and ECE10 with fixed bins. Values below are arithmetic means of each seed's metric difference from Base; negative favors the adapter. ECE is an aggregate diagnostic, not a per-question loss.

| Population | Mean Δ NLL | Mean Δ Brier | Mean Δ ECE10 |
| --- | ---: | ---: | ---: |
| decision DEV | -0.272974497 | -0.139455014 | -0.020749799 |
| transfer DEV | -0.158168992 | -0.124631821 | -0.036469607 |
| calibration only | -0.380477440 | -0.195589793 | -0.050754426 |

## Retained limitations and adverse results

Both seeds fall to 62/80 on PAWS from Base 67/80. Seed3 SciQ is 76/80 versus 77/80; seed2 BoolQ 70/80 and SST5 48/80 tie Base. Positive overall gains do not imply improvement on every source.

Seed3 decision permutation has 0/55 flips but only 51/55 both-correct. Perfect finite AGNews/SciQ variant cells each contain only 11 eligible reordered pairs; their 11/11 both-correct result is scoped to those pairs. Transfer NOTA both-right is only 16/36 and 17/36. Input-drop/blank controls and all source/type strata remain in the numerical package. Constant decisions can satisfy invariance, so consistency is always accompanied by discrimination. No matched Base variant-control acquisition is claimed here.

## Evidence and interpretation

The unchanged accepted consumer reconstructed three operands from saved DEV readouts, retaining exact ordered questions, candidates, gold, source/runtime and publication bindings. All six retained inference/scoring containers exited zero; adapters bind terminal 3116. Existing image/data/model acceptance was reused. Independent review and main replay passed 77,925 finite assertions covering pairs, nine probability panels and 90 ECE bins, 104 source/type rows, 224 clean/drop/blank paired rows, variant controls and lineage. The producer replay also passed 28,136 checks and a separate 91-check rational arithmetic verification. These checks do not imply new NPU runs.

Local reproducibility: `.local/releases/engineering-base-rc1/tasks/science/large-matched-dev-review/REPRODUCE.sh`; exact verdict and artifact pins are retained beside it. Process files stay local. Analysis SHA-256: `4ff42c4dea65b203beb0afc0626d84b8a4d8fa6d1a6825e658724856c955f6b7`.

This result addresses measurement defect 12 under the frozen DEV protocol. A lookup table is the unconstrained accuracy optimum; finite DEV improvement cannot prove generalization beyond the evaluated inputs. Full twelve-role same-TEST results and reference alignment remain separate pending deliverables. [Current conclusions](Current-Conclusions) · [Training setup](Functional-Training).
