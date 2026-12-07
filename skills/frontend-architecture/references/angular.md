# Angular
- Organize routes, components, services, models and tests around business features. Respect existing standalone or NgModule conventions.
- Use dependency injection with explicit provider scopes; do not accidentally create duplicate instances or global mutable feature state.
- Keep templates focused on presentation; move complex pure rules into testable functions. Use signals or RxJS according to installed versions and project conventions.
- Clean up subscriptions and handle errors, cancellation and loading explicitly. Avoid unnecessary nested subscriptions and repeated HTTP requests.
- Lazy-load routes where useful, preserve accessibility and use profiling before changing change-detection behavior.
- Enforce boundaries with existing workspace tooling and public feature APIs rather than creating an NgModule for every file.
