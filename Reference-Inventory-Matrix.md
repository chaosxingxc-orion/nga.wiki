# Reference inventory — 2026-11-08 corrected draft

Pending independent review before publication. Dated source/result inventory only; retained status includes the 11:17 update and is not live dispatch authority. A = acceptance within the JSON scope; R = reported with narrower/unknown acceptance. No global denominator or percentage. Full-precision metrics, report identities, unknown fields and authority are in INVENTORY.json. GAPS.json carries the incomplete planned cells.

| Collection | Exact backed amount | Unit / relationship |
|---|---:|---|
| reference38 |36 results /38 registered;2 blocked|model×dataset units;58 base protocol panels over30 units +6 additive units|
| public112 |112/112 parent-accepted|28 named panels×4 Base sizes;partial inventory|
| Jev-bench subset of public112 |88/88|22 named panels×4;source-reported subset, not added|
| largecandidate20 |20/20|5 panels×4;all20 joined into public112|
| Base8 / Instruct8 |8 /8 accepted full cells each|documents936 and devtools1073 ×4;release1071 masks below are CPU subsets|
| RC1 twelve-member |24 role/task panels;8 accepted size/task own-Base comparisons|4 sizes×(Base,s2,s3)×2 TEST tasks|
| Historical seven-member |14 role/task panels|separate milestone;different primary adapter results|
| hard synthetic long-DEV |4 model qualifications;36 forwards|engineering exactness only;no hard TEST admission|

Identity evidence: four BEV model-manifest SHA256 hashes and seven Nimble dataset-byte SHA256 hashes are retained as typed canonical identities. These establish neither fresh weight verification nor upstream revisions. Eleven row IDs change; ROW-ID-MAP.json preserves all 251 old→new mappings.

## Fixed Base public collection

| Task / protocol |0.8B Base|2B Base|4B Base|9B Base|
|---|---:|---:|---:|---:|
|bev_numeric_temporal / local_typed_exact|2847/6518 [A]|3311/6518 [A]|3734/6518 [A]|3980/6518 [A]|
|bev_default / full_label_fp32|24329/46320 [A]|26782/46320 [A]|30552/46320 [A]|30465/46320 [A]|
|bev_counterfactual / full_label_fp32_accuracy_not_paired_consistency|1229/2386 [A]|1538/2386 [A]|2123/2386 [A]|2173/2386 [A]|
|bev_hard / full_label_fp32|5677/14479 [A]|7688/14479 [A]|8748/14479 [A]|9701/14479 [A]|
|bev_skills / full_label_hard_targets_with_post_inference_descriptive_soft_supplement|4960/10316 [A]|6224/10316 [A]|7221/10316 [A]|7358/10316 [A]|
|typed_decisions / single_question_v2_not_original_five_question_endpoint|acc=0.384 [A]|acc=0.46 [A]|acc=0.557 [A]|acc=0.585 [A]|
|banking77 / nga-full-candidate-codebook-panel-v1|25/1000 [A]|272/1000 [A]|636/1000 [A]|693/1000 [A]|
|clinc150 / nga-full-candidate-codebook-panel-v1|61/1000 [A]|170/1000 [A]|632/1000 [A]|702/1000 [A]|
|massive / nga-full-candidate-codebook-panel-v1|28/1000 [A]|254/1000 [A]|562/1000 [A]|623/1000 [A]|
|ledgar / nga-full-candidate-codebook-panel-v1|109/1000 [A]|261/1000 [A]|649/1000 [A]|658/1000 [A]|
|go_emotions / nga-full-candidate-codebook-panel-v1|178/1000 [A]|200/1000 [A]|225/1000 [A]|244/1000 [A]|

> **largecandidate20 cells 数值更新（2026-11-18）：** 评测方式从 eval_r3 position scoring 切换为 chat-template scoring（`<|im_start|>` 格式），所有模型尺寸使用相同的转换后数据。旧 eval_r3 数值已被本版替换。

|mmlu / local_full_label_or_ordinal_not_proven_native_endpoint|374/1000 [A]|527/1000 [A]|707/1000 [A]|749/1000 [A]|
|arc_challenge / local_full_label_or_ordinal_not_proven_native_endpoint|571/1000 [A]|775/1000 [A]|911/1000 [A]|935/1000 [A]|
|mnli / local_full_label_or_ordinal_not_proven_native_endpoint|359/1000 [A]|642/1000 [A]|785/1000 [A]|812/1000 [A]|
|sst5 / local_full_label_or_ordinal_not_proven_native_endpoint|182/1000 [A]|315/1000 [A]|523/1000 [A]|530/1000 [A]|
|yelp5 / local_full_label_or_ordinal_not_proven_native_endpoint|251/1000 [A]|525/1000 [A]|627/1000 [A]|608/1000 [A]|
|helpsteer2_helpfulness / local_full_label_or_ordinal_not_proven_native_endpoint|389/1000 [A]|389/1000 [A]|377/1000 [A]|377/1000 [A]|
|helpsteer2_verbosity / local_full_label_or_ordinal_not_proven_native_endpoint|167/1000 [A]|155/1000 [A]|316/1000 [A]|350/1000 [A]|
|stsb / local_full_label_or_ordinal_not_proven_native_endpoint|236/1000 [A]|216/1000 [A]|424/1000 [A]|438/1000 [A]|
|measuring_hate_speech / local_full_label_or_ordinal_not_proven_native_endpoint|265/1000 [A]|279/1000 [A]|449/1000 [A]|297/1000 [A]|
|boolq / local_full_label_or_ordinal_not_proven_native_endpoint|676/1000 [A]|796/1000 [A]|827/1000 [A]|862/1000 [A]|
|fever_evidence / local_full_label_or_ordinal_not_proven_native_endpoint|528/1000 [A]|859/1000 [A]|932/1000 [A]|945/1000 [A]|
|paws / local_full_label_or_ordinal_not_proven_native_endpoint|684/1000 [A]|744/1000 [A]|826/1000 [A]|825/1000 [A]|
|civil_comments / local_full_label_or_ordinal_not_proven_native_endpoint|1846/2000 [A]|1746/2000 [A]|1539/2000 [A]|1655/2000 [A]|
|sms_spam / local_full_label_or_ordinal_not_proven_native_endpoint|684/800 [A]|598/800 [A]|755/800 [A]|771/800 [A]|
|strategyqa_closed / local_full_label_or_ordinal_not_proven_native_endpoint|344/687 [A]|407/687 [A]|402/687 [A]|384/687 [A]|
|strategyqa_grounded / local_full_label_or_ordinal_not_proven_native_endpoint|414/687 [A]|557/687 [A]|555/687 [A]|547/687 [A]|
|chaosnli / local_full_label_or_ordinal_not_proven_native_endpoint|740/1599 [A]|889/1599 [A]|805/1599 [A]|956/1599 [A]|

BEV typed6518 and native46320 are separate populations. BEV hard14479 is distinct from Kev hard1088. Typed Decisions uses2000 decisions /400 states and a single-question v2 interface, separate from historical trained-reference endpoint panels. Soft-target skills supplement reuses the same saved inference and adds zero inference cells. T fields not explicitly evidenced in the row documents remain unknown.

## Fixed Base/Instruct documents and devtools

| Task / variant / mask |0.8B|2B|4B|9B|
|---|---:|---:|---:|---:|
|documents-v1 / Base / full936|606/936 [A]|694/936 [A]|751/936 [A]|775/936 [A]|
|documents-v1 / Instruct / full936|506/936 [A]|694/936 [A]|755/936 [A]|782/936 [A]|
|devtools-v1 / Base / full1073|467/1073 [A]|539/1073 [A]|555/1073 [A]|606/1073 [A]|
|devtools-v1 / Instruct / full1073|461/1073 [A]|575/1073 [A]|667/1073 [A]|698/1073 [A]|
|devtools-v1 / Base / release-ID1071; exclude indices682,744|465/1071 [A]|538/1071 [A]|553/1071 [A]|604/1071 [A]|
|devtools-v1 / Instruct / release-ID1071; exclude indices682,744|459/1071 [A]|575/1071 [A]|666/1071 [A]|696/1071 [A]|

Mandatory Base caveat L11: 4B and 9B predict false on 150/150 code-review and 150/150 flaky-test questions, with 150 distinct logit vectors per task. Each task has changed 0/75 and both-correct 0/75. Overall devtools both-correct falls from 2B 112/454 to 4B 51/454 and 9B 68/454 despite higher accuracy. Every devtools Base size (0.8B/2B/4B/9B) has Brier and exact NLL worse than uniform. Documents bank-account correctness is 17/48, 15/48, 12/48, 16/48 for 0.8B/2B/4B/9B. All source L01–L17 definitions and applicable cell limitations are mandatory acceptance attachments in INVENTORY.json; their original scopes are unchanged.

Full documents pairs n395;full devtools pairs n454;release1071 has no pair population. 0.8B Instruct loses100/6 correct on documents/devtools. 2B documents ties694 correct but both-correct230→221 and NLL/Brier worsen;2B devtools accuracy rises but both-correct112→102.9B documents NLL/ECE worsen despite+7 correct. Historical full-devtools T1 NLLs0.799635046403376 and0.7997322810889385 remain distinct source reports;neither supplies missing release1071 shipped-temperature NLL.

## Current RC1 same-TEST

| Task / role / clean mask |0.8B|2B|4B|9B|
|---|---:|---:|---:|---:|
|decision-v7 / base|658/1200 [A]|757/1200 [A]|914/1200 [A]|952/1200 [A]|
|decision-v7 / s2|998/1200 [A]|1013/1200 [A]|1037/1200 [A]|1047/1200 [A]|
|decision-v7 / s3|1004/1200 [A]|1014/1200 [A]|1044/1200 [A]|1042/1200 [A]|
|transfer-v4 / base|412/656 [A]|422/656 [A]|497/656 [A]|517/656 [A]|
|transfer-v4 / s2|450/656 [A]|491/656 [A]|540/656 [A]|554/656 [A]|
|transfer-v4 / s3|437/656 [A]|491/656 [A]|514/656 [A]|560/656 [A]|

All8 size/task own-Base conditional comparisons are accepted. Transfer ECE worsens for0.8B and4B both seeds;4B seed3 transfer NLL also worsens.43 source/control adverse rows,258 small-n panels and516 rate endpoints remain in the accepted findings. These gains do not establish reference superiority.

## Historical native reference panels

| Dataset / protocol / mask |Kev0.8B|Kev4B|Kev9B|Nimble9B|Open-Jev2B|Open-Jev9B|
|---|---:|---:|---:|---:|---:|---:|
|decision-v7 / native / clean|acc=0.8375 [A]|acc=0.865 [A]|acc=0.8725 [A]|—|—|—|
|decision-v7 / raw_temperature_one / clean|acc=0.8375 [A]|acc=0.865 [A]|acc=0.8725 [A]|—|—|—|
|transfer-v4 / native / clean|acc=0.6966463414634146 [A]|acc=0.8384146341463414 [A]|acc=0.8521341463414634 [A]|—|—|—|
|transfer-v4 / raw_temperature_one / clean|acc=0.6966463414634146 [A]|acc=0.8384146341463414 [A]|acc=0.8521341463414634 [A]|—|—|—|
|hard-v1 / native / clean|acc=0.6663602941176471 [A]|acc=0.8033088235294118 [A]|acc=0.8345588235294118 [A]|—|—|—|
|hard-v1 / raw_temperature_one / clean|acc=0.6663602941176471 [A]|acc=0.8033088235294118 [A]|acc=0.8345588235294118 [A]|—|—|—|
|documents-v1 / native / clean|acc=0.8514957264957265 [A]|acc=0.9027777777777778 [A]|acc=0.8995726495726496 [A]|—|—|—|
|documents-v1 / raw_temperature_one / clean|acc=0.8514957264957265 [A]|acc=0.9027777777777778 [A]|acc=0.8995726495726496 [A]|—|—|—|
|devtools-v1 / native / full|acc=0.6365330848089469 [A]|acc=0.7558247903075489 [A]|acc=0.7912395153774464 [A]|—|—|—|
|devtools-v1 / raw_temperature_one / full|acc=0.6365330848089469 [A]|acc=0.7558247903075489 [A]|acc=0.7912395153774464 [A]|—|—|—|
|devtools-v1 / native / release|acc=0.6367880485527544 [A]|acc=0.7563025210084033 [A]|acc=0.7917833800186741 [A]|—|—|—|
|devtools-v1 / raw_temperature_one / release|acc=0.6367880485527544 [A]|acc=0.7563025210084033 [A]|acc=0.7917833800186741 [A]|—|—|—|
|massive-en-US / native_T1 / source-defined original population|—|—|—|304/350 [A]|—|—|
|massive-de-DE / native_T1 / source-defined original population|—|—|—|294/350 [A]|—|—|
|paws / native_T1 / source-defined original population|—|—|—|207/250 [A]|—|—|
|civil_comments / native_T1 / source-defined original population|—|—|—|210/300 [A]|—|—|
|aegis2 / native_T1 / source-defined original population|—|—|—|204/250 [A]|—|—|
|summeval-relevance / native_T1 / source-defined original population|—|—|—|117/240 [A]|—|—|
|summeval-consistency / native_T1 / source-defined original population|—|—|—|108/144 [A]|—|—|
|Typed Decisions test / serving / source-defined original population|acc=0.4595 [A]|acc=0.6645 [A]|acc=0.6805 [A]|acc=0.651 [A]|acc=0.5825 [A]|acc=0.678 [A]|
|Typed Decisions test / raw_T1 / source-defined original population|acc=0.4595 [A]|acc=0.6645 [A]|acc=0.6805 [A]|—|acc=0.5825 [A]|acc=0.678 [A]|
|Original release-v2 test / serving / source-defined original population|—|—|—|—|acc=0.9463468046983874 [R]|acc=0.9751144734222577 [R]|
|Original release-v2 test / raw_T1 / source-defined original population|—|—|—|—|acc=0.9463468046983874 [R]|acc=0.9751144734222577 [R]|

Historical [A] means scoped descriptive acceptance with the original audit limits. All 28 absent_legacy_inline_audit labels remain: 12 at Kev-0.8B, 8 at Kev-4B and 8 at Kev-9B. These runs lack an audit-SHA historical finisher binding; hashing a saved audit does not supply it. E39 is a dated re-audit of saved evidence (verified-existing-artifacts date 2026-11-01), not a retrospective historical terminal; its original limits remain attached. The 8 successful-finisher-bound 4B/9B decision/transfer panels are narrower, distinct context and do not repair the other 28 panels. Preserve local Ascend reproduction limits and reference TEST exposure to training design; no candidate selection or new training-benefit claim follows.

A dash means no backed row in that collection, not a newly authorized missing experiment. Native temperature is model-specific (Kev0.8B2.3510958125672174;4B2.406050072164233;9B2.193649959389252). Historical adapters, Nimble and Open-Jev remain source families in reference context;their size does not establish active Qwen3.5 lineage.

## Historical additive reference units

| Task / protocol |Kev0.8B|Kev4B|Kev9B|Nimble v1|Open-Jev2B|Open-Jev9B|
|---|---:|---:|---:|---:|---:|---:|
|JEVal classification / all10938|5089/10938|6741/10938|6931/10938|5394/10938|BLOCKED numerical admission|BLOCKED numerical admission|
|JEVal valid classification count|9911|9911|9911|7694|—|—|
|JEVal native score valid n|319|319|319|312|—|—|
|Original OOD release-v2 / serving|—|—|—|—|acc=0.8602874530622815 [A]|acc=0.9197850576200958 [A]|
|Original OOD release-v2 / raw_T1|—|—|—|—|acc=0.8602874530622815 [A]|acc=0.9197850576200958 [A]|

JEVal has11257 total rows;hard classification accuracy uses all10938, probability metrics use valid-classification denominators, score MAE is valid-only. OOD has15920 total rows and15446 one-hot rows;accuracy and soft-distribution losses have distinct denominators. These are six added model×dataset units;their mixed outputs do not define a global protocol-panel denominator.

## Historical seven-member same-TEST milestone

| Task / historical role |0.8B|
|---|---:|
|decision-v7 / k0_base|658/1200 [A]|
|transfer-v4 / k0_base|412/656 [A]|
|decision-v7 / k0_instruct|500/1200 [A]|
|transfer-v4 / k0_instruct|318/656 [A]|
|decision-v7 / primary_s2|995/1200 [A]|
|transfer-v4 / primary_s2|443/656 [A]|
|decision-v7 / primary_s3|1005/1200 [A]|
|transfer-v4 / primary_s3|443/656 [A]|
|decision-v7 / pt_s2|999/1200 [A]|
|transfer-v4 / pt_s2|454/656 [A]|
|decision-v7 / pt_s3|1002/1200 [A]|
|transfer-v4 / pt_s3|441/656 [A]|
|decision-v7 / qo_s2|460/1200 [A]|
|transfer-v4 / qo_s2|296/656 [A]|

Historical primary seeds have995/1005 decision correct and443/443 transfer correct;current RC1 primary seeds have998/1004 and450/437. Same seed names do not make these identical checkpoint/result generations. Equal historical/current Base counts alone do not prove identical execution;the explicit generation boundary remains.

## Same-source reference attachment

| Task / pointer context |Kev0.8B|Kev2B|Kev4B|Kev9B|
|---|---:|---:|---:|---:|
|decision-v7 / native|acc=0.8375 [A]|ABSENT|acc=0.865 [A]|acc=0.8725 [A]|
|decision-v7 / raw_temperature_one|acc=0.8375 [A]|ABSENT|acc=0.865 [A]|acc=0.8725 [A]|
|transfer-v4 / native|acc=0.6966463414634146 [A]|ABSENT|acc=0.8384146341463414 [A]|acc=0.8521341463414634 [A]|
|transfer-v4 / raw_temperature_one|acc=0.6966463414634146 [A]|ABSENT|acc=0.8384146341463414 [A]|acc=0.8521341463414634 [A]|

Among these 12 attachment rows, the 4 Kev-0.8B panels retain absent_legacy_inline_audit; the 8 Kev-4B/9B decision/transfer panels retain successful_finisher_sha256. Publisher aggregates remain separate.

The12 local attachment rows are the same12 historical rows already above. Six publisher-native aggregate task rows stay separately keyed;publisher NLL is null.4B/9B current seed/task accuracy is higher2,equal1,lower5 versus local native;NLL/Brier/ECE worsen in all8. Receipt-based source-question alignment supports descriptive context, not prompt/tokenizer/numerical equivalence or paired reference inference.

## Existing remaining queue — dated snapshot only

| Batch / task rows |0.8B|2B|4B|9B|
|---|---|---|---|
|Kev hard1088 TEST /134 frozen pairs|355/1088; 32/134 changed; 4/134 both correct [A]|408/1088; 63/134 changed; 29/134 both correct [A]|571/1088; 73/134 changed; 47/134 both correct [A]|588/1088; 79/134 changed; 46/134 both correct [A]|
|HelpSteer2 DEV128+12 ×4 conditions|preparation ×4|preparation ×4|outside frozen plan|outside frozen plan|
|H2 full DEV/calibration ×2 fixed seeds|outside frozen plan|outside frozen plan|preparation;own training running|outside frozen plan|
|Hard synthetic numerical qualification|accepted9/9|accepted9/9|accepted9/9|accepted9/9|

The four Kev hard TEST cells and their combined descriptive synthesis are independently accepted; see [metrics and limitations](Kev-Hard-Fixed-Base-TEST). The retained 2026-11-08 status snapshot supports no new ready baseline cells. The old backlog’s pending Instruct reviews and absent hard protocol/numerical evidence are superseded. No failed current scientific-result cell is inferred from expected fixture failures or a negative hypothesis. At that dated snapshot H2 training and shared-prefix DEV192 were running independently; no current liveness is asserted.

## Successor batches recorded in the dated snapshot

1. **Kev hard-v1 four fixed Base TEST cells** — Completed and independently accepted for descriptive reporting, including the four-model synthesis. No repetition is needed; the [result page](Kev-Hard-Fixed-Base-TEST) retains the protocol, negative results and reuse limits.
2. **H2 per-seed complete DEV/calibration after real terminal3116** — Each seed terminal and adapter publication, deployed task-bound continuation authority; per-seed independent launch. Reuse: Same-seed K1 saved baselines and frozen nine groups; current training keeps running. No TEST tuning or H2 TEST inference authorized by this artifact.
3. **HelpSteer2 DEV template × code factorial,0.8B/2B** — Close semantic-control review and B2 publication ownership/B3 termination recovery; exact fixed-RC1 resource-bound host package. Reuse: Eight frozen condition request files,128 main+12 controls/condition; accepted B1 scorer/runtime; two model-factorial studies.372 confirmation IDs remain locked.

Readiness and successor conditions above are historical source claims; this draft is not launch authority.

27B remains in the technical plan outside the active<10B formal goal. No completed result is queued for repetition. This candidate analysis grants no publication, TEST tuning or execution authority.
