# Scalability and Reliability Plan

## 1. Do not size by guesswork
Known: one community, 17 buildings.
Unknown: flat count, active users, peak concurrent users, API request rate, monthly bill/payment volume, attachment volume, AI requests/day, latency SLO, availability SLO and budget. Capture these before selecting production capacity.

## 2. Scale the modular monolith first
- Stateless FastAPI instances behind a load balancer when needed.
- Managed PostgreSQL with connection pooling.
- Short transactions; never hold a DB transaction open during Claude calls.
- Pagination and bounded filters.
- Composite indexes based on query patterns.
- Cache only safe, non-sensitive or carefully scoped data.
- Durable queue for slow/retryable tasks when operational need appears.
- Object storage for attachments; do not store large blobs in PostgreSQL.

## 3. Database growth
- Index foreign keys and common community/flat/period filters.
- Use `EXPLAIN ANALYZE` on critical reports.
- Avoid N+1 queries.
- Archive only under a documented retention policy.
- Consider read replicas for read-heavy reporting only after measurement.
- Partition high-volume tables only when row counts and query patterns justify it.

## 4. AI scalability and cost
- Keep AI calls asynchronous and time-bounded.
- Use smaller/cheaper models for classification only after evaluation proves quality.
- Use retrieval and minimal context rather than sending entire histories.
- Apply per-user/community rate limits and usage budgets.
- Cache only deterministic, non-sensitive results with correct authorization scope.
- Track tokens, latency, tool calls, errors and user feedback.
- Use a queue for long-running agent workflows.
- Claude outage must not block normal billing, payments or resident access.

## 5. Reliability patterns
- Idempotency keys for retried writes.
- Transactional outbox for reliable events/notifications when needed.
- Bounded retries with exponential backoff and jitter.
- Timeouts and circuit breakers for external services.
- Dead-letter handling for repeated background-job failures.
- Health/readiness checks.
- Backups, restore drills and recovery objectives to be agreed.

## 6. Service extraction criteria
Extract a module only when at least one is demonstrated:
- It needs independent scaling due to measured load.
- It needs independent deployment cadence.
- It has a distinct data/security boundary.
- It causes unacceptable contention or reliability coupling.
- A separate team owns it.
Do not split services solely because a diagram looks more scalable.
