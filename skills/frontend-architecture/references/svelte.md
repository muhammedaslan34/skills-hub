# Svelte and SvelteKit
- Organize feature components, state, API calls and tests by ownership. Respect the project's Svelte version and reactivity conventions.
- Keep SvelteKit route and load/action files in required framework locations; delegate reusable feature logic to owned modules.
- Keep server-only modules and secrets off the client; validate and authorize server actions and endpoints.
- Avoid request-shared mutable state for per-user data in SSR. Scope stores/state to the feature or request as appropriate.
- Preserve semantic markup, keyboard interaction, navigation, loading/error handling and hydration behavior. Measure before optimizing.
