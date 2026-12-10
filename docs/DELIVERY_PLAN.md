# Delivery Plan

A milestone-based plan. Estimates should be added only after the user confirms available weekly hours and the business-rule questions.

## Milestone 0 — Product and architecture baseline
- Approve working product name and repository visibility.
- Review PRD, HLD, LLD, data model, security and open questions.
- Confirm identity, hosting, data retention and budget assumptions.
- Record accepted decisions as ADRs.

Exit: no unresolved architecture contradiction; critical financial rules remain explicitly blocked.

## Milestone 1 — Repository and engineering foundation
- Create GitHub repository and branch protection.
- Scaffold frontend and backend.
- Add formatting, linting, type checking and CI.
- Add Docker development environment and `.env.example`.
- Add health endpoint and test skeleton.

Exit: clean clone can run locally; CI green.

## Milestone 2 — Identity and registry
- Integrate identity provider.
- Build profiles, community membership, buildings and flats.
- Implement role/resource authorization.
- Seed synthetic data for 17 buildings.
- Add negative authorization tests.

Exit: no cross-flat data leakage in tests.

## Milestone 3 — Owner and tenant lifecycle
- Registration links, claims, approvals and expiry.
- Ownership history and transfer state machine.
- Tenant occupancy, approval and move-out.
- Manager appointment and expiry.

Exit: historical data preserved and access revoked correctly.

## Milestone 4 — Finance foundation
- Confirm maintenance rates and billing calendar.
- Implement bill preview/finalization.
- Confirm water formula before enabling water charge.
- Implement payments, partial payments, receipt numbering and audit.
- Expenses and financial summaries.

Exit: transaction, reconciliation and boundary tests pass.

## Milestone 5 — Notices and reporting
- Notices and audience targeting.
- CSV/PDF exports.
- Financial dashboard and audit search.

Exit: role-appropriate reports and private attachments verified.

## Milestone 6 — AI copilot
- Claude adapter and prompt versioning.
- Read-only tools first.
- Golden dataset and evaluations.
- Maintenance triage and resident support.
- Approval workflow for proposed write actions.
- MCP boundary only after tool contracts stabilize.

Exit: AI cannot bypass authorization; safe fallback works.

## Milestone 7 — Production readiness
- Load profile and SLOs.
- Security review and dependency scan.
- Backup/restore rehearsal.
- Observability and incident runbook.
- Pilot with synthetic/test accounts, then controlled real-user pilot after consent and governance.

Exit: release checklist signed off.
