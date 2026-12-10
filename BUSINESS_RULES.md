# Business Rules and Invariants

## 1. Roles and permissions
| Capability | Admin / Permanent Owner | Active Manager | Owner | Tenant |
|---|---:|---:|---:|---:|
| Manage buildings/flats | Yes | No, unless explicitly delegated | No | No |
| Approve owner claims/transfers | Yes | No | No | No |
| Approve tenant registrations | Yes / configured approver | If delegated | No | No |
| Appoint manager | Yes | No | No | No |
| Enter water readings | Yes | Yes, during appointment | No | No |
| Finalize bills | Per policy | Only if delegated | No | No |
| Record collections | Yes | Yes, during appointment | No | No |
| Edit expenses | Yes | Yes, during appointment | No | No |
| View community summaries | Yes | Scoped | Read-only permitted summary | No |
| View own flat data | Yes | If needed for duty | Yes | Current permitted flat only |
| Publish notices | Yes | If authorized | No | No |

This matrix is a starting point. Confirm all delegated manager permissions and tenant visibility before production.

## 2. Ownership
- A registration submission is a claim, not proof.
- Only an authorized approver can verify and activate ownership.
- Ownership records are effective-dated and historical.
- Transfers do not silently transfer old personal balances, credits or tenant relationships.
- Financial liability during sale requires explicit policy and an audited adjustment/assumption workflow.

## 3. Tenant registration
- Owner creates a flat-scoped link.
- Token is unguessable, expiring, revocable and stored hashed.
- Submission is pending until approval.
- Move-out revokes access but does not erase history.

## 4. Manager appointment
- Original scope specifies appointments of 3–6 months.
- Manager cannot self-appoint or self-extend.
- Expiry immediately removes write permission.
- Expired manager history remains auditable.

## 5. Maintenance billing
- Original draft rates: ₹1,200/month for 1 BHK and ₹1,600/month for 2 BHK. Treat as proposed initial configuration requiring owner confirmation, not hard-coded constants.
- Each bill stores the rate applied at the time.
- Billing period, issue date, due date, arrears, late fees, credits and finalization rules require confirmation.
- Prevent duplicate bills for a flat/period.

## 6. Water
- Missing reading is PENDING, never zero.
- Detect duplicate, lower-than-previous and unusual readings.
- Overrides require reason and audit.
- Formula, rate, units, minimum charge, rounding and meter rollover are OPEN. Block final water billing until approved.

## 7. Payments and receipts
- Support partial payments.
- Outstanding balance is calculated transactionally.
- A partial payment never marks the bill fully paid.
- Each successful payment has a unique receipt.
- Failed transaction creates no valid receipt.
- Overpayment, refund, void and reissue rules require approval.
- Distinguish billed, collected, exempted, outstanding, expenses incurred and expenses paid.

## 8. Expenses
- Record incurred date, category, description/vendor, amount, incurred/paid status, payment date/method and optional private attachment.
- Do not overwrite/delete financial history silently.

## 9. Audit
Record actor, action, entity, timestamp, safe before/after summary and reason for sensitive changes. Never record passwords, OTPs, tokens or registration-link secrets.
