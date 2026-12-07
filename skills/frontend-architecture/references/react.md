# React
- Keep UI and user-action hooks near their feature. Use components for rendering, hooks for reusable stateful behavior, and pure functions for transformations.
- Use the project's router and data-fetching conventions. Keep query keys and mutations in the owning feature or entity, and invalidate related caches deliberately.
- Derive values during render when practical; avoid effects to synchronize redundant state. Effects synchronize external systems; ensure cleanup and stale-request handling.
- Keep local state close to consumers; use context or a store only for genuinely cross-tree state. Split providers when measured update patterns justify it.
- Use stable list keys, semantic HTML, accessible forms and error boundaries. Measure renders with profiling before adding memoization.
- Preserve existing framework and React version conventions. Do not force a particular state or form library.
