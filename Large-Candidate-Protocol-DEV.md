# Large-candidate protocol numerical DEV

Status (2026-11-04 16:47 UTC): all four genuine non-TEST probes completed with matched runtime/host/container exit code 0. Independent full-vocabulary reconstruction passed for all204 forwards: exact reference/repeat/adapter equality; behavioral correct counts2/17,6/17,15/17,17/17 remain separate. This is a functional prerequisite for the 20 remaining fixed-base TEST cells, not a TEST result or training gain.

The new local protocol retains all 28–151 source candidates, gives each a distinct single-token code, and uses one full-label forward with joint softmax. Original class names remain visible when definitions are null. It is not claimed equivalent to the previous prompt or a publisher-native endpoint.

| Model | Chip | Synthetic questions | Forward paths | Started UTC | Terminal |
| --- | ---: | ---: | --- | --- | --- |
| Qwen3.5-0.8B Base | 0 | 17 | reference / repeat / adapter, 51 forwards | 16:41:52 | exit 0 |
| Qwen3.5-2B Base | 1 | 17 | reference / repeat / adapter, 51 forwards | 16:42:25 | exit 0 |
| Qwen3.5-4B Base | 2 | 17 | reference / repeat / adapter, 51 forwards | 16:43:05 | exit 0 |
| Qwen3.5-9B Base | 3 | 17 | reference / repeat / adapter, 51 forwards | 16:44:27 | exit 0 |

Settings: fp32, HF32 off, batch1, maximum8192, saved full-vocabulary operands. Questions include first/middle/last candidate positions for 28/60/77/100/151 candidates and reversed duplicate-definition controls. Numerical repeat/adapter equality is checked separately from behavioral correctness. No TEST prompts or gold are used in these NPU probes. All 20,000 future TEST requests passed CPU source/tokenization audit; maximum observed lengths range454–2395 across the five panels. This does not grant TEST launch authority or numerical coverage automatically.

The initial host start failed before resource claim because system Python lacked numpy. The same exact plans were started with the existing verified CPU Python runtime; container scientific settings were unchanged. Future launch configuration must bind the host interpreter and dependency environment used by preflight. Monitoring reads logs, heartbeat and terminals using a detached script with a600-second fallback; CPU reconstruction follows NPU release.

Traceability: Ceph `r3_runs/large_candidate_probe_supply_20261104_v1/ACTUAL-STARTS.json`; independent CPU output `r3_runs/large_candidate_actual_review_20261104_v1/NUMERICAL-RESULT.json` when complete. Exact local activation review checked99dependency fingerprints, four Docker commands and nine adapter tests. It is parent component review, not named Astra review or final candidate admission.

Publication timing: the local/Ceph synthetic scope and activation were fixed before the probes; this Wiki summary was published after execution. It must not be described as a pre-launch remote publication. Subsequent formal TEST protocols require prospective registration and exact admission.

## Long-context follow-up: preregistered setup and completed result

Before launch, register four models × three newly synthesized inputs of exactly4097/5296/8192 tokens, with28/77/151 candidates and requested first/middle/last names. Each uses reference/repeat/adapter paths:9 forwards/model,36 total. Settings remain fp32, HF32 off, batch1, max8192. Full-vocabulary and input operands must match exactly (tolerance0); behavioral correctness is reported separately and is not an admission threshold. No TEST text/gold is used. Proposed cards4–7 require live resource checks at claim; plans and code are pinned in Ceph `large_candidate_long_supply_20261104_v1`. This numerical prerequisite does not authorize formal TEST or inherit publisher-native equivalence.


Result update 2026-11-04 17:15 UTC: all four long probes completed with matched host/runtime/container success. The detached CPU consumer returned EXIT0 and reconstructed all36 full-vocabulary operands; reference/repeat/adapter differences are exactly0. Parent rechecked78 operand/artifact hashes. Behavioral correct counts are0/3,1/3,2/3,2/3, so numerical equivalence does not establish reliable name-following. Short-probe acceptance independently bound413 operand/artifact hashes. Numerical results are in Ceph `large_candidate_long_review_20261104_v1/NUMERICAL-RESULT.json`. Both short and long checks support only the stated new local protocol; formal TEST still requires its own prospective registration, reviewed source/metric contract and exact resource binding.
