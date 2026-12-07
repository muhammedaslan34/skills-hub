# Feature-Sliced Design and CCP

FSD is a frontend organization methodology, not a deployment architecture. CCP groups code with common reasons for change. Use feature-first organization even when full FSD would be excessive.

## Layers (highest to lowest)
| Layer | Responsibility |
| --- | --- |
| app | Composition, routing, providers, global initialization |
| pages | Route-level screens and their composition |
| widgets | Substantial reusable or self-contained screen blocks |
| features | User actions and product use cases |
| entities | Business concepts, model and reusable entity UI |
| shared | Generic UI, API infrastructure, libraries, config |

A slice is a business-focused unit within pages, widgets, features or entities. Segments such as ui, model, api, lib and config group closely related technical roles within a slice. App and shared are exceptions: organize their segments directly.

Imports may point from a higher layer to any lower layer; no same-layer cross-slice imports by default. Compose features in pages/widgets instead of importing one feature into another. Narrow documented entity cross-reference APIs may be justified where supported. Keep public APIs explicit. Do not put business-specific helpers in shared merely to avoid a dependency.

## Decision
Start flat for small applications. Introduce FSD layers incrementally when reuse, multiple screens, complex user flows or team boundaries justify them. Avoid creating empty layers. For existing projects, respect the established architecture and migrate one feature at a time. A documented feature-first adaptation is valid; do not label it strict FSD if it deliberately differs.

## Enforcement
Use existing ESLint/compiler/build tooling or equivalent resolved dependency checks. Verify aliases, relative imports, re-exports, type imports and cycles. Baseline legacy violations, prevent new ones and document exceptions. Use route composition to break dependencies; do not hide cycles behind global stores.
