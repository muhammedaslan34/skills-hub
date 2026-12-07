# Component cohesion and dependency boundaries

## Principles
SRP: a module or class should have one coherent reason for change tied to its responsible actor. CCP applies the idea at component level: group changes driven by the same business reason and timing. CRP reduces unnecessary consumer dependencies; REP aligns reuse and release granularity. These cohesion principles trade off, so avoid applying all as rigid folder rules.

ADP prohibits component cycles. SDP favors dependencies on components that are stable relative to their consumers. SAP balances stability with appropriate abstraction. DIP directs high-level policies toward abstractions rather than low-level details. SOLID also includes OCP (extend through appropriate variation points), LSP (substitutable implementations preserve contracts) and ISP (small client-specific interfaces).

## Dependency direction
```text
presentation -> application -> domain
infrastructure -> application ports / domain
bootstrap -> concrete adapters + use cases
```
Arrows represent source imports, not runtime control flow. Domain has no ORM or web framework imports. Application owns the contracts it needs; concrete persistence and remote adapters implement them. Composition wires dependencies. Authorization and tenant checks must be enforced at trusted application boundaries as well as transport where needed.

## Public interfaces and ownership
- Define public API, allowed dependencies, data owner, invariants and transactional operations for every substantive module.
- Keep internal helpers private. Use explicit exports rather than exposing all internals. Enforce resolved imports including aliases, type-only imports, re-exports and dynamic imports where supported.
- Avoid cycles by moving cross-feature orchestration to an owning workflow or extracting truly shared stable concepts. Do not conceal cycles in a shared folder or event bus.
- A module may use other business capabilities through public commands/queries; coupling is not automatically a defect. Assess volatility and reasons for change.
- Shared utilities are generic and business-independent; shared kernel concepts require explicit ownership and coordinated changes.
- Transport DTOs should not define core domain behavior. Mapping is justified at boundaries; avoid redundant mapping and excessive layers.
- Domain entities and value objects are useful for invariants; simple CRUD can use records and functions. Prefer explicit functions over ceremonial abstractions.

## Auditing
Build module-level dependency and co-change graphs; exclude generated files, vendor files and mass formatting changes as appropriate. Correlation in Git history is a signal, not proof of shared responsibility. Document hotspots, fan-in/fan-out, cycles, broad exports, shared writes, mixed responsibilities and actual change impact. Verify with representative workflows and tests.
