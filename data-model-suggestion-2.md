# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Notary Management Platform · Created: 2025-05-25

## Philosophy

This model keeps the session workflow, identity proofing, and financial backbone relational while embedding variable-shape data in JSONB columns. Organisations carry their notaries, credentials, compliance configurations, and integrations as JSONB. Sessions carry their signers, documents, and AI analysis as JSONB.

The notary domain has significant variation by session type: RON sessions require audio-video recording, KBA results, and cover pages; in-person signings require location tracking, mileage, and scan-back workflows; mortgage closings require MISMO SMART Doc compliance and doc-package management. A JSONB hybrid absorbs this variation without nullable columns for session-type-specific fields.

State-by-state RON law variation is the primary schema pressure. Each of the 45+ RON-authorised states specifies different KBA providers, recording requirements, journal formats, fee schedules, and geographic restrictions. Embedding state compliance rules as JSONB on the organisation allows per-state configuration without a separate rules table.

**Best for:** Startups building an MVP, solo notaries wanting simplicity, and platforms targeting both RON and mobile notary workflows where session-type variation is high.

**Trade-offs:**
- (+) ~8 tables — dramatically simpler than the normalized model
- (+) Session-type-specific data (RON recording, in-person mileage, mortgage doc-package) is JSONB
- (+) State compliance rules are JSONB on the organisation — no separate rules table
- (+) Identity proofing and journal entries remain relational for compliance auditing
- (-) Cross-session signer queries require JSONB extraction
- (-) Document classification results embedded in sessions are harder to query across the platform
- (-) Notary credential queries across organisations require JSONB extraction
- (-) Multi-signer session management in JSONB is less structured than a junction table

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ESIGN Act / UETA | Session workflow ensures electronic signatures are logically associated with notarised records |
| NIST SP 800-63 (IAL2) | `identity_proofing` stays relational — each IAL2 component individually auditable |
| MISMO RON Standards V2 | Session structure and credential metadata align with MISMO data model |
| X.509 / IdenTrust | `organisations.notaries[].credentials[]` stores X.509 certificate metadata |
| SOC 2 Type II | Audit log with tamper-evident per-field tracking |
| PCI DSS v4.0 | `sessions.signers[].payment_method` stores processor tokens only |
| CloudEvents | `audit_log` follows CloudEvents attribute naming |

---

## Organisations

```sql
CREATE TABLE organisations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    organisation_type TEXT NOT NULL CHECK (organisation_type IN (
        'signing_service', 'title_company', 'law_firm', 'lender',
        'insurance', 'enterprise', 'solo_notary'
    )),
    owner_email TEXT NOT NULL,
    timezone TEXT NOT NULL DEFAULT 'America/New_York',
    currency TEXT DEFAULT 'USD',
    -- Notaries
    notaries JSONB DEFAULT '[]',
    -- notaries[]: [{id, email, full_name, phone, role, is_active,
    --   bio, photo_path, languages[], specialities[],
    --   home_address{}, service_radius_miles, home_latitude, home_longitude,
    --   availability{},
    --   mileage_rate_cents,
    --   credentials[]: [{id, credential_type, issuing_authority, jurisdiction,
    --     credential_number, effective_date, expiry_date, status,
    --     certificate_issuer, certificate_serial, certificate_fingerprint,
    --     eidas_level, verified_at, document_path}],
    --   ai_completion_rate, ai_avg_session_duration_minutes}]
    -- Compliance rules per state
    compliance_rules JSONB DEFAULT '{}',
    -- compliance_rules: {
    --   "TX": {ron_authorised: true, kba_required: true,
    --     kba_providers: ['experian', 'lexisnexis'],
    --     recording_required: true, recording_retention_years: 10,
    --     journal_retention_years: 10, biometric_required: false,
    --     fee_schedule: {acknowledgement_cents: 500, jurat_cents: 500},
    --     source_citation: "Texas Gov Code §406.101"},
    --   "CA": {...}, ...}
    -- White-label
    white_label_enabled BOOLEAN DEFAULT FALSE,
    branding JSONB DEFAULT '{}',
    -- Storefront
    storefront_slug TEXT UNIQUE,
    storefront_enabled BOOLEAN DEFAULT FALSE,
    -- Certifications
    mismo_certified BOOLEAN DEFAULT FALSE,
    soc2_certified BOOLEAN DEFAULT FALSE,
    -- Integrations
    integrations JSONB DEFAULT '[]',
    -- integrations[]: [{provider, status, oauth_access_token, oauth_refresh_token,
    --   token_expires_at, last_sync_at, config{}}]
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Sessions

```sql
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    session_type TEXT NOT NULL CHECK (session_type IN ('ron', 'in_person', 'ipen')),
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'scheduled', 'identity_proofing', 'in_progress',
        'signing', 'completed', 'cancelled', 'failed'
    )) DEFAULT 'draft',
    notary_id TEXT NOT NULL,              -- references organisations.notaries[].id
    notary_name TEXT,
    -- Signers
    signers JSONB DEFAULT '[]',
    -- signers[]: [{id, signer_id, full_name, email, phone, role, status,
    --   state, address{}, invited_at, joined_at, completed_at,
    --   payment_method: {processor_token, last_four, brand}}]
    -- Scheduling
    scheduled_at TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    duration_minutes INT,
    -- Location (in-person)
    location JSONB,
    -- location: {address{}, latitude, longitude, mileage_miles, mileage_amount_cents}
    -- Compliance
    signer_state TEXT NOT NULL,
    compliance_validated BOOLEAN DEFAULT FALSE,
    compliance_validation_at TIMESTAMPTZ,
    compliance_issues JSONB,
    -- RON session data
    ron_data JSONB,
    -- ron_data: {video_room_id, recording_path, recording_duration_seconds,
    --   cover_page_generated, cover_page_path}
    -- Documents
    documents JSONB DEFAULT '[]',
    -- documents[]: [{id, original_filename, document_type, ai_classified,
    --   ai_classification_confidence, notarisation_type,
    --   completeness_check{}, original_path, signed_path,
    --   mismo_smart_doc, page_count, seal_applied, seal_applied_at}]
    -- Order reference (signing-service dispatch)
    order_id UUID REFERENCES orders(id),
    -- AI
    ai_document_classified BOOLEAN DEFAULT FALSE,
    ai_audit_summary TEXT,
    ai_fraud_score NUMERIC(5,2),
    ai_fraud_flags JSONB,
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_sessions_org ON sessions(organisation_id, status);
CREATE INDEX idx_sessions_notary ON sessions(notary_id, scheduled_at);
CREATE INDEX idx_sessions_status ON sessions(status, scheduled_at);
CREATE INDEX idx_sessions_signer_state ON sessions(signer_state);
CREATE INDEX idx_sessions_signers ON sessions USING GIN (signers);
```

### Example: Find Sessions by Signer Email

```sql
SELECT id, session_type, status, scheduled_at, notary_name
FROM sessions
WHERE organisation_id = :org_id
  AND signers @> '[{"email": "jane@example.com"}]'::jsonb
ORDER BY scheduled_at DESC;
```

---

## Identity Proofing

```sql
CREATE TABLE identity_proofing (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES sessions(id),
    signer_id TEXT NOT NULL,              -- references sessions.signers[].id
    signer_name TEXT NOT NULL,
    -- IAL2 components
    document_type TEXT CHECK (document_type IN (
        'drivers_licence', 'passport', 'state_id', 'military_id', 'other'
    )),
    document_scan_result TEXT CHECK (document_scan_result IN ('pass', 'fail', 'manual_review')),
    document_scan_provider TEXT,
    document_scan_reference TEXT,
    -- KBA
    kba_provider TEXT,
    kba_questions_count INT,
    kba_correct_count INT,
    kba_result TEXT CHECK (kba_result IN ('pass', 'fail', 'not_required')),
    kba_reference TEXT,
    -- Biometric liveness
    liveness_provider TEXT,
    liveness_result TEXT CHECK (liveness_result IN ('pass', 'fail', 'not_required')),
    liveness_confidence NUMERIC(5,2),
    liveness_reference TEXT,
    -- Overall
    overall_result TEXT NOT NULL CHECK (overall_result IN ('pass', 'fail', 'manual_review')),
    ial_level TEXT CHECK (ial_level IN ('IAL1', 'IAL2', 'IAL3')),
    -- AI fraud detection
    ai_fraud_score NUMERIC(5,2),
    ai_fraud_indicators JSONB,
    proofed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_proofing_session ON identity_proofing(session_id);
CREATE INDEX idx_proofing_result ON identity_proofing(overall_result);
```

---

## Journal Entries

```sql
CREATE TABLE journal_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    notary_id TEXT NOT NULL,              -- references organisations.notaries[].id
    session_id UUID NOT NULL REFERENCES sessions(id),
    journal_number BIGINT NOT NULL,
    entry_date DATE NOT NULL,
    entry_time TIME NOT NULL,
    signer_name TEXT NOT NULL,
    signer_address TEXT,
    identification_type TEXT NOT NULL,
    identification_details TEXT,
    document_type TEXT NOT NULL,
    document_date DATE,
    notarisation_type TEXT NOT NULL,
    fee_cents BIGINT DEFAULT 0,
    session_type TEXT NOT NULL,
    signer_state TEXT NOT NULL,
    witness_name TEXT,
    witness_address TEXT,
    ai_populated BOOLEAN DEFAULT FALSE,
    recording_reference TEXT,
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, notary_id, journal_number)
);
CREATE INDEX idx_journal_org ON journal_entries(organisation_id);
CREATE INDEX idx_journal_notary ON journal_entries(notary_id, entry_date);
CREATE INDEX idx_journal_session ON journal_entries(session_id);
```

---

## Orders (Signing-Agent Dispatch)

```sql
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    order_number TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN (
        'received', 'dispatched', 'accepted', 'scheduled', 'in_progress',
        'docs_returned', 'completed', 'cancelled'
    )) DEFAULT 'received',
    -- Client
    client JSONB NOT NULL,
    -- client: {name, email, phone, company}
    -- Signing details
    signing_type TEXT NOT NULL CHECK (signing_type IN (
        'loan_closing', 'refinance', 'reverse_mortgage', 'heloc',
        'general_notary', 'apostille', 'other'
    )),
    signing_address JSONB,
    signing_date DATE,
    signing_time TIME,
    -- Assignment
    assigned_notary_id TEXT,
    ai_recommended_notary_id TEXT,
    ai_assignment_score NUMERIC(5,2),
    ai_assignment_factors JSONB,
    accepted_fee_cents BIGINT,
    -- Mileage
    mileage JSONB,
    -- mileage: {miles, amount_cents, calculated_at}
    -- Documents
    doc_package_path TEXT,
    scan_back_required BOOLEAN DEFAULT TRUE,
    scan_back_path TEXT,
    scan_back_at TIMESTAMPTZ,
    shipping JSONB,
    -- shipping: {tracking, carrier, shipped_at, delivered_at}
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, order_number)
);
CREATE INDEX idx_orders_org ON orders(organisation_id, status);
CREATE INDEX idx_orders_notary ON orders(assigned_notary_id);
CREATE INDEX idx_orders_date ON orders(signing_date);
```

---

## Invoices

```sql
CREATE TABLE invoices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    invoice_number TEXT NOT NULL,
    session_id UUID REFERENCES sessions(id),
    order_id UUID REFERENCES orders(id),
    client_name TEXT,
    client_email TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'sent', 'paid', 'past_due', 'void', 'refunded'
    )) DEFAULT 'draft',
    -- Line items
    line_items JSONB DEFAULT '[]',
    -- line_items[]: [{description, fee_type, quantity, unit_price_cents, total_cents}]
    subtotal_cents BIGINT NOT NULL,
    tax_cents BIGINT DEFAULT 0,
    mileage_cents BIGINT DEFAULT 0,
    total_cents BIGINT NOT NULL,
    due_date DATE,
    paid_at TIMESTAMPTZ,
    -- Payments
    payments JSONB DEFAULT '[]',
    -- payments[]: [{id, amount_cents, payment_method, status, processor_reference, paid_at}]
    payment_link_token TEXT,
    processor_reference TEXT,
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, invoice_number)
);
CREATE INDEX idx_invoices_org ON invoices(organisation_id, status);
CREATE INDEX idx_invoices_session ON invoices(session_id);
CREATE INDEX idx_invoices_order ON invoices(order_id);
```

---

## Audit Log

```sql
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL,
    ce_source TEXT NOT NULL,
    ce_type TEXT NOT NULL,
    ce_time TIMESTAMPTZ NOT NULL DEFAULT now(),
    ce_specversion TEXT NOT NULL DEFAULT '1.0',
    actor_type TEXT NOT NULL CHECK (actor_type IN ('notary', 'signer', 'admin', 'system', 'ai')),
    actor_id UUID,
    actor_ip INET,
    resource_type TEXT NOT NULL,
    resource_id UUID,
    action TEXT NOT NULL,
    detail JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (ce_time);

CREATE INDEX idx_audit_org_time ON audit_log(organisation_id, ce_time);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisations | 1 | organisations (notaries, credentials, compliance rules, integrations embedded) |
| Sessions | 1 | sessions (signers, documents, RON data, location embedded) |
| Identity Proofing | 1 | identity_proofing (relational — IAL2 compliance anchor) |
| Journal | 1 | journal_entries (relational — state-mandated sequential format) |
| Orders | 1 | orders (client, mileage, shipping embedded) |
| Billing | 1 | invoices (line items and payments embedded) |
| Audit | 1 | audit_log (partitioned) |
| **Total** | **7** | |

---

## Key Design Decisions

1. **Identity proofing stays relational** — NIST SP 800-63 IAL2 compliance requires document verification, KBA, and biometric liveness results to be individually auditable. SOC 2 Type II auditors need to query "show me all sessions where KBA failed but the session was completed anyway." This must be a simple indexed query, not JSONB extraction.

2. **Journal entries stay relational** — state RON statutes mandate sequential, tamper-evident notary journals. A relational table with `UNIQUE (organisation_id, notary_id, journal_number)` enforces sequential ordering. The journal is the notary's legal record — it must be queryable by date range, signer name, and document type for regulatory export.

3. **Signers embedded on sessions** — signers are always accessed in the context of a session. The notary opens a session and sees all participants with their identity proofing status and signing progress. Multi-signer sessions are common in mortgage closings — the JSONB array models this naturally without a junction table.

4. **Documents embedded on sessions** — documents are uploaded and classified per-session. AI classification results, notarisation type, and completeness checks are session-scoped. Embedding avoids a separate table for what is always read as a set within a session context.

5. **Compliance rules as JSONB on organisations** — each organisation configures compliance rules for the states it operates in. The JSONB structure mirrors the per-state rule hierarchy (KBA providers, recording requirements, fee schedules). When a state updates its law, the organisation's `compliance_rules` JSONB is updated — simpler than maintaining a separate rules table for small deployments.

6. **Notary credentials embedded on organisations** — notaries and their multi-jurisdiction credentials are business configuration. A solo notary has 1-3 credentials; a signing service has 10-50 notaries with 2-5 credentials each. Embedding them keeps the organisation record self-contained for profile rendering and credential validation.

7. **RON-specific data as JSONB** — `sessions.ron_data` contains video room ID, recording path, duration, and cover page status. This avoids nullable columns on sessions for data that only applies to RON sessions. In-person sessions use `sessions.location` JSONB for address and mileage data instead.

8. **Orders with embedded client and mileage** — signing-agent orders are self-contained work items. The client (title company/lender), mileage calculation, and shipping details are embedded because they're always read and written as a unit. The order flows into a session when the signing occurs.

9. **Invoices with embedded line items and payments** — invoices are the financial record for sessions or orders. Line items and payments are embedded because they're always created and read as a set at billing time. Mileage cents are broken out as a top-level field for tax reporting.

10. **Storefront and white-label on organisations** — `storefront_slug` enables direct-booking URLs for notary storefronts. `white_label_enabled` and `branding` JSONB support enterprise customers operating private notary pools under their own brand — two distinct go-to-market patterns served by the same schema.
