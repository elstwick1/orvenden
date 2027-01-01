# Product Requirements Document (PRD)
**Product family:** ORVENDEN client delivery and integration toolkit  
**Status:** PROPOSED — first offer is a service/productized-service, not a launched SaaS.

## 1. Product vision
Help a business connect one important workflow across its existing tools with clear ownership, observability, and handover.

## 2. Initial MVP scope
A reusable delivery toolkit supporting:
- intake and qualification;
- workflow discovery and process map;
- integration inventory and authorization checklist;
- solution proposal and scope approval;
- implementation checklist;
- test and acceptance record;
- handover pack and support log.

## 3. User roles
- Founder/admin: manages opportunities, scopes, delivery status.
- Customer owner: approves scope, access, and acceptance.
- Customer operator: validates workflow and reports issues.
- Implementer: builds, tests, documents and hands over.

## 4. Functional requirements
PR-01: Capture business problem, workflow, frequency, impact, and owner.  
PR-02: Record systems involved, API availability, auth method, rate limits, and costs.  
PR-03: Generate a process map and proposed target workflow.  
PR-04: Record data classification and permissions per integration.  
PR-05: Track tasks, blockers, test evidence, and acceptance.  
PR-06: Store runbooks, rollback steps, and owner contacts.  
PR-07: Record support requests and resolution history.  
PR-08: Export customer handover documentation.

## 5. Non-functional requirements
- Mobile-first and responsive.
- Least-privilege access.
- No secrets in source code or logs.
- Audit trail for approvals and changes.
- Clear error and retry handling.
- Portable data export.
- Accessibility target WCAG 2.2 AA where feasible.
- Performance budgets set after implementation baseline.

## 6. MVP exclusions
- Multi-tenant SaaS billing.
- Autonomous production changes.
- General-purpose workflow builder.
- 24/7 monitoring promise.
- Native mobile applications.
- Customer data warehouse.

## 7. Acceptance criteria
MVP is accepted when a real pilot can be qualified, scoped, implemented, tested, accepted, and handed over using the toolkit without losing authorization or operational records.

## 8. Product analytics
Track lead-to-discovery conversion, discovery-to-paid conversion, delivery lead time, scope variance, defect rate, support hours, repeat use, and gross margin.
