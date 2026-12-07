# Behavior-preserving refactoring and validation

## Safe migration
1. Baseline existing dependency graph, public contracts, tests, database behavior and known failures. Identify business invariants and owners. Do not assume existing tests are comprehensive.
2. Characterize critical behavior: normal/error paths, permissions, tenant scope, side effects, currency/precision, timestamps, ordering, pagination, retries, offline behavior and concurrency.
3. Select a small pilot. Extract existing pure rules verbatim where possible, introduce ports only where isolation helps, move persistence code without changing SQL semantics, and retain a compatibility facade.
4. Preserve transaction boundaries, locks, isolation, idempotency and atomic audit/outbox writes. A repository must participate in the caller's transaction rather than silently opening a new one.
5. Introduce module-level public interfaces and runtime DI composition gradually. Migrate callers in small changes. Avoid combining behavioral fixes, data migrations and architecture changes.
6. Run baseline and post-change tests in equivalent environments. Compare response semantics, database effects, query counts, latency and failure paths. Add focused regression tests when gaps are found.
7. Remove old compatibility paths only after callers migrate and checks pass. Keep rollback feasible; document any irreversible changes and obtain approval before production operations.

## Enforcement
Use existing lint tooling, compiler visibility, package exports and architecture tests. Add resolved dependency checks (e.g., dependency-cruiser, language-native graph tooling or equivalent) to detect cycles, forbidden imports and private access. Enforce domain purity, application-to-infrastructure restrictions, shared-kernel boundaries, frontend boundaries and ownership rules. Static imports alone cannot prove data ownership; review SQL and runtime behavior.

For legacy projects baseline existing violations and block new ones; make exceptions explicit, owned and time-bounded. Avoid suppressing entire rules to pass CI. Add architecture tests for permitted and forbidden patterns.

## Performance and security
Use the sibling database-optimization skill for N+1, indexes, execution plans, pagination, batching and locks. Do not introduce one query per entity through repository abstractions. Preserve authorized scope for all queries and mutations. Keep efficient projection and aggregation queries; CQRS can mean separate read/write models without separate databases or event sourcing.

Validate with unit tests for policies, application tests for use cases, real database integration tests, cross-module end-to-end tests, contract tests where remote boundaries exist, and concurrency/failure tests for critical flows. Use safe staging environments; do not load-test or migrate production without authorization.

## Example acceptance checklist
- No new cycles, prohibited imports or private API access.
- Public contracts, status/error semantics and business behavior preserved.
- Critical transactional writes succeed or roll back together.
- Permissions, tenant isolation, financial precision and audit unchanged.
- Query growth and performance do not regress on representative workloads.
- Existing tests not weakened; new tests cover extracted policies.
- Rollback, known limitations and unrun checks documented.

Report actual verification results, not assumed success.
