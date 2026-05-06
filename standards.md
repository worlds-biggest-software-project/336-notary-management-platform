# Standards & API Reference

> Project: Notary Management Platform · Generated: 2026-05-04

## Industry Standards & Specifications

### US Statutory and Regulatory Frameworks

**Electronic Signatures in Global and National Commerce Act (ESIGN Act, 15 U.S.C. § 7001)**
- URL: https://www.govinfo.gov/content/pkg/PLAW-106publ229/pdf/PLAW-106publ229.pdf
- Federal law enacted 2000. Establishes that electronic signatures and records carry the same legal weight as handwritten signatures, forming the foundational legal basis for all electronic and remote notarization in the US.

**Uniform Electronic Transactions Act (UETA)**
- URL: https://www.uniformlaws.org/acts/ueta
- Model state law (1999) adopted by 49 states. Section 11 explicitly authorises electronic notarization, requiring that the notary's electronic signature together with all required information be logically associated with the notarised record. Any RON platform must satisfy UETA Section 11 in each state where it operates.

**SECURE Notarization Act of 2025 (proposed federal legislation)**
- URL: https://www.congress.gov (search SECURE Notarization Act)
- Proposed federal legislation to establish uniform electronic and remote notarization standards across all US states, removing the current patchwork of 45+ distinct state statutes. If enacted, it would trigger a wave of platform consolidation and significantly reduce compliance integration complexity.

**State RON Statutes (45 states + DC, as of early 2026)**
- Reference: https://www.crimsonseal.com/remote-online-notarization-regulations-by-state/
- Each state enacts its own RON authorisation statute specifying audio-video quality, KBA provider approval, journal format, session-recording retention periods, notary credential requirements, and geographic restrictions. A compliant notary management platform must encode the specific rules of each operative state — minimum requirements vary significantly (e.g., California joined RON-authorised states in 2025; Texas updated KBA rules in 2025).

**National Association of Secretaries of State (NASS) eNotarization Standards**
- URL: https://www.nass.org/initiatives/electronic-notarization
- Industry-body standards for electronic notarization, referenced by multiple state statutes as a compliance benchmark. Covers electronic seal requirements, journal maintenance, and signer identity proofing.

---

### Identity Proofing Standards

**NIST Special Publication 800-63-3 / 800-63-4 — Digital Identity Guidelines**
- URL (800-63-4 draft): https://pages.nist.gov/800-63-4/
- URL (IAL2 implementation resources): https://pages.nist.gov/800-63-3-Implementation-Resources/63A/ial2remote/
- Defines Identity Assurance Levels (IAL1, IAL2, IAL3). IAL2 — the level required by many state RON statutes and enterprise RON platforms — requires a combination of document-based proofing, validation against authoritative sources, and biometric comparison or supervised remote proofing. Platforms claiming IAL2 compliance must implement the evidence collection, validation, and verification requirements of SP 800-63A.

**Knowledge-Based Authentication (KBA) Standards**
- Reference: State RON statutes and MISMO RON Standards
- KBA is a requirement under most state RON laws when the notary does not personally know the signer. Approved KBA providers (Experian, LexisNexis, Socure, and similar) generate dynamic questions drawn from authoritative records. Platforms must integrate an approved KBA provider and log pass/fail outcomes in the notary journal.

---

### MISMO Standards

**MISMO Remote Online Notarization (RON) Standards V2**
- URL: https://www.mismo.org/standards-resources/mismo-product/remote-online-notarization-standards
- URL (V1 for reference): https://www.mismo.org/standards-resources/mismo-product/remote-online-notarization-(ron)-standards-v1
- The primary industry technical standard for RON platforms in the US mortgage and real estate sectors. Covers credential analysis, borrower identification, audio-video quality requirements, secure record storage, audit trail content, and interoperability data formats. MISMO RON Certification (see below) is required by Fannie Mae and Freddie Mac for lender-facing platforms. V2 is under active revision (public comment closed August 2024; re-release anticipated 2026).

**MISMO RON Certification Program**
- URL: https://www.mismo.org/events-education/certifications/emortgage-technology-certification/ron
- Certification process confirming a RON System's functionality, procedures, and policies comply with MISMO RON Standards. Required for integration with major mortgage lenders and GSEs. Consists of documentation review plus live demonstration of the RON system.

---

### Electronic Signature and Digital Certificate Standards

**eIDAS Regulation (EU No 910/2014) and eIDAS 2.0**
- URL: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=uriserv:OJ.L_.2014.257.01.0073.01.ENG
- URL (eIDAS 2 overview): https://www.european-digital-identity-regulation.com/
- EU regulatory framework for electronic identification and trust services. Classifies electronic signatures as simple, advanced, or qualified (QES). QES are legally equivalent to handwritten signatures across EU member states. Essential for any platform targeting European notarization workflows. QES requires a Qualified Trust Service Provider (QTSP) and a Qualified Electronic Signature Creation Device (QESCD). eIDAS 2.0 adds the European Digital Identity (EUDI) wallet framework.

**X.509 Public Key Infrastructure (RFC 5280)**
- URL: https://datatracker.ietf.org/doc/html/rfc5280
- Standard for digital certificates used by notary platforms to bind a notary's identity to a public key. IdenTrust and similar CAs issue eNotary digital certificates conforming to X.509, used to apply legally binding digital signatures and seals in RON sessions.

**IdenTrust eNotary Digital Certificate Program**
- URL: https://www.identrust.com/digital-certificates/enotary-programs
- Government-approved CA program specifically for notary public digital certificates used in RON and in-person electronic notarisation. Certificates conform to X.509 and are accepted by courts as evidence of notary identity and signature authenticity.

---

### Security and Compliance Standards

**SOC 2 Type II (AICPA Trust Services Criteria)**
- URL: https://www.aicpa-cima.com/resources/article/soc-2-type-2-reports
- Several states explicitly require RON platforms to maintain SOC 2 Type II certification, confirming ongoing (not point-in-time) controls over security, availability, processing integrity, confidentiality, and privacy. Most enterprise buyer procurement checklists require SOC 2 Type II before vendor approval.

**OWASP Application Security Verification Standard (ASVS)**
- URL: https://owasp.org/www-project-application-security-verification-standard/
- Defines security requirements for web applications. ASVS Level 2 is the appropriate baseline for a notary management platform handling PII, identity proofing data, and legally binding documents. Key controls: input validation, session management, cryptographic storage, API security.

**OAuth 2.0 (RFC 6749) and OpenID Connect 1.0**
- URL (OAuth 2.0): https://datatracker.ietf.org/doc/html/rfc6749
- URL (OIDC): https://openid.net/connect/
- Standard protocols for delegated authorisation and identity federation. Required for enterprise SSO integration (Okta, Azure AD, Google Workspace) and for any third-party API integration where a user's notarisation data must be accessed by a downstream application on the user's behalf.

**GDPR (EU) 2016/679**
- URL: https://gdpr-info.eu/
- Applicable to any notary platform processing personal data of EU residents. Video recordings of RON sessions constitute special-category data (biometric) under GDPR; retention periods must be justified, data stored in GDPR-compliant infrastructure, and erasure workflows provided. Directly relevant for Legitify and any platform with European deployments.

---

### Video Session and Data Transport Standards

**WebRTC (W3C / IETF)**
- URL (W3C spec): https://www.w3.org/TR/webrtc/
- URL (IETF overview): https://datatracker.ietf.org/wg/rtcweb/documents/
- The dominant open standard for real-time peer-to-peer audio-video communication in browsers — used by all browser-based RON platforms. RON video sessions must meet state-specified minimum quality requirements (typically 720p+). WebRTC uses SRTP for media encryption and DTLS for key exchange.

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Industry-standard token format for API authentication and session identity assertion. Widely used in RON platform APIs to transmit session credentials and signer identity claims between services.

---

### Data Format and API Interoperability Standards

**OpenAPI Specification 3.1 (formerly Swagger)**
- URL: https://spec.openapis.org/oas/v3.1.0
- De-facto standard for documenting REST APIs. Proof, DocuSign, and OneNotary publish or reference OpenAPI-compatible API documentation. An AI-native notary platform should publish an OpenAPI 3.1 spec to enable automated client-SDK generation and ease third-party integrations.

**JSON Schema**
- URL: https://json-schema.org/
- Standard for describing and validating JSON payloads. Relevant for defining the data model for notarization transaction objects, notary journal entries, identity-proofing results, and audit-trail events in a portable, validatable format.

**MISMO SMART Doc® Standard**
- URL: https://www.mismo.org/standards-resources/mismo-product/smart-doc
- MISMO's standard for electronically signable mortgage documents, embedding signature fields, tamper-evident seals, and metadata directly in PDF/XML containers. Relevant for eClosing workflows where notarized documents must be SMART Doc compliant for GSE delivery.

---

## Similar Products — Developer Documentation & APIs

### Proof (Notarize) — Business API

- **Description:** Enterprise RON platform with REST APIs for programmatic transaction creation, signer invitation, identity proofing orchestration, and webhook event delivery. Supports both business (multi-vertical) and real-estate-specific workflows.
- **API Documentation:** https://dev.proof.com/docs
- **Business API Quickstart:** https://dev.proof.com/docs/business-quick-start
- **API Data Reference:** https://dev.proof.com/docs/api-data
- **Legacy Notarize Docs:** https://dev.notarize.com/docs
- **Postman Workspace:** Public Proof Postman Workspace (linked from dev.proof.com)
- **Standards:** REST / JSON; webhook events; no public OpenAPI spec identified
- **Authentication:** API key (organisation-scoped)
- **SDKs/Libraries:** No official SDK; community Postman collection available

---

### DocuSign Notary API

- **Description:** Extends DocuSign's eSignature REST API to add notary-public recipient type, notary pool management, and RON-compliant session execution within existing envelope workflows.
- **API Documentation:** https://developers.docusign.com/docs/notary-api/
- **REST API Reference (Notary category):** https://developers.docusign.com/docs/esign-rest-api/reference/notary/
- **Webhooks (Connect):** https://developers.docusign.com/platform/webhooks/
- **Developer Centre:** https://developers.docusign.com/
- **Standards:** REST / JSON; OpenAPI-described endpoints; Connect webhook push model
- **Authentication:** OAuth 2.0 (Authorization Code + JWT Grant)
- **SDKs:** Java, .NET, Python, Node.js, PHP, Ruby (official DocuSign SDKs cover Notary API)

---

### OneNotary — Integration API

- **Description:** RON-as-a-service API designed for embedding on-demand notarization into third-party platforms. Used as DocuSign Notary's on-demand notary-network back-end. Supports white-label integration.
- **API Documentation:** https://onenotary.com/online-notary-integration/
- **Standards:** REST / JSON
- **Authentication:** API key
- **SDKs/Libraries:** Not publicly listed

---

### SIGNiX API

- **Description:** Enterprise RON and e-signature platform offering API access for white-label embedding. TotalAudit audit trail embedded in every signed document.
- **API Documentation:** https://knowledge.signix.com/ (knowledge base; developer API details available on request)
- **Standards:** REST / JSON; SOC 2 Type II; MISMO-aligned
- **Authentication:** API key / enterprise SSO
- **SDKs/Libraries:** Not publicly listed

---

### Pactima API

- **Description:** RON + eSign platform with REST API and webhook support for workflow automation across finance, insurance, healthcare, and real estate verticals. White-label in-house notarization.
- **API Documentation:** https://pactima.com/ (API details in enterprise onboarding; not fully public)
- **Webhooks:** Supported (per product documentation)
- **Standards:** REST / JSON; MISMO RON certified; GDPR compliant
- **Authentication:** OAuth 2.0 / API key (enterprise accounts)
- **SDKs/Libraries:** Not publicly listed

---

### Notary Hub API

- **Description:** Cloud RON platform with API support for corporate and team account management. MISMO RON certified. Notary-centric storefront model.
- **API Documentation:** https://notaryhub.com/ (API details available to corporate account holders)
- **Standards:** REST / JSON; MISMO RON certified
- **Authentication:** API key
- **SDKs/Libraries:** Not publicly listed

---

### PandaDoc Notary API

- **Description:** PandaDoc's notary API allows embedding of RON capabilities within PandaDoc document workflows. Targeted at businesses already using PandaDoc for contracts and agreements.
- **API Documentation:** https://notary.pandadoc.com/api/
- **Standards:** REST / JSON; integrates with PandaDoc eSign API
- **Authentication:** API key (PandaDoc organisation credentials)
- **SDKs/Libraries:** PandaDoc SDKs (JavaScript, Python, PHP, Ruby, C#, Java)

---

### Acronis Notary API (v2)

- **Description:** Blockchain-based notarization API for data integrity verification — distinct from legal RON, but relevant for tamper-evident audit trail approaches using distributed ledger anchoring.
- **API Documentation:** https://developer.acronis.com/doc/notary/v2/guide/index
- **Standards:** REST / JSON; blockchain-anchored SHA-256 hashes
- **Authentication:** OAuth 2.0
- **SDKs/Libraries:** Not specific to notary module; Acronis Cyber Platform SDKs available

---

## Notes

1. **MISMO RON Standards V2 still in flux**: The V2 update closed public comment in August 2024 and is anticipated to be re-released for additional comment in 2026. Platform architects should monitor mismo.org for the final V2 specification before finalising their data model for mortgage-sector compliance.

2. **State-law patchwork remains the primary integration challenge**: Even with MISMO certification, each state's RON statute specifies unique requirements (journal format, KBA provider whitelist, recording retention, geographic restrictions). A compliance engine must be data-driven and updatable without code deployments when state laws change.

3. **eIDAS 2.0 and EUDI wallet**: For any international (EU) deployment, eIDAS 2.0's European Digital Identity wallet framework (EUDI) introduces a new identity presentation layer that may eventually supersede KBA for EU-citizen identity proofing in RON contexts. This standard is emerging and worth tracking.

4. **AI identity proofing interoperability**: No single open standard currently governs AI-powered liveness detection and document fraud-scoring outputs. Leading providers (Jumio, Onfido, Socure, iProov) publish proprietary APIs with varying output schemas. An AI-native notary platform should define a canonical identity-proofing result object (via JSON Schema) to abstract over provider differences.
