# Pre-run record: Qwen3.8-27B four-card FP32 forward

Status: **v10 passed exact launch acceptance and the four-card container has actually started** (`43793c49917fcce007274673a598353903cd0426b292e78b9d347b10bcb29b58`). The 07:53:17 UTC script digest observes forward-complete 4/4, terminal exit 0 and release of physical cards 4–7. Forward values, memory and timing still require independent result acceptance. A completion receipt alone does not establish accepted numerical correctness or memory fit. The tensor-save fix passed real CPU serialization, four-item completion, partial/full resume, malformed-item rejection, atomic durability and actual UID9009 scoring. Physical4–7/logical0–3, four synthetic inputs≤128 tokens, FP32 and56GiB per-device allocator threshold are unchanged. Fresh controller checks and atomic resource claim precede execution.

Setup: k8s-node1, four leased physical cards 4–7, frozen image and checkpoint manifest, isolated read-only model, no network, no training or generation. Sequence limit is 128 tokens; each input must be tokenized and rejected if over the limit. The four synthetic inputs are:

1. A customer requests a refund within the stated return period. Is the request eligible? Answer yes or no.
2. A customer requests a refund after the stated return period. Is the request eligible? Answer yes or no.
3. A document has no stated return period. Is the refund request eligible? Answer yes, no, or unknown.
4. A package arrived damaged and the policy permits replacement for damaged goods. Is replacement eligible? Answer yes or no.

Measurements: loading outcome, exact placement, finite logits, token count, per-chip allocator peaks and timed forward durations. The 56 GiB allocator peak threshold is checked after load and forward; it is not a continuous physical memory cap. Report claim-intent to release-intent/receipt cardsecond accounting separately from timed forward cardseconds; these timestamps do not establish physical occupancy bounds. CPU scoring follows release and must be independently retryable. Prior v5 implementation acceptance does not cover this v9 generation; actual valid forward, memory and timing remain unmeasured.

Exact prospective bindings:

- Model: `Qwen/Qwen3.8-27B`, upstream revision `1d4bf0f2ff6012fd82039f2fa52739d0dd7c60c0`.
- Container image: `sha256:8190b3ec51929baca2388452039ccf05d681c01b7c91cc55dd1e7ac5570a76b7`.
- Current accepted v10 CONFIG SHA256: `92e7c82f9c1d714ed9431a3f21e17bb12e609f2cd6d0f857a607017bb9adb5ed`; review `10a6b14a30ff771f58e27040e4a9703fece16a88228344f098ea76abe1544733`.
- WORKLOAD.json SHA256: `430c825747b662bd1580f5dc3594b54a9f8dc5d2cf91139fbaccfa5afcb776d7`.
- MODEL-PINS.json SHA256: `df172369f57cdac2cb5a5c3a4d93116c9704621d13b07a98ff4d14ff9a4f72eb`.
- PROFILES.json SHA256: `8509bde10098035f6e4880a865652fedc651b8ec1c8cf576ec4d80b3b3a92168`.

This record authorizes no claim by itself. The user has authorized a 2/4-card resource budget; this exact candidate is four-card inference only. Actual activation requires the independently accepted implementation and a fresh atomic group claim. LoRA remains subsequent work. Original model files are unchanged; matching runtime files does not assert whole-repository identity for README/LICENSE.

Setup amendment, 2026-11-05: v5 supersedes unlaunched v4 after two engineering corrections. Docker runtime is explicitly `ascend`, restart is `no`, and IPC is `private`; late/rejected heartbeats cannot bypass deadlines for a verified running container. The checkpoint, four inputs, FP32, four-card scope and 128-token ceiling remain unchanged. No v4 experiment ran; v5 was subsequently attempted as recorded below. Previous v4 config pin `19f8fd4168baf44be50bcd33607fd77e092b297c26e66bc114897c43685806e5` is historical only.

Resource decision, 2026-11-05: the 27B branch has a 2–4-card budget for both inference and training. Start with the accepted four-card inference probe. Prepare LoRA with four-card model/parameter sharding; a two-card alternative requires measured memory headroom and throughput. This does not establish that ordinary replicated data parallelism can fit the model, or that the current forward-only implementation supports training. Select subsequent configurations using numerical equivalence, peak memory, per-chip throughput and total card-hours. CPU scoring and analysis run asynchronously after resource release.

Outcome update, 2026-11-05: retained container `nga-qwen38-inference4-20261105-v5` (`a13d0ee2c57ff…`) started at host timestamp 05:10:54 UTC; bound terminal records exit 1 at 05:11:24 UTC and release records all physical cards 4–7 returned at 05:11:30 UTC. Root cause is pending bounded runtime-log diagnosis. Failed outputs and package remain intact; no automatic retry or CPU success scoring. These host timestamps are reported as recorded.

Prospective successor amendment, 2026-11-05: v6 passed exact independent review and parent acceptance before launch. CONFIG SHA256 `50831d082fd97b5b7930f6b942bf7f1e2dfc43c2820961e7aba4d032187bc2cf`, review SHA256 `9ecd8c224243bf12904b656e81cd016cad7206432acbc6b8d4751b6239989bf8`. Correct the runtime selector to logical `0,1,2,3`; keep physical devices, allocation and required ACL mapping `[4,5,6,7]`. Log count/selector before rejection. Four inputs, 128-token ceiling, FP32, image, model and memory limits are unchanged. Actual mapping and model fit remain to measure; v5 evidence is retained.

v6 outcome, 2026-11-05: retained container `82dcf47c8ba5…` has terminal exit 1 at host 05:35:50 UTC and four-card release at 05:35:55 UTC. Script monitoring identified runtime error pointers; actual visibility and subsequent failure mechanism remain to be diagnosed from bounded evidence. No identical retry was launched.

Diagnosed correction: v7 preparation normalizes set-valued loader-report fields only for JSON output while preserving the original exact loading acceptance checks; atomic telemetry receives mode0644 for the host controller. Eleven CPU regression checks reproduce the failure and preserve rejection cases. This is preparation, not a successful model-forward claim.

Prospective v7 amendment, 2026-11-05: exact independent engineering review and parent acceptance passed. CONFIG `1c290318606d595fb24a5771ce5625efc25d5727c4ec54b216a19f686bb96a0f`, review `f3d00d4e467df2b5dd9f75c0648b3569eb53ede344c4f8d39f59416ff0e0878d`. The only runtime changes are deterministic set-to-list loading-report serialization and atomic0644 receipt permissions. Original loader rejection rules, logical0–3/physical4–7 mapping, four inputs, FP32 and memory limits remain unchanged. Fresh resource checks precede launch; no successful forward is asserted.

Prospective v9 correction, 2026-11-05: pinned sibling import uses an explicit importlib path under Python safe-path mode while preserving CANN environment. Loader inventory uses a separate variable from heartbeat state. The direct-config meta fixture proves architecture/state-shape equality, with334FP32 and850BF16 entries; it does not prove all-FP32 loaded weights. Original mixed-dtype failures remain evidence. The actual from_pretrained FP32 constructor and strict15-MTP accounting checks remain unchanged. Producer CPU tests report23 boundary,21 accounting and32 lifecycle cases; actual safe-path host probe and stubbed loader-to-heartbeat/controller/completion fixture pass. These do not establish NPU execution. Exact independent review and fresh atomic claim still precede any run.

V10 prelaunch decision,2026-11-05: exact review and parent acceptance cover save-to-open-binary-file with0644, flush/file-fsync, atomic replace and directory-fsync. Preserved failed V9 evidence remains. Reviewer accidentally replaced one producer synthetic-fixture SCORER receipt; its original hash/stat and replacement are disclosed locally, and the acceptance relies on fresh independent whole-worker and UID9009 scoring evidence. Production packages/results are unchanged. Detached outer launch performs full model verification before controller resource claim. No valid NPU forward is yet reported.
