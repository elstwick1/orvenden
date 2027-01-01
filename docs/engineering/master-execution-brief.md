# ORVENDEN / Privilege First — Master Execution Brief

## Mission
Build the Privilege First ecosystem, not a generic integration agency or generic travel marketplace. The product helps people discover, verify, organize, match and lawfully activate benefits they genuinely own or are eligible to use.

## Canonical source of truth
Read in order:
1. README.md
2. docs/venture/venture-strategy.md
3. docs/business/BRD.md
4. docs/product/PRD.md
5. docs/experience/customer-journey.md
6. docs/business/monetization.md
7. docs/brand/brandbook.md
8. docs/design/information-architecture.md
9. docs/design/wireframes.md
10. docs/engineering/architecture.md
11. docs/engineering/security-privacy.md
12. docs/operations/roadmap.md
13. docs/governance/decision-register.md

If documents conflict, Privilege First strategy, BRD and decision register govern. Report conflict; do not silently invent scope.

## Product rules
- Family First is a trust principle, not an eligibility rule.
- A relationship never proves that a privilege can be shared.
- Issuer/provider terms and explicit owner consent govern use.
- Store source, owner, evidence, verification status, eligibility, transferability, expiry and last-checked timestamp.
- Unknown or unverified eligibility must not be recommended as confirmed.
- Never collect provider passwords, card PIN/CVV or loyalty-account credentials for MVP.
- No scraping closed portals, account sharing, points pooling or unauthorized redemption.
- Display total cost, restrictions, expiry, source freshness and commission disclosure.
- User controls sharing, revocation, correction, export and deletion.

## Delivery sequence
1. Validate manually with a small consenting pilot.
2. Prove one Travel & Hospitality use case.
3. Build the minimum private privilege ledger.
4. Add explainable opportunity matching.
5. Add authorized provider/partner activation.
6. Consider membership and other verticals only after evidence.

## Hard constraints
- Rp0-first. No paid services, domains, subscriptions, credits or infrastructure without explicit owner approval.
- No production data migrations or destructive changes without backup and approval.
- No secrets or real customer privilege records in source control.
- Provider-neutral, API-first architecture; technology supports the experience and is not the product thesis.
- No fabricated partner inventory, customer logos, savings, reviews, certifications or launch claims.
- No autonomous purchase or consequential write without explicit confirmation.

## Engineering workflow
1. Inspect current repo and report stack, tests, deployment and risks.
2. Identify approved phase and acceptance criteria.
3. Map personal data, privilege data, consent and provider terms.
4. Write implementation plan and cost/dependency assessment.
5. Add tests for eligibility, authorization, consent, expiry, revocation, privacy and failure paths.
6. Implement the smallest complete vertical slice.
7. Run tests, lint, type checks, accessibility and security checks available.
8. Review diff for data exposure, false eligibility, unauthorized sharing and scope creep.
9. Update docs and runbook.
10. Report changes, test evidence, blockers and approval gates.

## Definition of done
A feature is accepted only when it meets product acceptance criteria, preserves issuer restrictions and user consent, provides source provenance, handles errors safely, has tests and documentation, and introduces no unapproved spend or production change.
