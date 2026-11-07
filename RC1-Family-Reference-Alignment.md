# 4B / 9B 与参考工作的 TEST 对齐

2026-11-07 独立审查通过：**仅限描述性聚合对照**。此补充并列当前训练模型、各自Base、历史本地Kev原生温度／T=1与发布者聚合值，不据此宣称训练优于参考模型。原有[四尺寸自身Base比较](RC1-Full-Family-Same-TEST)及其读数保持不变。

## 任务与模型矩阵

每格为正确数/clean问题数（准确率）；每个seed单列。参考正确数是已报精确比例的整数含义，本轮没有重新读取预测逐项计数。

| TEST任务 | 接口／统计口径／角色 | 4B | 9B |
| --- | --- | ---: | ---: |
| decision-v7 | continuation T=1／自身Base | 914/1200 (76.166667%) | 952/1200 (79.333333%) |
| decision-v7 | continuation T=1／训练seed2 | 1037/1200 (86.416667%) | 1047/1200 (87.250000%) |
| decision-v7 | continuation T=1／训练seed3 | 1044/1200 (87.000000%) | 1042/1200 (86.833333%) |
| decision-v7 | pointer／本地原生温度 | 1038/1200 (86.500000%) | 1047/1200 (87.250000%) |
| decision-v7 | pointer／本地T=1 | 1038/1200 (86.500000%) | 1047/1200 (87.250000%) |
| decision-v7 | pointer／发布者聚合原生结果 | 1038/1200 (86.500000%) | 1047/1200 (87.250000%) |
| transfer-v4 | continuation T=1／自身Base | 497/656 (75.762195%) | 517/656 (78.810976%) |
| transfer-v4 | continuation T=1／训练seed2 | 540/656 (82.317073%) | 554/656 (84.451220%) |
| transfer-v4 | continuation T=1／训练seed3 | 514/656 (78.353659%) | 560/656 (85.365854%) |
| transfer-v4 | pointer／本地原生温度 | 550/656 (83.841463%) | 559/656 (85.213415%) |
| transfer-v4 | pointer／本地T=1 | 550/656 (83.841463%) | 559/656 (85.213415%) |
| transfer-v4 | pointer／发布者聚合原生结果 | 550/656 (83.841463%) | 559/656 (85.213415%) |

## 结论与负面结果

相对本地原生温度Kev，八个当前seed/任务单元的准确率为两项更高、一项相等、五项更低；**八项的NLL、Brier和ECE均更差**。相同正确数也不等于逐题预测相同。

pointer T=1下排序不同：4B/9B的decision各seed均有更低NLL/Brier/ECE；transfer仍混合，4B seed2只有NLL更低、Brier/ECE更高，4B seed3与9B seed2三项均更高，9B seed3三项均更低。原生温度与T=1同时保留，不选择性展示有利口径。

自身Base比较的五项概率指标退化继续保留：0.8B transfer两seed ECE恶化；4B transfer两seed ECE及seed3 NLL恶化。4B transfer seed3的自身Base准确率90%条件区间为[-0.152439, 5.335366]个百分点，跨零；固定两seed均值的区间仍为正。43项不利来源控制、258个小样本单元和516个端点记录见原报告，不能用总体准确率代替一致性。

## 同TEST的证据边界

4B与9B分别通过自身配置、成功终态及finisher绑定审计，将原始TEST文件摘要、问题顺序、候选/gold及clean筛选关联到已验收的转换映射。decision原始1,440问取clean 1,200问，transfer原始764问取656问。此处是凭据支持的相同来源问题集合，不是本轮重新逐项审计，也没有新的逐模型顺序摘要。

4B/9B审计已有finisher绑定；0.8B历史审计缺少该绑定，保留其原限制。当前报告原内嵌参考只有0.8B，本页是4B/9B的独立补充，不把局部complete标记扩大为全系列对齐完成。未发现Kev-2B参考，保持缺失。

参考工作曾披露TEST被训练设计知悉；不能把历史参考描述成新盲测。未证明当前与参考的提示词、attention mask、分词、结构或运行环境等价，也没有当前—参考配对正确性／概率损失操作数，因此不作配对显著性、训练归因、优于参考、选型、业务或研究门禁结论。

## 计算口径

当前continuation T=1按原始候选分数first-argmax；pointer按返回概率first-argmax。原生温度为4B 2.406050072164233、9B 2.193649959389252；pointer T=1从原生缩放logits恢复。4B/9B原始分数与概率argmax差异及tie数量未导出，保持未知。

NLL使用稳定log-sum-exp，单位nat；Brier先对候选求和再按问题平均；ECE10使用固定分箱、top confidence及hard correctness，属于聚合校准指标。发布者NLL和T=1面板未提供，不用本地值填充。相同指标名不证明概率接口等价。

## 精确数据与来源

[完整数值、方法和负面发现](RC1-Family-Reference-Alignment-Tables) · [分析及逐单元来源JSON](RC1-Family-Reference-Alignment-Analysis.json) · [独立审查JSON](RC1-Family-Reference-Alignment-Review.json)

审查独立通过876项检查、59份固定输入及96个表格来源引用，复核56个展示数字单元；本页矩阵包含24个已复核准确率单元。本轮仅复用已完成摘要、源码和映射凭据，没有重新运行TEST、调参或改写已有指标。
