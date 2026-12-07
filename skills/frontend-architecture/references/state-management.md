# State and data fetching

| State type | Preferred owner |
| --- | --- |
| Server state | Query cache or framework loader/server rendering |
| URL state | Router parameters/search params |
| Form state | Form or feature-local model |
| Ephemeral UI | Local component or nearest common owner |
| Shared client state | Small scoped context/store when multiple features truly need it |

Do not copy server cache into a global store by default. Use canonical keys that include tenant, user scope where needed, filters, pagination and locale. Clear or isolate private caches on sign-out and workspace switching. Invalidate precisely after mutations. Define optimistic update rollback, concurrency behavior, cancellation and retry safety; avoid retrying non-idempotent writes blindly.

Use bounded pagination, batched API calls and parallel independent requests. Avoid one request per rendered row, request waterfalls, unbounded prefetch and repeated polling without need. Distinguish server cache from HTTP/browser cache and explicitly control private data. Use selectors/subscriptions to avoid broad updates. For offline flows preserve queued mutations, idempotency, conflict resolution and source-of-truth rules.
