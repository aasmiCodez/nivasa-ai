# Product Requirements Document (PRD)

## 1. Product summary
Nivasa AI is a mobile-first apartment operations platform with an optional Claude-powered operations copilot. It serves a residential community initially containing 17 buildings.

## 2. Problem statement
Apartment operations often rely on fragmented spreadsheets, messages, manual calculations and informal approvals. This creates inconsistent records, delayed maintenance, weak auditability and poor visibility into bills, collections and expenses.

## 3. Product goals
- Maintain a trusted registry of buildings, flats, owners and tenants.
- Make ownership and occupancy changes controlled and auditable.
- Generate accurate maintenance bills and record water readings.
- Record payments, partial payments, receipts and expenses reliably.
- Provide residents with role-appropriate information.
- Give administrators operational and financial visibility.
- Introduce AI assistance without allowing AI to bypass permissions or business controls.

## 4. Non-goals for initial release
- Native iOS/Android applications; start with a responsive installable PWA.
- Automated bank reconciliation or payment-gateway integration.
- Automatic legal verification of ownership.
- Fully autonomous vendor procurement or payments.
- Offline editing of authenticated financial data.
- Microservices or Kubernetes.
- Multi-community SaaS billing and tenant self-service onboarding (design for future extension, but not initial delivery).

## 5. Personas and roles
### Permanent Owner / Administrator
Manages community settings, buildings/flats, owner verification, manager appointments, rates, financial records, notices and audit history.

### Maintenance Manager
A time-bounded appointment (original requirements specify 3–6 months). During the active term, may perform explicitly authorized operational tasks such as readings, bill preparation, payment entry, receipts, expenses and notices. Cannot appoint themselves or extend their own term.

### Owner
Can view permitted community financial summaries, their own flats and relevant notices. May initiate tenant registration and permitted profile updates. Cannot alter financial records.

### Tenant
After approval, can view only permitted information for their current flat, their own payment/receipt history and relevant notices.

### Future support role
Vendor/contact access is not part of the initial permission model. Add only after requirements and data exposure are defined.

## 6. Functional modules
1. Community/building/flat registry.
2. User profile and community membership.
3. Owner claim and verification.
4. Ownership history and transfers.
5. Tenant registration, approval and move-out.
6. Manager appointment and expiry.
7. Maintenance rates and monthly billing.
8. Water readings and configurable water calculation.
9. Payment collection, partial payments and receipts.
10. Expense register and attachments.
11. Financial dashboards and exports.
12. Notices and read tracking.
13. Audit history.
14. AI copilot and controlled tools (later phase).

## 7. Key user journeys
- Admin imports buildings/flats using a validated CSV.
- Admin issues a secure owner-registration link for a flat.
- Claimant submits details; status remains pending until verified.
- Admin approves/rejects claim; approval grants scoped access.
- Owner issues tenant registration link; tenant remains pending until approved.
- Manager enters a water reading; anomalous or missing readings are flagged.
- Authorized manager prepares bills only when required billing rules are configured.
- Manager records a cash/partial payment; transaction creates a unique receipt.
- Owner views permitted reports and notices.
- Resident asks copilot a question; the copilot retrieves only authorized information.
- Maintenance request is classified, ticketed and tracked; consequential actions require approval.

## 8. Non-functional requirements
- Security: deny by default, least privilege, backend authorization, audit trail.
- Privacy: collect only necessary personal data; use fake data in development.
- Reliability: financial operations are transactional and idempotent.
- Performance: pagination, indexes and bounded queries; targets to be set after usage assumptions are known.
- Accessibility: keyboard access, labels, contrast and semantic controls.
- Maintainability: modular monolith, typed interfaces, automated tests and documented decisions.
- Observability: structured logs, correlation/request IDs, metrics and error reporting.
- Recovery: backup and restore process documented and tested before production.

## 9. Cost constraint to validate
The earlier October 2026 specification targeted an initial operating cost of ₹0/month where free tiers make it feasible. Treat this as a historical target to reconfirm, not a guarantee. Before launch, verify current quotas, inactivity policies, backups, storage, bandwidth, support and provider terms. Do not add paid services by default without approval.

## 10. Success measures (targets to be agreed)
- Owner/tenant access-control test pass rate.
- Billing/payment calculation correctness.
- Time to create and resolve maintenance requests.
- Percentage of transactions with complete audit history.
- API latency and availability under an agreed load profile.
- Copilot answer quality and safe tool-use rate.
Do not invent numeric targets before a baseline and expected user volume are agreed.

## 11. Acceptance criteria
See `BUSINESS_RULES.md`, `SECURITY.md` and `TESTING.md`. Every module must include positive, negative, boundary and failure-path tests.
