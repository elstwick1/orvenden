# Privilege First — API & Partner Integration Strategy

## Integration purpose
APIs and MCP are enabling infrastructure for discovering authorized offers, checking public/provider terms, tracking referral handoffs and supporting customer workflows. They are not the customer-facing venture definition.

## Source priority
1. Official issuer/provider website and published terms.
2. Official documented API or partner feed.
3. Written confirmation from authorized provider representative.
4. Reputable secondary source, clearly marked secondary.
5. User-reported information, always marked unverified until checked.

## Provider connector contract
Document provider, API/version, endpoints, authentication/scopes, permitted purpose, data read/write, terms, rate limits, fees, freshness, error handling, audit, retention and deletion.

## Offer/privilege ingestion
- Ingest only public, licensed, partner-authorized or user-submitted data.
- Record source URL, source type, observed timestamp, effective dates and territory.
- Preserve restrictions and exclusions.
- Do not scrape logged-in portals or bypass bot/access controls.
- Never infer personal eligibility from generic public offer text.

## Eligibility engine
Rules must be explicit and testable: account holder, named beneficiary, household member, cardholder, employee, membership tier, residency, age or other issuer-defined criteria. Unknown criteria produce an “eligibility not verified” outcome, not a positive match.

## MCP and AI
Use MCP for narrow internal research/operations tools only when authorized. Keep read and write tools separate. Require human approval for consequential actions. AI can extract candidate terms and explain them, but a deterministic rule/evidence layer and source review decide what is presented as verified.

## Security
OAuth with minimum scopes, secret storage, webhook signature verification, rate limits, redaction, per-user authorization, tenant isolation and provider-term compliance.

## Acceptance
Test source freshness, invalid/expired offers, wrong beneficiary, non-transferable benefit, missing terms, rate limit, provider outage, duplicate events, revoked consent and user cancellation.
