# Testing and incremental migration
Baseline existing tests, routes, screenshots if useful, keyboard behavior, loading/errors, query/cache behavior, localization and critical flows. Record known failures before changes.

1. Identify feature ownership and dependency violations; select a low-risk pilot.
2. Move colocated UI, model, API and tests without changing behavior. Keep compatibility exports until callers migrate.
3. Introduce public APIs and import enforcement. Ratchet existing violations rather than suppressing entire rules.
4. Validate pure logic and component behavior with unit/component tests, integration tests for forms/cache/API and end-to-end tests for critical journeys. Include permission failures, tenant switches, retries, slow networks and offline behavior when applicable.
5. Test accessibility with keyboard/manual checks and automated tooling, plus responsive/RTL and visual regression where relevant.
6. Compare routes, state, API requests, rendering and representative performance before/after. Preserve existing tests; never weaken assertions to pass.
7. Document checks actually executed, skipped checks, risks and rollback. Avoid broad UI redesign, library migration or API changes in the same refactoring change.

Prefer assertions on observable user behavior over component internals. Mock remote boundaries deliberately; use realistic integration tests for critical workflows.
