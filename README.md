# Nivasa AI
## Intelligent Apartment Operations Platform

> Working product name. Verify domain, GitHub namespace and trademark availability before public launch.

Nivasa AI is a secure, mobile-first apartment operations platform for residents, owners, tenants, apartment administrators and maintenance managers. It combines conventional apartment-management workflows with an AI copilot powered by Claude.

## Product principles
1. Correctness before automation, especially for money, ownership and access.
2. Human approval for consequential or irreversible actions.
3. Backend-enforced authorization; never trust the browser or the AI model.
4. Auditability for financial, ownership and administrative changes.
5. Modular monolith first; extract services only when evidence justifies it.
6. AI augments deterministic business workflows; it does not replace them.

## Initial scope
- One residential community with 17 buildings.
- Building and flat registry.
- Owner and tenant onboarding, verification and access lifecycle.
- Ownership history and approved transfers.
- Maintenance billing and water readings.
- Cash/partial payments and receipts.
- Expenses, notices, reports and audit history.
- AI copilot for resident support and operational assistance.

The initial flat count, resident count, peak concurrent users and production service-level objectives are not yet confirmed. Do not invent these values.

## Technology direction
- Frontend: React + TypeScript + Vite, responsive PWA.
- Backend: Python + FastAPI, modular monolith.
- Data: PostgreSQL, SQLAlchemy 2.x, Alembic.
- Identity: Supabase Auth as the initial managed identity provider (provisional decision); FastAPI verifies tokens and enforces application authorization.
- AI: Anthropic Claude API through a dedicated adapter and controlled backend tools.
- Storage: private object storage; provider to be finalized.
- Tests: pytest, Vitest/React Testing Library, Playwright.
- Delivery: Docker, GitHub Actions; hosting provider to be finalized.

## Repository map
```text
.
├── frontend/
├── backend/
├── docs/
├── infrastructure/
├── tests/
├── .claude/
├── CLAUDE.md
├── README.md
└── .env.example
```

## Status
This repository blueprint is a design baseline, not a claim that the application has been implemented. Decisions marked OPEN must be resolved before the affected production workflow is enabled.

## Start here
1. Read `CLAUDE.md`.
2. Read `docs/PRD.md`.
3. Read `docs/HLD.md` and `docs/LLD.md`.
4. Read `docs/DECISIONS.md` and `docs/OPEN_QUESTIONS.md`.
5. Ask Claude to produce a plan; do not start code generation until the plan is reviewed.
