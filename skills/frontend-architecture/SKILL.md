---
name: frontend-architecture
description: Design, scaffold, audit and incrementally refactor frontend applications using feature-first architecture, Common Closure Principle (CCP), Feature-Sliced Design (FSD), public module APIs, state ownership and component composition. Use for React, Next.js, Vue, Angular, Svelte, frontend folder structure, routing, state management, design systems, performance, accessibility, testing and safe UI refactors.
---

# Frontend Architecture

## Modes
- Design: select the simplest architecture, feature boundaries, routing and state ownership.
- Implement: add feature-local UI, models, validation, API calls and tests consistently.
- Audit: inspect imports, state, data fetching, bundles, accessibility and runtime performance; report evidence before broad changes.
- Refactor: preserve user-visible behavior, routes, contracts and state semantics; migrate in small slices.

## Workflow
1. Inspect existing framework/version, router, rendering modes, package conventions, API contracts, design system, state libraries, tests, localization and deployment constraints.
2. Identify user journeys, screens, business entities, feature ownership and reasons for change. Apply CCP: colocate code that changes together, rather than grouping all UI, hooks and services globally.
3. Choose a flat feature-first structure for simple apps; use FSD or an explicitly documented adaptation for larger apps when its boundaries are useful. Do not impose backend layers on every UI component.
4. Define dependency direction, public APIs, route composition, server/client boundaries, ownership of server and client state, and shared UI primitives.
5. Implement the smallest complete feature. Keep API calls, forms, validation, state, UI and tests near their owner. Extract shared code only when genuinely reusable and independent.
6. Validate type checking, resolved imports, critical journeys, accessibility, responsive layouts, localization, security, data fetching and performance. Measure before claiming improvement.
7. Report changed files, decisions, trade-offs, test results, skipped checks and residual risks.

## Reference structure (FSD-style)
Adapt to the framework; create only layers and files needed.
```text
src/
├── app/                 # providers, router, composition
├── pages/               # route-level screens
├── widgets/             # substantial reusable screen blocks
├── features/            # user actions and use cases
│   ├── create-order/
│   │   ├── ui/
│   │   ├── model/
│   │   ├── api/
│   │   ├── lib/
│   │   └── index.ts
│   └── cancel-order/
├── entities/            # business concepts and reusable entity UI
│   ├── order/
│   └── customer/
└── shared/              # generic UI, API client, config, utilities
```

## Mandatory boundaries
- Higher FSD layers may import lower layers, not the reverse. Slices on the same layer must not import one another by default; compose at a higher layer. App and shared are organized by segments, not business slices. Explicitly document narrow cross-entity exceptions where justified.
- Cross-slice consumers use intentional public entry points; do not expose implementation internals through broad wildcard barrels. Internal files can use relative imports to avoid self-import cycles.
- Keep route entry points thin, respecting framework conventions. Do not introduce a second router or duplicate framework-required folders.
- Keep generic UI primitives independent of business features. Preserve semantics and accessibility in design-system wrappers.
- Colocate state. Distinguish server cache, URL state, form state, local UI state and truly global client state. Avoid duplicating server state in client stores.
- Keep sensitive business decisions, authorization, tenant checks and writes authoritative on the server. Client validation and permission-based UI are usability features, not security boundaries.
- Use safe request cancellation, tenant-aware cache keys, scoped invalidation and bounded pagination; avoid frontend request waterfalls and N+1 network calls.
- Use lazy loading, code splitting, stable keys and virtualization when measured or clearly justified. Do not memoize every component or assume smaller files mean faster rendering.
- Preserve accessibility, keyboard behavior, responsive UI, RTL/i18n and offline behavior when applicable.
- Prefer one deployable frontend with modular features. Do not introduce micro-frontends solely for architecture purity; require independent team/deployment needs and assess runtime, security and UX costs.

## Existing projects
Preserve routes, deep links, navigation, permissions, cache behavior, forms, loading/error states, localization, accessibility, visual behavior and offline flows. Characterize critical user journeys first. Do not redesign the UI, change API contracts, switch state libraries, replace routers or rewrite the whole application without explicit approval. Keep compatibility exports during migration and enforce boundaries incrementally.

## Reference routing
Load only the relevant references:
- FSD layers, CCP, public APIs: references/feature-sliced-design.md
- Simple, FSD and framework folder examples: references/folder-structures.md
- React, Next.js, Vue, Angular, Svelte: references/react.md, references/nextjs.md, references/vue.md, references/angular.md, references/svelte.md
- State and fetching: references/state-management.md
- Components and reusable UI: references/component-design.md, references/design-system.md
- Runtime and bundle performance: references/performance.md
- Security and trust: references/security.md
- Testing, accessibility and migration: references/testing.md

For full-stack boundaries consult clean-architecture. For backend persistence and query optimization consult database-optimization when available. The frontend skill also works independently.

## Output contract
Design: architecture rationale, ownership and dependency map, folder tree, rendering strategy, state ownership and validation plan.
Audit: severity, file:line, observed evidence, affected journey, proposed fix and risks. Label unverified findings.
Implementation: changes, verified checks, performance evidence or not measured, and remaining limitations.
