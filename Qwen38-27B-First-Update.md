# Qwen3.8-27B first-update fixture

**First actual attempt failed.** The21:19:24 UTC script digest reports phase1 exit1 at21:16:10 and controller/gate exit1 at21:16:34. Root cause is confirmed: VERL apply_fsdp2 indexes a nonempty set of wrap-class names, raising TypeError before sharding completes. Model loading and LoRA construction succeeded; no backward/update/checkpoint success is established. Guarded release of chips0–3 is verified at21:16:25 UTC. A candidate-scoped collection-validation correction and CPU regression are being prepared; no retry has launched. The other TEST and DEV diagnostic jobs continue independently.

The bounded run will use four chips on175, existing image8190, FSDP2/bf16 and LoRA r8/alpha16, batch4/micro1, length256, learning rate1e-5. Horizon remains2; this first phase saves and stops after step1. The historical4096-row engineering SFT fixture is not decision-v7 TRAIN. Sampler seed0 differs from engine seed42; seven of eight reference prompts truncate, while complete answers/EOS survive. These mechanics are frozen, not silently corrected.

Success requires actual finite gradients and nonzero adapter updates, unchanged frozen parameters, checkpoint evidence from every rank, controlled stop and matching retained-container/terminal evidence. One-time parameter comparison overhead will be reported separately from ordinary training expectations. This does not establish model quality or resume equivalence.

[Exact preregistration and source/configuration bindings](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-QWEN38-FIRST-UPDATE.md).

The original detached gate confirmed4/4 release conditions and handed off at21:14:48 UTC; its controller was verified live asPID3070056/start4973785. The group claim at21:15:11 records physical chips0–3 for this run. At the21:15:32 host snapshot there was no CONTAINER.json, phase/controller terminal or release; the earlier rank digest contained no rank files. This proves resource handoff, not actual backward/update/checkpoint success. No gate restart, preemption or new reservation was introduced. CPU statistics remain independent. Results will replace this status after actual execution and independent review. [27B inference findings](Qwen38-27B-Engineering-Forward) · [Current conclusions](Current-Conclusions).

[Accepted source inventory](https://github.com/chaosxingxc-orion/nga/tree/main/tools/qwen38_first_update) is preserved byte-for-byte; it is not a standalone deployment or proof of training success.
