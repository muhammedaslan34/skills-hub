# Component design
- Prefer composition and small meaningful interfaces. Components should have a coherent reason to change; do not split merely by line count.
- Separate generic UI primitives from business feature components. Keep feature-specific forms and actions with the feature.
- Extract complex calculations, validation and mapping into pure testable functions when useful. Avoid duplicated business rules or recreating backend authority.
- Use props and events for clear data flow, and avoid excessive prop drilling only where a scoped provider or composition improves it.
- Keep loading, empty, error, disabled and success states intentional. Preserve focus after dialogs and mutations; announce meaningful async status to assistive technology.
- Keep list keys stable and identity-based. Use memoization only when measured or clearly necessary. Avoid generic mega-components with dozens of flags.
