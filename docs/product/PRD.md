# Product Requirements Document — ORVENDEN Privilege First MVP
**Status:** MVP specification; concierge and paid-intent validation precede software build.

## 1. Product vision
Help every person discover useful information and legitimate opportunities, understand privileges they hold or may qualify for, and access suitable services. The product welcomes users at different starting points while offering paid products and services with clearly defined additional value.

## 2. User groups
- Open-access visitor: discovers public content and basic tools.
- Essentials buyer: purchases a guide, template or planning product.
- Assisted-service customer: pays for defined research, planning or concierge fulfillment.
- Privilege owner: records and controls their own benefits.
- Invited beneficiary: sees only benefits they are permitted to use.
- ORVENDEN researcher/concierge: verifies sources and prepares matches.
- Partner/provider: supplies authorized offer details and redemption paths.

## 3. Product layers
- Discover: public content and basic discovery.
- Essentials: one-time paid digital products.
- Assist: paid, scoped human services.
- Privilege: potential ongoing ledger and matching membership after repeat value is proven.
- Signature and Business: later premium/B2B offerings, outside MVP.

## 4. MVP workflow
1. Visitor discovers a travel need or opportunity.
2. User can read public information without first owning a premium benefit.
3. User may purchase a clearly scoped digital product or request a paid service.
4. For privilege review, user voluntarily provides minimal metadata; no account login/password is collected.
5. System records issuer/source, owner, benefit type, terms evidence, expiry, eligibility, transferability, permitted users and last-checked date.
6. Researcher verifies against official issuer/provider sources where possible.
7. User enters a trip or service need.
8. Matching identifies only eligible benefits and relevant public/partner opportunities.
9. Result explains evidence, restrictions, total cost and next action.
10. User activates through official booking/redemption channels.

## 5. Functional requirements
PF-01: Create, edit, archive and delete a privilege record.  
PF-02: Record source, issuer, owner, category, evidence URL, terms, validity and checked timestamp.  
PF-03: Use statuses USER-REPORTED, NEEDS-VERIFICATION, SOURCE-VERIFIED, ISSUER-CONFIRMED, EXPIRED, REVOKED and DISPUTED.  
PF-04: Classify transferability and eligibility explicitly; unknown must remain unknown.  
PF-05: Sharing requires owner authorization, issuer eligibility, scope and expiry; allow revocation.  
PF-06: Never infer access from relationship or family membership.  
PF-07: Match only benefits with sufficient eligibility evidence.  
PF-08: Show match explanation, evidence, limitations, expiry, total cost and freshness.  
PF-09: Provide official redemption/booking handoff.  
PF-10: Disclose commissions, paid placement and service fees.  
PF-11: Allow user export, correction and deletion.  
PF-12: Record consent and material changes.  
PF-13: Separate free information from paid deliverables and show price before purchase.  
PF-14: Do not make premium status a prerequisite for basic discovery.

## 6. MVP scope
Manual/concierge-assisted travel privilege review, one useful free discovery pathway and one testable paid offer. A responsive web interface may follow after workflow and paid-intent validation.

## 7. Non-functional requirements
Mobile-first; privacy by design; least privilege; encryption in transit and at rest; server-side authorization; audit trail; export/deletion; accessible UI; no secrets in logs or source control.

## 8. Explicit exclusions
No password vault, card credentials, loyalty scraping, unauthorized points pooling, non-transferable benefit resale, booking guarantee, unverified live inventory, automated purchase without confirmation, or unfunded subsidy promise.

## 9. Acceptance criteria
A user can discover a relevant pathway, understand any price and restrictions, and choose an appropriate free or paid route. A pilot user can record a benefit, see verification/eligibility state, request a trip match and follow an authorized redemption path. Unknown or prohibited transferability must never be recommended for another person.
