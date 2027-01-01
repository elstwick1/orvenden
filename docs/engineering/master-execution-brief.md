# ORVENDEN — Master Execution Brief
Use this brief when delegating implementation to a coding agent or development partner.

## Objective
Implement the next approved ORVENDEN deliverable from the canonical documentation. Do not assume the whole venture is a single SaaS application. The first approved build target must be selected from validated customer evidence and a signed scope.

## Source of truth
Read, in order:
1. README.md
2. docs/venture/venture-strategy.md
3. docs/business/BRD.md
4. docs/product/PRD.md
5. docs/design/information-architecture.md
6. docs/design/wireframes.md
7. docs/design/design-system.md
8. docs/engineering/architecture.md
9. docs/engineering/api-integrations.md
10. docs/engineering/security-privacy.md
11. docs/operations/roadmap.md
12. docs/governance/decision-register.md

If documents conflict, stop and report the conflict. Do not silently invent product scope.

## Hard constraints
- No paid services, domains, subscriptions, credits, or infrastructure without explicit owner approval.
- No production database migration or destructive change without backup and explicit approval.
- No secrets in source control, logs, screenshots, or generated documentation.
- Provider-neutral interfaces; API-first; customer-owned credentials where practical.
- No fake users, customer logos, testimonials, analytics or deployment claims.
- No autonomous production writes without authorization and confirmation.
- Keep all user-facing content honest about availability and limitations.

## Required engineering workflow
1. Inspect repository and report existing stack, tests, deployment and risks.
2. Confirm the approved feature, user, success metric and acceptance criteria.
3. Write implementation plan and identify dependencies/costs.
4. Add tests before changing behavior; test happy path, validation, authorization, failure, retry and recovery.
5. Implement smallest complete vertical slice.
6. Run tests, lint, type checks, accessibility and security checks available in repo.
7. Review diff for secrets, data exposure, unsafe defaults and scope creep.
8. Update documentation, runbook and changelog.
9. Report exactly what changed, test results, unresolved blockers and any approval needed.

## Definition of done
Feature works against acceptance criteria; tests pass; errors and permissions are handled; documentation is updated; no secrets or unapproved paid dependencies; operational handover is possible. Deployment is a separate gated action.
