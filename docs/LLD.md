# Low-Level Design (LLD)

## 1. Backend package layout
```text
backend/
  app/
    main.py
    core/             # config, logging, security, dependencies
    api/v1/            # routers and API composition
    modules/
      identity/
      communities/
      buildings/
      flats/
      residents/
      ownership/
      occupancy/
      managers/
      billing/
      water/
      payments/
      expenses/
      notices/
      reports/
      audit/
      copilot/
    integrations/
      identity_provider/
      anthropic/
      object_storage/
    db/
      base.py
      session.py
      models/
      migrations/
  tests/
```

Each module should contain `router.py`, `schemas.py`, `models.py` where relevant, `service.py`, `repository.py` and tests. Do not create empty layers without a real responsibility.

## 2. Request lifecycle
1. Receive request and assign request/correlation ID.
2. Validate request schema.
3. Verify identity-provider token.
4. Resolve user principal and active community membership.
5. Authorize role and resource scope.
6. Execute domain service.
7. Use explicit transaction for state-changing operations.
8. Write audit event in the same transaction for sensitive changes.
9. Serialize response using Pydantic response schema.
10. Emit structured telemetry without secrets or unnecessary personal data.

## 3. Ownership claim state machine
`DRAFT -> PENDING_REVIEW -> APPROVED | REJECTED | CANCELLED`
- Submission never grants verified owner permissions.
- Approval requires authorized administrator and evidence/reference according to community policy.
- Approval creates a time-bounded ownership record.
- Transfer closes old record and creates new record using effective dates in one transaction.
- Overlapping ownership periods rejected unless co-ownership is explicitly configured.
- Reversal/correction is an audited operation, not destructive editing.

## 4. Tenant occupancy state machine
`DRAFT -> PENDING_APPROVAL -> ACTIVE -> ENDED | REJECTED | CANCELLED`
- Registration token is random, hashed at rest, scoped, expiring and revocable.
- Link possession does not grant data access.
- Approval creates occupancy with effective dates.
- Move-out revokes future access but preserves history.
- Co-tenants and multiple active occupancy rules remain configurable/open.

## 5. Manager appointment state machine
`PENDING -> ACTIVE -> EXPIRED | REVOKED`
- Appointment duration must follow the approved policy (original scope: 3–6 months).
- Active status is computed/validated server-side using effective dates.
- Expired manager cannot write through API or direct database access.
- Manager cannot self-appoint or extend their own term.
- Historical records remain readable only according to policy.

## 6. Billing workflow
1. Load approved maintenance rate configuration for period.
2. Load water reading status and prior reading.
3. If water rules or reading are missing, mark water component pending.
4. Calculate using Decimal/NUMERIC and approved rounding rules.
5. Preview bill.
6. Authorized person reviews and finalizes.
7. Persist bill and line-item snapshots in transaction.
8. Prevent duplicate flat/period bills except audited correction/reissue.

Do not enable final water billing while water formula, units, rate, meter rollover and rounding are unresolved.

## 7. Payment workflow
1. Authenticate and authorize collector.
2. Validate bill is payable and amount is positive.
3. Require idempotency key for retryable submission.
4. Lock relevant bill/balance rows or use safe atomic update strategy.
5. Validate amount against outstanding balance and approved overpayment policy.
6. Insert payment.
7. Recompute balance transactionally.
8. Allocate unique receipt number transactionally.
9. Insert immutable receipt/payment snapshot.
10. Insert audit event.
11. Commit; only then return receipt.

Never generate a valid receipt before commit. Corrections, voids and refunds are separate audited workflows.

## 8. AI copilot tool lifecycle
1. API authenticates the human and builds a minimal user context.
2. AI orchestrator sends a versioned prompt and allowlisted tool definitions to Claude.
3. Claude may request a tool.
4. Backend validates tool schema and rechecks authorization and current domain state.
5. Read-only tool executes and returns minimized data.
6. Write-capable tool creates a proposed action or pending workflow.
7. Human approval is collected where required.
8. Domain service executes approved action with idempotency and audit.
9. Claude summarizes result; backend does not trust model-generated claims about success.

## 9. Error model
Use a consistent envelope:
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be processed.",
    "request_id": "opaque-request-id",
    "details": []
  }
}
```
Do not expose stack traces, SQL, secrets or internal provider responses to clients.
