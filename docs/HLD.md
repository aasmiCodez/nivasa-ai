# High-Level Design (HLD)

## 1. Architecture style
A modular monolith with clear domain boundaries. One deployable FastAPI application initially; modules share a PostgreSQL database but do not reach into each other's internals. Extract services only when scale, ownership boundaries or independent release needs justify the operational cost.

## 2. Logical architecture
```mermaid
flowchart TB
  RES[Residents / Owners / Tenants] --> WEB[React + TypeScript PWA]
  ADM[Admin / Maintenance Manager] --> WEB
  WEB --> API[FastAPI API]
  API --> IAM[Identity token verification + RBAC]
  API --> DOM[Domain modules]
  DOM --> PG[(PostgreSQL)]
  DOM --> OBJ[Private object storage]
  API --> AI[AI orchestration adapter]
  AI --> CL[Anthropic Claude API]
  AI --> TOOLS[Allowlisted Python tools]
  TOOLS --> DOM
  API --> OBS[Logs / metrics / traces]
  API -. later .-> Q[Durable job queue]
  API -. later .-> REDIS[Redis cache / rate limits]
```

## 3. Components
- Web client: responsive PWA; typed API client; no authority over permissions.
- API layer: FastAPI routers, request validation, authentication dependencies and response schemas.
- Identity adapter: verifies Supabase Auth JWTs initially; identity provider is replaceable.
- Authorization: role, community, flat ownership/occupancy and manager appointment scope.
- Domain services: registry, onboarding, ownership, billing, water, payments, expenses, notices, reports and audit.
- Persistence: SQLAlchemy 2.x repositories and PostgreSQL constraints.
- AI adapter: Anthropic SDK wrapper; prompts, tool schemas, timeouts and usage telemetry.
- Tool layer: allowlisted functions that call domain services, never arbitrary SQL.
- Object storage: private attachments with short-lived authorized access.
- Observability: structured logs, metrics, traces and error reporting.

## 4. Trust boundaries
1. Browser to API: untrusted client; validate all fields and identity.
2. API to database: least-privilege application role; transaction-scoped user/community context where database row policies are enabled.
3. API to Claude: send minimum necessary context; model output is untrusted.
4. Claude tool request to backend: validate schema, user authorization, business state and approval requirement independently.
5. File upload: validate size/type, store privately, scan where feasible, and authorize every download.

## 5. Deployment topology (initial)
- Frontend static hosting/CDN.
- FastAPI container/service.
- Managed PostgreSQL.
- Managed identity provider.
- Private object storage.
- CI pipeline for checks and deployment.
- Separate development, test and production environments.
Exact providers, regions, backup tiers and monthly costs are OPEN decisions.

## 6. Evolution path
### Stage 1 — MVP
One API deployment, PostgreSQL, managed identity, private file storage. No mandatory Redis, queue, service mesh or Kubernetes.

### Stage 2 — Operational growth
Add durable background jobs/outbox processing, caching and rate limiting based on measured need. Add read replicas only if database read load warrants them.

### Stage 3 — AI workflows
Add MCP server boundary for standardized tool exposure, durable workflow orchestration for long-running tasks, evaluations and human approval inbox.

### Stage 4 — Multi-community / SaaS
Enforce community isolation in every domain and database query. Add tenant-level configuration, per-community quotas and observability. Consider service extraction only with evidence.

## 7. Scalability principles
- Include `community_id` in domain ownership and query scope from the beginning, even though initial launch is one community.
- Index foreign keys and common filters; use composite indexes based on actual queries.
- Paginate all list endpoints.
- Use transaction boundaries for financial workflows.
- Use idempotency keys for retried write operations.
- Move slow or retryable tasks to a durable queue when needed.
- Keep AI calls outside database transactions.
- Apply timeouts, bounded retries and provider circuit-breaking.
- Avoid N+1 queries; inspect query plans.
- Establish load profiles and SLOs before capacity sizing.

## 8. Availability and failure behavior
- If Claude is unavailable, core manual operations remain available.
- If object storage is unavailable, reject attachment operation clearly without losing the parent business transaction.
- If email/SMS delivery is unavailable, retain notification status and support retry; do not falsely mark delivered.
- Payment/receipt transaction failure must roll back as a unit.
- Database unavailability must fail closed; do not serve stale financial data as current.
