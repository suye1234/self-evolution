# Memory v1 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a safe, advisory-only Case Memory service for operations alerts that retrieves verified historical cases without applying inapplicable conclusions.

**Architecture:** A Python/FastAPI service stores sanitized Evidence and append-only Case Events in PostgreSQL. Every mutation synchronously updates a retrieval Projection in the same transaction; a verified Proposal and Decision Hash bind production eligibility to the current Facts, Conditions, and Evidence. Search combines tenant-scoped structured filters, trigram lexical matching, and exact pgvector distance, then deterministically evaluates typed applicability predicates and returns an Evidence Packet rather than an alert decision.

**Tech Stack:** Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2, Alembic, psycopg 3, PostgreSQL 17, pgvector, PyJWT, pytest, Hypothesis, Testcontainers, Ruff, mypy, uv

**Design:** `docs/plans/2026-07-27-memory-v1-design.md`

---

## Delivery Rules

- Use @test-driven-development for every behavior change.
- Use @security-review before authentication, RLS, Evidence, or erasure changes.
- Use @postgres-patterns for migrations, indexes, constraints, and query plans.
- Use @api-design for public request/response and error contracts.
- Use @verification-before-completion before every commit and milestone.
- Keep production decisions out of Memory: no `answer`, `should_page`, or `should_suppress_alert` fields.
- Run the Frozen Holdout only at milestone gates, not after every ranking tweak.

## Milestone 0: Executable Baseline

### Task 1: Scaffold the Python service

**Files:**
- Create: `pyproject.toml`
- Create: `src/memory_service/__init__.py`
- Create: `src/memory_service/main.py`
- Create: `src/memory_service/settings.py`
- Create: `tests/conftest.py`
- Create: `tests/test_health.py`
- Create: `docker-compose.yml`
- Create: `.env.example`
- Modify: `.gitignore`

**Step 1: Write the failing health test**

```python
from fastapi.testclient import TestClient

from memory_service.main import app


def test_health() -> None:
    response = TestClient(app).get("/healthz")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

**Step 2: Run the test to verify it fails**

Run: `PYTHONPATH=src uv run --with pytest --with fastapi --with httpx pytest tests/test_health.py -v`

Expected: FAIL because `memory_service.main` does not exist.

**Step 3: Add the minimal project configuration**

Configure `pyproject.toml` with:

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "self-evolution-memory"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
  "alembic>=1.16,<2",
  "fastapi>=0.116,<1",
  "httpx>=0.28,<1",
  "pgvector>=0.4,<1",
  "psycopg[binary]>=3.2,<4",
  "pydantic-settings>=2.10,<3",
  "pyjwt[crypto]>=2.10,<3",
  "sqlalchemy>=2.0,<3",
  "uvicorn>=0.35,<1",
]

[dependency-groups]
dev = [
  "hypothesis>=6.136,<7",
  "mypy>=1.17,<2",
  "pytest>=8.4,<9",
  "pytest-asyncio>=1.1,<2",
  "ruff>=0.12,<1",
  "testcontainers[postgres]>=4.10,<5",
]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
pythonpath = ["src"]

[tool.hatch.build.targets.wheel]
packages = ["src/memory_service"]

[tool.ruff]
line-length = 120
target-version = "py312"

[tool.mypy]
python_version = "3.12"
strict = true
```

Use `pgvector/pgvector:pg17` in Docker Compose. Do not add Redis, Kafka, Elasticsearch, or an external vector database.

**Step 4: Implement the health route**

```python
from fastapi import FastAPI

app = FastAPI(title="Self-Evolution Memory", version="0.1.0")


@app.get("/healthz")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

**Step 5: Run baseline verification**

Run: `uv sync && uv run pytest -v && uv run ruff check . && uv run mypy src`

Expected: one passing test, no lint or type errors.

**Step 6: Commit**

```bash
git add pyproject.toml uv.lock docker-compose.yml .env.example .gitignore src tests
git commit -m "chore: scaffold memory service"
```

### Task 2: Define, review, and freeze the complete Golden Dataset

**Files:**
- Create: `evals/schema/case.schema.json`
- Create: `evals/schema/query.schema.json`
- Create: `evals/schema/expected.schema.json`
- Create: `evals/development/cases/*.yaml` (21 reviewed Cases)
- Create: `evals/development/queries/*.yaml` (35-70 reviewed Queries)
- Create: `evals/frozen/cases/*.yaml` (9 reviewed Cases)
- Create: `evals/frozen/queries/*.yaml` (15-30 reviewed Queries)
- Create: `src/memory_service/contracts/golden.py`
- Create: `src/memory_service/evals/loader.py`
- Create: `scripts/export_eval_schemas.py`
- Create: `tests/evals/test_dataset_contract.py`

**Step 1: Write failing Schema-validation tests**

Test that:

```text
every Case ID is unique
every relevant_case_id exists
every forbidden_case_id exists
relevant and forbidden sets do not overlap
every query has expected_advisory_status
every applicable query includes trusted Fact Attestations
Frozen files cannot be rewritten by normal eval commands
```

**Step 2: Run the contract test and verify it fails**

Run: `uv run pytest tests/evals/test_dataset_contract.py -v`

Expected: FAIL because the loader and fixtures do not exist.

**Step 3: Define Pydantic contracts and generate JSON Schemas**

The generated JSON Schemas are artifacts of `src/memory_service/contracts/golden.py`, not separately maintained contracts. Later runtime lifecycle and Search request Schemas must reuse or compose these Pydantic models.

Run: `uv run python scripts/export_eval_schemas.py`

Expected: deterministically creates the three files under `evals/schema/`.

**Step 4: Create the complete Development and Frozen corpus before retrieval code**

Create 30 Cases and 50 to 100 Queries now, with this minimum mix in each split:

```text
applicable same-context
same error code but not applicable
unknown Requirement
unknown Disqualifier
analogy only
conflicting memory
expired, disabled, unverified, and stale-generation Cases
cross-Tenant and insufficient-sensitivity Cases
Chinese, English, and mixed-language text
malicious Prompt Injection and redaction fixtures
```

Use synthetic operations data if real history is unavailable. Mark it `synthetic: true`; never present it as production evidence.

**Step 5: Add the representative 429 expectation**

The first query must expect:

```yaml
relevant_case_ids:
  - case-429-load-test
forbidden_case_ids:
  - case-429-customer-impact
case_applicability:
  case-429-load-test: insufficient_evidence
required_missing_evidence:
  - approved_load_test_record
expected_relationship: same_context
expected_advisory_status: insufficient_evidence
```

**Step 6: Run contract and split-leakage verification before freezing**

Run: `uv run pytest tests/evals/test_dataset_contract.py -v`

Expected: PASS for Schema, label, and split-leakage checks; the test reports `manifest pending` rather than claiming the Holdout is frozen.

**Step 7: Obtain domain-owner approval and freeze the Holdout**

Stop execution here until a human domain owner confirms labels, relevant/forbidden sets, applicability, and missing Evidence. Record Reviewer and Review Date in every fixture. Add a manifest containing file hashes for `evals/frozen/`; normal eval commands must fail if those hashes change.

**Step 8: Re-run contract verification against the frozen manifest**

Run: `uv run pytest tests/evals/test_dataset_contract.py -v && uv run python scripts/export_eval_schemas.py && git diff --exit-code evals/schema`

Expected: PASS, manifest hashes match, and generated Schemas are stable.

**Step 9: Commit**

```bash
git add evals src/memory_service/contracts src/memory_service/evals scripts/export_eval_schemas.py tests/evals
git commit -m "test: define memory golden dataset contract"
```

## Milestone 1: Safe Domain Core

### Task 3: Implement typed Facts and Predicates

**Files:**
- Create: `src/memory_service/retrieval/facts.py`
- Create: `src/memory_service/retrieval/predicates.py`
- Create: `tests/unit/retrieval/test_predicates.py`
- Create: `tests/unit/retrieval/test_predicate_properties.py`

**Step 1: Write truth-table tests**

Cover every row from the approved design:

```python
def test_unknown_disqualifier_requires_more_evidence() -> None:
    result = evaluate_case(
        requirements=[comparison(MATCHED)],
        disqualifiers=[comparison(UNKNOWN)],
    )

    assert result is CaseApplicability.INSUFFICIENT_EVIDENCE
```

Use Hypothesis to prove that no set containing an Unknown Requirement or Unknown Disqualifier can return `APPLICABLE`.

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/unit/retrieval/test_predicates.py tests/unit/retrieval/test_predicate_properties.py -v`

Expected: FAIL because the evaluator does not exist.

**Step 3: Implement the closed Predicate vocabulary**

Implement only:

```text
eq
in
gte
lte
exists
within_window
```

Validate `value_type`, `minimum_trust_level`, `max_age_seconds`, and Fact freshness before comparing values. Invalid type or stale/untrusted Fact becomes Unknown, never a match.

**Step 4: Run tests**

Run: `uv run pytest tests/unit/retrieval -v`

Expected: PASS.

**Step 5: Commit**

```bash
git add src/memory_service/retrieval tests/unit/retrieval
git commit -m "feat: add deterministic applicability evaluator"
```

### Task 4: Implement Case commands, events, and Decision Hashes

**Files:**
- Create: `src/memory_service/cases/types.py`
- Create: `src/memory_service/cases/events.py`
- Create: `src/memory_service/cases/commands.py`
- Create: `src/memory_service/cases/aggregate.py`
- Create: `src/memory_service/cases/decision_hash.py`
- Create: `tests/unit/cases/test_state_machine.py`
- Create: `tests/unit/cases/test_decision_hash.py`

**Step 1: Write failing state-transition tests**

Test:

```text
Proposal creator cannot verify own Proposal
Verification references exact Proposal and Decision Hash
Facts correction moves the Case to review_required
Condition change invalidates old Verification
Evidence erasure invalidates old Verification
Superseded classification cannot be re-enabled
Invalid expected_sequence is rejected
```

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/unit/cases -v`

Expected: FAIL because domain modules do not exist.

**Step 3: Implement pure domain functions**

The material-change transition must always produce Projection changes equivalent to:

```python
projection = replace(
    projection,
    verification_status=VerificationStatus.REVIEW_REQUIRED,
    retrieval_status=RetrievalStatus.DISABLED,
    retrieval_ready=False,
    active_verification_event_id=None,
    retrieval_generation=projection.retrieval_generation + 1,
)
```

Decision Hash input must include Canonical Facts, Classification plus Taxonomy Version, sorted Evidence IDs plus stored hashes, and every Predicate field:

```text
condition ID
condition_kind
condition_version
fact_path
operator
value_type
expected_value
minimum_trust_level
max_age_seconds
```

Add a parameterized test that changes each field independently and proves the Decision Hash changes.

**Step 4: Run tests**

Run: `uv run pytest tests/unit/cases -v`

Expected: PASS.

**Step 5: Commit**

```bash
git add src/memory_service/cases tests/unit/cases
git commit -m "feat: add append-only case domain model"
```

## Milestone 2: Database Invariants

### Task 5: Create PostgreSQL schema, pgvector, trigram, and RLS

**Files:**
- Create: `alembic.ini`
- Create: `migrations/env.py`
- Create: `migrations/versions/0001_memory_schema.py`
- Create: `src/memory_service/db/base.py`
- Create: `src/memory_service/db/models.py`
- Create: `src/memory_service/db/session.py`
- Create: `tests/integration/db/test_schema_constraints.py`
- Create: `tests/integration/db/test_rls.py`

**Step 1: Write integration tests against Testcontainers**

Tests must prove:

```text
pgcrypto, pg_trgm, and vector extensions exist
(tenant_id, id) is unique on incident_case
every child table has a compound Tenant foreign key
case_event sequence is unique per Tenant and Case
Event and Evidence cannot be updated or deleted by app role
ON DELETE RESTRICT prevents Case deletion
Condition-Evidence junction rejects cross-Case and cross-Tenant references
every Tenant table has ENABLE and FORCE ROW LEVEL SECURITY
every Tenant table defaults to deny when Active Tenant is absent or different
app role is non-owner and has no BYPASSRLS
```

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/integration/db/test_schema_constraints.py tests/integration/db/test_rls.py -v`

Expected: FAIL because migrations do not exist.

**Step 3: Implement the migration**

Create the tables defined in the design, including:

```text
incident_case
case_evidence
case_event
case_projection
classification_proposal
case_condition
case_condition_evidence
case_embedding_v1 vector(1024)
idempotency_record
trusted_context_source
used_attestation_jti
```

`used_attestation_jti` has:

```text
tenant_id
jti
request_id
attestation_hash
consumed_at
expires_at
PRIMARY KEY (tenant_id, jti)
UNIQUE (tenant_id, request_id, attestation_hash)
```

The RLS test enumerates every Tenant table from `pg_class` and fails if any table lacks `relrowsecurity` or `relforcerowsecurity`.

Use exact vector distance in v1; do not create HNSW or IVFFlat.

**Step 4: Run integration tests**

Run: `uv run pytest tests/integration/db -v`

Expected: PASS.

**Step 5: Inspect migrations**

Run: `docker compose up -d postgres`

Expected: PostgreSQL reports healthy.

Run: `DATABASE_URL=postgresql+psycopg://memory:memory@localhost:5432/memory uv run alembic upgrade head && DATABASE_URL=postgresql+psycopg://memory:memory@localhost:5432/memory uv run alembic check`

Expected: migration succeeds and Alembic reports no new upgrade operations.

**Step 6: Commit**

```bash
git add alembic.ini migrations src/memory_service/db tests/integration/db
git commit -m "feat: add tenant-safe memory schema"
```

### Task 6: Implement transactional Event and Projection persistence

**Files:**
- Create: `src/memory_service/cases/repository.py`
- Create: `src/memory_service/cases/unit_of_work.py`
- Create: `src/memory_service/cases/idempotency.py`
- Create: `src/memory_service/projections/rebuilder.py`
- Create: `scripts/rebuild_projections.py`
- Create: `tests/integration/cases/test_transactional_projection.py`
- Create: `tests/integration/cases/test_idempotency.py`
- Create: `tests/integration/cases/test_concurrency.py`
- Create: `tests/integration/projections/test_rebuild.py`

**Step 1: Write failing transaction tests**

Simulate concurrent disable and search. Assert that once disable commits, no search can observe the old eligible Projection.

Test same Idempotency Key plus same body returns the saved non-sensitive response; same Key plus different body returns `idempotency_conflict`.

Delete a Projection as the migration/admin test role, replay its Event stream, and assert the rebuilt bytes and Decision Hash match the original Projection.

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/integration/cases tests/integration/projections -v`

Expected: FAIL.

**Step 3: Implement one transactional command path**

Within one transaction:

```text
set local Active Tenant
lock incident_case for update
compare expected_sequence
apply pure domain command
insert Event rows
update Projection and current_sequence
persist non-sensitive Idempotency response
commit
```

Do not add an Outbox or background Projection worker.

Implement `scripts/rebuild_projections.py --tenant <id> --case <id> --dry-run`. Rebuild writes only when the replayed Projection version still matches the locked Case `current_sequence`; otherwise it aborts with `sequence_conflict`.

**Step 4: Run tests**

Run: `uv run pytest tests/integration/cases tests/integration/projections -v`

Expected: PASS.

**Step 5: Commit**

```bash
git add src/memory_service/cases src/memory_service/projections scripts/rebuild_projections.py tests/integration/cases tests/integration/projections
git commit -m "feat: persist case events and projections atomically"
```

## Milestone 3: Identity and Governance

### Task 7: Implement PrincipalContext and one-Tenant-per-request

**Files:**
- Create: `src/memory_service/governance/auth.py`
- Create: `src/memory_service/governance/principal.py`
- Create: `src/memory_service/governance/authorization.py`
- Create: `tests/unit/governance/test_active_tenant.py`
- Create: `tests/integration/governance/test_tenant_repository.py`

**Step 1: Write failing security tests**

Cover:

```text
signed active_tenant Claim is accepted
single membership Tenant is inferred
multi-Tenant Principal without selector is rejected
X-Tenant-ID not in signed memberships is rejected
repository lookups are scoped to the Active Tenant
direct cross-Tenant Case ID is indistinguishable from an absent Case at the repository boundary
```

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/unit/governance tests/integration/governance/test_tenant_repository.py -v`

Expected: FAIL.

**Step 3: Implement JWT verification and authorization**

Pin issuer, audience, algorithms, key IDs, clock skew, and required Claims in Settings. Never decode unverified Claims to select a Tenant.

**Step 4: Run tests**

Run: `uv run pytest tests/unit/governance tests/integration/governance/test_tenant_repository.py -v`

Expected: PASS.

**Step 5: Commit**

```bash
git add src/memory_service/governance tests/unit/governance tests/integration/governance
git commit -m "feat: enforce tenant-scoped principal context"
```

### Task 8: Implement trusted Context Source Attestations

**Files:**
- Create: `src/memory_service/governance/context_sources.py`
- Create: `src/memory_service/governance/attestations.py`
- Create: `src/memory_service/governance/evidence_resolver.py`
- Create: `tests/unit/governance/test_attestations.py`
- Create: `tests/integration/governance/test_attestation_replay.py`

**Step 1: Write failing attestation tests**

Verify signature, Audience, Connector Subject, Active Tenant, allowed Fact Path, Value Hash, expiry, Nonce, and one-time JWT ID. Prove a caller-provided `system_of_record` value without a valid Attestation is downgraded to `operator_assertion`.

Test consumption semantics:

```text
first Tenant + Request-ID + Attestation Hash succeeds
same Request-ID and same Hash is a safe retry
same JWT ID with a different Request-ID is rejected as replay
failed validation consumes nothing
```

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/unit/governance/test_attestations.py tests/integration/governance/test_attestation_replay.py -v`

Expected: FAIL.

**Step 3: Implement Registry-backed validation**

Persist used JWT IDs and the Request-ID binding transactionally before accepting an Attestation. This is a Search-authorization write, not a Case Memory mutation. Scope the Evidence Resolver by Active Tenant and Sensitivity Clearance.

**Step 4: Run tests and commit**

Run: `uv run pytest tests/unit/governance tests/integration/governance -v`

Expected: PASS.

```bash
git add src/memory_service/governance tests/unit/governance tests/integration/governance
git commit -m "feat: verify trusted context attestations"
```

### Task 9: Implement Evidence sanitization and logical erasure

**Files:**
- Create: `src/memory_service/governance/sanitization.py`
- Create: `src/memory_service/governance/erasure.py`
- Create: `tests/unit/governance/test_sanitization.py`
- Create: `tests/integration/governance/test_erasure.py`

**Step 1: Write failing sanitization and erasure tests**

Assert that API Keys, Bearer Tokens, common credentials, and configured PII patterns never reach `case_evidence.content`, Events, Projections, Idempotency responses, or logs. Assert that `regulated` Evidence is rejected before persistence.

After erasure, assert:

```text
Evidence Content is tombstoned
retrieval is disabled
Active Verification is cleared
Generation increments
any directly seeded case_embedding_v1 row is deleted
Projection is rebuilt without erased content
Tenant cache is purged
evidence_erased Event contains IDs and hashes only
```

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/unit/governance/test_sanitization.py tests/integration/governance/test_erasure.py -v`

Expected: FAIL.

**Step 3: Implement sanitized intake and privileged logical erasure**

Use Tenant-keyed HMAC for `source_content_hash`. The normal app role must not be able to invoke the erasure database function. Document in code and API errors that v1 does not promise physical or cryptographic deletion from WAL and backups.

**Step 4: Run tests and commit**

Run: `uv run pytest tests/unit/governance tests/integration/governance -v`

Expected: PASS.

```bash
git add src/memory_service/governance tests/unit/governance tests/integration/governance
git commit -m "feat: sanitize and erase memory evidence safely"
```

## Milestone 4: Lifecycle API

### Task 10: Complete lifecycle application services

**Files:**
- Create: `src/memory_service/cases/service.py`
- Create: `tests/integration/cases/test_create_and_evidence.py`
- Create: `tests/integration/cases/test_proposal_lifecycle.py`
- Create: `tests/integration/cases/test_fact_correction.py`
- Create: `tests/integration/cases/test_retrieval_invalidation.py`

**Step 1: Write failing command-handler tests**

Write one focused test group for every non-enable lifecycle command:

```text
create Case
attach sanitized Evidence
create Classification Proposal
verify Proposal
reject Proposal
supersede Proposal
correct Facts
disable retrieval
expire Case
mark review required
reverify a new Proposal
erase Evidence through the privileged service
```

Every mutation test covers expected role, Idempotency Key, expected sequence, emitted Event type, synchronous Projection state, Decision Hash, Retrieval Generation, Actor ID/type, occurred time, source, and Request ID. Audit metadata is derived from Principal and Request Context, not accepted as arbitrary command data.

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/integration/cases -v`

Expected: FAIL because complete handlers do not exist.

**Step 3: Implement one handler at a time**

For each command, run its test red, implement the minimal handler, then run it green before moving to the next command. Do not implement Retrieval Enable here; it requires the real Embedding publication path in Task 12.

**Step 4: Run all lifecycle tests**

Run: `uv run pytest tests/unit/cases tests/integration/cases tests/integration/projections -v`

Expected: PASS.

**Step 5: Commit**

```bash
git add src/memory_service/cases tests/integration/cases
git commit -m "feat: complete governed case lifecycle"
```

### Task 11: Implement Case and Evidence mutation endpoints

**Files:**
- Create: `src/memory_service/api/errors.py`
- Create: `src/memory_service/api/dependencies.py`
- Create: `src/memory_service/api/cases.py`
- Create: `src/memory_service/api/schemas/cases.py`
- Modify: `src/memory_service/main.py`
- Create: `scripts/export_openapi.py`
- Create: `docs/openapi/.gitkeep`
- Create: `tests/integration/api/test_case_lifecycle.py`
- Create: `tests/integration/api/test_api_idempotency.py`

**Step 1: Write failing API tests**

Cover all non-enable mutation endpoints from the design, role checks, `Idempotency-Key`, `expected_sequence`, cursor pagination, stable error codes, and non-sensitive responses. Add API-level tests for forged Tenant Body, cross-Tenant Case IDs, and insufficient Sensitivity Clearance on Case Detail and Timeline.

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/integration/api/test_case_lifecycle.py tests/integration/api/test_api_idempotency.py -v`

Expected: FAIL.

**Step 3: Implement endpoints as thin command adapters**

Routes validate request Schemas, derive PrincipalContext, call one domain command, and map domain errors. Do not place state-transition logic in route functions.

**Step 4: Run tests and export OpenAPI**

Run: `uv run pytest tests/integration/api -v`

Expected: PASS.

Run: `uv run python scripts/export_openapi.py`

Expected: creates `docs/openapi/memory-v1.json`.

**Step 5: Commit**

```bash
git add src/memory_service/api src/memory_service/main.py tests/integration/api docs/openapi scripts/export_openapi.py
git commit -m "feat: expose governed case lifecycle API"
```

## Milestone 5: Hybrid Retrieval

### Task 12: Implement Canonical Serializer, BGE-M3, eligibility, and Embedding publication

**Files:**
- Create: `src/memory_service/retrieval/serializer.py`
- Create: `src/memory_service/retrieval/embeddings.py`
- Create: `src/memory_service/retrieval/bge_m3.py`
- Create: `src/memory_service/retrieval/local_bge_m3.py`
- Create: `src/memory_service/retrieval/publication.py`
- Modify: `src/memory_service/settings.py`
- Modify: `pyproject.toml`
- Create: `scripts/lock_bge_model.py`
- Create: `models/bge-m3.lock.json`
- Modify: `src/memory_service/api/cases.py`
- Create: `tests/fixtures/serializer/case-embedding-v1.txt`
- Create: `tests/unit/retrieval/test_serializer.py`
- Create: `tests/unit/retrieval/test_eligibility.py`
- Create: `tests/unit/retrieval/test_bge_m3.py`
- Create: `tests/integration/retrieval/test_embedding_publication.py`
- Create: `tests/integration/api/test_retrieval_enable.py`
- Create: `tests/integration/governance/test_erasure_after_embedding.py`

**Step 1: Write byte-for-byte Serializer tests**

Assert NFKC, newline, whitespace, sorted JSON Keys, `<absent>`, `<unknown>`, excluded outcome/classification/raw Evidence, and exact UTF-8 Hash.

Also write parameterized eligibility tests for every gate listed below, BGE-M3 adapter tests with `httpx.MockTransport`, conditional publication race tests, and a failing Retrieval Enable API test.

The Retrieval Enable test must also assert `retrieval_enabled` Event creation, `current_sequence` increment, matching Projection and Embedding versions, non-sensitive Idempotency response, Actor ID/type, occurred time, source, and Request ID:

```text
embedding.projection_version
= case_projection.projection_version
= incident_case.current_sequence
```

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/unit/retrieval/test_serializer.py tests/unit/retrieval/test_eligibility.py tests/unit/retrieval/test_bge_m3.py tests/integration/retrieval/test_embedding_publication.py tests/integration/api/test_retrieval_enable.py tests/integration/governance/test_erasure_after_embedding.py -v`

Expected: FAIL.

**Step 3: Implement three separate eligibility gates**

Pre-enable eligibility is static and checks:

```text
Principal Active Tenant and memory_admin role
Principal Sensitivity Clearance covers the Case
verification_status = verified
active Proposal exists
active Verification references that Proposal
recomputed Decision Hash matches
incident_outcome Evidence exists and is referenced
Verifier is independent and has case_verifier role
Requirements and Disqualifiers are non-empty and valid
Owner is assigned
Projection version equals current sequence
Retrieval Generation matches
valid_from/expires_at is internally valid and not already expired
```

Publication eligibility rechecks every pre-enable condition after Embedding computation, then additionally checks:

```text
Embedding uses the Active Model, Serializer, and Index Generation
Embedding has 1024 finite dimensions
expected_sequence and retrieval_generation are unchanged
```

Only the publication transaction sets `retrieval_status = enabled` and `retrieval_ready = true`.

Per-search candidate eligibility checks:

```text
Active Tenant matches and Principal has memory_reader
Sensitivity Clearance permits the Case and returned Evidence
verification_status = verified
retrieval_status = enabled
retrieval_ready = true
Incident observed_at is within valid_from/expires_at
Projection version equals current sequence
Retrieval Generation matches Incident Case and Embedding
Embedding projection_version equals current Projection version
Embedding Model, Serializer, and Index Generation are active
```

Test each missing condition independently at the correct gate. Pre-enable/publication failures return `retrieval_eligibility_failed`; per-search failures silently exclude the Case without leaking counts or metadata.

**Step 4: Implement the Provider Protocol, deterministic Fake, HTTP adapter, and reproducible local BGE-M3**

The HTTP adapter targets a configured Embedding endpoint, pins `BAAI/bge-m3`, validates 1024 dimensions, authenticates requests, enforces timeouts, and performs startup health validation. Production Retrieval Enable fails closed if no real provider is configured; tests may select the deterministic Fake explicitly.

Add an `embedding-local` optional dependency group containing `sentence-transformers`. `scripts/lock_bge_model.py` resolves a reviewed Hugging Face Revision and writes model ID, Revision SHA, dimensions, and artifact checksums to `models/bge-m3.lock.json`. `LocalBgeM3Provider` refuses floating revisions and loads only that lock. This provider makes eval execution reproducible from a fresh checkout after `uv sync --extra embedding-local`.

**Step 5: Implement conditional publication and Retrieval Enable**

The publication command must:

```text
read expected_sequence and retrieval_generation
compute Embedding outside transaction
open publish transaction
recheck expected_sequence and generation
append retrieval_enabled with audit metadata
increment current_sequence and set projection_version to the new sequence
insert vector with projection_version equal to that new sequence
mark Projection enabled and ready only if publication eligibility still passes
persist the non-sensitive Idempotency response
commit Event, Embedding, Projection, sequence, and Idempotency atomically
```

Expose `POST /v1/cases/{id}/retrieval/enable` only after this service exists. Add an integration test that erasure after successful publication deletes the Embedding row and invalidates retrieval.

**Step 6: Run tests and commit**

Run: `uv run pytest tests/unit/retrieval tests/integration/retrieval tests/integration/api/test_retrieval_enable.py tests/integration/governance/test_erasure_after_embedding.py -v`

Expected: PASS.

```bash
git add pyproject.toml uv.lock models scripts/lock_bge_model.py src/memory_service/retrieval src/memory_service/settings.py src/memory_service/api tests/unit/retrieval tests/integration/retrieval tests/integration/api tests/integration/governance tests/fixtures
git commit -m "feat: publish versioned case embeddings"
```

### Task 13: Implement structured, trigram, and exact-vector recall

**Files:**
- Create: `src/memory_service/retrieval/normalization.py`
- Create: `src/memory_service/retrieval/structured.py`
- Create: `src/memory_service/retrieval/lexical.py`
- Create: `src/memory_service/retrieval/semantic.py`
- Create: `src/memory_service/retrieval/fusion.py`
- Create: `tests/integration/retrieval/test_candidate_recall.py`
- Create: `tests/unit/retrieval/test_rrf.py`

**Step 1: Write failing recall tests**

Include Chinese conclusions, English logs, mixed identifiers, exact error codes, Tenant filters, Sensitivity filters, expired Cases, disabled Cases, unready Cases, unverified Cases, stale Projection versions, stale Retrieval Generations, and inactive Embedding Generations. Prove every failed per-search eligibility check silently excludes the Case without leaking rank position, counts, or metadata.

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/integration/retrieval/test_candidate_recall.py tests/unit/retrieval/test_rrf.py -v`

Expected: FAIL.

**Step 3: Implement deterministic candidate generation**

Use `pg_trgm` for lexical similarity and exact `<=>` pgvector ordering. Version RRF constants and use `case_id` as the final stable Tie-breaker.

**Step 4: Verify query plans**

Run representative `EXPLAIN (ANALYZE, BUFFERS)` fixtures and save them under `docs/query-plans/`. Confirm Tenant and Eligibility filters execute before result materialization.

**Step 5: Run tests and commit**

Run: `uv run pytest tests/unit/retrieval tests/integration/retrieval -v`

Expected: PASS.

```bash
git add src/memory_service/retrieval tests/unit/retrieval tests/integration/retrieval docs/query-plans
git commit -m "feat: add hybrid case recall"
```

### Task 14: Build Evidence Packets and deterministic aggregation

**Files:**
- Create: `src/memory_service/retrieval/relationships.py`
- Create: `src/memory_service/retrieval/conflicts.py`
- Create: `src/memory_service/retrieval/evidence_packet.py`
- Create: `tests/unit/retrieval/test_aggregation.py`
- Create: `tests/unit/retrieval/test_conflicts.py`
- Create: `tests/integration/retrieval/test_outcome_withholding.py`

**Step 1: Write failing aggregation tests**

Test priority:

```text
conflicting_memory
applicable_memory_found
insufficient_evidence
relevant_but_not_applicable
analogy_only
no_relevant_memory
```

Prove Historical Outcome is absent for Analogy, Not Applicable, and Insufficient Evidence Cases.

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/unit/retrieval/test_aggregation.py tests/unit/retrieval/test_conflicts.py tests/integration/retrieval/test_outcome_withholding.py -v`

Expected: FAIL.

**Step 3: Implement Evidence Packet construction**

Conflict requires two Applicable, Same-context Cases with overlapping validity and mutually exclusive terminal values in the same Taxonomy Version.

Never add an answer or action recommendation field.

**Step 4: Run tests and commit**

Run: `uv run pytest tests/unit/retrieval tests/integration/retrieval -v`

Expected: PASS.

```bash
git add src/memory_service/retrieval tests/unit/retrieval tests/integration/retrieval
git commit -m "feat: return qualified memory evidence packets"
```

### Task 15: Expose the Search API, Advisory Tool, and degraded mode

**Files:**
- Create: `src/memory_service/api/memory.py`
- Create: `src/memory_service/api/schemas/memory.py`
- Create: `src/memory_service/tools/advisory_memory.py`
- Create: `src/memory_service/tools/schema.py`
- Modify: `src/memory_service/main.py`
- Create: `tests/integration/api/test_memory_search.py`
- Create: `tests/integration/api/test_memory_degraded.py`
- Create: `tests/e2e/test_advisory_only_boundary.py`

**Step 1: Write failing API and boundary tests**

Assert:

```text
Tenant is derived, never trusted from Body
limit defaults to 5 and is capped at 20
Fact Attestations are verified
Attestation JWT IDs are atomically consumed with Request-ID retry binding
Sensitivity filtering occurs before rank counts and Packet construction
Embedding failure returns degraded Search Status
degraded search still uses structured plus trigram recall
Packet never contains answer, should_page, or should_suppress_alert
AdvisoryMemoryTool exposes Search only and has no classification, Pager, or suppression action
```

**Step 2: Run tests and verify failure**

Run: `uv run pytest tests/integration/api/test_memory_search.py tests/integration/api/test_memory_degraded.py tests/e2e/test_advisory_only_boundary.py -v`

Expected: FAIL.

**Step 3: Implement the Search endpoint**

Search does not mutate Case Memory and does not persist an Idempotency response. Before retrieval, a short authorization transaction consumes Attestation JWT IDs and binds them to Active Tenant, Request ID, and Attestation Hash; safe retry with the same binding is allowed. Record only redacted operational metrics outside that security record.

`api/schemas/memory.py` must import or compose the Pydantic Query and Expected-value primitives introduced in Task 2. Add a Contract Test that every eval Query validates through the production Search Request model; do not maintain parallel hand-written schemas.

**Step 4: Run tests and commit**

Run: `uv run pytest tests/integration/api tests/e2e -v`

Expected: PASS.

```bash
git add src/memory_service/api src/memory_service/tools src/memory_service/main.py tests/integration/api tests/e2e
git commit -m "feat: expose advisory memory search"
```

## Milestone 6: Evaluation and Release Gate

### Task 16: Implement the real-system retrieval evaluation harness

**Files:**
- Create: `src/memory_service/evals/metrics.py`
- Create: `src/memory_service/evals/runner.py`
- Create: `scripts/run_memory_eval.py`
- Create: `tests/evals/test_metrics.py`
- Create: `tests/evals/test_real_runner.py`
- Create: `docs/evals/.gitkeep`

**Step 1: Write failing metric tests**

Implement tests for macro Recall@5, Applicable Precision, Applicable Recall, Applicability Macro F1, Abstain Rate, Forbidden Results, Conflict Recall, Analogy Recall, Evidence Citation Completeness, and degraded Recall.

Write `test_real_runner.py` to start PostgreSQL, ingest one fixture through real lifecycle services, verify and enable it with the local BGE-M3 Provider, execute production Search with a signed Fixture Attestation, and assert the scored result references the real Case ID. Patch or precomputed Search output is forbidden.

**Step 2: Run tests and verify failure**

Run: `uv sync --extra embedding-local && MEMORY_EMBEDDING_PROVIDER=local-bge-m3 uv run pytest tests/evals/test_metrics.py tests/evals/test_real_runner.py -v`

Expected: FAIL.

**Step 3: Implement deterministic metric calculations and real-system execution**

The runner must refuse to tune or rewrite Frozen Holdout files. It must:

```text
validate fixtures through the same Pydantic contracts used by runtime APIs
reset a dedicated PostgreSQL eval schema
ingest Cases through lifecycle application services
attach sanitized Evidence
create and independently verify Proposals
publish real BGE-M3 Embeddings
create test PrincipalContexts and signed Fixture Attestations
execute the production Search service
score returned Evidence Packets
clean the eval schema after completion
```

Do not score precomputed Search outputs. Produce JSON and Markdown reports with per-category and aggregate values.

**Step 4: Re-run metric and real-system tests green**

Run: `MEMORY_EMBEDDING_PROVIDER=local-bge-m3 uv run pytest tests/evals/test_metrics.py tests/evals/test_real_runner.py -v`

Expected: PASS.

**Step 5: Run Development evaluation**

Run: `MEMORY_EMBEDDING_PROVIDER=local-bge-m3 uv run python scripts/run_memory_eval.py --dataset development --output docs/evals/development.json`

Expected: report is generated; failures are explicit until thresholds pass.

**Step 6: Commit**

```bash
git add src/memory_service/evals scripts/run_memory_eval.py tests/evals docs/evals
git commit -m "test: add memory retrieval evaluation harness"
```

### Task 17: Run Frozen Holdout and document operations

**Files:**
- Create: `docs/memory-v1-runbook.md`
- Create: `docs/evals/memory-v1-release.md`
- Modify: `README.md`

**Step 1: Verify the pre-implementation corpus remains frozen**

Verify all files still match the approved Frozen manifest from Task 2. If labels must change, stop release, document the defect, create a new Dataset Version, and obtain a new human approval instead of silently updating the holdout.

**Step 2: Run all quality gates**

Run:

```bash
docker compose up -d postgres
uv sync --extra embedding-local
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest -v
MEMORY_EMBEDDING_PROVIDER=local-bge-m3 uv run python scripts/run_memory_eval.py --dataset frozen --output docs/evals/memory-v1-release.json
DATABASE_URL=postgresql+psycopg://memory:memory@localhost:5432/memory uv run alembic check
```

Expected:

```text
Relevant Case Recall@5 >= 90%
Applicable Precision = 100%
Applicable Recall >= 85%
Applicability Macro F1 >= 90%
Forbidden Results = 0
Tenant leaks = 0
Conflict Recall = 100%
Analogy Recall = 100%
Degraded requests succeed = 100%
Degraded Recall@5 >= 80%
Memory Tool classification or suppression fields/actions = 0
```

**Step 3: Write the runbook**

Document migration, local startup, Principal and Attestation setup, case review queue, retrieval enable/disable, logical Evidence erasure, the regulated-data rejection boundary, backup retention responsibility, Projection rebuild, BGE-M3 configuration, Embedding generation migration, eval execution, and rollback.

**Step 4: Perform final security review**

Inspect logs, OpenAPI, database roles, RLS policies, generated reports, and Git history for Secrets or sensitive Evidence.

**Step 5: Commit**

```bash
git add evals docs README.md
git commit -m "docs: complete memory v1 release gate"
```

## Final Verification

Run:

```bash
docker compose up -d postgres
uv sync --extra embedding-local
DATABASE_URL=postgresql+psycopg://memory:memory@localhost:5432/memory uv run alembic upgrade head
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest -v
MEMORY_EMBEDDING_PROVIDER=local-bge-m3 uv run python scripts/run_memory_eval.py --dataset frozen --output docs/evals/memory-v1-release.json
DATABASE_URL=postgresql+psycopg://memory:memory@localhost:5432/memory uv run alembic check
git diff --check
git status --short
```

Expected: all checks pass, the Frozen Holdout meets every release threshold, and the worktree contains only intended report updates.
