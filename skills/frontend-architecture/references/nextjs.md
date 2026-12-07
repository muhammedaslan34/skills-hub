# Next.js
- Respect App Router or Pages Router already used by the project. Keep required route files thin; use feature modules for product logic.
- In App Router, keep server-only dependencies and credentials out of client components; use client components where interactivity or browser APIs require them.
- Choose rendering and caching intentionally per route. Verify behavior for the installed Next.js version, especially cache invalidation, revalidation and request-specific data. Do not cache tenant-specific or private responses across users.
- Treat server actions, route handlers and API endpoints as untrusted entry points. Validate inputs and enforce authorization on the server on every operation.
- Avoid unnecessary client boundaries and client-side fetch waterfalls; parallelize independent server reads where appropriate. Preserve streaming/loading/error behavior, metadata and deep links.
- Use the framework's supported dynamic import and image handling where appropriate. Measure bundles and hydration cost.
