# Qwen3.8-27B first-update fixture

**CPU preparation complete; automatic continuation armed and waiting unclaimed.** Independent review closed the renderer false-success bug and the preclaim source-binding/purpose corrections. Actual tokenizer, custom dataset, sampler and loader reproduced the first two batches for four simulated ranks. No actual27B backward/update/save or resume equivalence has yet been demonstrated.

The bounded run will use four chips on175, existing image8190, FSDP2/bf16 and LoRA r8/alpha16, batch4/micro1, length256, learning rate1e-5. Horizon remains2; this first phase saves and stops after step1. The historical4096-row engineering SFT fixture is not decision-v7 TRAIN. Sampler seed0 differs from engine seed42; seven of eight reference prompts truncate, while complete answers/EOS survive. These mechanics are frozen, not silently corrected.

Success requires actual finite gradients and nonzero adapter updates, unchanged frozen parameters, checkpoint evidence from every rank, controlled stop and matching retained-container/terminal evidence. One-time parameter comparison overhead will be reported separately from ordinary training expectations. This does not establish model quality or resume equivalence.

[Exact preregistration and source/configuration bindings](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-QWEN38-FIRST-UPDATE.md).

The detached continuation gate was verified live at18:37 UTC. The18:59 script digest reports2/4 release conditions met (q0p8b-s2 and q2b-base); it awaits the4B/9B Base TEST runs on chips2–3; no claim or controller launch exists. It reads small metadata at600-second fallback, then invokes the accepted guarded controller once; it does not wait for CPU statistics. Existing TEST has priority through all assigned successors on chips0–3. CPU preparations use no cards; admission waits for actual release without reservations, preemption or repeated model/data validation. Results will replace this status after actual execution and independent review. [27B inference findings](Qwen38-27B-Engineering-Forward) · [Current conclusions](Current-Conclusions).

[Accepted source inventory](https://github.com/chaosxingxc-orion/nga/tree/main/tools/qwen38_first_update) is preserved byte-for-byte; it is not a standalone deployment or proof of training success.
