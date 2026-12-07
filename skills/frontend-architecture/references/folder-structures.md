# Folder structure examples

Illustrative TypeScript paths; adapt to the framework and actual project.

## Simple feature-first application
```text
src/
  app/
  features/
    authentication/
      LoginForm.tsx
      useLogin.ts
      auth.api.ts
      auth.schema.ts
      auth.test.tsx
      index.ts
    orders/
    settings/
  shared/
    ui/
    api/
    lib/
```

## FSD application
```text
src/
├── app/
│   ├── providers/
│   ├── router/
│   └── layouts/
├── pages/
│   ├── dashboard/
│   └── orders/
├── widgets/
│   ├── header/
│   └── order-summary/
├── features/
│   ├── create-order/
│   └── cancel-order/
├── entities/
│   ├── order/
│   └── customer/
└── shared/
    ├── ui/
    ├── api/
    ├── lib/
    └── config/
```

## Detailed feature
```text
features/create-order/
  ui/
    OrderForm.tsx
    OrderDialog.tsx
  model/
    useCreateOrder.ts
    order.schema.ts
  api/
    createOrder.ts
  lib/
    calculatePreview.ts
  tests/
    create-order.test.tsx
  index.ts
```
Public API exports only the entry points consumers require. Internal hooks and mapping remain private. Move truly reusable entity behavior to entities/order, not generic shared. Authoritative totals and permissions remain server-side.

## Next.js App Router adaptation
```text
src/
  app/
    orders/
      page.tsx
      loading.tsx
      error.tsx
    layout.tsx
  views/
    orders/
  features/
    create-order/
  entities/
    order/
  shared/
    ui/
    api/
```
Keep framework route files in app; views can represent the FSD pages layer without a conflicting pages router. Document the adaptation.

## Monorepo
```text
apps/
  web/src/features/
  admin/src/features/
  api/
packages/
  ui/          # generic primitives and tokens
  contracts/   # explicit API contracts
  api-client/  # transport utilities and typed clients
```
Do not share whole business feature internals between unrelated apps just because both use the same framework. Avoid frontend imports of server-only packages.
