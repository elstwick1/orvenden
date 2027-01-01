# Privilege First — Reference Technical Architecture
**Status:** proposed logical architecture; not a deployed production system.

## Architecture principles
- Privacy-first privilege records and explicit consent.
- Source provenance and eligibility rules are core domain data.
- API-first, provider-neutral and Cloudflare/BYOK-first where suitable.
- Keep user accounts separate from provider accounts; do not collect provider passwords.
- Concierge/manual operations first; automate only proven repeatable tasks.
- No booking/payment execution without explicit confirmation and authorized provider integration.

## Logical architecture
```mermaid
flowchart TD
  U[Member / Household] --> APP[Privilege First Web Experience]
  APP --> ID[Identity & Consent]
  APP --> PL[Private Privilege Ledger]
  PL --> VE[Verification & Source Registry]
  U --> NEED[Trip / Experience Brief]
  NEED --> MATCH[Eligibility & Opportunity Matching]
  VE --> MATCH
  MATCH --> CAT[Opportunity Catalogue]
  CAT --> PARTNER[Authorized Provider / Partner Sources]
  MATCH --> REVIEW[User Review & Cost Comparison]
  REVIEW --> ACT[Official Redemption / Booking Handoff]
  ACT --> OUT[Activation Outcome & Value Record]
  OPS[ORVENDEN Concierge Operations] --> VE
  OPS --> MATCH
```

## Core domain services
1. Identity and household/trusted-circle membership.
2. Consent and sharing authorization.
3. Privilege ledger.
4. Source and issuer registry.
5. Verification and eligibility rules.
6. Opportunity catalogue.
7. Matching and explanation.
8. Activation handoff and referral attribution.
9. Audit, privacy requests and notifications.

## Privilege record (conceptual)
- id; owner_user_id; issuer_id; category; benefit_name; description.
- source_url; evidence_reference; source_checked_at; verification_status.
- eligibility_rule; permitted_beneficiary_type; transferability_status.
- terms_summary; restrictions; expiry_at; region; value_type/value_estimate.
- consent_scope; shared_with; consent_expires_at; revoked_at.
- created_at; updated_at; audit reference.

Do not store account passwords, card PIN/CVV, full payment-card data, or loyalty credentials. Store only the minimum metadata needed to identify and verify a benefit.

## Matching rule
A privilege is eligible for a user only when the issuer's published terms or authorized confirmation support that user's exact eligibility. Unknown means no confirmed match. Explain the evidence, constraints and last-checked time. Do not infer transferability from a family or relationship link.

## Suggested implementation stack
- Responsive web app and API on Cloudflare Pages/Workers where suitable.
- D1 for modest relational metadata; reassess if query/transaction needs exceed fit.
- R2 only for necessary non-sensitive evidence files; prefer external source links.
- Clerk or equivalent only when member authentication is required; minimal scopes.
- Queues/Cron for expiry reminders and scheduled source freshness checks.
- AI is optional for summarization and discovery; it cannot decide legal eligibility without rule/evidence checks.
- Provider integrations only through documented authorized APIs/affiliate programs.

## Environments and controls
Dev with synthetic records → private pilot → production after security, privacy, legal and owner approval. Back up before production changes.

## Reliability and cost
Idempotent activation tracking; bounded retries; source freshness indicators; audit logs; quotas and alerts. Free tiers are not assumed permanent. No paid resources without approval.
