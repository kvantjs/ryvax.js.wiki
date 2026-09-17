# Platform Capabilities

Ryvax.js exposes provider-neutral interfaces for common application platform concerns. These interfaces describe lifecycle and ownership; they do not choose a vendor or hide application policy.

## Authentication and authorization

Authentication establishes identity. Authorization decides whether that identity may perform an action on a resource. Keep these checks separate and enforce resource ownership near the data access boundary, not only in a page or UI component.

Use signed sessions, secure cookie attributes, CSRF protection where cookies are used for browser mutations, key rotation, expiration, and explicit revocation behavior. Never log raw tokens or complete session payloads.

## SQL and migrations

Use parameterized queries, transactions for multi-step invariants, and migration files with checksums and status reporting. Migrations should be deterministic, reviewable, and safe to retry or roll back according to the database's actual guarantees.

## Cache and storage

The response cache supports bounded policies such as TTL, tags, invalidation, stale-while-revalidate, and concurrent-miss deduplication. A cache is not the source of truth. Define what happens on a miss, stale result, invalidation race, and process restart.

Storage ownership must specify durability, naming, access control, retention, and deletion behavior. Do not assume that local filesystem writes persist on every deployment target.

## Jobs and resilience

Background work should have an idempotency key, retry policy, concurrency limit, timeout, and dead-letter behavior. Retries need jitter and must not amplify a downstream outage. Circuit breakers and bounded upstream fetch policies make failure modes explicit.

## Health and observability

Separate liveness from readiness. A process can be alive while a required database or upstream dependency is unavailable. Emit structured logs with request IDs, metrics for latency and failures, and traces where the provider supports them.
