# EvalGate · AI Agent 评测中台方案

> 面向个人研究的评测中台参考架构。默认工作台为 Langfuse（Cloud Hobby 或 Docker Compose 自托管）。调研截止 2026-12-06（亚洲/上海）。
>
> 可迭代页面：[EvalGate · AI Agent 评测中台方案](https://cursor.com/canvas/store-34a4723d-adfc-414d-b798-83b02bcce4ee/ec7825eb-35a6-4fc8-97d6-cec92919dd85)

## 相对总方案的变更

默认工作台由 LangSmith 改为 Langfuse。约束是个人研究、不付费：优先 Cloud Hobby（无需信用卡）或开源版 Docker Compose 自托管。不与 LangSmith 叠用。数据中台半边仍见总方案页；本仓库与本方案只拥有评测中台。

共享架构源（数据中台 + 评测中台总方案，最后更新 2026-11-27 16:55，亚洲/上海；该页正文默认工作台仍写 LangSmith）：https://cursor.com/canvas/store-34a4723d-adfc-414d-b798-83b02bcce4ee/e75088cc-4268-4ac3-84fa-ceae85997fb7

## 假设与阅读说明

| 项 | 值 |
| --- | --- |
| 英文名 | EvalGate |
| 技术栈 | LangChain + LangGraph |
| 默认工作台 | Langfuse（Hobby 或自托管 OSS） |
| 约束 | 个人研究、不付费；不叠用 LangSmith |
| 阶段 | 方案整理；无实现排期 |

本方案是可迭代参考架构，不是某家公司的产品界面或落地设计。采集层保留 OpenTelemetry GenAI 属性，便于日后换工作台；不要把数据契约绑死在单一厂商 SDK 上。

## 定位与边界

评测中台负责可复现的质量判定与发布门禁：定义质量标准；管理评测集版本、评估器、实验、人工标注队列、回归与门禁；覆盖任务成功、轨迹质量、检索与工具调用、安全护栏与 A/B。它消费并写回轨迹、数据集版本与分数，不独立持久化一套原始轨迹仓。

| 对象 | 负责什么 | 不负责什么 |
| --- | --- | --- |
| 数据中台 | Agent 运行事实与评测资产的系统记录：轨迹、记忆、语料、数据集、目录与血缘 | 质量标准、实验编排、发布门禁策略 |
| 评测中台（EvalGate） | 离线/在线评测、评估器、标注、回归、门禁 | 自建第二套轨迹仓库；替代 APM |
| APM / 观测 | 延迟、错误、可用性 | 评测集、裁判、金标回流；应复用同一 `trace_id` |
| Langfuse 产品 | 买来或自托管的工作台：traces、datasets、experiments、scores、annotation queues | 与数据中台对齐的契约、CI 发布策略、部分专项评测与血缘目录 |

## 整体架构（能力层）

运行时经 OTel 或 Langfuse Callback 写入轨迹；评测中台读评测集与直播轨迹，用同一套评估器跑离线实验与在线抽样，再把分数与坏例写回。离线通向发布门禁，在线通向护栏与 A/B。

能力流（摘要）：

1. Agent 运行时（LangGraph / 工具 / RAG）
2. 观测采集（OTel / Langfuse Callback）
3. 数据中台契约（轨迹 · 数据集 · 分数写回）与 Langfuse 工作台并行接收
4. 评估器（规则 / LLM 裁判 / 人工）+ 专项评测（agentevals / Ragas / Promptfoo）
5. 发布门禁（CI/CD）→ 发布 / 回滚

### 模块分工

| 模块 | 解决什么问题 | 默认承担 |
| --- | --- | --- |
| 数据契约 | 两个中台各管一套 ID，样例和分数对不上 | 自建；属性骨架用 OTel GenAI |
| 观测采集 | 运行时黑盒，追不回某一步 | Langfuse Callback 或 OTLP；属性按 OTel |
| 评测集版本 | 每次实验用的不是同一批题，结果不可比 | Langfuse Datasets |
| 评估器 | 没有稳定尺子，分数随人随模型漂 | Langfuse（LLM-as-judge、Code、API/SDK scores）+ 自建专项 |
| 标注队列 | 金标和评委校准没有稳定入口 | Langfuse Annotation Queues |
| 离线实验 | 上线前比不了版本，出了问题也复现不了 | Langfuse Experiments（UI / SDK） |
| 在线抽样 | 只测旧题，测不到线上长尾 | Langfuse 对生产 traces 打分 |
| 专项评测 | 只看最终答案，漏掉中途违规、检索失败或工具选错 | agentevals / DeepEval / Ragas / Promptfoo 组合 |
| 回归与门禁 | 质量好坏挡不住发布 | CI 编排自建；实验可跑在 Langfuse |
| 护栏与 A/B | 线上恶化时不能降流或对比版本 | 策略与流量编排自建；监控与分数可用 Langfuse |
| 目录 / 血缘 / 湖仓 | 改了提示词或索引说不清影响 | 自建（属数据中台侧） |

## 评测体系

| 层次 | 例子指标 | 优先评委 |
| --- | --- | --- |
| 运维 | 错误率、延迟、成本 | 程序化 |
| 组件 | 检索质量、工具参数 | 程序化，辅以裁判 |
| 轨迹 | 计划遵从、步骤效率、循环 | 规则 + LLM 评委 |
| 任务 | 任务成功、答案正确 | 有金标用规则，否则人工或裁判 |
| 安全 | 泄露、注入、越权 | 护栏规则 + 人工抽查 |
| 业务 | 解决率、投诉、人工接管 | 产出结果与人工反馈 |

- **离线实验**：固定 DatasetVersion + 程序化规则 / LLM-as-judge / 人工评审；失败产线 traces 沉淀进回归集。
- **在线抽样**：对生产流量抽样打分、护栏与异常告警；A/B 应对齐 Agent 版本。
- **人工标注**：金标集、高风险决策、评委校准；不要用人工做大规模通度打分。
- **回归与发布门禁**：评测集版本、评估器版本、Agent 版本三者锁定；坏例清单化进入 CI。

## 工具链与集成

LangChain / LangGraph 走官方 Callback：`langfuse.langchain.CallbackHandler`，在 `invoke` / `ainvoke` 的 `config.callbacks` 传入。见 [LangChain tracing](https://langfuse.com/docs/integrations/langchain/tracing) 与 [LangGraph](https://langfuse.com/integrations/frameworks/langgraph)。

采集层同时保留 OpenTelemetry 路径：Langfuse `/api/public/otel` OTLP HTTP 端点。见 [OpenTelemetry get started](https://langfuse.com/docs/opentelemetry/get-started)。

| 能力 | 首选 | 备注 |
| --- | --- | --- |
| 工作台 | Langfuse | Hobby 或自托管 OSS；不叠用 LangSmith |
| 离线实验 | Langfuse Experiments | UI / SDK |
| 在线打分 | Langfuse LLM-as-judge / Code / Scores API | 分数挂 traces 或 observations |
| 轨迹评测 | agentevals 或 DeepEval | 本地/CI；分数可写回 Langfuse |
| RAG 专项 | Ragas（有 RAG 时） | 忠实度、上下文精度与召回 |
| 红队 / 声明式门禁 | Promptfoo | 适合 CI 侧可重复层 |
| 人工标注 | Langfuse Annotation Queues | 金标与评委校准 |

部署二选一（2026-12-06 核对官方定价）：Cloud Hobby（免费、无需信用卡）或自托管 Open Source（核心 MIT，Docker Compose）。计费单位见 [billable units](https://langfuse.com/docs/administration/billable-units)。

## 建与买及分阶路线

买的是工作台（Langfuse），建的是契约、门禁策略与专项评测组合。

1. **第一阶段：采集与离线回归** — LangGraph 接入 Langfuse、失败样例沉淀为首个 DatasetVersion、本地或 CI 可跑离线实验。
2. **第二阶段：在线抽样与门禁** — 标注队列、生产 traces 抽样打分、发布门禁；有 RAG 补 Ragas。
3. **第三阶段：治理加固（按需）** — 保留与脱敏、与自有分析对齐、护栏与简单 A/B。

本阶段只整理方案，上表是能力顺序，不是立刻开工的实现排期。

## 风险与待决问题

- 评委漂移、评测集腐烂、隐私与成本、Hobby 用量上限、许可边界、缺少质量主人时停在仪表盘。
- 即使默认 Langfuse，也不要把数据契约绑定在单一 SDK 上。

仍待拍板：优先 Cloud Hobby 还是本机 Docker Compose；首个 Agent 是否含 RAG；自托管机器资源是否够；首要业务场景与可接受失败代价；是否第一阶段就接 CI 门禁。

## 参考来源（节选）

- [Langfuse Docs](https://langfuse.com/docs)
- [Langfuse Pricing](https://langfuse.com/pricing)（2026-12-06）
- [Self-host](https://langfuse.com/self-hosting)
- [Evaluation Overview](https://langfuse.com/docs/evaluation/overview)
- 完整链接见方案页「参考来源」一节。
