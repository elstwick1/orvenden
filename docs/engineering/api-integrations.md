# API & Integration Strategy

## Supported integration patterns
1. REST/JSON APIs.
2. Webhooks with signature verification.
3. OAuth 2.0 / OAuth 2.1 where supported.
4. API keys stored as secrets, never in source or browser code.
5. MCP servers for tool interoperability where host/provider support exists.
6. Scheduled polling only when webhooks are unavailable and rate limits permit.

## Connector contract
Every connector must document:
- Provider and API version.
- Base URL and endpoints used.
- Authentication and exact scopes.
- Data read and data written.
- Rate limits, quotas, pricing and terms.
- Timeout, retries, idempotency and pagination.
- Error mapping and recovery.
- Data retention and deletion behavior.
- Test fixtures and acceptance scenarios.

## MCP design
- Expose narrow, task-oriented tools.
- Use descriptive names and typed schemas.
- Separate read and write operations.
- Require confirmation for consequential writes.
- Validate all arguments server-side.
- Return concise structured results and actionable errors.
- Apply per-user authorization and tenant isolation.
- Never treat tool output as trusted instructions.

## Provider-neutral AI adapter
Define an internal interface for model provider, model identifier, request options, structured output, token/usage metadata, timeout and error mapping. Provider-specific SDKs remain behind adapters. No provider is a required system dependency.

## Security checklist
- Verify webhook signatures and replay windows.
- Validate OAuth state and PKCE where applicable.
- Rotate/revoke credentials.
- Enforce least privilege.
- Redact secrets and personal data from logs.
- Rate limit public endpoints.
- Protect against SSRF, injection, replay and confused-deputy behavior.
- Test failure and permission-denied paths.

## Integration acceptance
A connector is not production-ready until happy path, invalid input, unauthorized access, timeout, provider error, rate limit, duplicate event, retry, and recovery scenarios are tested.
