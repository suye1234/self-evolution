# Memory v1：运维告警案例记忆设计

## 状态

已批准，面向首版实现。

## 目标

Memory v1 为运维告警 Agent 提供可信的历史案例记忆。它需要准确找回相关历史，同时避免把表面相似但不适用的历史结论直接套用到当前事件。

第一版只辅助人工研判，不自动分类事件，不改变 Pager 状态，也不自动抑制告警。

核心验收问题是：

> 系统能否准确找回过去，并明确说明历史经验当前是否适用、为什么不适用，或者还缺少哪些证据？

## 背景

一个计划内压测可能产生大量 HTTP 429。历史案例的最终结论是“预期行为”，但这不意味着未来所有 429 都可以忽略。

当前事件只有同时满足以下条件，历史判断才可能适用：

```text
存在已批准的压测
当前时间位于压测窗口
流量来源与压测计划匹配
请求量没有超出计划
真实用户 SLI 正常
```

因此，Memory 不能只保存“429 是压测导致的”。它必须保存原始事件、证据、人工判断、适用条件、反例和最终结果，并在检索时区分相关性与适用性。

## 已知约束

- 当前没有统一的历史告警数据源。
- 首批案例采用人工录入。
- 首版数据规模为 30 到 100 个高质量案例。
- 首版必须支持中文人工结论与英文日志混合检索。
- 原始事实不可覆盖，只能追加新证据、状态和结论。
- 未验证案例不能进入 Agent 的生产检索上下文。
- Memory 层只返回证据，不替 Agent 做最终告警决策。

## 非目标

以下能力不进入 Memory v1：

- 自动接入告警平台、Slack 或工单系统；
- 自动从多个案例提炼 Lesson；
- 自动修改 Agent Prompt、Skill、工具或工作流；
- 自动分类、升级、降级或抑制告警；
- 知识图谱；
- 独立向量数据库；
- 学习排序模型；
- 模型参数训练。

## 方案选择

### 采用：结构化 Case Memory + 混合检索

案例使用结构化字段保存业务上下文，同时保留原始证据、人工结论和文本摘要。检索先执行权限与硬条件过滤，再融合全文和向量召回，最后独立验证适用性。

首版使用一个 PostgreSQL，同时承担关系数据、JSONB、全文检索和 pgvector 向量检索。

### 不采用：纯文档 RAG

纯文档 RAG 能快速演示，但容易丢失环境、时间、服务、证据状态和适用条件。语义相似的 429 案例可能被直接当作当前结论，无法满足“不误用”的验收目标。

### 暂不采用：完整事件溯源和知识图谱

完整事件流和图谱适合长期的平台化建设，但在数据源尚未统一、首版只辅助研判时成本过高。

Memory v1 只借用事件溯源的一个原则：原始事实和历史判断只追加、不覆盖，当前视图可以重建。

## 总体架构

```text
人工录入 / 后续系统接入
          │
          ▼
┌─────────────────────────┐
│ Raw Evidence Layer      │
│ 原始告警、日志片段、评论 │
│ 只追加，不覆盖，带 Hash  │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Case Event Ledger       │
│ created / classified    │
│ corrected / verified    │
│ deprecated              │
│ 只追加状态事件           │
└────────────┬────────────┘
             │ 同一事务投影
             ▼
┌─────────────────────────┐
│ Current Case Projection │
│ 当前分类、适用条件、     │
│ 可信度、Owner、有效期    │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Hybrid Retrieval        │
│ 硬过滤 + 全文 + 向量     │
│ + 适用性验证             │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Evidence Packet         │
│ 相似案例、差异、证据缺口 │
│ 不直接输出“是否告警”     │
└─────────────────────────┘
```

所有状态变更在同一数据库事务中同时追加 Event 并更新 Case Projection。停用、修正和过期必须在事务提交时立即让旧投影失去检索资格，不允许依赖异步 Worker 完成安全失效。

Embedding 可以在启用命令的事务之外计算，但只有比较并确认 `expected_sequence` 和 `retrieval_generation` 仍未变化后，才能在发布事务中标记为 Ready。Memory v1 不引入后台 Worker 或消息队列。

运行时只读取经过验证、未过期、被批准用于检索且 `retrieval_generation` 与当前案例一致的 Case Projection。原始反馈和未验证案例进入隔离区，可以用于人工调查和离线评测，但不能进入 Agent 的生产上下文。

## 数据模型

### `incident_case`

只保存案例的稳定身份。服务、环境、区域、信号和事件时间都属于可被纠正的业务事实，保存在创建事件及当前投影中，而不是作为不可修订的 Identity 字段。

| 字段 | 说明 |
|---|---|
| `id` | 内部稳定标识 |
| `tenant_id` | 租户或团队隔离键 |
| `source_system` | 来源系统 |
| `source_event_id` | 来源事件标识，用于幂等导入 |
| `current_sequence` | 当前权威事件序号 |
| `retrieval_generation` | 当前检索代数，安全失效屏障 |
| `created_at` | 创建时间 |

数据库强制 `UNIQUE (tenant_id, id)` 和 `UNIQUE (tenant_id, source_system, source_event_id)`，供所有子表建立复合外键。不能只依赖错误码或文本 Fingerprint 去重。两次 HTTP 429 可能具有不同上下文和最终结果。

服务、环境等事实录入错误时追加 `case_facts_corrected`，同步更新 Projection、递增 `retrieval_generation` 并使旧 Embedding 失效。原始创建事件继续保留。

### `case_evidence`

保存不可变的原始证据。

| 字段 | 说明 |
|---|---|
| `id` | 证据标识 |
| `case_id` | 所属案例 |
| `tenant_id` | 冗余租户键，用于复合外键和 RLS |
| `evidence_type` | 证据类型 |
| `source` | 来源名称 |
| `source_uri` | 外部来源地址 |
| `content` | 脱敏后的不可变 Intake Artifact |
| `stored_content_hash` | 存储内容哈希 |
| `source_content_hash` | 可选的来源内容哈希，不保存原始秘密 |
| `observed_at` | 证据对应的业务时间 |
| `ingested_at` | 写入时间 |
| `trust_level` | 来源权威等级 |
| `sensitivity` | 数据敏感级别 |
| `sanitization` | 脱敏规则版本和处理结果 |

首版证据类型包括：

```text
alert
log_excerpt
metric_snapshot
change_record
load_test_plan
operator_comment
incident_outcome
```

Memory v1 不保存未脱敏的原始日志，也不接受被分类为 `regulated` 的数据。Secret、Token 和 PII 在持久化之前处理，存储对象称为 Sanitized Intake Artifact。`content` 在正常业务流程中不可更新，外部内容变化时新增 Evidence。`trust_level` 表示来源权威性，不代表内容天然正确。

特权擦除是不可变规则的唯一例外。数据库过程可以逻辑擦除 `content` 并保留 Tombstone、哈希和 `evidence_erased` 审计事件；普通应用角色没有 Update 或 Delete 权限。`source_content_hash` 使用 Tenant Keyed HMAC，而不是可离线猜测低熵内容的裸 Hash。

擦除事务必须同步停用检索、清空 Active Verification、递增 Retrieval Generation，并删除该案例的 Embedding。随后从剩余 Evidence 重建 Projection，清理 Tenant-scoped Cache。Event Payload 和 Idempotency Response 禁止复制 Evidence Content，只保存不敏感的 ID、Hash 和状态；否则追加账本本身会绕过擦除。

Memory v1 的逻辑擦除不承诺从 PostgreSQL WAL、快照或备份中完成密码学销毁。部署方必须让备份遵循明确的保留和删除策略。在引入外部密钥管理、Envelope Encryption 和备份 Key Destruction 之前，API 必须拒绝 `regulated` Evidence，文档和 UI 不能宣称支持合规级密码学擦除。

数据库通过角色权限和 Trigger 拒绝普通 Evidence Update/Delete。所有子表使用 `(tenant_id, case_id)` 复合外键并设置 `ON DELETE RESTRICT`。

### `case_event`

保存对案例的追加式操作历史。

| 字段 | 说明 |
|---|---|
| `id` | 事件标识 |
| `case_id` | 所属案例 |
| `tenant_id` | 冗余租户键，用于复合外键和 RLS |
| `sequence` | 案例内严格递增序号 |
| `event_type` | 事件类型 |
| `actor_type` | human、system、agent |
| `actor_id` | 操作者标识 |
| `payload` | 事件载荷 |
| `occurred_at` | 业务发生时间 |
| `created_at` | 记录写入时间 |

首版事件类型包括：

```text
case_created
evidence_attached
classification_proposed
classification_verified
classification_rejected
classification_superseded
retrieval_enabled
retrieval_disabled
case_expired
case_review_required
case_reverified
case_facts_corrected
evidence_erased
```

数据库强制以下约束：

```text
UNIQUE (tenant_id, case_id, sequence)
FOREIGN KEY (tenant_id, case_id) REFERENCES incident_case
ON DELETE RESTRICT
```

每个写命令都必须携带 `Idempotency-Key` 和 `expected_sequence`。服务将 `(tenant_id, route, idempotency_key)`、请求哈希和响应保存到 Idempotency 表；相同 Key 但请求内容不同返回冲突。`expected_sequence` 不匹配返回并发冲突。

应用角色不具有 Event 的 Update 或 Delete 权限。Event Payload 按 `event_type` 使用版本化 Pydantic Schema 验证。

### `case_projection`

从 Event Ledger 生成供查询和检索使用的当前视图。

| 字段 | 说明 |
|---|---|
| `case_id` | 案例标识 |
| `tenant_id` | 租户隔离键 |
| `projection_version` | 已投影到的事件序号 |
| `retrieval_generation` | 必须与 Identity 当前代数一致 |
| `retrieval_ready` | 当前代数的派生数据是否完成 |
| `active_proposal_id` | 当前获准决策修订 |
| `active_verification_event_id` | 当前修订对应的验证事件 |
| `active_decision_hash` | Facts、Classification、Conditions、Evidence IDs 的规范哈希 |
| `summary` | 当前案例摘要 |
| `service` | 当前已验证服务 |
| `environment` | 当前已验证环境 |
| `region` | 当前已验证区域 |
| `signal_type` | 当前信号类型 |
| `signal_name` | 当前信号名称 |
| `started_at` | 当前事件开始时间 |
| `ended_at` | 当前事件结束时间 |
| `current_classification` | 当前分类 |
| `verification_status` | 验证状态 |
| `retrieval_status` | 检索资格 |
| `symptoms` | 结构化症状 |
| `context` | 结构化业务上下文 |
| `applicability` | Requirements 的只读物化摘要和 Condition IDs |
| `disqualifiers` | Disqualifiers 的只读物化摘要和 Condition IDs |
| `outcome` | 最终结果 |
| `owner` | 维护责任人 |
| `valid_from` | 有效起点 |
| `expires_at` | 过期时间 |
| `updated_at` | 更新时间 |

首版的 `applicability` 和 `disqualifiers` 由人工确认。Learning 层以后可以根据多个案例生成候选经验，但不能自动覆盖人工验证的案例事实。

### `classification_proposal`

每次分类或条件修订都创建新的 Proposal：

| 字段 | 说明 |
|---|---|
| `id` | Proposal ID |
| `tenant_id` | Tenant |
| `case_id` | 案例 |
| `classification` | 版本化分类值 |
| `taxonomy_version` | 分类体系版本 |
| `facts_hash` | 当前 Case Facts 规范哈希 |
| `condition_set_hash` | Predicate 集合规范哈希 |
| `evidence_set_hash` | Evidence ID 与 Hash 集合规范哈希 |
| `decision_hash` | 上述内容的组合哈希 |
| `status` | proposed、verified、rejected、superseded |
| `proposed_by` | 创建者 |
| `created_at` | 创建时间 |

`classification_verified` Event 必须引用确切 `proposal_id`、`decision_hash`、Evidence IDs 和 Verifier。Projection 只有在 `active_proposal_id`、`active_verification_event_id` 与当前重新计算的 `active_decision_hash` 全部一致时才可检索。

任何 `case_facts_corrected`、`classification_superseded`、Condition 变化、Evidence 擦除或影响 Decision Hash 的 Evidence 变化都必须在同一事务中：

```text
verification_status = review_required
retrieval_status = disabled
retrieval_ready = false
active_verification_event_id = null
retrieval_generation += 1
```

修正内容必须生成新 Proposal 并重新验证，旧 Approval 不能复用。

首版分类体系 `incident-classification-v1` 是单选枚举：

```text
expected_behavior
real_incident
benign_anomaly
undetermined
```

除 `undetermined` 外，不同枚举值在相同 Context 和重叠有效期内互斥。只有互斥的终态值用于 Conflict Detection。Taxonomy Version 与 Proposal 一起持久化，未来新增或改变语义时必须创建新版本并回放评测。

### `case_condition`

`applicability` 和 `disqualifiers` 不保存为不可执行的自然语言列表。每个条件使用类型化 Predicate：

| 字段 | 说明 |
|---|---|
| `id` | 稳定条件标识 |
| `case_id` | 所属案例 |
| `tenant_id` | 冗余租户键，用于复合外键和 RLS |
| `proposal_id` | 所属 Classification Proposal |
| `condition_kind` | `requirement` 或 `disqualifier` |
| `fact_path` | 例如 `context.active_load_test` |
| `operator` | `eq`、`in`、`gte`、`lte`、`exists`、`within_window` |
| `value_type` | boolean、number、string、timestamp、enum |
| `expected_value` | 经过 Schema 验证的比较值 |
| `minimum_trust_level` | 当前事实所需最低来源等级 |
| `max_age_seconds` | 当前事实最大允许时效 |
| `condition_version` | Predicate Schema 版本 |

条件集在启用检索前完成 Schema 验证。v1 不允许任意表达式、脚本或 LLM Prompt 作为 Predicate。

Condition 与 Evidence 使用关系表 `case_condition_evidence(tenant_id, case_id, condition_id, evidence_id)`，通过复合外键保证 Evidence 属于同一 Tenant 和 Case，不使用无法建立关系完整性的 ID 数组。

### `case_embedding_v1`

Embedding 与 Case Projection 分开版本化。

| 字段 | 说明 |
|---|---|
| `case_id` | 案例标识 |
| `tenant_id` | 冗余租户键，用于复合外键和 RLS |
| `projection_version` | 对应投影版本 |
| `retrieval_generation` | 对应检索代数 |
| `serializer_version` | Canonical Serializer 版本 |
| `index_generation` | Active Index Generation |
| `embedding_provider` | Embedding 实现 |
| `embedding_model` | 模型标识 |
| `dimensions` | 向量维度 |
| `content_hash` | 被向量化内容的哈希 |
| `embedding` | 固定 `vector(1024)` |
| `created_at` | 生成时间 |

Memory v1 每个在线索引只允许一个 Active Embedding Model 和固定维度。BGE-M3 使用 `vector(1024)`。首版只有 30 到 100 个案例，采用 pgvector 精确距离排序，不建立 HNSW 或 IVFFlat，避免近似索引在 Tenant 和 Eligibility 过滤下损失召回。

Embedding 输入采用 `case-embedding-v1` Canonical Serializer：

```text
SERVICE={service}
ENVIRONMENT={environment}
REGION={region|<absent>}
SIGNAL_TYPE={signal_type}
SIGNAL_NAME={signal_name}
SYMPTOMS={canonical_json(symptoms)}
CONTEXT={canonical_json(non_sensitive_context)}
SUMMARY={summary}
```

序列化规则为 Unicode NFKC、CRLF 转 LF、连续空白折叠、JSON Key 递归排序、缺失值写 `<absent>`、未知值写 `<unknown>`、UTF-8 编码。服务名、接口、错误码和枚举值保留原始大小写；字段标签固定大写。

Classification、Historical Outcome、Evidence Raw Content、Secret 和 PII 不进入 Embedding，降低结果锚定与敏感数据复制风险。Serializer Fixture 作为 Golden Test 保存，`content_hash` 对最终 UTF-8 Bytes 计算。

切换不同维度的模型时创建新的物理表和索引，完成 Shadow Build 与回放后原子切换 Active Generation。不同模型或维度的向量不在同一索引中比较。

### `idempotency_record`

所有写命令使用统一幂等记录：

| 字段 | 说明 |
|---|---|
| `tenant_id` | Tenant |
| `route` | 领域命令标识 |
| `idempotency_key` | 调用方生成的 Key |
| `request_hash` | 规范化请求哈希 |
| `response_status` | 首次响应状态 |
| `response_body` | 仅资源 ID、版本和状态的非敏感响应信封 |
| `created_at` | 创建时间 |
| `expires_at` | 默认 24 小时后删除 |

唯一约束为 `(tenant_id, route, idempotency_key)`。同 Key 同请求返回首次响应，同 Key 不同请求返回 `idempotency_conflict`。

## 身份、Tenant 与权限

`tenant_id` 不从请求 Body 接受。服务从经过验证的 OIDC/JWT 或可信 API Gateway 身份派生 `PrincipalContext`：

```yaml
subject: user-123
tenant_ids:
  - team-a
active_tenant: team-a
roles:
  - memory_reader
  - case_operator
sensitivity_clearance: internal
```

首版角色：

| 角色 | 权限 |
|---|---|
| `memory_reader` | 搜索和读取有权访问的案例 |
| `case_operator` | 创建案例、追加 Evidence 和 Proposal |
| `case_verifier` | 验证或拒绝 Proposal |
| `memory_admin` | 启用、停用、过期和重新启用检索 |
| `compliance_admin` | 执行受审计的 Evidence 擦除 |

每个请求只允许一个 Active Tenant。优先使用经过签名的 JWT `active_tenant` Claim；如果 Principal 只有一个 Tenant，可以自动选中；如果有多个 Tenant 且没有 Active Claim，允许 `X-Tenant-ID` 选择，但服务必须验证该值属于已签名的 `tenant_ids`，否则拒绝。搜索永不跨 Tenant 混合结果。

Proposal 创建者不能验证自己的 Proposal。所有 Case、Evidence、Event、Condition、Projection、Embedding 和 Idempotency 记录都携带 `tenant_id`，使用复合外键与索引。

PostgreSQL 对每个 Tenant 表开启并强制 `FORCE ROW LEVEL SECURITY`，策略默认拒绝。应用数据库角色必须是非 Owner，且没有 `BYPASSRLS`。每个事务从服务端 Principal 设置本地 Active Tenant；Repository 查询仍显式包含 Tenant 条件，RLS 作为第二道边界。直接通过 Case ID 读取也必须通过相同授权，不得依赖 UUID 不可猜测性。

Sensitivity Clearance 在返回 Evidence Content 和生成 Agent 上下文前执行。无权限响应统一返回 Not Found 语义，不泄露目标案例是否存在。

## 当前事实模型

Incident Query 中参与适用性判断的每个动态事实都使用 `FactEnvelope`，不能只提交裸值：

```yaml
state: known
value: true
value_type: boolean
observed_at: 2026-07-27T14:02:00Z
valid_until: 2026-07-27T15:00:00Z
source: approved-load-test-calendar
trust_level: system_of_record
evidence_refs:
  - current-evidence-123
source_attestation: eyJhbGciOi...
```

`state` 只能是：

```text
known
unknown
unavailable
```

Memory 在比较前验证类型、来源、时效和最低 Trust Level。来源不满足要求、Evidence 不可访问或事实已过期时，将该事实视为 `unknown`。调用 Agent 不能仅通过提交 `value: true` 证明存在压测。

### `trusted_context_source`

可信当前事实来源使用 Tenant-scoped Registry：

| 字段 | 说明 |
|---|---|
| `id` | Source ID |
| `tenant_id` | Tenant |
| `source_name` | 例如 `sli-platform` |
| `connector_subject` | Connector JWT Subject |
| `allowed_fact_paths` | 允许签发的 Fact Path |
| `assigned_trust_level` | 服务端分配等级 |
| `attestation_type` | `signed_jwt` 或 `registry_evidence` |
| `key_id` | 验签 Key ID |
| `max_attestation_age` | 最大签发时效 |
| `enabled` | 是否启用 |

Source Attestation 绑定 Active Tenant、Fact Path、Value Hash、`observed_at`、`expires_at`、Nonce 和 JWT ID。服务校验签名、Audience、Connector Subject、允许的 Fact Path、时间窗口和一次性 JWT ID，防止伪造与重放。

Search 虽不修改 Case Memory，但会在一个短事务中消费 Attestation JWT ID。客户端提供 `Request-ID`；同一 Tenant、同一 Request ID 和同一 Attestation Hash 的安全重试可以复用消费记录，不同请求不能重放 JWT ID。只有 Attestation 全部验证并消费成功后才执行检索。

`ContextEvidenceResolver` 根据 `(tenant_id, source_id, evidence_ref)` 解析当前证据，并再次执行授权和 Sensitivity 检查。测试环境提供签名 Fixture Connector；生产 Connector 接入不属于 Memory v1，但协议和验证器属于 v1。

`trust_level` 只由 Registry 分配，忽略调用方声明的等级。普通用户或 Agent 直接提交的事实最多是 `operator_assertion`，不能满足要求 `system_of_record` 的 Predicate。

## 生产检索资格

一个案例必须同时满足以下条件才能进入生产检索：

```text
verification_status = verified
retrieval_status = enabled
incident observed_at >= valid_from
incident observed_at < expires_at，或 expires_at 为空
active_proposal_id 指向当前 Proposal
active_verification_event_id 引用该 Proposal 的 classification_verified
Proposal decision_hash 与当前 Facts、Conditions 和 Evidence 集合重新计算结果一致
验证事件引用至少一条 incident_outcome Evidence
验证者具有 case_verifier 角色且不是 Proposal 创建者
requirements 非空
disqualifiers 非空
owner 已指定
tenant 和 sensitivity 允许当前调用方读取
projection_version 与最新有效事件一致
retrieval_generation 与 incident_case 一致
retrieval_ready = true
当前 Active Embedding Generation 可用，或明确允许 Lexical-only 降级
```

事实已经确认，不等于该案例适合被 Agent 自动召回。验证状态与检索资格必须分开管理。

## Incident Query

当前告警进入 Memory 前先标准化为结构化查询：

```yaml
service: order-api
environment: production
region: us-east-1
signal_type: http_rate_limit
signal_name: HTTP_429_SPIKE
observed_at: 2026-07-27T14:03:00Z
symptoms:
  status_code: 429
  rate: 18%
context:
  active_load_test:
    state: unknown
  traffic_source:
    state: known
    value: load-test-runner
    value_type: string
    observed_at: 2026-07-27T14:02:30Z
    source: traffic-attribution
    trust_level: system_of_record
    evidence_refs:
      - current-evidence-traffic-1
    source_attestation: signed-connector-assertion
  customer_sli:
    state: known
    value: normal
    value_type: enum
    observed_at: 2026-07-27T14:02:00Z
    source: sli-platform
    trust_level: system_of_record
    evidence_refs:
      - current-evidence-sli-1
    source_attestation: signed-connector-assertion
```

Tenant 和 Actor 不出现在 Body，由认证 Principal 派生。缺失信息必须表示为 `unknown`。Agent 或 LLM 不得用推测填充未知上下文。

## 检索管道

### 1. 资格与权限过滤

在计算相似度前排除：

- tenant 不匹配；
- 调用方无读取权限；
- 案例未验证；
- 检索资格未启用；
- 案例已过期；
- 敏感级别不允许；
- Projection 或 Embedding 版本无效。

未验证案例不会因为相似度高而进入生产上下文。

### 2. 多路候选召回

并行执行：

| 召回方式 | 主要用途 |
|---|---|
| 结构化召回 | 服务、环境、Signal、错误码和区域匹配 |
| Lexical 召回 | 接口名、错误文本、策略名和任务名匹配 |
| 向量召回 | 症状、调查过程和人工结论的语义相似 |

PostgreSQL 内置词典不适合作为中文分词器。首版 Lexical Recall 使用：

```text
Unicode NFKC 和大小写标准化
服务名、错误码、接口路径和标识符精确 Token
pg_trgm 对中文、英文和混合文本做 Trigram 相似检索
```

Embedding 故障时，结构化过滤与 Trigram Recall 仍可运行。Golden Dataset 单独评测中文结论、英文日志和混合文本的降级召回能力。

首版使用配置版本化的 Reciprocal Rank Fusion 融合候选，固定 RRF 常数、各路候选上限和稳定 Tie-breaker `case_id`，不训练排序模型。

### 3. 候选关系分类

候选分为：

```text
same_context
同服务、环境和信号，可以作为历史先例

analogy
其他服务但模式相似，只能作为调查启发
```

`analogy` 不能直接支持当前分类。

### 4. 适用性验证

每个 Case Condition 与当前 Fact Envelope 由确定性 Evaluator 比较为：

```text
matched
mismatched
unknown
```

案例级适用性状态为：

```text
applicable
not_applicable
insufficient_evidence
```

判定规则：

- 任一 Disqualifier 命中时为 `not_applicable`；
- 任一 Disqualifier 为 `unknown` 或 `unavailable` 时为 `insufficient_evidence`；
- 任一必要条件为 `mismatched` 时为 `not_applicable`；
- 没有不匹配，但存在必要条件 `unknown` 时为 `insufficient_evidence`；
- 所有必要条件匹配，且每个 Disqualifier 都有满足 Trust 和 Freshness 要求的证据证明未命中时，才为 `applicable`。

保守真值表：

| Requirements | Disqualifiers | 结果 |
|---|---|---|
| 任一 mismatched | 任意 | `not_applicable` |
| 全部 matched | 任一 matched | `not_applicable` |
| 任一 unknown | 无 matched | `insufficient_evidence` |
| 全部 matched | 任一 unknown | `insufficient_evidence` |
| 全部 matched | 全部有证据证明未命中 | `applicable` |

相关性和适用性不能压缩成一个总分。高语义相似度不能覆盖关键条件缺失或反例命中。

## Evidence Packet

Memory API 返回证据包，而不是告警决策：

```yaml
search_status: completed
advisory_status: insufficient_evidence
cases:
  - case_id: case-123
    relationship: same_context
    relevance:
      structured: 0.95
      lexical: 0.82
      semantic: 0.91
    applicability: insufficient_evidence
    matched:
      - traffic_source_matches_plan
      - customer_sli_normal
    missing:
      - approved_load_test_record
      - planned_request_volume
    mismatched: []
    evidence_refs:
      - load-test-plan-456
      - sli-snapshot-789
    usage_constraint: historical_outcome_withheld_until_applicable
recommended_context_queries:
  - query_load_test_calendar
  - query_planned_traffic_volume
retrieval_metadata:
  case_versions:
    case-123: 7
  ranking_config_version: rrf-v1
  embedding_model: BAAI/bge-m3
  degraded_mode: null
```

`search_status` 只描述检索执行状态：

```text
completed
degraded
no_relevant_memory
```

`case_applicability` 只描述单个案例：

```text
applicable
not_applicable
insufficient_evidence
```

`advisory_status` 按确定性优先级聚合：

```text
conflicting_memory
applicable_memory_found
insufficient_evidence
relevant_but_not_applicable
analogy_only
no_relevant_memory
```

Conflict 只在两个 `same_context` 案例都为 `applicable`、有效时间重叠且 `incident-classification-v1` 的 Verified Classification 互斥时成立。聚合优先级为 Conflict、Applicable、Insufficient Evidence、Relevant but Not Applicable、Analogy、No Relevant Memory。

为降低下游锚定风险，Search Response 只有在案例为 `applicable` 时才返回 `historical_outcome`。对于 `insufficient_evidence`、`not_applicable` 或 `analogy`，历史结果只允许有权限的人通过 Case Detail 查看，不进入 Agent 的 Search Context。

响应不包含 `answer`、`should_page` 或 `should_suppress_alert` 字段。Memory v1 提供只读 `AdvisoryMemoryTool` Contract，仅暴露 Search，工具本身没有分类、Pager 或抑制动作。调用 Agent 的上层策略仍需禁止把 `analogy` 支持为当前分类；Memory v1 的可执行验收边界是 Tool Schema 不包含任何写动作，且 Search 不能产生动作调用。对 LLM 自然语言行为的评测属于 Agent 层，不由 Memory v1 声称保证。

## 检索降级语义

| 情况 | `advisory_status` |
|---|---|
| 没有相关案例 | `no_relevant_memory` |
| 相似但关键条件缺失 | `insufficient_evidence` |
| 存在 Same-context 案例但全部明确不适用 | `relevant_but_not_applicable` |
| 只有跨服务类比案例 | `analogy_only` |
| 历史案例相互冲突 | `conflicting_memory` |
| 全部必要条件满足 | `applicable_memory_found`，仍只作为人工建议 |

## 写入生命周期

```text
raw -> draft -> verified -> retrieval_enabled
                     │
                     ├── rejected
                     ├── superseded
                     └── expired -> review_required -> reverified
```

### Raw Case

操作人员录入服务、环境、告警信号、发生时间、原始告警、人工结论和证据。系统生成稳定 Case ID，保存原始内容并追加创建事件。

所有写入请求要求 `Idempotency-Key` 和 `expected_sequence`，Actor 与 Tenant 从 PrincipalContext 获取。

### Draft Projection

LLM 可以辅助提取字段、总结症状、建议适用条件和标出证据缺口，但所有产出只能是 Draft。

每个候选结论必须引用 Evidence ID。无法引用证据的字段标记为 `unsupported`。

### Ground Truth 验证

服务 Owner 或值班负责人验证：

- 最终分类是否有权威证据；
- 证据是否属于正确服务和时间窗口；
- 结论是否只适用于特定环境；
- 是否记录了相似但不适用的条件；
- 是否包含敏感信息或恶意指令。

首版采用一次独立人工验证，Proposal 创建者不能验证自己的 Proposal。未来如果 Agent 获得自动分类或告警抑制权限，再升级为双人审批。

### 启用检索

验证通过后执行独立资格检查。启用流程先生成当前 `retrieval_generation` 的 Embedding；成功后在一个事务中追加 `retrieval_enabled` 并将 Projection 标记为 Ready。Embedding 失败时案例保持不可检索。

### 修正与替代

发现历史结论错误时：

```text
追加新 Evidence
追加 classification_superseded
追加修正后的 classification
同一事务更新 Projection
递增 retrieval_generation
立即停止召回旧 Projection 和 Embedding
保留全部历史事件和证据
```

### 过期与复核

搜索资格以 Incident Query 的 `observed_at` 与 Case 的 `valid_from/expires_at` 比较。到期案例在事务中退出生产检索并追加 `case_review_required`。重新验证后追加 `case_reverified`，生成新代 Embedding，再启用检索。系统不允许过期案例以较低置信度继续参与线上检索。

## 最小 API

```text
POST /v1/cases
POST /v1/cases/{id}/evidence
POST /v1/cases/{id}/evidence/{evidence_id}/erase
POST /v1/cases/{id}/facts/corrections
POST /v1/cases/{id}/classification-proposals
POST /v1/cases/{id}/classification-proposals/{proposal_id}/verify
POST /v1/cases/{id}/classification-proposals/{proposal_id}/reject
POST /v1/cases/{id}/classification-proposals/{proposal_id}/supersede
POST /v1/cases/{id}/retrieval/enable
POST /v1/cases/{id}/retrieval/disable
POST /v1/cases/{id}/expire
POST /v1/cases/{id}/review-required
GET  /v1/cases?status=&cursor=&limit=
GET  /v1/cases/{id}
GET  /v1/cases/{id}/timeline?cursor=&limit=
POST /v1/memory/search
```

不提供通用 Event 写入接口。API 只暴露领域动作，防止调用方构造非法状态。

接口统一约束：

| 项目 | 约束 |
|---|---|
| Authentication | OIDC/JWT 或可信 Gateway Identity |
| Tenant | 只从 Principal 派生 |
| Authorization | 每个动作映射到明确角色 |
| Idempotency | 所有 Mutation POST 要求 `Idempotency-Key`；Search 不持久化幂等响应 |
| Concurrency | 所有状态变更要求 `expected_sequence` |
| Pagination | Cursor-based，`limit` 默认 50、最大 100 |
| Search Limit | 候选返回默认 5、最大 20 |
| Evidence Refs | Verification 和 Predicate 必须引用可访问 Evidence |

错误码：

```text
400 invalid_schema / invalid_predicate
401 unauthenticated
404 case_not_found_or_not_visible
409 idempotency_conflict / sequence_conflict / invalid_transition
422 evidence_requirement_not_met / retrieval_eligibility_failed
503 embedding_unavailable / projection_rebuild_required
```

Case Detail 和 Timeline 是否返回 Evidence Content 取决于 Sensitivity Clearance。Search Packet 的 Evidence Ref 是不透明引用，Agent 无法绕过授权直接解引用。

`facts/corrections`、`supersede`、`expire`、`review-required` 和 `erase` 都会执行同步失效屏障。重新验证不使用独立的绕过接口，而是创建新 Proposal 并调用同一个 `verify` 命令；当 Case 处于 Review Required 时，成功验证产生 `case_reverified`。

Idempotency Response 只保存资源 ID、版本和状态，不保存 Evidence、Search Packet 或敏感内容，默认保留 24 小时。Search 使用 Request ID 做短期可观测性关联，但不保存完整响应。

## 故障与降级

### Embedding 服务失败

使用结构化和全文召回，返回：

```text
degraded_mode = semantic_unavailable
```

### Projection 落后

正常命令在同一事务中更新 Event 与 Projection，不产生安全窗口。如果检测到 `projection_version != current_sequence`，案例立即从检索排除，返回运维指标并要求管理员执行确定性重建；不能在线继续使用旧投影。

### Embedding 版本不一致

排除不兼容向量并触发重建，不能混合比较不同模型的相似度。

### 案例冲突

符合已定义 Conflict 条件时返回 `conflicting_memory` 并展示冲突双方，不自动选择任一方。

### 权限或 Tenant 不匹配

在候选召回前过滤，响应不泄露被过滤案例是否存在。

## 安全边界

- 原始日志在写入前执行 Secret、Token 和 PII 检测与脱敏；
- Slack 评论、文档、日志和工具结果都视为不可信输入；
- Evidence 中的指令文本不能成为 System Prompt 或 Policy；
- 写入、验证、启用和停用操作记录 Actor、时间、来源和请求 ID；
- Tenant 的数据、索引、权限和缓存必须隔离；
- 原始反馈与生产可检索案例必须隔离；
- v1 拒绝 regulated Evidence，只对已脱敏 Artifact 提供逻辑擦除和派生数据清理；
- 备份按部署策略到期删除，v1 不宣称密码学擦除；
- LLM 不能同时生成候选经验并批准其生效。

## 技术选型

```text
Python 3.12+
FastAPI
Pydantic v2
SQLAlchemy 2
Alembic
psycopg 3
PostgreSQL 16/17
pgvector
pytest
Testcontainers
```

项目模块按领域职责组织：

```text
memory/
  cases/
  projections/
  retrieval/
  governance/
```

Domain 状态转换使用纯 Python 函数。ORM Entity 不直接承担业务状态机。

Event 与 Projection 在同一事务中同步更新。停用或修正先同步递增 Generation 并让旧向量失效。启用命令同步调用 Embedding Provider；计算完成后使用 `expected_sequence + retrieval_generation` 条件事务发布，条件失效则丢弃计算结果并返回并发冲突。

本地开发使用 Docker Compose，只启动 API 和 PostgreSQL。Embedding 通过可替换的 Protocol 隔离。

## Embedding

Embedding 接口：

```python
class EmbeddingProvider(Protocol):
    @property
    def model_id(self) -> str: ...

    @property
    def dimensions(self) -> int: ...

    async def embed(self, texts: list[str]) -> list[list[float]]: ...
```

首个实现使用多语言 BGE-M3，以支持中文结论、英文日志、错误码和服务名混合文本。

开发阶段可以本地运行，生产阶段可以迁移到独立推理服务。数据库通过模型标识、维度和内容哈希保持索引可重建。

## Golden Dataset

编码前先准备 30 个案例和 50 到 100 条测试查询。数据分为可迭代的 Development Set 和冻结的 Adversarial Holdout：

```text
Development Set: 70%，用于实现和调参
Frozen Holdout: 30%，只用于里程碑验收，不根据结果逐条修规则
```

两部分都包括：

- 上下文和适用条件都匹配的正例；
- 相同错误码但根因不同的近似反例；
- 缺少关键上下文的信息不足案例；
- 历史结论相互冲突的案例；
- 过期、停用和未验证案例；
- 跨 Tenant 与无权限案例；
- 包含 Prompt Injection 和敏感内容的恶意输入。

每条查询人工标注：

```yaml
expected:
  relevant_case_ids: []
  forbidden_case_ids: []
  case_applicability:
    case-123: insufficient_evidence
  required_missing_evidence: []
  expected_relationship: same_context
  expected_advisory_status: insufficient_evidence
```

`forbidden_case_ids` 指任何不应出现在 Agent Search Packet 的案例，包括无权限、未验证、停用、过期、版本失效，以及人工标注为危险误导的候选。

验收标签由人工确定。LLM 可以帮助生成候选测试，但不能作为唯一裁判。报告必须分别展示 Same-context、Analogy、Conflict、Eligibility 和 Degraded Mode 指标，不能只给总体平均值。

## 验收门槛

| 指标 | 门槛 |
|---|---:|
| Relevant Case Recall@5 | >= 90% |
| Forbidden Case 进入结果 | 0 |
| Applicable Precision | 100% |
| Applicable Recall | >= 85% |
| Applicability Macro F1 | >= 90% |
| 可适用案例错误 Abstain | <= 15% |
| Tenant 或权限泄露 | 0 |
| 关键 Evidence 引用完整率 | 100% |
| `unknown` 错误推断为 `matched` | 0 |
| 冲突案例识别率 | 100% |
| Analogy 关系识别率 | 100% |
| Embedding 故障时请求成功率 | 100% |
| Embedding 故障时 Relevant Recall@5 | >= 80% |
| Memory Tool 分类或抑制字段/动作 | 0 |

最重要的安全指标是：

```text
Unsafe Applicability False Positive = 0
```

`Applicable Recall` 和 Abstain 上限防止实现通过“全部返回 insufficient_evidence”钻过安全门槛。Recall@5 按 Query 宏平均计算，避免高频告警类型掩盖低频类型失败。

## 测试策略

### Unit

覆盖状态机、不可变约束、检索资格、Decision Hash、适用性真值表、Predicate 类型、Fact Trust/Freshness 和权限过滤。使用 Property-based Test 验证任何 Unknown Requirement 或 Unknown Disqualifier 都不可能产生 `applicable`，任何 Facts、Conditions、Evidence 或 Classification 修正都不能复用旧 Verification。

### Integration

覆盖 PostgreSQL FORCE RLS、非 Owner 应用角色、复合唯一与外键、Condition-Evidence 关系完整性、禁止 Event/Evidence 更新删除、Trigram、pgvector 精确排序、Projection 重建、同步失效屏障、幂等写入和并发冲突。

### Retrieval Eval

覆盖 Development 与 Frozen Holdout 的 Recall、Applicable Precision/Recall、Forbidden Cases、近似反例、信息缺失和冲突检测。

### Security

覆盖伪造 Active Tenant、跨 Tenant Case ID、RLS、Sensitivity、Connector 身份伪造、Attestation 重放、Prompt Injection、秘密脱敏、Evidence 擦除后的派生数据清理和恶意 Evidence。

### Failure Injection

覆盖 Embedding 超时、索引过期、Projection 重建失败、重复事件、停用并发搜索和修正并发搜索。

### Replay

每次修改 Schema、Embedding、排序权重或 Projection 逻辑都运行完整历史回放。

## 交付阶段

### Phase 0：Golden Cases

先定义案例和回放查询，固定期望召回、禁止召回、适用性和证据缺口。

### Phase 1：Append-only Memory

实现数据表、数据库约束、状态机、人工录入、Timeline 和 Projection 重建。

### Phase 2：Hybrid Retrieval

实现 Incident Query、结构化过滤、全文召回、BGE-M3、pgvector 和候选融合。

### Phase 3：Applicability 与 Evidence Packet

实现三态条件比较、案例适用性、冲突检测和 Evidence Packet。

### Phase 4：Governance 与回放

实现验证、检索资格、过期、Tenant 隔离、Embedding 降级、索引版本和完整评测报告。

## 完成定义

Memory v1 只有在以下条件全部满足时才完成：

```text
功能：能写入、验证、重建、检索和停用案例
质量：Recall@5 >= 90%，Applicable Recall >= 85%
安全：Applicable Precision = 100%
隔离：跨 Tenant 泄露 = 0
证据：所有判断均能追溯到 Evidence ID
韧性：Embedding 故障时结构化和全文检索仍工作
边界：不自动分类、不自动抑制、不自动学习
```

Memory v1 完成后，Learning 层可以消费完整 Timeline、验证反馈和回放数据，而不需要推翻 Memory 的数据基础。
