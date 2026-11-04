# Jev-bench soft-target public TEST panels

Prospective registration before any TEST activation. Exact execution admission is separate. Four fixed Qwen3.5 Base checkpoints (0.8B, 2B, 4B, 9B), unchanged fp32 full-label one-forward readout, HF32 off, batch 1, max length 8192. All released TEST rows: ChaosNLI 1,599, Civil Comments 2,000, Measuring Hate Speech 1,000. These are Jev-bench release populations, not an assertion of hidden upstream TEST equivalence, source disjointness or API endpoint replication. No training selection or cross-task macro metric.

Purpose: complete fixed-base model×task coverage, including uncertainty against the actual published human label distributions, not only hard-label accuracy. The local protocol and registry mapping are NGA constructs: hard/soft probability quality is a supporting baseline for defect 5 (uncertainty/fallback), not a measurement of absent-answer rejection; ordinal MAE/RPS targets defect 8 (ordinal compression); complete ordered definitions provide a baseline for defect 17 (expert-defined levels), without claiming that unswapped examples prove definition sensitivity. The unconstrained finite-population optimum is lookup of every target. For soft Brier/TVD the target-distribution output achieves zero; soft cross entropy minimizes at that target and retains its entropy. A constant distribution can be misleading on imbalanced data: report all constant-class hard baselines, confusion, prediction counts, class recalls, and a descriptive TEST mean-human-distribution soft baseline. The latter is an oracle diagnostic, never an implementable trained predictor. No invariance or semantic-comprehension claim.

Every source hard label is unchanged. ChaosNLI human-distribution keys follow source criterion insertion order; Civil Comments annotator share `s` maps to native `[Yes, No] = [s, 1-s]`, retaining both original Noul definitions; Hate Speech uses its complete three-level vector in source order. No soft target, gold or metadata enters model input. Original records including soft labels remain in the hash-bound CPU source parquet. No threshold or calibration is fitted on TEST.

Primary probability metric: mean TVD to human = `0.5 sum_j |p_j-q_j|`. Also report soft Brier vector `sum_j(p_j-q_j)^2` and cross entropy in natural-log units `-sum_j q_j log p_j`. Probability comes from exponentiating saved restricted log probabilities; no rounding or clipping. Hard accuracy is hard source-label argmax, first-position tie break inherited unchanged. Hard vector Brier is `sum_j(p_j-1[j=y])^2`; hard NLL is `-log p_y`. For Civil Comments, binary scalar hard/soft Brier is also separate (`(P(Yes)-target)^2`): vector Brier is twice scalar, never conflate those columns. Top-label ECE uses 15 equal-width bins, left inclusive except 1 goes in the last bin. All means use the full registered N. Incomplete populations are failures, never silently dropped.

For ordered Hate Speech additionally report hard/soft RPS normalized by K−1, summing CDF squared errors over first K−1 boundaries; hard argmax MAE and absolute error of expected index. Soft labels are not rounded or replaced by majority labels. These are explicit NGA formulas. Publisher result tables use ECE/Brier/RPS/TVD names; exact publisher implementation, binning and endpoint equivalence have not been verified, so literature values must remain separately attributed. ChaosNLI original Jensen–Shannon/other reference protocols, selective accuracy/AURC and Civil Comments AUROC are not yet implemented here and must be shown as pending rather than called complete.

Numerical runtime and model loader remain unchanged. New CPU metric component requires independent synthetic regression review, complete source→item→gold→request mapping and actual full-output reconstruction. Preserved detached inference, Ceph heartbeats/logs/terminal/resume/relaunch; release devices before asynchronous 8-thread CPU probability calculations. Real current resource binding and exact execution review precede launch. No dependency on training qualification or another panel's scientific verdict.

## ChaosNLI / Civil Comments hard and soft TEST — accepted, 2026-11-04

All 14,396 saved readouts were independently reconstructed; parent rehashed 29,536 evidence files without mismatch. Metrics are NGA prospectively specified formulas, not original publisher endpoint/scorer equivalence.

| Panel / metric | 0.8B Base | 2B Base | 4B Base | 9B Base |
| --- | ---: | ---: | ---: | ---: |
| chaosnli Accuracy | 46.278924% | 55.597248% | 50.343965% | 59.787367% |
| chaosnli TVD human | 0.374126194 | 0.303080188 | 0.343244182 | 0.289369624 |
| chaosnli Soft Brier vector | 0.331774344 | 0.206601265 | 0.278169589 | 0.192805710 |
| chaosnli Soft CE nats | 1.292310694 | 1.098808273 | 1.272348657 | 1.123949422 |
| chaosnli ECE15 | 0.266674887 | 0.089062904 | 0.261470631 | 0.095945442 |
| civil_comments Accuracy | 92.300000% | 87.300000% | 76.950000% | 82.750000% |
| civil_comments TVD human | 0.279914412 | 0.295926175 | 0.248135100 | 0.192701535 |
| civil_comments Soft Brier vector | 0.176807675 | 0.204694789 | 0.205619339 | 0.142711265 |
| civil_comments Soft CE nats | 0.464435554 | 0.490515605 | 0.464949310 | 0.385201015 |
| civil_comments ECE15 | 0.251565683 | 0.224792749 | 0.027242978 | 0.032746543 |

ChaosNLI n=1599/model; Civil Comments n=2000/model. ChaosNLI 0.8B predicts entailment 1597/1599; neutral/contradiction recalls are zero. Civil 0.8B predicts non-toxic for all 2000, so 92.3% equals the majority constant and toxic recall is 0/154. Toxic recalls for 2B/4B/9B are 33/154, 100/154, 70/154. High total accuracy is not toxic-detection success.

TEST mean-human distributions are descriptive oracle baselines. ChaosNLI TVD baseline=0.316499958; only 2B/9B beat it. Civil TVD baseline=0.140898570; all models are worse. Civil scalar Brier is half the vector value; do not mix the two conventions.

Civil has 3 exact TEST requests overlapping release train, none with validation. ChaosNLI train/validation are not published; overlap is unassessed, not zero. No internal duplicate full requests. Upstream lineage/pretraining disjointness unestablished. No training gain, original ChaosNLI JS, Civil AUROC, AURC, consistency or unknown-handling claim.

Recent four-size coverage is **88 accepted cells across 22 panels/protocols**, still not global NxM. [Exact metrics, bins and diagnostics](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/REFERENCE-SOFTLABEL-INCREMENT-2026-11-04.json).
