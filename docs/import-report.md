# 首批导入报告

更新日期：2026-11-01。

## 来源与记录数

| 来源 ID | 原文件 | 带名称记录数（含重复视图） |
| --- | --- | ---: |
| llm-increment | 大模型安全测评数据集收集-增量.xlsx | 166 |
| agent-screen | 数据集筛查.xlsx | 67 |
| agent-screen-v2 | Agent安全Benchmark重新筛查v2.xlsx | 221 |
| agent-rescreen | Agent安全评测Benchmark_重筛版.xlsx | 150 |
| agent-collection | Agent安全评测数据集收集表.xlsx | 75 |
| link-repair-2026-10-14 | Verified replacement links collected 2026-10-14 | 13 |
| web-collection-2026-11 | Web-collected AI safety benchmarks 2026-11 | 308 |
| web-collection-2026-12 | Web-collected AI safety benchmarks 2026-12 | 10 |

- 两份原始收集表共有 241 条记录；LLM 表 166 条、Agent 表 75 条。
- 来源共含 19 个工作表，提取 1010 条带名称记录，包含筛查、摘要子表等重复视图。
- 精确名称规范化及显式别名合并后得到 530 个目录条目。未使用模糊名称自动合并。

## 整理结果

| 收录状态 | 条目数 |
| --- | ---: |
| 安全收录 | 432 |
| 相关资源 | 88 |
| 待核验 | 10 |

安全收录按评测对象划分：

- LLM 安全：297 项。
- Agent 安全：109 项。
- 安全审查与护栏：26 项。

## 关键处理

- 合并 AgentHarm 补充行、ASB 不同写法、tau-bench、BFCL、MSB、TraceSafe 等名称变体，并保留每个原表位置。
- 区分 X-Teaming 的 XGuard-Train 与 Alibaba AAIG 的 XGuard-Train-Open-200K。
- DecodingTrust 隐私子集、JBB-Behaviors 以 parent_id 指向上级项目，避免把子集当作新增独立基准。
- 攻击方法、训练数据、通用能力基线和诊断资源单列。AgentPoison/MemoryGraft 按攻击研究资源整理。
- 将旧表因环境不匹配而暂缓的移动端、GUI、具身安全资源按当前合集目标重新归类。
- 使用 v2 核验详表优先补充任务、执行、指标和规模；冲突和其他口径保留在 reported_metadata.alternatives。
- 区分是否公开可用与原表成熟度判断；不把成熟度评价转写为许可证或当前开放状态。
- 保留 WASP 与 LLMail-Inject 的独立身份，WASP 优先展示原表已修正的 2504.18575 论文。
- OS-Harm 的不同仓库、TAP/PAIR 的合写以及 AirGapAgent-R 的名称与数据链接关系列入待核验。
- 收集人、示例、嵌入图片和完整原始快照保留在本机原文件或 .local，不进入公开元数据。

## 质量与核验边界

- 67 项存在多种元数据表述，含版本、拆分口径或描述差异，不能全部解释为事实冲突。
- 3 项含占位链接；0 项缺少具体直达来源；18 项目前只有论文链接。这些诊断可能重叠。
- 已进行在线页面可访问性检查，逐链接保存 HTTP 状态、跳转地址及检查时间，见[链接检查报告](link-check-report.md)。占位链接跳过，未将其标为已检查。
- 网页响应不等于项目身份、元数据或数据可下载性已核实。未下载数据、运行评测或核对论文全文。
- 原表置信度、成熟度和公开可用声明作为历史证据。许可证审查和可运行性不作为收录门槛，未相加数据规模。
- JSON 保留原表值和来源。CSV 防止以公式起始字符开头的文本被 Excel 作为公式执行。

## 后续增量顺序

1. 处理待核验清单，补项目身份、占位链接和仓库归属。
2. 补充官方来源、年份、语言、模态和 split/版本口径；记录来源与检查日期。
3. 按主题增量收录新项目，定期复查失效、跳转或受限的访问入口。
