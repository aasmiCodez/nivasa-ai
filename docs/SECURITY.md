# Security and Privacy Design

## 1. Security objectives
Confidentiality of resident/tenant and financial data; integrity of ownership and money records; availability of core manual operations; traceability of privileged actions.

## 2. Identity and authorization
- Initial identity provider: Supabase Auth, provisional.
- FastAPI verifies signature, issuer, audience, expiry and relevant claims; do not trust decoded-but-unverified JWTs.
- Map provider subject to internal profile.
- Resolve active community membership server-side.
- Enforce role and resource scope for every request.
- Deny by default. UI visibility is not a security control.
- Database row-level security is a defense-in-depth requirement; document the chosen connection role and transaction-scoped identity context before enabling production access. Never use a privileged bypass-RLS credential for ordinary user requests.

## 3. Registration tokens
- Generate cryptographically random tokens.
- Store only a secure hash where practical.
- Scope to intended community/flat/action.
- Add expiry, revocation, rate limiting and one-time-use semantics where applicable.
- Do not log raw tokens.
- Link submission never grants private access before approval.

## 4. Data protection
- TLS in transit.
- Provider encryption at rest.
- Secrets in environment/secret manager, never Git.
- Private object storage; short-lived signed URLs after authorization.
- Validate upload content, extension, size and ownership.
- Minimize personal data collection and retention.
- Use synthetic data in development and demos.
- Do not expose private data in URLs, logs, analytics or public caches.

## 5. Application security
- Input validation and output encoding.
- Parameterized SQL/ORM.
- CSRF protection where cookie-based auth is used.
- CORS allowlist.
- Rate limits on login, registration links, OTP and AI endpoints.
- Protect against IDOR, mass assignment, injection, SSRF and unsafe file upload.
- Dependency and container scanning in CI.
- Secure headers and production error handling.

## 6. AI-specific security
- Prompt injection is expected; retrieved content and user input are untrusted.
- Never allow arbitrary SQL, shell, filesystem or unrestricted network tools.
- Tool allowlist with strict JSON schemas.
- Reauthorize every tool call against the authenticated principal.
- Do not let model-supplied IDs override server-derived user/community scope.
- Consequential writes require approval and idempotency.
- Minimize data sent to Claude; do not send unrelated resident records.
- Keep API keys server-side.
- Define retention and redaction for prompts/tool events.
- Provide a non-AI fallback for core workflows.

## 7. Audit and incident response
- Append-only audit semantics for sensitive events.
- Correlation IDs for requests.
- Redact credentials and personal data from logs.
- Document backup/restore and access revocation.
- Maintain a security incident contact and response checklist before production.

## 8. Release blockers
No production release if any of the following is true:
- Cross-flat or cross-community access test fails.
- Expired manager can still write.
- Unapproved claimant can access owner data.
- Payment/receipt transaction can become inconsistent.
- Secrets or real personal data are committed.
- Backup restore has not been rehearsed.
