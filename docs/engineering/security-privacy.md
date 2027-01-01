# Security, Privacy & Data Governance
**Status:** baseline requirements; legal review and implementation testing remain required.

## Security principles
Least privilege; defense in depth; secure defaults; data minimization; tenant isolation; explicit consent; auditable changes; recoverability.

## Identity and access
- Require MFA for privileged accounts where available.
- Separate founder, operator, customer-owner and read-only roles.
- Enforce authorization on the server for every protected action.
- Do not rely on hidden UI controls as access control.
- Revoke access promptly after project completion.
- Use customer-owned provider accounts where practical.

## Secrets
- Store secrets in managed secret storage/environment bindings.
- Never commit tokens, passwords, private keys, session cookies or customer exports.
- Never expose server secrets to browser bundles.
- Rotate after suspected exposure; document revocation and recovery.
- Use separate credentials per environment and customer.

## Data handling
Classify data as public, internal, confidential, or sensitive. Collect only what is needed. Avoid storing customer business payloads unless essential. Define retention and deletion for leads, logs, backups and project artifacts.

## Application controls
Input validation; output encoding; CSRF protection where relevant; secure cookies; CSP; rate limits; upload restrictions; SSRF protection; dependency review; audit logging; backups and restore drills.

## AI data controls
Do not send customer personal/confidential data to model providers without an authorized purpose, appropriate customer permission, and review of provider terms. Redact where possible. Keep model output untrusted and validate before action.

## Incident response
1. Detect and classify.
2. Contain access or affected integration.
3. Preserve relevant evidence without expanding exposure.
4. Notify owner and affected parties as required.
5. Rotate credentials and remediate.
6. Restore safely and validate.
7. Document timeline, impact and corrective action.

## Launch gate
Security review, privacy notice, terms, data processing terms where applicable, backup/restore test, role test, dependency scan, and incident contact path must be completed before production use.
