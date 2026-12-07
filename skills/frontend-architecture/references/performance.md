# Frontend performance
Measure representative devices, networks and real journeys. Baseline loading, interaction and rendering using suitable field/lab tools, network traces, bundle analysis and framework profilers. Track LCP, INP and CLS where relevant, as well as route-specific latency, memory, JS execution and API counts. Distinguish measurements from estimates.

- Split code by route or expensive feature; avoid excessive tiny chunks and indiscriminate prefetch.
- Optimize images, fonts and critical resources using the framework's supported mechanisms; avoid layout shifts.
- Remove request waterfalls, duplicate requests and N+1 calls; use caching and scoped invalidation.
- Virtualize long lists where useful while preserving keyboard navigation and accessible semantics.
- Avoid unnecessary client-side rendering and global state subscriptions; profile before adding memoization.
- Clean up subscriptions, timers, listeners and aborted requests.
- Compare before/after under equivalent conditions. Do not claim speedups from file reorganization alone. Do not trade correctness, accessibility or security for performance.
