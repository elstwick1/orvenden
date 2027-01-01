# Privilege First — Security, Privacy & Consent
**Status:** requirements baseline; legal review and implementation tests required.

## Sensitive domain
Privilege records can reveal memberships, financial relationships, travel patterns, employer affiliations and personal relationships. Treat the ledger as confidential personal data even when an individual benefit seems low risk.

## Consent and control
- Each privilege has an identifiable owner.
- Owner explicitly authorizes any permitted sharing.
- Sharing scope names the beneficiary and exact benefit/purpose where feasible.
- Consent has timestamp, scope, expiry and revocation.
- Revocation removes future access and triggers deletion/retention handling.
- A family relationship, contact list or household membership does not grant access automatically.

## Data minimization
For MVP, store benefit metadata, issuer/source, terms URL, eligibility, expiry and verification evidence. Do not collect provider passwords, card PINs, CVVs, full card numbers, loyalty logins, passport scans or identity documents unless a separately reviewed legal necessity exists. Prefer official links and user-side redemption.

## Access controls
- Server-side authorization on every read/write.
- Owner, invited beneficiary, concierge and administrator roles separated.
- Tenant/household isolation tested.
- Concierge access is purpose-limited and logged.
- MFA for privileged accounts where available.
- No shared staff accounts.

## Security controls
Encryption in transit and at rest; secret manager for integration credentials; secure cookies; CSRF protection; rate limits; input validation; output encoding; audit logging; backups; restore tests; dependency scanning; incident response.

## AI controls
Do not send privilege data or relationship information to AI providers without a defined purpose, appropriate permission and provider-term review. Redact where possible. AI may summarize source terms but must not independently certify eligibility. Human/source verification remains required.

## Partner and referral data
Share no identifiable privilege inventory with partners by default. Use user-directed handoff or minimal referral data with explicit consent. No sale, rental or exchange of individual privilege data.

## Launch gate
Complete privacy impact review, notice/terms, data retention/deletion policy, role tests, consent/revocation tests, security review, incident contact and applicable local legal review before production.
