# RC1 shared-prefix DEV requalification

**Status: RUNNING; numerical and timing results pending.** Started on host175 physical4/logical0 at 2026-11-08 07:12:22 UTC. Main independently observed the retained container running, exact fixedRC1 image/device mapping, supervisor PID2642999/start ticks17198207 and CPU watcher PID2645316/start ticks17200129. Container ID: `1a84024aff241b119ef70a343fd20f46f52c5b566ceea0540156771aeafd83e2`. CPU consumption waits for matching successful completion and release at600s intervals; independent operational review passed at host175 07:17:15 UTC, with a fresh runner heartbeat and rightpad warmup (0/192 complete at that observation). The first CPU watcher interval was verified; later consumption remains pending; no numerical benefit or adoption is claimed. The [prospective protocol](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/RC1-SHARED-PREFIX-DEV.md) was published before launch in main commit0850b48, with this prelaunch page in wiki commit9b2f52a.

## Purpose and hypothesis

Defect 12: determine whether shared-prefix execution reduces scoring wall time while preserving the rightpad measurement instrument. A constant/lookup scorer or omitted candidates is the degenerate speed optimum; the discrimination counterpart is complete ordered continuation-score equivalence. The falsifiable hypothesis is that this exact implementation preserves the registered numerical criteria and is faster in all three comparable measured pairs. Failure, invalid timing, and no benefit are reportable outcomes.

## Setup and gates

Host175, one physical chip4 mapped to logical0, Qwen3.5-9B Base, unmerged RC1 seed2 terminal3116 adapter, fixed image `sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d`, DEV physical rows33–96, clean/question-only/blank input: 192 conditions per path. Dataset `/mnt/cephfs/xingchao/experiments/jev/KEV/decision-v7/dev.jsonl`; model `/mnt/cephfs/xingchao/models/jev/Qwen__Qwen3.5-9B-Base`; adapter `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/functional-20261106/q9b-s2/result/adapter`. Use all candidates and frozen identities, FP32 with matmul/conv HF32 off and readback. No TEST, truncation, changed population, or score-dependent selection.

The registered discrimination checks require exact ordered key/gold/candidate/token identity, finite vectors, correct duplicate expansion and no parent/sibling cache mutation; max score delta ≤0.001 nat; an argmax flip with baseline margin >0.002 nat fails. Report every flip, both margins, ties, R0, duplicates and near-ties at 0.001/0.01/0.1. One full untimed warmup per path, then paired order rightpad/shared-prefix, shared-prefix/rightpad, rightpad/shared-prefix. Record synchronized comparable scoring and end-to-end wall time, encoding and checkpoint costs, per-chip question-conditions/s (one chip), reserved memory and layout-dependent forwarded positions. Timing spanning a restart is invalid. Benefit requires `numerical_pass AND timing_valid AND all_pairs_benefit` (strictly lower shared-prefix wall time in each pair); rightpad is fallback. Independent actual-result review is required before any adoption decision.

Budget after model load: 8 GiB, fixed allowance 2 GiB, 16 MiB per row and cap8; these are planned bounds, not measured safe headroom. Refuse insufficient memory or unsupported cache; record OOM. No changed precision or lengths. Approx. 6.14 hours on one chip excluding load/lifecycle is inherited planning, not measured here.

## Exact binding and prerequisites

The exact review returned `PASS_EXACT_FIX_DISPATCH_CONDITIONAL` on 2026-11-08, accepting CPU preparation and the existing single DEV192 followup conditionally, with no new authority. Its original verdict SHA-256 is `580668c51d7c4cfde2d0a8330db6949be7751c5d89cd93002be4e5104003f8e6` and its full source-pin receipt SHA-256 is `bf1ab8bf1e576ba5c5ac6e262287397f0351f6a191b8427675b3a9ad1fc6335a`. The compact [review receipt](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/records/RC1-shared-prefix-hostfix-exact-review.json) records those pins and conditions. Inherited asset acceptance was not requalified. The host correction fixes the retained supervisor and allocator helper to `/usr/bin/python3.12 -B -P`; the container retains `python3 -B -P` and CANN `PYTHONPATH`.

Stage: `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-dev-requal-20261108-hostfix`. CPU package: `/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-cpu-requal-20261108-hostfix`. The retained container is `shared-prefix-dev-rc1-s2-requal-20261108-hostfix`. No prior generation, output, authorization or claim is reused.

| Stage artifact | SHA-256 |
| --- | --- |
| `DOCKER-COMMAND.txt` | `a22e61f7b40e93fbef9006886cd7fba2e4724fdd4e90db41858ae07b9808ce75` |
| `FINALIZED.json` | `1eea543217d01a1dba9afe4a47a8c20fb1443510a6b3166d9cbe0c46c90a493a` |
| `PREPARED.json` | `71824ef40db46ded974cbeb4a751986f830690aa0fca48ddc927bc22c8d4f7b2` |
| `RELAUNCH.txt` | `7bea7a7314e98aa9f86412dde404af662b44d8d146c52189b371d81451f4da2d` |
| `RUNNER-READY.json` | `2a915d0d7daa880182398b259f37b7016c6b76d46ddb5d109142ed22d5c2a70f` |
| `adapter.py` | `f90ae21242b78c4c774ff5c12b5ff30d9e7b1bd927d42f910fc157c6538a574a` |
| `config.json` | `e88289c80304ce4b65233fb8dacc6fc5c5d6a42814f408d14c26447eb9b717a5` |
| `container-entry.sh` | `26aa7913034556004f4114e249b227b5315bab9ee57f15535d1eb94e163a0b9c` |
| `launcher.py` | `05dd1356b6709e5ccc2af4647dd0e266bb6a964a111e519b3d967d5fa52d5e54` |
| `probe.py` | `970990a82c773af9738c9e0f0a8fc89720271874e9a26ef6a2c27168cbc8a259` |
| `receipts/CPU-ACCOUNT.json` | `7d551f9d391d29f5cd80186dc30d69df8f5f008be99629ea4f7ef8430c5ca046` |
| `receipts/DEV-MANIFEST.json` | `66d02a54cef6a6d5e79f8d06c7774f9642f13940c150820d4bca3106c5a6870e` |
| `receipts/IMAGE-SOURCE-HANDOFF.md` | `e3d23676d17cee0a24d90800bb7d4cedb620f4a44e7043820d934e37b7520823` |
| `receipts/SOURCE-PINS.json` | `902f0d26477a153ecb35a1d9cac5f9e4eb246e1a8714b93a5fed4efb4029cc9f` |
| `receipts/TOKENIZER-IDENTITY-REUSE.json` | `5c1ea3315e4605b87d3e7db5df67912140ed69f72aa6c431b21bfa5ce717895a` |
| `source/compare.py` | `a32f76a83ad65f7ec2e558a153503ddbde348ed10b8a1a71f3d14b84755f3448` |
| `source/container-entry.sh` | `26aa7913034556004f4114e249b227b5315bab9ee57f15535d1eb94e163a0b9c` |
| `source/diagnostic.py` | `cd7a9c87937994b50fbd84508b16f7339a82544e3d3d81a30bb3c7a127ba451b` |
| `source/prompt.py` | `84c99aec2817de3365e650c7c6c846aeddc1ec675b3321cf80be267a7557f0fc` |
| `source/runner.py` | `4190a3ed7238eac3af4717cc77cc05570a681569ffaebb3a6df68ccad9b702a7` |
| `source/scorer_r3.py` | `f1de708a28b47cdb513eb79c7306510df8312f6a92f96a75adcfe59ba0cf6a49` |

| Independent CPU package artifact | SHA-256 |
| --- | --- |
| `BIND-COMMAND.txt` | `95c91aa9ca27d2fd0dcc5db5683ff6202dc733324f606aa0ab8ead1c56d6398b` |
| `CPU-COMMAND.txt` | `a8299800d71e895aee26f8a661157cd9759c5a447723d37c6676b17269f4a0e6` |
| `RELAUNCH.txt` | `65f3f486c18be91347e0821d53c6ec0eb4b831cb42073ec184baf71b4b93e9d3` |
| `bind.py` | `8238e21b63125180ec1e781edd5014484d246cf5e3d7aca347aa4e1f6cec3de1` |
| `config.json` | `3b24a7774c0b53e62b5e93f5b208b3e88252c02f3e980769b8b8baff0301199a` |
| `consumer/consume.py` | `f2862863ee6e8a5c5db1bb653ce9988f823ba397016173b4c0f843bf7702f8e5` |
| `static-scope.json` | `d323c32477e3b4e81236adfceba2065b9eb173df608b0cc9715479e2df314113` |
| `waiter.py` | `dc4a858cdd75628186dad09b6fb7f9f1b47c382bb1d8445da6601b69c94dabcc` |

Review snapshots: [config](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/records/RC1-shared-prefix-hostfix-config.json), [PREPARED](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/records/RC1-shared-prefix-hostfix-PREPARED.json), [FINALIZED](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/records/RC1-shared-prefix-hostfix-FINALIZED.json), [CPU config](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/records/RC1-shared-prefix-hostfix-cpu-config.json), [CPU static scope](https://github.com/chaosxingxc-orion/nga/blob/main/experiments/records/RC1-shared-prefix-hostfix-cpu-static-scope.json). These snapshots must be published with this amendment.

Main must publish the dated amendment, linked receipts on origin/main and this prelaunch page in the GitHub Wiki before dispatch. Bind the published amendment and exact review to a fresh DISPATCH-AUTHORIZATION.json through the existing authorized process, including the exact PREPARED/FINALIZED hashes. At dispatch recheck physical4 predecessor generation/release, existing allocator, ready TEST priority and Docker conflicts. Protect H2 physical2/3 and other-project0/1/6/7. Nothing here reserves a chip or adds authority. Actual future IDs must come from launch records, never from an earlier attempt.

## Phases and durable execution

1. Publish and bind authorization as above; verify the exact pins and resource conditions. Use the guarded launcher, which verifies, claims, rechecks and records launch intent before creating the retained container. The raw Docker command below documents the exact bounded container and is executed by the guarded launcher, not independently.
2. Detached execution writes to the stage output, emits progress heartbeats and saves item-level checkpoints. Warmups precede the three paired passes. Monitor through the watchdog digest. The container writes `output/terminal.marker` and runner `output/EXIT.json`; the supervisor records matching `TERMINAL.json`, claim-linked `RELEASE.json` and `RELEASED.json`. The marker, exit and actual container generation must agree. Failure or missing marker is retained for investigation, not converted to success.
3. Choose the prepared detached CPU waiter path below, or explicitly reconcile a separate binder path; do not run both binders. The 600-second waiter waits for authorization, intent, actual container, claim, terminal, EXIT, marker and release, then binds and invokes the independent consumer. It refuses nonzero completion; record `binding_failed` for failure review. Scope remains unbound until real evidence exists. Inspect the resulting analysis and seek independent review; exit0 alone is not a benefit.
4. Reconcile any uncertain claim or retained container before relaunch; do not reuse an old generation. Item-level resume can preserve numerical work but invalidates a timing series spanning restarts. The exact relaunch below is guarded and refuses existing attempt state; use the authorized reconciliation/observe procedure for an existing generation, never blindly rerun it.

### Guarded supervisor relaunch (after prerequisites)

```sh
nohup /usr/bin/python3.12 -B -P /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-dev-requal-20261108-hostfix/launcher.py dispatch --attempt /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-dev-requal-20261108-hostfix >> /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-dev-requal-20261108-hostfix/supervisor.log 2>&1 < /dev/null &
```

### Exact container command recorded by launcher

```sh
docker run -d --pull=never --restart=no --name shared-prefix-dev-rc1-s2-requal-20261108-hostfix --network=none --shm-size=64g --mount type=bind,src=/mnt/cephfs/xingchao/experiments/jev/KEV/decision-v7/dev.jsonl,dst=/mnt/cephfs/xingchao/experiments/jev/KEV/decision-v7/dev.jsonl,readonly --mount type=bind,src=/mnt/cephfs/xingchao/models/jev/Qwen__Qwen3.5-9B-Base,dst=/mnt/cephfs/xingchao/models/jev/Qwen__Qwen3.5-9B-Base,readonly --mount type=bind,src=/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/functional-20261106/q9b-s2/result/adapter,dst=/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/functional-20261106/q9b-s2/result/adapter,readonly --mount type=bind,src=/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-dev-requal-20261108-hostfix/source,dst=/stage,readonly --mount type=bind,src=/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-dev-requal-20261108-hostfix/receipts,dst=/receipts,readonly --mount type=bind,src=/usr/local/Ascend/driver,dst=/usr/local/Ascend/driver,readonly --mount type=bind,src=/etc/ascend_install.info,dst=/etc/ascend_install.info,readonly --mount type=bind,src=/mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-dev-requal-20261108-hostfix/output,dst=/output --device /dev/davinci_manager --device /dev/devmm_svm --device /dev/hisi_hdc --device /dev/davinci4:/dev/davinci0 -e ASCEND_RT_VISIBLE_DEVICES=0 -e PYTHONPATH=/stage:/usr/local/Ascend/ascend-toolkit/latest/python/site-packages:/usr/local/Ascend/ascend-toolkit/latest/opp/built-in/op_impl/ai_core/tbe -e PYTHONSAFEPATH=1 -e TRANSFORMERS_OFFLINE=1 -e HF_HUB_OFFLINE=1 -e PYTHONDONTWRITEBYTECODE=1 --entrypoint /bin/bash sha256:472672563b30226fbc012c3c15d3d35f2c74dac88775d4970c8fea834d10605d /stage/container-entry.sh
```

### Independent CPU waiter relaunch

```sh
nohup /usr/bin/python3.12 -B -P /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-cpu-requal-20261108-hostfix/waiter.py /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-cpu-requal-20261108-hostfix/config.json >> /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-cpu-requal-20261108-hostfix/watcher.log 2>&1 < /dev/null &
```

Alternative manual binder, only after reconciling waiter state and matching successful completion and release:

```sh
/usr/bin/python3.12 -B -P /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-cpu-requal-20261108-hostfix/bind.py /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-cpu-requal-20261108-hostfix/config.json
```

The consumer command used after binding is:

```sh
/usr/bin/python3.12 -B -P /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-cpu-requal-20261108-hostfix/consumer/consume.py --stage /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-dev-requal-20261108-hostfix --out /mnt/cephfs/xingchao/experiments/jev/engineering-base-rc1/shared-prefix-cpu-requal-20261108-hostfix/analysis
```

## Results and verdict

Pending. No new numerical, timing, memory or scientific result exists for this attempt. Record actual report files and independently assessed numerical, timing and benefit gates after completion; retain failure and no-benefit outcomes.
