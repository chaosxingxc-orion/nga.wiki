# 实验队列与依赖

更新：2026-11-08；TEST终态核对05:26 UTC，H2脚本进度06:12 UTC。计划、真实启动和终态分别记录。

| 分支 | 当前实际状态 | 下一节点 |
| --- | --- | --- |
| H2 seed2/3 | 卡2/3运行1274/3116、1302/3116，errors=0 | 各自完训发布检查点/释放→DEV |
| 四规格Instruct数值资格 | 4/4实际完成并独立限定接受 | 复用，不重跑；不当作TEST成绩 |
| documents0.8B TEST936/395对 | NPU/CPU exit0，卡4释放；旧失败保留 | 限定描述性结果接受：506/936；已发布 |
| devtools0.8B TEST1073/454对 | NPU/CPU exit0，卡5释放 | 限定描述性结果接受：461/1073；已发布 |
| 六格Instruct后继 | 2B documents推理及两类CPU完成、结果独立接受（694/936）；其余5格源包均接受，2B devtools与4B documents已绑定、最终运行审查中 | 定点审查→实际live绑定和最终包验证→运行接受→启动；再展开其余五格 |
| factor修复重试 | NPU/CPU exit0，Sol复算和Astra限定接受负工程发现 | 最小区分方案批准；首版不完整；采集器发现D1分层checkpoint顺序缺陷，修复后15项CPU测试并独立接受；16次重放消费者审查和契约适配待闭合；无NPU启动授权 |
| H2 DEV接续 | 源/功能审查接受，05:20 UTC实际部署prepare+arm，CPU后台存活、两路等待训练终态 | 各自真实SPEC生成后绑定接受凭据，资源释放及live检查后DEV |
| Base公共参考矩阵 | 四规格×两任务8/8格已接受发布 | 不重复填卡 |
| 27B | 首次更新及极小DEV限定接受；当前无NGA运行 | 保留技术方案，按资源与任务就绪推进 |

另一项目占0/1/6/7，正式H2占2/3。旧factor和documents尝试均已释放；新documents/devtools也已完成并释放4/5。后继仍须live lease与Docker设备检查；当前无已交付ready后继，不宣称满载。

当前脚本接续：0.8B两格独立复算及Astra结果审查完成→已发布；2B documents实际bind/final包→运行审查→条件启动→真实终态→Sol→Astra已安排后台接续；另外五格CPU包已全部交付并通过源审查，按两条物理卡lane接续。H2 DEV后台等待真实训练终态。修复的当前交付不能替代实际成功推理证据。CPU结果分析不阻塞无关NPU任务，无需用户新决策。

[详细报告](Research-Status-and-Plan) · [当前结论](Current-Conclusions)

[Instruct矩阵、固定设置与执行范围](Instruct-Public-TEST)

## 已安排的两条执行链

| 资源 | NPU顺序 | CPU协同 |
| --- | --- | --- |
| 物理4 | 2B documents（推理已完成并释放）→4B documents（推理完成并释放）→9B documents（卡4运行中） | 后继CPU包已接受；实际释放后绑定、最终请求审查、启动；独立评分/科学审查不阻塞下一格 |
| 物理5 | 2B devtools（推理完成并释放）→4B devtools（卡5运行中）→9B devtools | 同上；每格完整1073、454对，1071子集另列 |

六格均已安排独立终态观察、Sol分析与Astra结果审查。这里是后台任务依赖图，不能把等待中的节点算作NPU已经运行或最终ready。监控复用一个600秒脚本，按每格host/runner/CPU/Kev-CPU真实目录读取心跳、日志及终态；没有新增高频NPU监控。
