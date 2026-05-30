# Notary Management Platform — Phased Development Plan

> Project: 336-notary-management-platform · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three data-model suggestions. The database design adopts **Data Model 1 (entity-centric normalized relational)** as the canonical schema because the platform's core value proposition is compliance and audit-grade documentation: MISMO RON certification, SOC 2 Type II, and NIST SP 800-63 IAL2 all require per-field referential integrity and individually queryable identity-proofing and journal records. The append-only `audit_log` borrows the audit-first philosophy from Data Model 3 (CloudEvents-shaped immutable events) without paying the full event-sourcing complexity tax.

---

## Core Requirements Synthesis

**What it does.** An AI-native, open-source platform that unifies Remote Online Notarization (RON), in-person mobile notary dispatch, and multi-jurisdiction compliance in one tool. It manages the full notarization lifecycle: booking, identity proofing, audio-video session, document classification and sealing, auto-populated electronic journal, invoicing, and signing-agent dispatch — with an LLM-driven compliance engine that blocks non-compliant sessions before launch.

**Who uses it.** Solo mobile notaries (business management + RON), signing services and title companies (order intake and signing-agent dispatch), enterprise legal/financial teams (white-label private notary pools), and developers embedding RON via API.

**Key differentiators.** (1) Unified mobile + RON in one product; (2) real-time multi-jurisdiction compliance engine that pre-validates a session against the signer's state RON law; (3) AI document classification with checklist surfacing; (4) auto-populated journal from session metadata; (5) cross-session fraud anomaly detection; (6) a deep, Stripe-grade API with webhooks and an OpenAPI 3.1 spec.

**MVP scope (must-have).** RON session management (video, IAL2 identity proofing, recording, tamper-evident audit trail); electronic journal with auto-population; state compliance engine with pre-session validation; document upload + classification + e-signature/seal; notary credentialing; basic invoicing and payment collection.

**Post-MVP (v1.1 / backlog).** Mobile notary dispatch + AI signing-agent assignment; multi-jurisdiction compliance tracker with live updates; white-label / BYO notary pool; REST API + webhooks; team/org RBAC; cross-session fraud detection; storefront booking; CRM; eIDAS mode; multi-language SDKs.

**Deployment model.** Self-hostable (Docker Compose) and SaaS, with a white-label mode. Identity proofing, KBA, video, and payments use pluggable third-party providers behind internal adapter interfaces.

**Integration surface.** KBA (Experian, LexisNexis, Socure), document/liveness IDV (Jumio, Onfido, iProov), WebRTC SFU (LiveKit), digital certificates (IdenTrust / X.509), payments (Stripe), LLM providers (Anthropic / OpenAI via a gateway), calendar (Google/Outlook), and downstream LOS/CRM/DMS via webhooks.

**Standards compliance targets.** ESIGN/UETA §11; NIST SP 800-63A IAL2; MISMO RON Standards V2 + SMART Doc; X.509 / RFC 5280 seals; SOC 2 Type II controls; OWASP ASVS L2; OAuth 2.0 / OIDC + RFC 7519 JWT; WebRTC; OpenAPI 3.1; JSON Schema; CloudEvents 1.0 audit envelope; eIDAS (backlog).

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Python 3.12** | Domain is LLM-heavy (compliance reasoning, document classification, journal extraction, fraud detection); Python has the strongest LLM/ML ecosystem and lets the compliance/AI engine, API, and workers share one codebase. |
| API framework | **FastAPI** | Async (needed for fanning out to KBA/IDV/LLM providers concurrently), Pydantic-native, and auto-generates the OpenAPI 3.1 spec that the project explicitly targets for SDK generation. |
| Data validation | **Pydantic v2** | Single source of truth for request/response schemas, config, and the canonical identity-proofing result object (abstracts over IDV providers per standards.md note 4). |
| Database | **PostgreSQL 16** | Normalized model needs FK integrity + `CHECK` constraints; `JSONB` for `compliance_rules.rule_value`, `branding`, audit `detail`; `GIN` indexes for specialities/array search; declarative range partitioning for `audit_log`; PostGIS-lite distance math for dispatch. |
| ORM + migrations | **SQLAlchemy 2.0 (async) + Alembic** | Mature async ORM; Alembic gives versioned, reviewable migrations required for a regulated data model where schema change history itself is auditable. |
| Task queue | **Celery + Redis** | Async, retryable workloads: webhook delivery, recording post-processing, LLM calls, scheduled credential-expiry checks, fraud sweeps. Redis doubles as cache and rate-limit store. |
| Real-time video | **LiveKit (self-hostable SFU) via WebRTC** | Open-source, self-hostable (matches the self-host requirement), server-side recording (egress) producing the tamper-evidence source, meets state 720p+ rules. Abstracted behind a `VideoProvider` interface. |
| LLM access | **Provider-agnostic gateway (`LLMClient`)** | Compliance reasoning, classification, journal extraction, audit summaries, and fraud explanations route through one client supporting Anthropic + OpenAI, so self-hosters can swap providers. Structured outputs via JSON Schema / tool-calling. |
| Document/PDF | **pypdf + reportlab + pyHanko** | pypdf/reportlab for cover-page generation and page counting; **pyHanko** for standards-grade PAdES/X.509 digital signatures and tamper-evident seals (RFC 5280 / MISMO SMART Doc alignment). |
| Object storage | **S3-compatible (MinIO self-host / AWS S3 SaaS)** | Documents, recordings, and ID scans are large binary + special-category data; object storage with server-side encryption and signed URLs. Abstracted behind a `BlobStore` interface. |
| Auth | **OAuth 2.0 / OIDC + JWT (Authlib + python-jose)** | Enterprise SSO (Okta/Azure AD), delegated API access, and signer magic-link sessions; RFC 6749 / RFC 7519 per standards.md. |
| Frontend | **Next.js 15 (React, TypeScript) + Tailwind + shadcn/ui** | Three surfaces: notary/admin dashboard, signer in-browser session (no install — matches incumbent UX), and public storefront. SSR for storefront SEO; React for the live session UI; consumes the OpenAPI client. |
| Containerisation | **Docker + Docker Compose** | Self-hosted deployment is a first-class requirement; Compose wires api, worker, postgres, redis, minio, livekit for one-command local + self-host bring-up. |
| Testing | **pytest + pytest-asyncio + respx + testcontainers** | respx mocks provider HTTP; testcontainers spins real Postgres/Redis for integration tests; Playwright for frontend E2E. |
| Code quality | **ruff (lint+format) + mypy (strict) + bandit** | ruff for speed; mypy strict for a compliance domain where type errors are costly; bandit for OWASP ASVS-aligned static security checks. |
| Package manager | **uv** | Fast, lock-file-based reproducible builds for backend; pnpm for frontend. |
| API security | **slowapi rate limiting + HMAC webhook signing + secret encryption** | ASVS L2: per-key rate limits, signed outbound webhooks, envelope-encrypted provider tokens at rest. |

### Project Structure

```
notary-platform/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── .env.example
├── openapi/
│   └── notary-platform.json          # exported OpenAPI 3.1 spec (CI artefact)
├── migrations/                        # Alembic versions
│   └── versions/
├── seeds/
│   └── compliance_rules/              # per-state RON rule seed data (YAML → DB)
│       ├── TX.yaml
│       ├── CA.yaml
│       └── ...
├── src/
│   └── notary/
│       ├── __init__.py
│       ├── main.py                    # FastAPI app factory, router mounting
│       ├── config.py                  # Pydantic Settings (env-driven)
│       ├── db/
│       │   ├── base.py                # async engine/session
│       │   ├── models/                # SQLAlchemy ORM models (one file per aggregate)
│       │   └── repositories/          # data-access layer
│       ├── schemas/                   # Pydantic request/response/domain models
│       ├── api/
│       │   ├── deps.py                # auth, db-session, org-scoping dependencies
│       │   ├── v1/
│       │   │   ├── sessions.py
│       │   │   ├── signers.py
│       │   │   ├── identity.py
│       │   │   ├── documents.py
│       │   │   ├── journal.py
│       │   │   ├── compliance.py
│       │   │   ├── orders.py
│       │   │   ├── invoices.py
│       │   │   ├── notaries.py
│       │   │   ├── organisations.py
│       │   │   └── webhooks.py
│       │   └── middleware/            # rate limit, request-id, audit emitter
│       ├── services/                  # business logic (orchestration)
│       │   ├── session_service.py
│       │   ├── compliance_engine.py
│       │   ├── identity_service.py
│       │   ├── journal_service.py
│       │   ├── document_service.py
│       │   ├── dispatch_service.py
│       │   ├── billing_service.py
│       │   └── fraud_service.py
│       ├── integrations/              # provider adapters behind interfaces
│       │   ├── kba/                   # base.py, experian.py, mock.py
│       │   ├── idv/                   # base.py, jumio.py, mock.py
│       │   ├── video/                 # base.py, livekit.py, mock.py
│       │   ├── payments/              # base.py, stripe.py, mock.py
│       │   ├── signing/               # base.py, pyhanko_signer.py
│       │   ├── llm/                   # client.py, prompts/
│       │   └── blob/                  # base.py, s3.py, local.py
│       ├── workers/
│       │   ├── celery_app.py
│       │   └── tasks/                 # webhooks, recordings, ai, scheduled
│       ├── audit/
│       │   └── emitter.py             # CloudEvents audit-log writer
│       └── security/                  # jwt, hmac, crypto, rbac
└── tests/
    ├── unit/
    ├── integration/
    ├── fixtures/                      # sample PDFs, IDV payloads, state rule sets
    └── e2e/
frontend/
├── package.json
├── app/                               # Next.js App Router
│   ├── (dashboard)/                   # notary/admin
│   ├── (session)/                     # signer in-browser RON session
│   └── (storefront)/                  # public booking
├── lib/api/                           # generated OpenAPI client
└── components/
```

The structure groups by concern (api / services / integrations / db), so every phase adds modules without restructuring.

---

## Phase 1: Foundation, Data Model & Multi-Tenancy

### Purpose
Establish the runnable skeleton: FastAPI app, Postgres schema for the full normalized model, Alembic migrations, org-scoped multi-tenancy, OAuth/JWT auth with RBAC, the CloudEvents audit log, and Docker Compose. After this phase the platform boots, authenticates, enforces tenant isolation, and records every state change — the compliance backbone everything else relies on.

### Tasks

#### 1.1 — Project scaffold, config, and Docker Compose

**What**: Bootstrap the FastAPI app, settings, and the multi-service Compose stack.

**Design**:
- `config.py` Pydantic `Settings` reads env vars with defaults:
```python
class Settings(BaseSettings):
    database_url: str = "postgresql+asyncpg://notary:notary@db:5432/notary"
    redis_url: str = "redis://redis:6379/0"
    jwt_secret: str
    jwt_algorithm: str = "HS256"
    access_token_ttl_minutes: int = 30
    blob_backend: Literal["s3", "local"] = "local"
    s3_endpoint: str | None = None
    livekit_url: str | None = None
    llm_provider: Literal["anthropic", "openai", "mock"] = "anthropic"
    secret_encryption_key: str            # Fernet key for provider tokens at rest
    environment: Literal["dev", "staging", "prod"] = "dev"
    model_config = SettingsConfigDict(env_prefix="NOTARY_", env_file=".env")
```
- `main.py` exposes `create_app()` mounting `/api/v1`, `/health`, and `/openapi.json`.
- `docker-compose.yml` services: `api`, `worker`, `db` (postgres:16), `redis`, `minio`, `livekit`. `GET /health` returns `{"status":"ok","db":bool,"redis":bool}`.

**Testing**:
- `Unit: Settings loads from env with NOTARY_ prefix → correct typed values; missing jwt_secret → ValidationError`.
- `Integration: GET /health with db+redis up → 200 {"status":"ok"}`.
- `Integration: GET /health with db down → 503, db:false`.
- `E2E: docker compose up → all 6 services healthy within 60s`.

#### 1.2 — Database schema & Alembic migrations

**What**: Implement the full normalized schema from Data Model 1 as SQLAlchemy models and an initial migration.

**Design**: Tables (17): `organisations`, `notaries`, `notary_credentials`, `signers`, `sessions`, `session_signers`, `identity_proofing`, `documents`, `journal_entries`, `compliance_rules`, `orders`, `invoices`, `invoice_line_items`, `payments`, `payment_methods`, `integrations`, `audit_log` (range-partitioned by `ce_time`). All DDL is taken verbatim from `data-model-suggestion-1.md` (UUID PKs, `CHECK` enums, FK constraints, the listed indexes). Every tenant-scoped table carries `organisation_id`. Example ORM (truncated):
```python
class Session(Base):
    __tablename__ = "sessions"
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    organisation_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("organisations.id"), index=True)
    session_type: Mapped[str]   # ron | in_person | ipen   (CHECK enforced)
    status: Mapped[str] = mapped_column(default="draft")
    signer_state: Mapped[str]
    compliance_validated: Mapped[bool] = mapped_column(default=False)
    # ... full column set per Data Model 1
```
- Alembic `env.py` runs async; initial migration creates all tables + a monthly default partition for `audit_log`.

**Testing**:
- `Integration (testcontainers): alembic upgrade head → all 17 tables exist; downgrade base → clean`.
- `Integration: insert session with session_type='bogus' → IntegrityError (CHECK)`.
- `Integration: insert journal_entry with duplicate (notary_id, journal_number) → IntegrityError (UNIQUE)`.
- `Integration: insert notary referencing nonexistent organisation_id → ForeignKeyViolation`.

#### 1.3 — Auth, RBAC & org-scoped tenancy

**What**: OAuth2 password + magic-link login issuing JWTs, role enforcement, and a dependency that scopes every query to the caller's organisation.

**Design**:
- JWT claims: `{sub: notary_id, org: organisation_id, role, exp, iat, jti}` (RFC 7519). Refresh tokens stored hashed.
- Roles (from `notaries.role`): `owner`, `admin`, `notary`, `signing_agent`, `dispatcher`. `require_role(*roles)` FastAPI dependency.
- `get_current_org()` dependency injects `organisation_id`; repositories accept it and add `WHERE organisation_id = :org` to every query. Signers authenticate via short-lived magic-link tokens scoped to a single session.
- `POST /api/v1/auth/login` → `{access_token, refresh_token, token_type}`; `POST /auth/refresh`; `POST /auth/magic-link` (signer).

**Testing**:
- `Unit: token with role='notary' → require_role('admin') raises 403`.
- `Integration: notary in org A requests session belonging to org B → 404 (not leaked as 403)`.
- `Integration: expired JWT → 401`.
- `Integration: valid login → token decodes with correct org+role claims`.

#### 1.4 — CloudEvents audit log emitter

**What**: A single chokepoint that writes an immutable audit event for every state-changing action.

**Design**:
- `audit.emit(event_type, actor, resource_type, resource_id, detail)` writes one `audit_log` row with CloudEvents 1.0 attributes (`ce_source`, `ce_type` e.g. `com.notary.session.completed`, `ce_time`, `ce_specversion='1.0'`). Hooked via middleware on mutating endpoints and called explicitly by services for domain events (identity_proofed, seal_applied, journal_recorded).
- Append-only: no UPDATE/DELETE grants on `audit_log` for the app role (enforced in migration with a DB role grant).

**Testing**:
- `Unit: emit() builds row with correct ce_type and actor fields`.
- `Integration: completing a session writes a 'session.completed' audit row with session_id in detail`.
- `Integration: attempt UPDATE on audit_log via app role → permission denied`.

---

## Phase 2: Compliance Engine (Differentiator Core)

### Purpose
Build the data-driven, multi-jurisdiction compliance engine — the platform's headline differentiator. It encodes each state's RON law as updatable `compliance_rules` rows, validates a proposed session against the signer's state before launch, and blocks non-compliant configurations. This ships early (Phase 2) because it gates every session.

### Tasks

#### 2.1 — Rule store & seed loader

**What**: Load per-state RON rules from versioned YAML seeds into `compliance_rules`.

**Design**:
- Seed files `seeds/compliance_rules/<STATE>.yaml`:
```yaml
jurisdiction: TX
effective_date: 2025-09-01
source_citation: "Texas Gov't Code §406.101 et seq."
rules:
  ron_authorised: true
  kba_required: true
  kba_provider_whitelist: ["experian", "lexisnexis"]
  recording_required: true
  recording_retention_years: 10
  credential_analysis_required: true
  biometric_required: false
  witness_required: false
  cover_page_required: true
  fee_schedule: { acknowledgement_cents: 600, jurat_cents: 600 }
```
- `python -m notary.seeds.load_compliance` upserts each rule as a `compliance_rules` row keyed by `(jurisdiction, rule_type, effective_date)`. Superseded rules get `superseded_date` set rather than deleted (audit trail).

**Testing**:
- `Unit: TX.yaml parses → N compliance_rules rows with correct rule_type/rule_value`.
- `Integration: re-running loader with a new effective_date → old row keeps superseded_date, new row active`.
- `Fixture: seed all 46 jurisdictions → every row has ron_authorised present`.

#### 2.2 — Validation engine

**What**: `ComplianceEngine.validate(session_config) -> ComplianceResult` that checks a session against the signer's state.

**Design**:
```python
class ComplianceResult(BaseModel):
    compliant: bool
    jurisdiction: str
    issues: list[ComplianceIssue]   # blocking
    warnings: list[ComplianceIssue]
class ComplianceIssue(BaseModel):
    code: str          # e.g. "KBA_PROVIDER_NOT_WHITELISTED"
    rule_type: str
    message: str
    citation: str | None
```
Logic: resolve active rules for `signer_state` at `now()`; assert `ron_authorised` for RON sessions; verify the chosen KBA provider is whitelisted; verify recording/biometric/witness/cover-page flags match session config; verify notary holds an active `ron_authorisation` credential for that jurisdiction. Each failed assertion appends an `issue`. `compliant = len(issues) == 0`.
- `POST /api/v1/compliance/validate` returns the result. Session launch (Phase 3) calls this and refuses to transition past `scheduled` if non-compliant.

**Testing**:
- `Unit: RON session in non-authorised state → compliant=false, issue RON_NOT_AUTHORISED`.
- `Unit: KBA provider 'socure' not in TX whitelist → issue KBA_PROVIDER_NOT_WHITELISTED`.
- `Unit: notary lacks active ron_authorisation for CA → issue NOTARY_NOT_AUTHORISED`.
- `Unit: fully compliant TX RON config → compliant=true, issues=[]`.
- `Integration: POST /compliance/validate → 200 with structured result`.

#### 2.3 — LLM-assisted rule research helper (assistive, non-authoritative)

**What**: An admin tool that drafts a `compliance_rules` YAML from a pasted statute, for human review.

**Design**: `LLMClient.extract_rules(statute_text, jurisdiction) -> RuleDraft` using a structured-output prompt. System prompt: *"You extract RON compliance parameters from US state notary statutes into a fixed JSON schema. Output only fields you can support with a quoted citation; mark uncertain fields as needs_review."* Output is **never** auto-applied — it produces a draft YAML for an admin to commit. This keeps the authoritative source human-curated (standards.md note 2: rules must be data-driven and updatable without deployment).

**Testing**:
- `Unit (mocked LLM): statute text → RuleDraft with citation per field`.
- `Unit: low-confidence field → needs_review=true`.
- `Integration: draft is returned, NOT written to compliance_rules`.

---

## Phase 3: RON Session Lifecycle & Identity Proofing

### Purpose
Deliver the heart of the product: the RON session state machine, IAL2 identity proofing through pluggable providers, and the in-browser audio-video session with server-side recording. After this phase a notary can run a fully compliant, recorded RON session against verified signers.

### Tasks

#### 3.1 — Session state machine & signers

**What**: Session CRUD, signer attachment, and enforced lifecycle transitions.

**Design**:
- States: `draft → scheduled → identity_proofing → in_progress → signing → completed`; plus `cancelled` / `failed` reachable from any active state. Transition guard table; illegal transitions raise `InvalidTransition` (409).
- `draft → scheduled` requires a passing `ComplianceEngine.validate`.
- `identity_proofing → in_progress` requires every `session_signers` row in state `proofed`.
- Endpoints: `POST /sessions`, `GET /sessions/{id}`, `POST /sessions/{id}/signers`, `POST /sessions/{id}/transition {to}`. Each `session_signers` row tracks per-signer `status`.

**Testing**:
- `Unit: transition draft→in_progress (skipping scheduled) → InvalidTransition`.
- `Unit: scheduled with failing compliance → transition blocked`.
- `Integration: add 2 signers, proof both, transition to in_progress → 200`.
- `Integration: transition to in_progress with one unproofed signer → 409`.

#### 3.2 — Identity proofing pipeline (IAL2)

**What**: Orchestrate document scan + KBA + liveness through provider adapters into a canonical result.

**Design**:
- Canonical result object (standards.md note 4 — abstract over providers) mapped to the `identity_proofing` table:
```python
class IdentityProofingResult(BaseModel):
    document_type: DocType
    document_scan_result: Literal["pass","fail","manual_review"]
    kba_result: Literal["pass","fail","not_required"]
    kba_correct_count: int | None
    liveness_result: Literal["pass","fail","not_required"]
    liveness_confidence: float | None
    overall_result: Literal["pass","fail","manual_review"]
    ial_level: Literal["IAL1","IAL2","IAL3"]
    provider_references: dict[str, str]
```
- Adapter interfaces: `KBAProvider.challenge()/verify()`, `IDVProvider.scan_document()/check_liveness()`. `mock` implementations ship for dev/test. `overall_result = pass` only if all required components (per the state's compliance rules) pass; `ial_level = IAL2` when document + (KBA or biometric) + validation all pass per SP 800-63A.
- Endpoints: `POST /sessions/{id}/signers/{sid}/proofing/start`, `POST .../proofing/kba/answer`, `POST .../proofing/liveness`. Writes one `identity_proofing` row; emits audit events per step.

**Testing**:
- `Unit: doc pass + KBA pass + liveness pass → overall pass, IAL2`.
- `Unit: KBA fail where state requires KBA → overall fail`.
- `Unit: liveness not required by state + doc pass + KBA pass → overall pass`.
- `Integration (mocked providers): full happy-path proofing → identity_proofing row written, signer status=proofed`.
- `Integration: KBA provider timeout → result manual_review, signer NOT proofed`.

#### 3.3 — WebRTC session & server-side recording

**What**: Provision a video room, join signer+notary, and capture a recording for the audit trail.

**Design**:
- `VideoProvider` interface: `create_room(session_id) -> room`, `mint_token(room, participant, role)`, `start_recording(room)`, `stop_recording(room) -> RecordingHandle`. LiveKit implementation uses egress to write the recording to `BlobStore`; mock provider returns deterministic handles.
- On `in_progress` transition: create room, write `sessions.video_room_id`. On `completed`: stop recording, store `recording_path`, `recording_duration_seconds`. Recording retention scheduled per state `recording_retention_years`.
- Endpoints: `POST /sessions/{id}/video/token` (returns participant JWT), webhook from LiveKit → worker stores recording metadata.

**Testing**:
- `Unit: mint_token for signer role → token with correct grants`.
- `Integration (mock video): in_progress → room created, video_room_id set`.
- `Integration: completed → recording_path stored, duration > 0`.
- `Integration: 720p minimum enforced in room config per state rule`.

---

## Phase 4: Documents, Sealing & Auto-Populated Journal

### Purpose
Add document upload with AI classification and completeness checks, standards-grade digital sealing, state-compliant cover pages, and the auto-populated electronic notary journal. After this phase a session produces legally sealed documents and a complete journal entry with zero manual data entry — directly attacking the incumbents' biggest gap.

### Tasks

#### 4.1 — Document upload & AI classification

**What**: Upload documents to blob storage and classify type + surface the notarisation checklist.

**Design**:
- `POST /sessions/{id}/documents` (multipart) → stores to `BlobStore`, writes `documents` row (`original_path`, `page_count`, `mime_type`, `file_size_bytes`).
- Async worker calls `LLMClient.classify_document(text_excerpt) -> Classification`:
```python
class Classification(BaseModel):
    document_type: str          # deed | power_of_attorney | affidavit | ...
    confidence: float
    notarisation_type: Literal["acknowledgement","jurat","oath","copy_certification","other"]
    completeness: CompletenessCheck   # {is_complete, missing_fields[], warnings[]}
```
System prompt instructs the model to identify the document category, the correct notarial act, and missing notarisation elements (signature lines, dates, notarial certificate). Results write back to `documents.document_type`, `ai_classification_confidence`, `notarisation_type`, `completeness_check`.

**Testing**:
- `Unit (mock LLM): deed sample → document_type='deed', notarisation_type='acknowledgement'`.
- `Unit: doc missing notarial certificate → completeness.is_complete=false, missing_fields includes it`.
- `Integration: upload PDF → documents row created, page_count correct (pypdf)`.
- `Integration: classification worker runs → ai_classified=true`.

#### 4.2 — Digital seal, signature & cover page

**What**: Apply an X.509 digital signature/seal and generate a state-compliant cover page.

**Design**:
- `Signer.apply_seal(document, notary_cert, certificate)` uses **pyHanko** to embed a PAdES signature using the notary's X.509 certificate (`notary_credentials` of type `digital_certificate`); produces `signed_path`. Tamper-evidence comes from the cryptographic signature, not a vendor trademark (avoids SIGNiX TotalAudit per features.md legal note).
- Cover-page generator (reportlab) renders state-required venue/commission/expiry/act fields when `cover_page_required`. Writes `cover_page_path`, `seal_applied=true`, `seal_applied_at`.
- Endpoint: `POST /sessions/{id}/documents/{did}/seal` (notary role; session must be `signing`).

**Testing**:
- `Unit: apply_seal produces a PDF with a valid PAdES signature (pyHanko validator passes)`.
- `Unit: tampering with sealed PDF bytes → signature validation fails`.
- `Unit: cover page renders required fields for a TX session`.
- `Integration: seal endpoint outside 'signing' state → 409`.

#### 4.3 — Auto-populated journal entries

**What**: Generate the sequential, state-compliant journal entry from session metadata.

**Design**:
- On session `completed`, `JournalService.populate(session)` assembles a `journal_entries` row: next `journal_number` for the notary (gap-free via `SELECT max+1` under row lock), `signer_name`, `identification_type` (from `identity_proofing.document_type`), `document_type`, `notarisation_type`, `fee_cents`, `signer_state`, witness fields, `recording_reference`, `ai_populated=true`.
- Journal export: `GET /journal?from=&to=&format=pdf|csv` renders the state-compliant sequential journal (reportlab) for regulatory review; CSV for bookkeeping.

**Testing**:
- `Unit: populate from completed session → entry with correct signer_name + identification_type`.
- `Unit: two concurrent completions for same notary → strictly sequential journal_numbers, no gap/dupe`.
- `Integration: GET /journal?format=pdf → state-compliant PDF with entries in order`.
- `Integration: journal_number uniqueness violated → handled, retried`.

---

## Phase 5: Billing, Invoicing & Payments

### Purpose
Add the financial lifecycle so solo notaries and signing services can monetise: invoices linked to sessions/orders, line items including notarial fees and mileage, Stripe-backed payment collection, and payment links for clients. This completes the MVP for the solo-notary persona.

### Tasks

#### 5.1 — Invoices & line items

**What**: Create invoices from a session or order with itemised fees.

**Design**:
- `BillingService.create_invoice(session_id|order_id)` derives line items: notarial act fees (capped by the state `fee_schedule` from compliance rules), travel/mileage, scan-back, rush. Writes `invoices` + `invoice_line_items`; computes `subtotal_cents`, `tax_cents`, `mileage_cents`, `total_cents`.
- Endpoints: `POST /invoices`, `GET /invoices/{id}`, `POST /invoices/{id}/send`. Per-notary sequential `invoice_number`.

**Testing**:
- `Unit: acknowledgement fee exceeding state max → clamped to fee_schedule cap, warning attached`.
- `Unit: line-item totals sum to invoice total`.
- `Integration: create invoice from order with mileage → mileage_cents populated`.

#### 5.2 — Stripe payments & payment links

**What**: Collect payment via Stripe and reconcile via webhook.

**Design**:
- `PaymentProvider` interface (`stripe`, `mock`): `create_payment_intent`, `create_payment_link`. `payment_methods` stores **processor tokens only** (PCI DSS — no PAN). `POST /invoices/{id}/payment-link` → tokenised link. Stripe webhook → worker marks `payments`/`invoices` paid, emits audit event.

**Testing**:
- `Integration (mocked Stripe): payment-link created → token stored, no card data persisted`.
- `Integration: stripe webhook payment_intent.succeeded → invoice status=paid, payment row completed`.
- `Integration: refund → payment with refund_of_id, invoice refunded`.
- `Unit: webhook with bad signature → 400, no state change`.

---

## Phase 6: Mobile Notary Dispatch & AI Assignment

### Purpose
Add the in-person signing-service workflow that no incumbent unifies with RON: order intake, signing-agent dispatch with AI assignment scoring, mileage, and scan-back. This opens the signing-service/title-company market.

### Tasks

#### 6.1 — Order lifecycle

**What**: Order intake and status flow for in-person signings.

**Design**:
- States: `received → dispatched → accepted → scheduled → in_progress → docs_returned → completed` (+ `cancelled`). `orders` per Data Model 1. Endpoints: `POST /orders`, `POST /orders/{id}/assign`, `POST /orders/{id}/scan-back`. An accepted order can spawn a `session` (`session.order_id`).

**Testing**:
- `Unit: illegal order transition → 409`.
- `Integration: order → assign notary → accepted → completed flow`.
- `Integration: scan-back upload → scan_back_path set, scan_back_at recorded`.

#### 6.2 — AI signing-agent dispatch optimisation

**What**: Recommend the best notary for an order using geo, credentials, and completion-rate signals.

**Design**:
- `DispatchService.recommend(order) -> list[Ranked]`. Score per candidate notary:
  `score = w_geo*proximity + w_cred*credential_match + w_rate*ai_completion_rate + w_avail*availability` (haversine distance from `home_lat/long` to `signing_address`, within `service_radius_miles`; must hold active credentials for the jurisdiction/signing_type). Writes `ai_recommended_notary_id`, `ai_assignment_score`, `ai_assignment_factors` (explainable breakdown). Recommendation is advisory — a dispatcher confirms `assigned_notary_id`.

**Testing**:
- `Unit: nearest qualified notary with high completion rate ranks first`.
- `Unit: notary outside service_radius excluded`.
- `Unit: notary lacking jurisdiction credential excluded`.
- `Integration: recommend writes factors breakdown, does not auto-assign`.

---

## Phase 7: Public API, Webhooks & OpenAPI

### Purpose
Expose the Stripe-grade developer surface called out as an underserved gap: API keys, HMAC-signed webhook event streaming, and a published OpenAPI 3.1 spec for SDK generation. This enables LOS/CRM/DMS embedding and white-label integrations.

### Tasks

#### 7.1 — API keys & webhook subscriptions

**What**: Org-scoped API keys and subscribable webhook endpoints with signed delivery.

**Design**:
- API keys hashed at rest, org-scoped, rate-limited (slowapi, per-key). `integrations`/a new `webhook_endpoints` config holds subscriber URLs + signing secret.
- Event types mirror audit `ce_type` (`session.completed`, `identity.proofed`, `document.sealed`, `order.assigned`, `invoice.paid`). Worker delivers CloudEvents-shaped payloads with `X-Notary-Signature: HMAC-SHA256(secret, body)`; retries with exponential backoff; dead-letters after N attempts.

**Testing**:
- `Integration: subscribe endpoint, complete session → POST received with valid HMAC signature`.
- `Unit: signature computed over raw body matches header`.
- `Integration: subscriber 500s → retried with backoff, then dead-lettered`.
- `Integration: API key over rate limit → 429`.

#### 7.2 — OpenAPI 3.1 spec & generated client

**What**: Publish the OpenAPI spec and a typed frontend client.

**Design**: FastAPI emits OpenAPI 3.1 at `/openapi.json`; CI exports it to `openapi/notary-platform.json` and fails if it drifts from committed. Frontend client generated from the spec into `frontend/lib/api/`.

**Testing**:
- `Integration: /openapi.json validates against OpenAPI 3.1 meta-schema`.
- `CI: regenerate spec → no diff vs committed (else fail)`.
- `Unit: every v1 route appears in spec with request/response schemas`.

---

## Phase 8: Frontend — Dashboard, Signer Session & Storefront

### Purpose
Build the three user-facing surfaces: the notary/admin dashboard, the install-free in-browser signer RON session, and the public storefront for direct booking. After this phase the platform is usable end-to-end by non-developers.

### Tasks

#### 8.1 — Notary/admin dashboard

**What**: Authenticated SPA for sessions, orders, journal, invoices, credentials.

**Design**: Next.js App Router under `(dashboard)`; uses the generated client + OAuth login. Live order/session status board (CloseWise-style); journal viewer with PDF export; credential expiry alerts.

**Testing**:
- `E2E (Playwright): login → create session → see it on dashboard`.
- `E2E: journal export downloads a PDF`.

#### 8.2 — Signer in-browser session

**What**: No-install signer flow: invite → ID proofing → join video → sign.

**Design**: `(session)` route opened via magic-link token. Progressive proofing UI (document scan → KBA → liveness), then LiveKit video join, then document review + signature placement. Matches incumbent UX (browser-only).

**Testing**:
- `E2E (mock providers): magic-link → proofing → video join → sign → session completed`.
- `E2E: failed KBA blocks progression`.

#### 8.3 — Public storefront

**What**: SEO-friendly per-notary booking page at `/n/{storefront_slug}`.

**Design**: SSR `(storefront)` route reads `organisations.storefront_slug`; shows notary profile, availability, and a booking form that creates a `draft` session/order. Respects `white_label_enabled` branding.

**Testing**:
- `E2E: visit /n/{slug} → book → draft session created, confirmation shown`.
- `Integration: unknown slug → 404`.

---

## Phase 9: AI Fraud Detection & Audit Summaries

### Purpose
Add the cross-session fraud-defence layer absent from every surveyed incumbent, plus plain-language post-session audit summaries for legal review — completing the AI-native differentiation.

### Tasks

#### 9.1 — Cross-session anomaly detection

**What**: Detect identity reuse and coordinated fraud across sessions.

**Design**:
- Scheduled worker scans `identity_proofing` + `sessions` for signals: same document reference across distinct signers, identical KBA answer patterns, same IP/device across unrelated sessions, abnormal booking velocity. Writes `sessions.ai_fraud_score`, `ai_fraud_flags`, and `identity_proofing.ai_fraud_indicators`; raises an alert when score exceeds threshold. LLM produces a human-readable explanation of each flag.

**Testing**:
- `Unit: same document reference in 2 signers → reuse flag raised`.
- `Unit: normal sessions → low score, no flag`.
- `Integration: fraud sweep populates ai_fraud_score + flags`.

#### 9.2 — Post-session audit summaries

**What**: Generate a plain-language summary of each notarisation for legal review.

**Design**: On `completed`, `LLMClient.summarise_session(session, journal_entry, proofing, recording_meta) -> str` writes `sessions.ai_audit_summary` (states what was verified, by which method, what was signed, and any anomalies). Summary is assistive, with the immutable `audit_log` remaining authoritative.

**Testing**:
- `Unit (mock LLM): summary names signer, document type, verification methods`.
- `Integration: completing a session populates ai_audit_summary`.

---

## Phase 10: Compliance Hardening, White-Label & SOC 2 Controls

### Purpose
Productionise for regulated buyers: enforce encryption and retention, implement white-label/BYO-notary pools, finalise RBAC for team accounts, and put SOC 2 Type II / OWASP ASVS L2 controls in place. After this phase the platform is enterprise-deployable.

### Tasks

#### 10.1 — Encryption, retention & data lifecycle

**What**: Encrypt sensitive data at rest and enforce per-state retention.

**Design**: Provider tokens and proofing references encrypted with Fernet (`secret_encryption_key`); blob storage server-side encryption + signed URLs; scheduled worker enforces `recording_retention_years` / `journal_retention_years` per state, deleting or archiving expired recordings with an audit event. GDPR-style erasure endpoint for non-statutory PII (backlog flag for full eIDAS/EU mode).

**Testing**:
- `Unit: stored provider token is ciphertext, decrypts correctly`.
- `Integration: recording past retention → archived/deleted with audit event`.
- `Integration: signed URL expires after TTL`.

#### 10.2 — White-label & team RBAC

**What**: BYO-notary pools and org-level branding with role-scoped access.

**Design**: `organisations.white_label_enabled` + `branding` JSONB drive storefront/session theming; team accounts add `admin`/`dispatcher` scoping over the org's notaries and orders. Enterprise SSO via OIDC.

**Testing**:
- `Integration: white-label org → session UI renders org branding, no platform logo`.
- `Integration: dispatcher can assign orders but cannot seal documents`.

#### 10.3 — Security & SOC 2 control verification

**What**: ASVS L2 verification and SOC 2-aligned control checks in CI.

**Design**: bandit + dependency audit in CI; input-validation, session-management, and crypto-storage checks mapped to ASVS L2; audit-log immutability test; access-review export. Document control mapping for SOC 2 Type II evidence.

**Testing**:
- `CI: bandit + pip-audit pass with no high severity`.
- `Integration: audit_log immutability enforced`.
- `Integration: every mutating endpoint requires auth (no anonymous mutation)`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation, Data Model, Auth, Audit   ─── required by everything
    │
Phase 2: Compliance Engine                      ─── requires 1
    │
Phase 3: RON Session & Identity Proofing        ─── requires 1, 2
    │
    ├── Phase 4: Documents, Sealing, Journal     ─── requires 3
    │       │
    │       └── Phase 5: Billing & Payments      ─── requires 4
    │
    ├── Phase 6: Mobile Dispatch & AI Assignment ─── requires 1,2 (parallel with 4/5)
    │
    └── Phase 7: Public API, Webhooks, OpenAPI   ─── requires 3,4 (parallel with 5/6)
            │
Phase 8: Frontend (Dashboard/Signer/Storefront) ─── requires 3,4,5,7
    │
Phase 9: AI Fraud Detection & Audit Summaries   ─── requires 3,4
    │
Phase 10: Hardening, White-Label, SOC 2         ─── requires all
```

**Parallelism opportunities**
- After Phase 3: Phases **4**, **6**, and **7** can be developed concurrently (distinct modules).
- Phase **9** can run concurrently with Phases 5–8 once Phases 3–4 land.
- Frontend Phase 8 sub-tasks (8.1 / 8.2 / 8.3) are independently buildable once the API client (7.2) exists.

**Estimated scope: large** (full-stack, multi-tenant, regulated-domain platform with AI, video, payments, and a public API).

---

## Definition of Done (per phase)

1. All tasks in the phase implemented.
2. All unit and integration tests pass; new test scenarios from the phase's Testing sections exist and pass.
3. `ruff check` and `ruff format --check` pass; `mypy --strict` passes for new code.
4. `bandit` reports no high-severity findings (security-relevant phases).
5. `docker compose up` builds and the stack is healthy.
6. The phase's feature works end-to-end against mock providers.
7. New config options documented in `.env.example`.
8. New API endpoints appear in the auto-generated OpenAPI 3.1 spec, and `openapi/notary-platform.json` is regenerated with no drift.
9. Alembic migration(s) created, `upgrade`/`downgrade` verified against a real Postgres (testcontainers).
10. Every state-changing action emits a CloudEvents `audit_log` entry.
11. Tenant isolation verified: no cross-organisation data access in new endpoints.
