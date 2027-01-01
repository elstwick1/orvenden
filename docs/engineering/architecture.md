# Reference Technical Architecture
**Status:** proposed reference architecture; no production system is deployed by this document.

## Architecture principles
- API-first and provider-neutral.
- Cloudflare/BYOK-first where it is the lowest-cost suitable option.
- Prefer managed services over self-hosting for founder-led operations.
- Separate corporate website, internal delivery tooling, and customer-facing products.
- Minimize stored personal data.
- Customer owns third-party accounts and credentials where practical.

## Logical architecture
```mermaid
flowchart TD
  U[Visitor / Customer] --> W[Corporate Website]
  W --> F[Inquiry Intake]
  F --> C[CRM / Delivery Workspace]
  C --> O[Founder / Delivery Operations]
  O --> S[Scoped Solution]
  S --> I[Integration Layer]
  I --> A[Customer APIs / MCP / SaaS]
  I --> Q[Queue / Scheduled Jobs]
  Q --> M[Monitoring & Alerts]
  O --> D[Documentation & Handover]
```

## Suggested implementation stack (select only after requirements)
- Website: static-first frontend, Cloudflare Pages or Workers.
- API: Cloudflare Workers.
- Database: D1 for modest relational workloads; evaluate managed Postgres if requirements exceed D1 fit.
- Object storage: R2 for non-sensitive files where appropriate.
- Authentication: Clerk or equivalent only when private workspace is required; Google sign-in can be the initial method.
- Automation: Workers Cron/Queues or customer-owned automation provider.
- AI: optional provider adapters; BYOK; explicit consent before sending customer data to an AI provider.
- Observability: structured logs, request IDs, error tracking and uptime checks with retention controls.
- Source control: GitHub; no secrets in repository.

## Environments
Local/dev → staging with synthetic data → production after owner approval, backup and access review.

## Data boundaries
Public website data; lead data; customer project metadata; customer payloads; credentials. Keep credentials outside app database where possible. Do not persist full payloads by default.

## Reliability
Idempotency keys for retried writes; bounded retries with exponential backoff; dead-letter handling for repeated failures; timeout and circuit-breaker patterns; manual recovery path.

## Cost controls
Free tiers are not assumed permanent. Set quotas, alert thresholds, log retention and per-customer usage visibility. Do not enable paid resources without explicit approval.

## Architecture decision gates
Before implementation: confirm data flow, provider terms, auth scopes, data residency needs, expected volume, backup/restore, failure behavior, and monthly cost estimate.
