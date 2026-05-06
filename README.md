# Notary Management Platform

> Part of the [worlds-biggest-software-project](https://github.com/worlds-biggest-software-project) initiative.
>
> An AI-native, open-source platform unifying remote online notarization, mobile notary dispatch, and multi-jurisdiction compliance in a single tool.

The Notary Management Platform combines appointment booking, document management, electronic notary journal, and e-notary capabilities for solo notaries, signing services, and enterprise legal and financial teams. It targets the gap left by incumbents that handle either Remote Online Notarization (RON) or in-person mobile notary workflows, but rarely both, and that leave compliance, journaling, and document classification largely manual.

---

## Why Notary Management Platform?

- **Fragmented incumbents force tool-stacking.** Proof and DocuSign Notary excel at RON but lack mobile notary scheduling; CloseWise dispatches signing agents but has no RON capability; NotaryAssist and NotaryGadget cover bookkeeping but neither RON nor dispatch.
- **State-by-state RON variation creates compliance risk.** With 45 states plus DC operating distinct RON statutes (KBA, journal, audio-video requirements), no platform proactively validates a session against the signer's specific state law before launch.
- **Per-transaction pricing is high.** Enterprise platforms like Proof and DocuSign Notary charge per-transaction plus subscription fees, pricing out solo notaries and small signing services.
- **Manual journal and audit data entry persists.** Notaries still hand-fill state-compliant journal entries; AI extraction from session metadata is absent across the surveyed market.
- **API ecosystems are shallow.** Most RON vendors publish basic REST endpoints; none match the SDK breadth, webhook event streaming, and developer sandboxes seen in adjacent SaaS categories.

---

## Key Features

### RON Session Management

- Audio-video sessions with full recording and tamper-evident audit trails
- Identity proofing combining KBA, document scan, and biometric liveness detection
- Electronic seal and digital signature application
- State-compliant cover page generation
- Multi-signer and multi-notary session support

### Compliance and Notary Journal

- Real-time multi-jurisdiction compliance engine validating session configuration against the signer's state RON law before launch
- Automatic electronic journal population from session metadata (signer name, document type, timestamps, verification method)
- Sequential, state-compliant journal format with downloadable session recordings
- SOC 2 Type II–aligned secure document storage
- ESIGN/UETA and state RON law compliance controls

### Mobile Notary and Signing-Agent Workflow

- Order intake and signing-agent dispatch for in-person notarizations
- AI scheduling using geographic clustering, signer urgency, notary credentials, and historical completion rates
- Mileage tracking, invoicing, and payment collection
- Client and title-company portal with status tracking and automated SMS/email reminders
- Notary credentialing and profile management

### AI Document Intelligence

- LLM-based document type classification (deed, power of attorney, affidavit, etc.)
- Surfacing of the correct notarisation procedure and completeness check before the session
- Cross-session behavioural anomaly detection for identity reuse and coordinated fraud patterns
- Post-session plain-language audit summaries for legal review

### Developer and Enterprise Integration

- REST API with webhook event streaming
- White-label / bring-your-own-notary pool support
- Team and organisation accounts with role-based permissions
- Notary storefront with direct booking URL
- Integration hooks for LOS, CRM, and DMS systems

---

## AI-Native Advantage

AI is applied at every high-friction point in the existing workflow: credential analysis with liveness detection cuts identity-proofing time, an LLM-driven compliance engine tracks each state's evolving RON requirements and blocks non-compliant sessions, and document classification surfaces the right checklist automatically. Journal entries populate themselves from session metadata, and ML dispatch optimises signing-agent assignment using geo, credential, and completion-rate signals. Cross-session anomaly detection — absent from every surveyed incumbent — adds a fraud-defence layer aimed at coordinated identity reuse.

---

## Tech Stack & Deployment

The platform is designed for both cloud and self-hosted deployment, with a white-label mode for enterprises operating private notary pools. Identity proofing integrates licensed third-party providers (e.g. Experian, LexisNexis, Jumio) for KBA and credential analysis. Cryptographic operations use standard open libraries (e.g. OpenSSL, Bouncy Castle) for digital signatures and tamper-evident seals. The API layer follows a REST + webhooks model with planned SDKs across multiple languages and a developer sandbox. MISMO RON certification and SOC 2 Type II are target compliance milestones. An optional eIDAS-compliant mode is on the backlog for European deployments.

---

## Market Context

The e-notary software market is estimated at approximately USD 284.63 million in 2026, growing at a CAGR above 9.6% toward USD 655 million by 2035 (Research Nester). DocuSign and Proof together control roughly 25% of global share. The mortgage industry generates approximately 38% of all notarizations, and eClosing volumes have grown an estimated 240% since 2020. Primary buyers are mortgage lenders, title companies, signing services, law firms, and solo mobile notaries; pricing among incumbents ranges from per-session (OneNotary) and ~$8.99/month (NotaryAssist) up to enterprise per-transaction fees from Proof, DocuSign Notary, and Black Knight.

---

## Project Status

> This project is in the **research and specification phase**.  
> Contributions, feedback, and domain expertise are welcome.

---

## Contributing

We welcome contributions from developers, domain experts, and potential users.
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Important:** All contributions must be your own original work or clearly attributed
open-source material with a compatible licence. Copyright infringement and licence
violations will not be tolerated and will result in immediate removal of the offending
contribution. If you are unsure whether a piece of code, text, or other material is
safe to contribute, open an issue and ask before submitting.

---

## Licence

Licence to be determined. See [discussion](#) for context.
