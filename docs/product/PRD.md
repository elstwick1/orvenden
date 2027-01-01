# Product Requirements Document — Privilege First MVP
**Product:** Privilege First by ORVENDEN  
**Status:** MVP specification; concierge validation precedes software build.

## 1. Product vision
Help a person or trusted household understand the benefits they legitimately hold, discover relevant opportunities, and activate them through authorized channels.

## 2. Primary users
- Individual member: records and manages personal benefits.
- Privilege owner: controls whether a benefit may be shared.
- Invited beneficiary: sees only benefits they are permitted to use.
- ORVENDEN researcher/concierge: verifies sources and prepares matches.
- Partner/provider: supplies authorized offer details and redemption path.

## 3. MVP workflow
1. User creates a private profile and selects a need (initially travel).
2. User adds a privilege manually using minimal metadata; no account login/password is collected.
3. System captures issuer/source, owner, benefit type, terms URL/evidence, expiry, eligibility, transferability, permitted users and last-checked date.
4. Researcher verifies against official issuer/provider source where possible.
5. User enters a trip/experience need: dates, destination, party size, budget and preferences.
6. Matching engine identifies eligible benefits and relevant public/partner opportunities.
7. Result explains why it matches, what evidence supports it, restrictions, total cost and next action.
8. User activates via official booking/redemption channel; outcome is recorded with consent.

## 4. Functional requirements
PF-01: Create, edit, archive and delete a privilege record.  
PF-02: Record source, issuer, owner, category, evidence URL, terms, validity and checked timestamp.  
PF-03: Use statuses: USER-REPORTED, NEEDS-VERIFICATION, SOURCE-VERIFIED, ISSUER-CONFIRMED, EXPIRED, REVOKED, DISPUTED.  
PF-04: Classify transferability: PERSONAL-ONLY, HOUSEHOLD-ELIGIBLE, NAMED-BENEFICIARY, TRANSFERABLE-WITH-PERMISSION, PUBLIC-ELIGIBILITY, UNKNOWN.  
PF-05: Invite a trusted person only with owner authorization; record scope and expiry; allow revocation.  
PF-06: Never infer access from relationship or membership in a family group.  
PF-07: Capture a trip or service need and match only benefits whose eligibility is sufficiently evidenced.  
PF-08: Show match explanation, evidence, limitations, expiry, total cost and source freshness.  
PF-09: Provide official redemption/booking handoff; no unauthorized account automation.  
PF-10: Disclose commissions, paid placement and service fees.  
PF-11: Allow user export, correction and deletion.  
PF-12: Record consent and material changes in an audit log.

## 5. MVP scope
Manual/concierge-assisted privilege ledger and travel opportunity matching. Start with a small invited pilot. A responsive web interface may follow only after concierge workflow validation.

## 6. Non-functional requirements
Mobile-first; privacy by design; least privilege; encryption in transit and at rest; server-side authorization; audit trail; data export; deletion; clear error states; accessible UI; no secrets in logs or source control.

## 7. Explicit exclusions
No password vault; no card credentials; no loyalty account scraping; no points pooling; no transfer/resale of non-transferable benefits; no booking guarantee; no live inventory promise unless connected to an authorized current source; no automated purchase without explicit confirmation.

## 8. Acceptance criteria
A pilot user can create a benefit record, see its verification/eligibility state, request a trip match, receive an evidence-backed explanation, and follow an authorized redemption path. A benefit with unknown or prohibited transferability must not be recommended for another person.

## 9. Product metrics
Verified records per active user; percentage with current evidence; eligible match rate; match-to-activation conversion; realized user value; incorrect eligibility rate; trust complaints; deletion completion; support minutes per activation.
