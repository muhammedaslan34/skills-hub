# Vue
- Colocate feature SFCs, composables, API modules, schemas and tests; keep route pages as composition roots.
- Use props and events for clear component contracts; avoid hidden shared mutable state. Use provide/inject or a store only when scope and ownership justify it.
- Keep computed values pure. Watchers should serve explicit side effects with cleanup and avoid duplicate derived state.
- Respect existing Vue Router, Nuxt and state tooling. Keep Nuxt file-based routes and server-only modules in their required locations.
- Use stable keys, semantic templates, accessible controls and route-level lazy loading where appropriate. Verify SSR and hydration if used.
