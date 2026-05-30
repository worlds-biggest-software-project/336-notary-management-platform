# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Notary Management Platform · Created: 2025-05-25

## Philosophy

Every state change — session created, signer invited, identity proofed, document uploaded, seal applied, journal entry recorded, payment processed — is an immutable event. The `event_store` is the single source of truth; relational read models are materialised projections rebuilt from the event stream.

The notary domain is exceptionally well-suited to event sourcing because the entire business value proposition is the audit trail. A notarised document's legal weight depends on proving that specific procedural steps occurred in the correct order: the signer's identity was verified, the document was presented, the notary witnessed the signing, and the seal was applied. In a normalized model, the audit trail is a secondary concern. In an event-sourced model, the audit trail IS the primary data.

Identity proofing is naturally event-based: document scan → KBA challenge → KBA result → liveness check → liveness result → overall determination. Each step is a discrete event with its own provider, reference ID, and result. Cross-session fraud detection replays identity proofing events to find patterns: the same document appearing across multiple sessions, the same KBA answers from different signers, coordinated booking from the same IP address.

RON session compliance is provable from event replay: given a signer's state, the system can replay the session's event stream and verify that every required step (KBA, recording, journal entry, cover page) was completed in the mandated order. This is exactly what SOC 2 Type II auditors and state regulatory boards need.

**Best for:** Platforms targeting MISMO RON certification and SOC 2 Type II compliance, enterprise deployments where the audit trail is the product, and multi-organisation platforms where cross-session fraud detection is a differentiator.

**Trade-offs:**
- (+) Complete session history — every procedural step preserved as an immutable event
- (+) RON compliance provable from event replay — auditors read the stream directly
- (+) Cross-session fraud detection consumes raw event sequences
- (+) Read models can be rebuilt or reshaped for new compliance frameworks without migrating data
- (+) Journal entries are materialised from events — auto-population is native, not bolted on
- (-) Higher write amplification — every identity proofing step writes to event store + updates read models
- (-) Eventual consistency between event store and read models
- (-) Session volume is moderate (~500-5,000/year for a signing service); event sourcing overhead may exceed benefit for solo notaries
- (-) More complex application code for a domain where operators are often non-technical

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ESIGN Act / UETA | Session events prove electronic signatures are logically associated with notarised records |
| NIST SP 800-63 (IAL2) | Identity proofing events capture each IAL2 component with provider and result |
| MISMO RON Standards V2 | Session event stream aligns with MISMO audit trail requirements |
| X.509 / IdenTrust | `notary.credential_updated` events capture X.509 certificate lifecycle |
| SOC 2 Type II | Event store IS the audit trail — tamper-evident by design |
| WebRTC | `session.recording_started` / `session.recording_completed` events capture video lifecycle |
| eIDAS (EU) | `notary.credential_updated` events support qualified certificate classification |
| PCI DSS v4.0 | Payment events store processor tokens only |
| CloudEvents | Every event follows CloudEvents attribute naming |

---

## Event Infrastructure

```sql
CREATE TABLE event_store (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type TEXT NOT NULL,
    stream_id UUID NOT NULL,
    event_type TEXT NOT NULL,
    event_version INT NOT NULL,
    payload JSONB NOT NULL,
    metadata JSONB DEFAULT '{}',
    -- CloudEvents
    ce_source TEXT NOT NULL,
    ce_type TEXT NOT NULL,
    ce_time TIMESTAMPTZ NOT NULL DEFAULT now(),
    ce_specversion TEXT NOT NULL DEFAULT '1.0',
    -- Actor
    actor_type TEXT NOT NULL CHECK (actor_type IN ('notary', 'signer', 'admin', 'system', 'ai')),
    actor_id UUID,
    organisation_id UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_type, stream_id, event_version)
) PARTITION BY RANGE (ce_time);

CREATE INDEX idx_events_stream ON event_store(stream_type, stream_id, event_version);
CREATE INDEX idx_events_org ON event_store(organisation_id, ce_time);
CREATE INDEX idx_events_type ON event_store(event_type, ce_time);
CREATE INDEX idx_events_actor ON event_store(actor_id, ce_time);

-- Stream Types:
--   'session'     — created, scheduled, started, signer_joined, compliance_validated,
--                    recording_started, recording_completed, completed, cancelled, failed
--   'identity'    — document_scanned, kba_challenged, kba_answered, liveness_checked,
--                    overall_determined, fraud_flagged
--   'document'    — uploaded, classified, completeness_checked, signed, seal_applied,
--                    cover_page_generated
--   'journal'     — entry_created, entry_amended
--   'order'       — received, dispatched, accepted, scheduled, in_progress,
--                    docs_returned, completed, cancelled
--   'notary'      — registered, credential_updated, credential_expired, availability_set,
--                    profile_updated
--   'payment'     — invoice_created, payment_link_sent, payment_received, payment_failed,
--                    refunded
--   'signer'      — registered, profile_updated, portal_accessed
--   'compliance'  — rule_updated, session_validated, session_flagged
--   'ai'          — document_classified, fraud_detected, dispatch_recommended,
--                    journal_populated, audit_summarised, compliance_checked

-- Example Events:
-- {stream_type: 'session', event_type: 'session.created', payload: {session_type, notary_id, notary_name, signer_state, scheduled_at}}
-- {stream_type: 'session', event_type: 'session.signer_joined', payload: {signer_id, signer_name, role, joined_at, ip_address, user_agent}}
-- {stream_type: 'identity', event_type: 'identity.document_scanned', payload: {session_id, signer_id, document_type, provider, result, reference, scan_data{}}}
-- {stream_type: 'identity', event_type: 'identity.kba_answered', payload: {session_id, signer_id, provider, questions_count, correct_count, result, reference}}
-- {stream_type: 'identity', event_type: 'identity.liveness_checked', payload: {session_id, signer_id, provider, result, confidence, reference}}
-- {stream_type: 'identity', event_type: 'identity.overall_determined', payload: {session_id, signer_id, overall_result, ial_level, components_summary{}}}
-- {stream_type: 'document', event_type: 'document.classified', payload: {session_id, document_id, original_filename, document_type, notarisation_type, confidence, completeness_check{}}}
-- {stream_type: 'document', event_type: 'document.seal_applied', payload: {session_id, document_id, notary_id, certificate_serial, seal_hash, signed_path}}
-- {stream_type: 'order', event_type: 'order.dispatched', payload: {notary_id, notary_name, signing_type, signing_address{}, fee_cents, mileage_miles, ai_recommended}}
-- {stream_type: 'ai', event_type: 'ai.fraud_detected', payload: {session_id, signer_id, fraud_type, description, indicators[], confidence, related_sessions[]}}
-- {stream_type: 'ai', event_type: 'ai.dispatch_recommended', payload: {order_id, recommended_notary_id, score, factors{geo_distance_miles, credential_match, completion_rate, availability}}}
-- {stream_type: 'ai', event_type: 'ai.journal_populated', payload: {session_id, journal_entries[], fields_extracted[], confidence}}

CREATE TABLE stream_snapshots (
    stream_type TEXT NOT NULL,
    stream_id UUID NOT NULL,
    snapshot_version INT NOT NULL,
    state JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_type, stream_id, snapshot_version)
);

CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_event_id UUID NOT NULL,
    last_event_time TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Read Models

### Sessions

```sql
CREATE TABLE rm_sessions (
    id UUID NOT NULL,
    organisation_id UUID NOT NULL,
    session_type TEXT NOT NULL,
    status TEXT NOT NULL,
    notary_id TEXT,
    notary_name TEXT,
    signer_state TEXT NOT NULL,
    -- Signers (materialised from session + identity events)
    signers JSONB DEFAULT '[]',
    -- signers[]: [{id, name, email, role, status,
    --   identity_proofing: {document_result, kba_result, liveness_result,
    --     overall_result, ial_level, fraud_score}}]
    -- Schedule
    scheduled_at TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    duration_minutes INT,
    -- Documents (materialised from document events)
    documents JSONB DEFAULT '[]',
    -- documents[]: [{id, filename, document_type, notarisation_type,
    --   completeness_status, seal_applied, ai_classified}]
    documents_count INT DEFAULT 0,
    documents_sealed INT DEFAULT 0,
    -- Compliance
    compliance_validated BOOLEAN DEFAULT FALSE,
    compliance_issues JSONB,
    -- RON data
    recording_path TEXT,
    recording_duration_seconds INT,
    cover_page_path TEXT,
    -- Location (in-person)
    location JSONB,
    -- Order reference
    order_id UUID,
    -- Journal
    journal_entries_count INT DEFAULT 0,
    -- Financial
    invoice_id UUID,
    total_cents BIGINT,
    payment_status TEXT,
    -- AI
    ai_fraud_score NUMERIC(5,2),
    ai_fraud_flags JSONB,
    ai_audit_summary TEXT,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (id)
);
CREATE INDEX idx_rm_sessions_org ON rm_sessions(organisation_id, status);
CREATE INDEX idx_rm_sessions_notary ON rm_sessions(notary_id, scheduled_at);
CREATE INDEX idx_rm_sessions_state ON rm_sessions(signer_state);
CREATE INDEX idx_rm_sessions_fraud ON rm_sessions(ai_fraud_score) WHERE ai_fraud_score IS NOT NULL;
```

### Notary Dashboard

```sql
CREATE TABLE rm_notary_dashboard (
    organisation_id UUID NOT NULL,
    notary_id TEXT NOT NULL,
    notary_name TEXT,
    period_date DATE NOT NULL,
    -- Sessions
    sessions_completed INT DEFAULT 0,
    sessions_cancelled INT DEFAULT 0,
    ron_sessions INT DEFAULT 0,
    in_person_sessions INT DEFAULT 0,
    total_documents_notarised INT DEFAULT 0,
    -- Identity proofing
    proofing_pass_count INT DEFAULT 0,
    proofing_fail_count INT DEFAULT 0,
    -- Schedule
    sessions_scheduled JSONB DEFAULT '[]',
    -- sessions_scheduled[]: [{id, session_type, signer_name, scheduled_at,
    --   signer_state, status}]
    orders_pending JSONB DEFAULT '[]',
    -- orders_pending[]: [{id, order_number, signing_type, signing_date,
    --   client_name, status}]
    -- Financial
    revenue_today_cents BIGINT DEFAULT 0,
    revenue_mtd_cents BIGINT DEFAULT 0,
    mileage_mtd_miles NUMERIC(8,1) DEFAULT 0,
    mileage_mtd_cents BIGINT DEFAULT 0,
    outstanding_invoices_cents BIGINT DEFAULT 0,
    -- Credentials
    credentials_expiring_30_days JSONB DEFAULT '[]',
    -- credentials_expiring_30_days[]: [{type, jurisdiction, expiry_date}]
    -- Journal
    journal_entries_today INT DEFAULT 0,
    total_journal_entries INT DEFAULT 0,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organisation_id, notary_id, period_date)
);
```

### Revenue

```sql
CREATE TABLE rm_revenue (
    organisation_id UUID NOT NULL,
    period_date DATE NOT NULL,
    -- Session revenue
    ron_revenue_cents BIGINT DEFAULT 0,
    in_person_revenue_cents BIGINT DEFAULT 0,
    total_revenue_cents BIGINT DEFAULT 0,
    -- By signing type
    loan_closing_revenue_cents BIGINT DEFAULT 0,
    general_notary_revenue_cents BIGINT DEFAULT 0,
    other_revenue_cents BIGINT DEFAULT 0,
    -- Mileage
    total_mileage_miles NUMERIC(8,1) DEFAULT 0,
    total_mileage_cents BIGINT DEFAULT 0,
    -- Payments
    payments_received_cents BIGINT DEFAULT 0,
    payments_failed INT DEFAULT 0,
    outstanding_cents BIGINT DEFAULT 0,
    -- Volume
    sessions_completed INT DEFAULT 0,
    orders_completed INT DEFAULT 0,
    documents_notarised INT DEFAULT 0,
    -- Per-notary breakdown
    notary_revenue JSONB DEFAULT '[]',
    -- notary_revenue[]: [{notary_id, name, sessions, revenue_cents, mileage_cents}]
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organisation_id, period_date)
);
```

### Compliance

```sql
CREATE TABLE rm_compliance (
    organisation_id UUID NOT NULL,
    period_date DATE NOT NULL,
    -- Identity proofing
    total_proofing_attempts INT DEFAULT 0,
    proofing_pass_rate NUMERIC(5,2),
    proofing_failures_by_component JSONB DEFAULT '{}',
    -- proofing_failures_by_component: {document_scan: 3, kba: 7, liveness: 1}
    -- Fraud
    fraud_alerts INT DEFAULT 0,
    fraud_alerts_by_type JSONB DEFAULT '{}',
    -- fraud_alerts_by_type: {identity_reuse: 2, coordinated_booking: 1, document_fraud: 0}
    high_risk_sessions JSONB DEFAULT '[]',
    -- high_risk_sessions[]: [{session_id, signer_name, fraud_type, score, date}]
    -- Credential status
    active_credentials INT DEFAULT 0,
    expiring_30_days INT DEFAULT 0,
    expired_credentials INT DEFAULT 0,
    -- Journal compliance
    sessions_with_journal INT DEFAULT 0,
    sessions_missing_journal INT DEFAULT 0,
    -- State coverage
    states_covered INT DEFAULT 0,
    sessions_by_state JSONB DEFAULT '{}',
    -- sessions_by_state: {"TX": 45, "CA": 23, "FL": 12}
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organisation_id, period_date)
);
```

### Organisation Dashboard

```sql
CREATE TABLE rm_org_dashboard (
    organisation_id UUID NOT NULL,
    period_date DATE NOT NULL,
    -- Sessions
    active_sessions INT DEFAULT 0,
    sessions_today INT DEFAULT 0,
    sessions_this_week INT DEFAULT 0,
    sessions_mtd INT DEFAULT 0,
    avg_session_duration_minutes INT,
    -- Orders
    orders_pending INT DEFAULT 0,
    orders_completed_this_week INT DEFAULT 0,
    avg_order_completion_hours NUMERIC(5,1),
    -- Revenue
    revenue_mtd_cents BIGINT DEFAULT 0,
    revenue_target_cents BIGINT DEFAULT 0,
    outstanding_invoices_cents BIGINT DEFAULT 0,
    -- Notaries
    active_notaries INT DEFAULT 0,
    notaries_available_today INT DEFAULT 0,
    credential_alerts INT DEFAULT 0,
    -- Compliance
    fraud_alerts_pending INT DEFAULT 0,
    compliance_score NUMERIC(5,2),
    -- AI
    ai_documents_classified INT DEFAULT 0,
    ai_journals_populated INT DEFAULT 0,
    ai_fraud_detections INT DEFAULT 0,
    ai_dispatches_recommended INT DEFAULT 0,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (organisation_id, period_date)
);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Model: Sessions | 1 | rm_sessions (signers, documents, compliance, financials, AI) |
| Read Model: Notary | 1 | rm_notary_dashboard (daily schedule, revenue, credentials, journal) |
| Read Model: Revenue | 1 | rm_revenue (daily financial aggregation with per-notary breakdown) |
| Read Model: Compliance | 1 | rm_compliance (daily proofing, fraud, credentials, journal, state coverage) |
| Read Model: Dashboard | 1 | rm_org_dashboard (daily KPIs) |
| **Total** | **8** | 3 infrastructure + 5 read models |

---

## Key Design Decisions

1. **Identity proofing as events** — every document scan, KBA challenge/answer, and liveness check is a separate event. Replaying the identity stream for a session produces the complete IAL2 verification chain. SOC 2 auditors get exactly what they need: the ordered sequence of verification steps with timestamps, providers, and results. Cross-session fraud detection consumes these events to find patterns (same document across sessions, same KBA answers from different signers).

2. **Session compliance from event replay** — given a signer's state, the compliance validator replays the session's event stream and checks that every required step was completed. A `compliance.session_validated` event records the result. If a state changes its RON law (e.g., adds a biometric requirement), existing sessions can be re-validated by replaying their events against the new rules — something impossible with a mutable compliance status flag.

3. **AI fraud detection from cross-session events** — the AI fraud engine analyses identity proofing events across all sessions to detect coordinated patterns: the same document image appearing in multiple sessions, the same KBA reference IDs from different signers, clusters of sessions from the same IP address. `ai.fraud_detected` events are emitted with the fraud type, indicators, confidence, and related session IDs. The `rm_compliance` read model surfaces these alerts.

4. **Journal entries materialised from events** — `journal.entry_created` events are auto-generated from session completion events (signer name from identity events, document type from document events, timestamps from session events). The `ai.journal_populated` event captures which fields were AI-extracted and at what confidence. The read model can produce state-compliant journal exports by replaying journal events in sequence.

5. **Document classification as events** — `document.uploaded` → `document.classified` → `document.completeness_checked` → `document.signed` → `document.seal_applied` events capture the full document lifecycle. The AI classification event includes the document type, notarisation type, and confidence. If the AI model improves, documents can be reclassified by replaying upload events through the new model.

6. **Signing-agent dispatch from order events** — `order.received` → `order.dispatched` → `order.accepted` → `order.completed` events capture the dispatch lifecycle. `ai.dispatch_recommended` events include the recommended notary, score, and decision factors (geographic distance, credential match, completion rate). The dispatch algorithm can be improved by analysing historical dispatch and completion events.

7. **Credential lifecycle as events** — `notary.credential_updated` events capture every credential change: new commission, RON authorisation, digital certificate renewal, E&O insurance update. The `rm_notary_dashboard` and `rm_compliance` read models materialise current credential status. Credential expiry alerts are computed by querying events for credentials without a subsequent renewal event.

8. **Revenue as a daily projection** — `rm_revenue` aggregates all payment events by day across RON sessions, in-person signings, and mileage charges. Per-notary breakdowns enable payroll and commission calculations. Mileage tracking from order events feeds IRS-aligned tax reporting.

9. **Compliance dashboard as a dedicated read model** — `rm_compliance` aggregates identity proofing pass/fail rates, fraud alerts by type, credential status, journal compliance, and per-state session distribution. This separation ensures compliance visibility regardless of business metric filtering — critical for SOC 2 Type II continuous monitoring.

10. **GDPR-aware crypto-shredding** — for European deployments (eIDAS mode), when a signer exercises their right to erasure, a `signer.data_shredded` event replaces PII in previous events with tombstone markers. The event structure (timestamps, verification steps, document types) is preserved for compliance analytics while individual identity is removed.
