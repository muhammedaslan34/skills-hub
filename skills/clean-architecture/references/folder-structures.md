# Feature-first folder structures

These are examples, not mandatory templates. Follow framework conventions and create only useful files.

## Project example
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

## Complex business feature
```text
modules/payments/
├── domain/
│   ├── entities/payment.ts
│   ├── value-objects/money.ts
│   ├── policies/refund-policy.ts
│   └── events/payment-confirmed.ts
├── application/
│   ├── commands/create-payment.ts
│   ├── commands/confirm-payment.ts
│   ├── commands/refund-payment.ts
│   ├── queries/get-payment.ts
│   ├── queries/list-payments.ts
│   └── ports/
│       ├── payment.repository.ts
│       └── payment-gateway.ts
├── infrastructure/
│   ├── persistence/payment.repository.ts
│   ├── adapters/provider-gateway.ts
│   └── mappers/payment.mapper.ts
├── presentation/
│   ├── controllers/payments.controller.ts
│   └── validators/payment.schema.ts
├── tests/
│   ├── unit/
│   └── integration/
├── payments.module.ts
└── index.ts
```
Alternatively group each command/query with its own DTO, validator and test as a vertical slice inside application. Domain policies remain in domain; do not duplicate business knowledge per slice.

## Simple CRUD feature
```text
modules/categories/
├── categories.model.ts
├── categories.service.ts
├── categories.repository.ts
├── categories.controller.ts
├── categories.schema.ts
├── categories.test.ts
└── index.ts
```
Omit a repository abstraction if framework-native persistence is adequate and no meaningful boundary is gained. Extract pure policies when complexity grows.

## Multi-application monorepo
```text
apps/
  api/         # HTTP composition
  web/         # frontend feature modules
  worker/      # background composition
packages/
  core/        # business modules shared by API and worker
  contracts/   # intentional versioned boundaries
  database/    # schema, migration tooling, connection setup
  ui/          # generic UI components
tooling/
```
Keep feature-specific adapters with the owning feature even when database connection setup is shared. Separate packages only for real ownership, build, release or runtime needs. Avoid global barrels that expose internals.

## Framework adaptation
- TypeScript/NestJS: feature modules own controllers, DI registration and minimal exports; pure domain is framework-free. Bind ports using injection tokens at composition.
- React/Vite: feature-local components, hooks, queries, state, validation and tests. Shared UI primitives must not depend on business features.
- Next.js: keep required app/ or pages/ routes, use thin route entry points and feature folders; keep server-only code and secrets out of client bundles.
- Laravel/PHP: respect framework routes, migrations and service providers; organize domain/application actions and persistence by feature; avoid leaking Eloquent models into pure domain rules where meaningful.
- Rust/Axum: use feature modules, traits for justified ports, route composition and infrastructure adapters; avoid crate proliferation; manage visibility with pub(crate) and explicit public interfaces.
- Other languages: preserve idiomatic package/module structure and framework entry points while enforcing ownership and dependency direction.

## Anti-pattern
Global controllers/, services/, repositories/ and models/ containing unrelated business capabilities often spread one change across technical folders. This is a warning signal, not proof of CCP violation; verify reasons for change and actual dependencies.
