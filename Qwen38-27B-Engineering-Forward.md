# Pre-run record: Qwen3.8-27B four-card FP32 forward

Status: prospective setup recorded before launch; v4 independent engineering review pending; no NPU run started. Goal: measure whether the unchanged checkpoint loads and runs a four-card FP32 single-pass forward under the specified engineering guardrails. Hypothesis: the checkpoint and runtime can load and produce finite output for each input; failure, including insufficient memory or unsupported operations, is informative. This is an engineering feasibility check, not a scientific gain claim.

Setup: k8s-node1, four leased physical cards 4–7, frozen image and checkpoint manifest, isolated read-only model, no network, no training or generation. Sequence limit is 128 tokens; each input must be tokenized and rejected if over the limit. The four synthetic inputs are:

1. A customer requests a refund within the stated return period. Is the request eligible? Answer yes or no.
2. A customer requests a refund after the stated return period. Is the request eligible? Answer yes or no.
3. A document has no stated return period. Is the refund request eligible? Answer yes, no, or unknown.
4. A package arrived damaged and the policy permits replacement for damaged goods. Is replacement eligible? Answer yes or no.

Measurements: loading outcome, exact placement, finite logits, token count, per-chip allocator peaks and timed forward durations. The 56 GiB allocator peak threshold is checked after load and forward; it is not a continuous physical memory cap. Report lower and upper bounds for entire lease cardseconds separately from timed forward cardseconds. CPU scoring follows release and must be independently retryable. This setup is pending independent review of the v4 implementation; token counts and actual physical mapping are measured at runtime.

Exact prospective bindings:

- Model: `Qwen/Qwen3.8-27B`, upstream revision `1d4bf0f2ff6012fd82039f2fa52739d0dd7c60c0`.
- Container image: `sha256:8190b3ec51929baca2388452039ccf05d681c01b7c91cc55dd1e7ac5570a76b7`.
- v4 CONFIG SHA256: `19f8fd4168baf44be50bcd33607fd77e092b297c26e66bc114897c43685806e5`.
- WORKLOAD.json SHA256: `430c825747b662bd1580f5dc3594b54a9f8dc5d2cf91139fbaccfa5afcb776d7`.
- MODEL-PINS.json SHA256: `df172369f57cdac2cb5a5c3a4d93116c9704621d13b07a98ff4d14ff9a4f72eb`.
- PROFILES.json SHA256: `8509bde10098035f6e4880a865652fedc651b8ec1c8cf576ec4d80b3b3a92168`.

This record authorizes no claim by itself. The user has authorized a 2/4-card resource budget; this exact candidate is four-card inference only. Actual activation requires the independently accepted implementation and a fresh atomic group claim. LoRA remains subsequent work. Original model files are unchanged; matching runtime files does not assert whole-repository identity for README/LICENSE.
