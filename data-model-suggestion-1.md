# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Notary Management Platform · Created: 2025-05-25

## Philosophy

This model gives every notarization domain concept its own table with explicit foreign keys. The operational lifecycle flows through: organisations/notaries → signers → sessions (RON or in-person) → identity proofing → documents → journal entries → signatures/seals → recordings → invoices. Each table enforces referential integrity across the notarization pipeline.

The notary domain centres on two parallel workflows: Remote Online Notarization (RON) sessions with audio-video recording and identity proofing, and mobile notary (in-person) dispatching with signing-agent order management. A normalized model makes the relationships explicit: a session has one or more signers, each signer undergoes identity proofing, the session produces journal entries and signed documents, and the financial lifecycle tracks from order through invoicing.

Multi-jurisdiction compliance is the most complex dimension. 45+ US states each have distinct RON statutes specifying KBA requirements, journal format, recording retention periods, and geographic restrictions. A dedicated compliance rules table allows data-driven state validation without code changes.

**Best for:** Enterprise platforms serving mortgage lenders and title companies needing MISMO RON certification, multi-notary signing services requiring audit-grade compliance documentation, and platforms targeting SOC 2 Type II certification where per-field audit trails matter.

**Trade-offs:**
- (+) Full referential integrity across session-signer-document-journal chain
- (+) Identity proofing results are individually queryable for compliance audits
- (+) Journal entries are a dedicated table matching state-mandated sequential format
- (+) Multi-jurisdiction compliance rules are data-driven, not hard-coded
- (+) Signing-agent dispatch and RON sessions share the same financial and signer models
- (-) ~23 tables is complex for a solo notary running 10 sessions/week
- (-) Multi-signer, multi-notary sessions require junction-style relationships
- (-) State compliance rules table needs ongoing maintenance as laws change

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ESIGN Act / UETA | Session workflow ensures electronic signatures are logically associated with notarised records |
| NIST SP 800-63 (IAL2) | `identity_proofing` table captures document verification + KBA + liveness at IAL2 level |
| MISMO RON Standards V2 | Session structure, audit trail, and credential storage align with MISMO data model |
| X.509 / IdenTrust | `notary_credentials.digital_certificate` stores X.509 certificate metadata |
| SOC 2 Type II | Tamper-evident audit log with per-field change tracking |
| WebRTC | `sessions.recording_path` stores WebRTC session recordings |
| eIDAS (EU) | `notary_credentials.eidas_level` supports qualified electronic signature classification |
| PCI DSS v4.0 | `payment_methods` stores processor tokens only |
| CloudEvents | `audit_log` follows CloudEvents attribute naming |

---

## Organisations & Notaries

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
    -- White-label
    white_label_enabled BOOLEAN DEFAULT FALSE,
    branding JSONB DEFAULT '{}',
    -- Storefront
    storefront_slug TEXT UNIQUE,
    storefront_enabled BOOLEAN DEFAULT FALSE,
    -- Compliance
    mismo_certified BOOLEAN DEFAULT FALSE,
    soc2_certified BOOLEAN DEFAULT FALSE,
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE notaries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    email TEXT NOT NULL,
    full_name TEXT NOT NULL,
    phone TEXT,
    role TEXT NOT NULL CHECK (role IN (
        'owner', 'notary', 'signing_agent', 'admin', 'dispatcher'
    )),
    is_active BOOLEAN DEFAULT TRUE,
    -- Profile
    bio TEXT,
    photo_path TEXT,
    languages TEXT[] DEFAULT '{}',
    specialities TEXT[] DEFAULT '{}',
    -- Location (for mobile notary dispatch)
    home_address JSONB,
    service_radius_miles INT,
    home_latitude NUMERIC(9,6),
    home_longitude NUMERIC(9,6),
    -- Scheduling
    availability JSONB DEFAULT '{}',
    -- availability: {monday: [{start, end}], tuesday: [{start, end}], ...}
    -- Mileage
    mileage_rate_cents INT DEFAULT 67,     -- IRS standard rate
    -- AI
    ai_completion_rate NUMERIC(5,2),
    ai_avg_session_duration_minutes INT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, email)
);
CREATE INDEX idx_notaries_org ON notaries(organisation_id);
CREATE INDEX idx_notaries_location ON notaries(home_latitude, home_longitude) WHERE is_active = TRUE;
CREATE INDEX idx_notaries_specialities ON notaries USING GIN (specialities);

CREATE TABLE notary_credentials (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notary_id UUID NOT NULL REFERENCES notaries(id),
    credential_type TEXT NOT NULL CHECK (credential_type IN (
        'notary_commission', 'ron_authorisation', 'signing_agent_certification',
        'nna_certification', 'e_and_o_insurance', 'background_check',
        'digital_certificate', 'state_bond'
    )),
    issuing_authority TEXT NOT NULL,
    jurisdiction TEXT NOT NULL,
    credential_number TEXT,
    effective_date DATE,
    expiry_date DATE,
    status TEXT NOT NULL CHECK (status IN ('active', 'pending', 'expired', 'suspended', 'revoked')) DEFAULT 'pending',
    -- Digital certificate (X.509)
    certificate_issuer TEXT,
    certificate_serial TEXT,
    certificate_fingerprint TEXT,
    -- eIDAS level (for EU deployments)
    eidas_level TEXT CHECK (eidas_level IN ('simple', 'advanced', 'qualified')),
    verified_at TIMESTAMPTZ,
    verified_by TEXT,
    document_path TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_credentials_notary ON notary_credentials(notary_id);
CREATE INDEX idx_credentials_expiry ON notary_credentials(expiry_date) WHERE status = 'active';
CREATE INDEX idx_credentials_jurisdiction ON notary_credentials(jurisdiction, credential_type);
```

---

## Signers

```sql
CREATE TABLE signers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    email TEXT,
    full_name TEXT NOT NULL,
    phone TEXT,
    -- Address
    address JSONB,
    state TEXT,
    -- Portal access
    portal_enabled BOOLEAN DEFAULT FALSE,
    portal_last_login TIMESTAMPTZ,
    tags TEXT[] DEFAULT '{}',
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_signers_org ON signers(organisation_id);
CREATE INDEX idx_signers_email ON signers(email) WHERE email IS NOT NULL;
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
    -- Notary
    notary_id UUID REFERENCES notaries(id),
    -- Scheduling
    scheduled_at TIMESTAMPTZ,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    duration_minutes INT,
    -- Location (in-person)
    location_address JSONB,
    location_latitude NUMERIC(9,6),
    location_longitude NUMERIC(9,6),
    -- RON session
    video_room_id TEXT,
    recording_path TEXT,
    recording_duration_seconds INT,
    -- Compliance
    signer_state TEXT NOT NULL,           -- state law governing this session
    compliance_validated BOOLEAN DEFAULT FALSE,
    compliance_validation_at TIMESTAMPTZ,
    compliance_issues JSONB,
    -- Cover page
    cover_page_generated BOOLEAN DEFAULT FALSE,
    cover_page_path TEXT,
    -- Order reference (for signing-service dispatch)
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

CREATE TABLE session_signers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES sessions(id),
    signer_id UUID NOT NULL REFERENCES signers(id),
    role TEXT NOT NULL CHECK (role IN ('signer', 'witness', 'co_notary')),
    status TEXT NOT NULL CHECK (status IN (
        'invited', 'identity_proofing', 'proofed', 'signing',
        'signed', 'declined', 'failed'
    )) DEFAULT 'invited',
    invited_at TIMESTAMPTZ,
    joined_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_session_signers_session ON session_signers(session_id);
CREATE INDEX idx_session_signers_signer ON session_signers(signer_id);
```

---

## Identity Proofing

```sql
CREATE TABLE identity_proofing (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES sessions(id),
    signer_id UUID NOT NULL REFERENCES signers(id),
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
CREATE INDEX idx_proofing_signer ON identity_proofing(signer_id);
CREATE INDEX idx_proofing_result ON identity_proofing(overall_result);
```

---

## Documents

```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES sessions(id),
    original_filename TEXT NOT NULL,
    document_type TEXT,                    -- AI-classified: 'deed', 'power_of_attorney', 'affidavit', etc.
    ai_classified BOOLEAN DEFAULT FALSE,
    ai_classification_confidence NUMERIC(5,2),
    -- Notarisation requirements (AI-surfaced)
    notarisation_type TEXT CHECK (notarisation_type IN (
        'acknowledgement', 'jurat', 'oath', 'copy_certification', 'other'
    )),
    completeness_check JSONB,
    -- completeness_check: {is_complete, missing_fields[], warnings[]}
    -- Storage
    original_path TEXT NOT NULL,
    signed_path TEXT,
    -- MISMO SMART Doc
    mismo_smart_doc BOOLEAN DEFAULT FALSE,
    page_count INT,
    file_size_bytes BIGINT,
    mime_type TEXT,
    -- Seal and signature
    seal_applied BOOLEAN DEFAULT FALSE,
    seal_applied_at TIMESTAMPTZ,
    sort_order INT DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_documents_session ON documents(session_id);
CREATE INDEX idx_documents_type ON documents(document_type);
```

---

## Journal Entries

```sql
CREATE TABLE journal_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    notary_id UUID NOT NULL REFERENCES notaries(id),
    session_id UUID NOT NULL REFERENCES sessions(id),
    -- Sequential journal number per notary
    journal_number BIGINT NOT NULL,
    -- Entry fields (state-compliant)
    entry_date DATE NOT NULL,
    entry_time TIME NOT NULL,
    signer_name TEXT NOT NULL,
    signer_address TEXT,
    identification_type TEXT NOT NULL,
    identification_details TEXT,
    document_type TEXT NOT NULL,
    document_date DATE,
    notarisation_type TEXT NOT NULL,       -- acknowledgement, jurat, oath, etc.
    fee_cents BIGINT DEFAULT 0,
    -- Session reference
    session_type TEXT NOT NULL,
    signer_state TEXT NOT NULL,
    -- Witness info
    witness_name TEXT,
    witness_address TEXT,
    -- AI auto-populated
    ai_populated BOOLEAN DEFAULT FALSE,
    -- Recording reference
    recording_reference TEXT,
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (notary_id, journal_number)
);
CREATE INDEX idx_journal_org ON journal_entries(organisation_id);
CREATE INDEX idx_journal_notary ON journal_entries(notary_id, entry_date);
CREATE INDEX idx_journal_session ON journal_entries(session_id);
```

---

## Compliance Rules

```sql
CREATE TABLE compliance_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction TEXT NOT NULL,            -- US state code or 'EU'
    rule_type TEXT NOT NULL CHECK (rule_type IN (
        'ron_authorised', 'kba_required', 'kba_provider_whitelist',
        'recording_required', 'recording_retention_years',
        'journal_format', 'journal_retention_years',
        'credential_analysis_required', 'biometric_required',
        'max_notarisations_per_session', 'geographic_restriction',
        'witness_required', 'cover_page_required', 'fee_schedule'
    )),
    rule_value JSONB NOT NULL,
    -- rule_value examples:
    --   {ron_authorised: true}
    --   {kba_provider_whitelist: ['experian', 'lexisnexis']}
    --   {recording_retention_years: 10}
    --   {fee_schedule: {acknowledgement_cents: 500, jurat_cents: 500, max_travel_cents_per_mile: 100}}
    effective_date DATE NOT NULL,
    superseded_date DATE,
    source_citation TEXT,                  -- statute reference
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rules_jurisdiction ON compliance_rules(jurisdiction, rule_type);
CREATE INDEX idx_rules_effective ON compliance_rules(effective_date);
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
    -- Client (title company, lender, etc.)
    client_name TEXT NOT NULL,
    client_email TEXT,
    client_phone TEXT,
    client_company TEXT,
    -- Signing details
    signing_type TEXT NOT NULL CHECK (signing_type IN (
        'loan_closing', 'refinance', 'reverse_mortgage', 'heloc',
        'general_notary', 'apostille', 'other'
    )),
    signing_address JSONB,
    signing_date DATE,
    signing_time TIME,
    -- Assignment
    assigned_notary_id UUID REFERENCES notaries(id),
    ai_recommended_notary_id UUID REFERENCES notaries(id),
    ai_assignment_score NUMERIC(5,2),
    ai_assignment_factors JSONB,
    -- bid workflow
    bid_deadline TIMESTAMPTZ,
    accepted_fee_cents BIGINT,
    -- Mileage
    mileage_miles NUMERIC(6,1),
    mileage_amount_cents BIGINT,
    -- Documents
    doc_package_path TEXT,
    scan_back_required BOOLEAN DEFAULT TRUE,
    scan_back_path TEXT,
    scan_back_at TIMESTAMPTZ,
    -- Shipping
    shipping_tracking TEXT,
    shipping_carrier TEXT,
    shipped_at TIMESTAMPTZ,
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

## Invoices & Payments

```sql
CREATE TABLE invoices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    invoice_number TEXT NOT NULL,
    -- Linked to session or order
    session_id UUID REFERENCES sessions(id),
    order_id UUID REFERENCES orders(id),
    signer_id UUID REFERENCES signers(id),
    client_name TEXT,
    client_email TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'sent', 'paid', 'past_due', 'void', 'refunded'
    )) DEFAULT 'draft',
    -- Line items
    subtotal_cents BIGINT NOT NULL,
    tax_cents BIGINT DEFAULT 0,
    mileage_cents BIGINT DEFAULT 0,
    total_cents BIGINT NOT NULL,
    due_date DATE,
    paid_at TIMESTAMPTZ,
    -- Payment link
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

CREATE TABLE invoice_line_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id UUID NOT NULL REFERENCES invoices(id),
    description TEXT NOT NULL,
    fee_type TEXT CHECK (fee_type IN (
        'notarisation', 'travel', 'mileage', 'scan_back',
        'shipping', 'rush', 'witness', 'other'
    )),
    quantity INT DEFAULT 1,
    unit_price_cents BIGINT NOT NULL,
    total_cents BIGINT NOT NULL,
    sort_order INT DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_line_items_invoice ON invoice_line_items(invoice_id);

CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id UUID NOT NULL REFERENCES invoices(id),
    amount_cents BIGINT NOT NULL,
    payment_method TEXT NOT NULL CHECK (payment_method IN (
        'credit_card', 'ach', 'check', 'cash', 'wire', 'other'
    )),
    status TEXT NOT NULL CHECK (status IN ('pending', 'completed', 'failed', 'refunded')) DEFAULT 'pending',
    processor_reference TEXT,
    paid_at TIMESTAMPTZ,
    refund_of_id UUID REFERENCES payments(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payments_invoice ON payments(invoice_id);

CREATE TABLE payment_methods (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    signer_id UUID REFERENCES signers(id),
    organisation_id UUID REFERENCES organisations(id),
    method_type TEXT NOT NULL CHECK (method_type IN ('card', 'ach')),
    processor TEXT DEFAULT 'stripe',
    processor_token TEXT NOT NULL,
    last_four TEXT,
    brand TEXT,
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payment_methods_signer ON payment_methods(signer_id);
```

---

## Integrations & Audit

```sql
CREATE TABLE integrations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    provider TEXT NOT NULL CHECK (provider IN (
        'stripe', 'experian_kba', 'lexisnexis_kba', 'jumio',
        'onfido', 'iproov', 'identrust', 'docusign',
        'google_calendar', 'outlook', 'quickbooks', 'zapier'
    )),
    status TEXT NOT NULL CHECK (status IN ('connected', 'disconnected', 'error', 'expired')) DEFAULT 'disconnected',
    oauth_access_token TEXT,
    oauth_refresh_token TEXT,
    token_expires_at TIMESTAMPTZ,
    last_sync_at TIMESTAMPTZ,
    config JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organisation_id, provider)
);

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
CREATE INDEX idx_audit_session ON audit_log((detail->>'session_id')) WHERE detail ? 'session_id';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisations & Notaries | 3 | organisations, notaries, notary_credentials |
| Signers | 1 | signers |
| Sessions | 2 | sessions, session_signers |
| Identity Proofing | 1 | identity_proofing |
| Documents | 1 | documents |
| Journal | 1 | journal_entries |
| Compliance | 1 | compliance_rules |
| Orders | 1 | orders |
| Billing | 4 | invoices, invoice_line_items, payments, payment_methods |
| Integrations & Audit | 2 | integrations, audit_log (partitioned) |
| **Total** | **17** | |

---

## Key Design Decisions

1. **Identity proofing as a dedicated table** — each identity proofing attempt captures document verification, KBA, and biometric liveness results separately. NIST SP 800-63 IAL2 requires evidence collection at multiple levels; a dedicated table ensures each component is individually queryable for compliance audits and cross-session fraud analysis.

2. **Journal entries as a sequential relational table** — state RON statutes require notary journals in a specific sequential format. `journal_entries` with a per-notary `journal_number` enforces ordering. The `ai_populated` flag marks entries auto-generated from session metadata. The table can be exported to state-compliant PDF format for regulatory review.

3. **Compliance rules as a data-driven table** — each state's RON requirements (KBA providers, recording retention, fee schedules, geographic restrictions) are rows in `compliance_rules` with effective dates. When a state updates its RON law, a new row is added with the new effective date — no code deployment needed. The session pre-launch validator queries this table for the signer's state.

4. **Session-signer junction table** — multi-signer and multi-notary sessions are common in mortgage closings. `session_signers` tracks each participant's identity proofing status and signing progress independently. Co-notary sessions (required in some jurisdictions) use the `co_notary` role.

5. **Documents with AI classification** — `documents.document_type` is AI-classified from the uploaded file. `notarisation_type` surfaces whether the document needs an acknowledgement, jurat, or oath. `completeness_check` JSONB captures missing fields or warnings. This automates the pre-session checklist that notaries currently fill manually.

6. **Orders for signing-agent dispatch** — `orders` models the title-company-to-signing-agent workflow: order received, notary dispatched (with AI recommendation), docs shipped, signing completed, scan-back returned. This is separate from `sessions` because an order may result in multiple sessions or require rescheduling.

7. **Notary credentials with multi-jurisdiction support** — `notary_credentials` supports multiple credential types per notary per jurisdiction. A notary operating in three states has three `ron_authorisation` rows. The `digital_certificate` type stores X.509 certificate metadata for electronic seal application.

8. **Storefront slug on organisations** — `organisations.storefront_slug` enables the notary storefront direct-booking URL (e.g., `/n/john-smith-notary`). Solo notaries and small signing services can share their booking link without platform branding.

9. **AI fraud detection at multiple levels** — `identity_proofing.ai_fraud_score` detects per-signer identity fraud. `sessions.ai_fraud_score` detects cross-session patterns (same identity proofing documents appearing in multiple sessions, coordinated booking patterns). The AI fraud engine queries across both tables.

10. **Mileage tracking on orders** — `orders.mileage_miles` and `mileage_amount_cents` support the mobile notary workflow where mileage is a significant cost component. The IRS standard mileage rate is configurable on the notary profile. Mileage flows through to invoice line items.
