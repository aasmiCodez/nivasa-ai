# Testing Strategy

## Backend
- pytest for unit and integration tests.
- Test domain services independently of HTTP.
- Test API validation, authentication, authorization and error mapping.
- Test migrations against clean and upgrade databases.
- Test PostgreSQL constraints and transaction behavior.
- Use property/boundary tests for money, billing and date calculations.

## Frontend
- Vitest + React Testing Library.
- Test role-based UI states but never treat them as the security boundary.
- Test loading, empty, error, denied and success states.
- Accessibility checks for critical flows.

## End-to-end
- Playwright for owner claim, approval, tenant onboarding, bill review, partial payment, receipt and notice journeys.
- Use synthetic data only.
- Include negative cross-flat and cross-community access cases.

## AI evaluation
- Golden dataset for resident questions and maintenance classification.
- Evaluate answer groundedness, correct refusal, correct tool selection, authorization behavior and escalation.
- Test prompt injection and malicious content in notices/attachments.
- Test Claude timeout, rate limit and malformed tool arguments.
- Verify model never calculates authoritative balances or bypasses approval.

## CI quality gates
1. Formatting and lint.
2. Backend static checks/type checks.
3. Frontend type check/lint.
4. Unit tests.
5. Database/RLS authorization integration tests.
6. Build.
7. Critical E2E tests.
8. Dependency/security scans.

Never mark a check as passed unless CI or local command output confirms it.
