# Deployment architecture: monoliths and microservices

Clean Architecture governs source dependencies and business isolation; deployment topology is a separate decision. Monorepo describes repository organization, not runtime topology.

| Approach | Choose when | Trade-offs |
| --- | --- | --- |
| Traditional monolith | Small, cohesive app with simple CRUD and limited complexity | One deployable; simplest operations; global technical layers may become tightly coupled as features grow |
| Modular monolith | Multiple business capabilities sharing transactional workflows | One primary deployable with enforced module boundaries; in-process calls and local transactions; scale replicas as a unit |
| Microservices | Evidence of independent scaling, releases, fault isolation or team autonomy | Network failures, distributed data consistency, observability, on-call and deployment overhead |
| Hybrid | Existing product boundaries or selectively extracted services | Preserve local transactions within each product and explicit remote contracts between them |

A traditional monolith can still be well engineered. Prefer a modular monolith for a growing cohesive application; a small flat feature-based monolith is sufficient for simple projects.

## Modular monolith reference
```text
src/
  modules/
    orders/
      domain/
      application/
      infrastructure/
      presentation/
      index.ts
    payments/
    inventory/
    notifications/
  shared/
  infrastructure/
  bootstrap/
```
One application composition root wires features. API handlers invoke use cases. Modules call public interfaces in-process, not loopback HTTP. A shared physical database is acceptable: each module owns its tables and mutations; database migrations and connection pools may be centralized. Database access for cross-module reports must use explicitly governed read models or query APIs. A worker may be deployed separately for operational needs; do not equate that with full microservices.

## Transactional workflow
Order placement may require inventory reservation and order creation in one transaction. Use explicit module APIs with a shared transaction scope, preserving locking and concurrency. Record an outbox entry in the same transaction for notification or indexing when reliable eventual consistency is acceptable. Do not use a queue to replace necessary atomic writes.

## Scaling a monolith
Measure latency, throughput, CPU, memory, query counts, connection pools, lock waits and queue lag. Improve indexing, batching and caching where valid; scale stateless replicas and workers independently where appropriate. Preserve tenant isolation and database consistency. Do not infer capacity from architecture diagrams.

## Extracting a service
1. Identify a measurable problem and ownership boundary. Compare simpler alternatives (query optimization, replicas, dedicated workers).
2. Stabilize public contracts, data ownership and dependency direction. Verify there are no hidden shared writes or cycles.
3. Design remote contracts, versioning, deadlines, retry policy, idempotency, authentication, observability and failure recovery.
4. Plan data migration, reconciliation, event delivery, consistency and rollback; do not promise distributed ACID by default.
5. Use an incremental cutover with monitoring. Avoid uncoordinated dual writes. Preserve behavior and verify correctness under failure.
6. Extract only after benefits justify operational and consistency costs.

Media processing, notifications, indexing and independent integrations may be good candidates, but evaluate actual workloads. Financial ledgers, reservations and inventory often share strong invariants; keep them together unless a carefully designed boundary is justified.
