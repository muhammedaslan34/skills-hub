# Frontend security and trust boundaries
- Treat browser code, inputs, local storage and client state as untrusted. Authentication, authorization, tenant scope and financial/business invariants must be enforced by the server.
- Never expose private keys, provider secrets or server-only environment variables in client bundles. Avoid storing sensitive tokens or personal data in persistent browser storage; use the project's reviewed authentication approach.
- Render untrusted content safely; avoid raw HTML or sanitize with appropriate maintained tooling. Validate external URLs and file inputs; server validation remains mandatory.
- Consider XSS, CSRF, clickjacking, CORS, redirects and CSP in the context of the actual authentication and deployment design.
- Isolate private query caches and persisted state across user/tenant switches and logout. Avoid leaking data through logs, analytics, error reports, SSR caches or service workers.
- Check permission-based UI but never treat hidden buttons or routes as authorization. Respect least privilege and deny by default at server boundaries.
- Review dependencies and report risks; do not claim security compliance from folder structure alone.
