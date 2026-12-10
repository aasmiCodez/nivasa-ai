# Architecture Decision Records (ADR) Index

Use one ADR per material decision. Status values: PROPOSED, ACCEPTED, SUPERSEDED.

## ADR-001 — Modular monolith
Status: PROPOSED
Decision: Start with one FastAPI deployable organized into domain modules.
Reason: simplest reliable architecture for one community and a learning-focused project.
Consequence: clear module boundaries are required; no premature microservices.

## ADR-002 — Python FastAPI backend
Status: PROPOSED
Decision: Use Python + FastAPI for APIs and domain services.
Reason: user wants practical Python backend upskilling and Claude/AI integration.
Consequence: Python quality, typing, tests and deployment become core learning outcomes.

## ADR-003 — PostgreSQL as system of record
Status: PROPOSED
Decision: PostgreSQL with SQLAlchemy 2.x and Alembic.
Reason: relational ownership, billing, payment and audit relationships require constraints and transactions.
Consequence: schema migrations and transaction design are mandatory.

## ADR-004 — Supabase Auth as initial identity provider
Status: PROPOSED
Decision: Evaluate Supabase Auth for managed identity; FastAPI remains the application backend and verifies tokens.
Reason: avoid implementing password storage, reset and identity lifecycle from scratch.
Consequence: document JWT verification, role mapping and database access/RLS carefully. Do not expose privileged service credentials.

## ADR-005 — Claude behind an application adapter
Status: PROPOSED
Decision: Integrate Claude through a provider adapter and allowlisted backend tools.
Reason: testability, provider portability, security and controlled business actions.
Consequence: AI is not trusted for authorization or authoritative calculations.

## ADR-006 — PWA before native mobile
Status: PROPOSED
Decision: Build responsive React + TypeScript PWA first.
Reason: original requirement prioritized mobile-first installable web experience.
Consequence: native React Native app is deferred until a concrete need exists.

## ADR-007 — Delay distributed infrastructure
Status: PROPOSED
Decision: Do not add Redis, durable queues, Temporal, Kafka or Kubernetes until measured requirements justify them.
Reason: reduce operational complexity while retaining clear extension points.
Consequence: document thresholds and revisit based on telemetry.
