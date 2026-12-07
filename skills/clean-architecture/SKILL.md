---
name: clean-architecture
description: Design, scaffold, review and incrementally refactor feature-first software using Clean Architecture, Common Closure Principle (CCP), SOLID, DDD boundaries and modular monoliths. Use for folder structure, module ownership, use cases, dependency inversion, circular dependencies, architecture audits, monolith design and evidence-based microservice extraction.
---

# Clean Architecture & Modular Monolith

## Modes
- Design: identify business capabilities, boundaries, deployment topology and a minimal folder structure before implementation.
- Implement: follow existing conventions; add feature-local code and enforce dependency direction.
- Audit: report concrete evidence, coupling, cycles, ownership and risks before proposing changes.
- Refactor: preserve behavior; migrate incrementally with regression tests and rollback.

## Workflow
1. Inspect requirements, existing code, architectural decisions, framework conventions, entry points, data ownership, tests and deployment constraints. Do not infer a boundary from a folder name.
2. Identify business capabilities, actors, reasons for change, invariants and workflows. For existing projects, inspect dependency graphs and Git co-change history when available; distinguish evidence from hypotheses.
3. Choose the simplest deployment topology that satisfies requirements. Default to a feature-first modular monolith for cohesive new applications. Preserve existing deployment boundaries unless evidence and explicit scope justify changes.
4. Propose module ownership, public APIs, allowed dependencies, transaction boundaries and folder structure. Group code by feature or use case, not technical type alone.
5. For complex modules isolate domain policies, application use cases and ports, infrastructure adapters, and presentation. For simple CRUD use a flat feature folder. Do not generate empty layers or unnecessary interfaces.
6. Implement the smallest useful slice. Keep business rules in their owner; compose workflows through public interfaces and inject adapters at the composition root.
7. Validate tests, resolved import graphs, cycles, security, transactions, query counts and performance. Apply the database-optimization skill when touching persistence.
8. Report decisions, trade-offs, evidence, tests run, skipped checks, remaining risks and rollback. Never claim verified compliance or performance without evidence.

## Architecture rules
- CCP: group components that change for the same reasons and at the same times; separate different reasons for change.
- CRP: avoid forcing consumers to depend on unused components. REP: align independently reusable components with coherent release units.
- ADP: prohibit dependency cycles. SDP: depend toward stable components. SAP: balance stability and abstraction; avoid unnecessary interfaces.
- Apply SOLID, especially SRP and DIP; use DRY for business knowledge, KISS and YAGNI to avoid premature abstraction.
- Domain must not import database drivers, ORM, web frameworks, transport, queue clients or provider SDKs. Application depends on domain and appropriate ports; adapters implement ports. Presentation invokes use cases; composition wires concrete dependencies.
- Expose intentional public module interfaces. No private deep imports, cross-module writes or shared utility dumps. Keep shared kernel minimal. Feature-specific logic remains with its owner even if reused.
- Centralize business decisions, not unrelated technical files. Preserve efficient set-based reads and bulk operations. Read models may join across owned tables through explicitly approved query interfaces.
- Keep atomic operations in one transaction where required; use transaction-scoped ports or a unit of work. Use reliable outbox and idempotent consumers for asynchronous side effects when justified.
- Enforce authentication, authorization, tenant isolation, validation, least privilege, secret handling and auditability. Do not trust frontend permission checks.
- Prefer in-process module calls in a monolith. Do not replace them with HTTP, brokers or distributed transactions merely for architectural purity.
- Microservices require independently justified deployment/scaling, data ownership, failure isolation and operational capacity; folder separation alone is not microservice readiness.

## Reference folder structure
Illustrative TypeScript names; adapt to the language and framework. Keep actual entry points and framework-required route locations.

```text
src/
├── modules/
│   ├── authentication/
│   │   ├── domain/
│   │   ├── application/
│   │   ├── infrastructure/
│   │   ├── presentation/
│   │   └── index.ts
│   ├── users/
│   ├── payments/
│   ├── subscriptions/
│   └── notifications/
├── shared/
│   ├── errors/
│   ├── types/
│   └── utilities/
├── infrastructure/
│   ├── database/
│   ├── cache/
│   └── queue/
└── bootstrap/
```

Each feature owns its relevant models, services, controllers, use cases, repositories, validation, events and tests, but only create what is needed.

## Frontend integration
- Apply CCP to frontend features too: colocate UI, hooks, state, API calls, validation and tests.
- Do not force backend domain/application/infrastructure layers onto every UI feature. For complex frontends, consider Feature-Sliced Design or a documented feature-first adaptation.
- Preserve framework-required route structure, accessibility and rendering boundaries; keep authoritative business rules and authorization on the server.
- Consult the sibling frontend-architecture skill when available for FSD, state ownership, React, Next.js, Vue, Angular, Svelte, design systems, performance and safe UI migration.

## Existing projects: mandatory guardrails
- Same inputs, outputs and side effects; preserve business rules, error semantics, API contracts, financial precision, permissions, audit, tenant isolation, offline compatibility and transaction guarantees.
- Establish characterization and regression tests before moving critical rules. Separate behavioral fixes from structural changes.
- Do not rewrite the entire repository, change deployment topology, perform destructive migrations or modify public contracts without explicit approval.
- Preserve locking, isolation, idempotency, query semantics, batching, indexes and performance. Never weaken tests to make a refactor pass.
- Prefer small independently reviewable changes, compatibility facades, baseline architecture violations and ratchet enforcement.

## Reference routing
Load only relevant references:
- Topology, traditional monolith, modular monolith and microservices: references/monolith-and-microservices.md
- Project, complex feature, simple CRUD and framework examples: references/folder-structures.md
- Domain, dependency direction, SOLID and component principles: references/module-boundaries.md
- Safe migration, testing, transactions and enforcement: references/refactoring-and-validation.md

## Output contract
For design: architecture choice and rationale, ownership map, dependency direction, folder tree, transaction and security considerations, test strategy and trade-offs.
For audit: severity, file:line, evidence, affected modules, business risk, proposed fix and validation. Mark unverified findings.
For implementation: scope, changes, tests and architecture checks actually run, remaining risks and next steps.
