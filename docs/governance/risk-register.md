# Risk Register

| Risk | Likelihood | Impact | Mitigation | Trigger |
|---|---|---|---|---|
| No validated willingness to pay | Medium | High | Interviews, paid discovery, narrow pilot | Repeated interest but no purchase |
| Scope creep | High | Medium | SOW, exclusions, change control | Unapproved requests |
| Provider API changes | Medium | High | Version pinning, monitoring, adapters | Deprecation notice/errors |
| Credential exposure | Low/Med | Critical | Secret storage, least privilege, rotation | Secret in logs/repo |
| Customer data leakage | Low/Med | Critical | Tenant isolation, minimization, access tests | Cross-tenant access |
| Provider cost spike | Medium | High | Quotas, alerts, customer-owned billing | Usage exceeds budget |
| Founder capacity bottleneck | High | High | Productized scope, WIP limits, runbooks | Delivery delays |
| Platform dependency | Medium | Medium | Provider-neutral adapters, export | Provider terms/pricing shift |
| Weak unit economics | Medium | High | Time tracking, support caps, pricing review | Margin below threshold |
| Legal/privacy non-compliance | Medium | High | Local legal review, notices, contracts | New data processing/use |
| Reputation from failed automation | Medium | High | Staging, approvals, rollback, incident comms | Incorrect production action |

Risk ratings are initial judgments and should be updated from real evidence.
