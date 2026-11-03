# Configuration-only actual second-model long DEV

Status: actual chip7 execution and independent numerical/lifecycle verification PASS. Started 2026-11-03 10:34:12 UTC, finished 10:34:44 UTC, released 10:34:48 UTC. This verifies a configuration-only second-model engineering seam under a fixed synthetic load. It is not a model-quality or training-improvement result.

## Purpose and scope

Use the accepted 9B v4 execution sources unchanged to execute Qwen3.5-0.8B-Base. Only registry/model, configured input binding, run/output and resource policy differ. The model is a real local checkpoint, not a stub. This supports trustworthy measurement for survey defect 11 (hybrid input representation) and defect 12 (consistency measurement); it does not claim to solve either defect.

The unconstrained engineering optimum is complete reuse with zero semantic drift. A degenerate way to appear to satisfy that objective is to replay stored operands without evaluating the new model. The discrimination counterpart is a fresh run identity and model manifest, preserved actual forward / resource receipts, three nonidentical input lengths, all raw reference and adapter operands, plus existing wrong-model identity rejection. Numeric equality alone does not establish that work was executed. No optimization objective is fitted on this DEV population.

## Fixed population and numerical protocol

Reuse the exact three existing synthetic long DEV choice inputs, in their existing order, with independently checked 0.8B tokenizer lengths 4097, 5296 and 8192. Request bytes equal the accepted 9B input bytes. Run reference, reference_repeat and adapter for every item: nine true forwards in total. Preserve complete 248320-dimensional logits / selected operands, fp32, HF32 disabled, original padding and batch1, and zero-tolerance comparisons. No changed metrics, splits, thresholds, training, TEST reads or candidate selection.

All execution module references (contract, runtime, host, resource, resource_base, loader, native, probe) equal the accepted 9B v4 references and SHA256 values. UPSTREAM binding is also reused. `tools/bev_native_config_prepare.py` is a new generic CPU composition entrypoint; it generates an immutable existing-schema plan, invokes frozen runtime verification, and neither claims a chip nor grants acceptance. Its independent preparation/execution review passed; the four builder tests and exact real preflights were also rerun.

## Prospective acceptance

1. The exact pinned plan, all config and registry sources, model files and input bytes verify on the real target image. Actual host and image preflights pass without devices. These checks are complete in `preflight/ACTUAL.json` and `preflight/HOST.json`.
2. Independent execution review approves the exact command, source closure, resource policy and attempt. The policy binds chip7 to its actual native_full_panel_20261103_v3 predecessor claim/release and terminal generation. The pinned predecessor INDEPENDENT-REVIEW.json is an engineering launch approval, not scientific result acceptance. Reviewer must affirm this resource-only boundary.
3. At launch, the existing resource adapter checks allocation and conflicts inside its lock. Static compatibility checks used mocked live observations and establish no current idle state. Do not reuse them as launch authority.
4. The retained NPU container and host/runtime terminals bind to this plan and actual container. Three items and all nine forward operands must be present. Independently reconstruct comparisons from persisted operands and require every reference-repeat and reference-adapter equality at the original zero tolerance.
5. Release the NPU before independent CPU comparison. Numerical validation and model/source identity validation remain distinct; an exit code of zero or old model acceptance is insufficient. A successor needing only this resource can proceed after release; a successor needing this result must wait for its explicit acceptance.

## Operations and interpretation

Use the generated COMMANDS.json with the existing frozen host lifecycle and exact review receipt. Detached retained container, durable logs/heartbeats, terminal files, item-granular resume and explicit relaunch are unchanged. Monitoring is event driven or about 600 seconds. No extra NPU run is required to demonstrate an artificial interruption.

A pass establishes only the supported same-family long-DEV configuration reuse seam. It does not generalize to full panels, arbitrary vocabularies, precision, batch sizes, architectures or throughput. A failure identifies a configuration or interface incompatibility to fix in a future version; do not mutate accepted frozen sources. No duration promise is made before comparing real same-protocol evidence.

精确执行接受（2026-11-03）：PLAN SHA-256 1c599b0ee7537b1473abd0fb457d11f5e1638dff1d0720141cb71a943ece9e74；独立凭据 52169fb89d18f21c8f52169ef14aa969a0dcbe098a05c9eda186ba0ec0e58e97。88 项包检查、17 项准入检查及17测试通过，允许 fresh attempt1 工程执行。实际启动已通过 chip7 锁内资源准入；结果数值验收随后独立通过。


## Actual results and interpretation

347 independent checks passed. All nine complete 248320-dimensional FP32 logits, input tensors and masks agree elementwise across reference/reference_repeat/adapter at each of 4097/5296/8192 tokens. Independent NumPy reconstruction confirms restricted log-probabilities, choice and margin at the original zero tolerance. The adapter is the execution adapter, not new LoRA weights.

All nine module references (eight executable sources plus UPSTREAM) retain the exact accepted 9B paths and hashes. The reviewer rehashed 42 execution dependencies and 13 model files; actual command, image, mounts, environment, container identity, host/runtime terminals, claim/release and approval all bind to this package. Runtime single-chip reserved/peak memory was 4.724609375 GiB; this is not a full-panel memory or throughput claim.

Independent actual receipt SHA256: 73eb2838163930d4eb24af6c81cc2056ba3933dee5757d0777edc1849f8a3136. The main session rechecked all 94 receipt evidence pins. Raw process artifacts remain local/Ceph. No NPU rerun was needed for review.

Dated correction, 2026-11-03: the previous pending-launch status is superseded by the actual retained run and independent evidence. Frozen protocol, inputs and tolerances are unchanged. Scientific and candidate-TEST authority remain false. Resource-only successors need not wait for CPU numerical acceptance.
