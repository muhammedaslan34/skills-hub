# Skills Hub

Reusable engineering skills for AI coding agents — one repository, multiple skills, independent of project and technology stack.

## Skills catalog

| Skill | Capabilities | Status |
| --- | --- | --- |
| [Database Optimization](skills/database-optimization/) | N+1 prevention, query tuning, index audits, execution plans, pagination, transactions and caching | Available |
| [Clean Architecture](skills/clean-architecture/) | Feature-first CCP, SOLID, modular monoliths, module boundaries, microservice readiness and safe refactoring | Available |
| [Frontend Architecture](skills/frontend-architecture/) | Feature-first CCP, FSD, React/Next.js/Vue/Angular/Svelte, state, accessibility and UI performance | Available |

## Quick start

Clone the repository:

```bash
git clone https://github.com/muhammedaslan34/skills-hub.git
cd skills-hub
```

**Codex (user-level):**
```bash
mkdir -p ~/.agents/skills
cp -r skills/database-optimization ~/.agents/skills/
cp -r skills/clean-architecture ~/.agents/skills/
cp -r skills/frontend-architecture ~/.agents/skills/
```

**Claude Code (user-level):**
```bash
mkdir -p ~/.claude/skills
cp -r skills/database-optimization ~/.claude/skills/
cp -r skills/clean-architecture ~/.claude/skills/
cp -r skills/frontend-architecture ~/.claude/skills/
```

**Windows PowerShell (Codex):**
```powershell
New-Item -ItemType Directory -Force "$HOME/.agents/skills" | Out-Null
Copy-Item -Recurse -Force ./skills/database-optimization "$HOME/.agents/skills/"
Copy-Item -Recurse -Force ./skills/clean-architecture "$HOME/.agents/skills/"
Copy-Item -Recurse -Force ./skills/frontend-architecture "$HOME/.agents/skills/"
```

For Claude Code on Windows, substitute `$HOME/.claude/skills`. Confirm discovery paths for your installed agent/version. For other agents, use their supported skill location or explicitly reference SKILL.md. Reload the agent if required.

## Usage

Ask your agent:

> Use database-optimization to audit the backend. Identify N+1 patterns, missing or redundant indexes and inefficient execution plans. Report evidence and risks before editing.

Or add to AGENTS.md / CLAUDE.md:

> Consult database-optimization whenever creating or reviewing database-backed code. Preserve semantics, authorization and tenant isolation. Validate performance with evidence.

Use the architecture skill alongside database optimization:

> Use clean-architecture to design a modular monolith or audit existing module boundaries. Preserve behavior, transaction guarantees and security; consult database-optimization for persistence changes.

### Frontend project

> Use frontend-architecture to design the frontend using feature-first architecture or Feature-Sliced Design (FSD), applying CCP. Generate the folder structure, dependency boundaries, routing, state ownership and test strategy before implementation.

### New full-stack project

> Use clean-architecture for backend and module boundaries, frontend-architecture for frontend architecture, and database-optimization for database access. Prefer a modular monolith unless requirements justify separate services. Define the folder structure, public APIs, data ownership, security, state management and testing plan before implementation.

### Existing full-stack project audit

> Use all three skills to audit this repository. Identify architectural coupling, circular dependencies, private imports, duplicated state, request waterfalls, N+1 queries and index issues. Report file-level evidence, business risks and an incremental migration plan. Preserve existing business logic, API contracts, UI behavior, permissions, transactions and performance. Do not modify production code before presenting the audit.

### Persistent agent instructions

Add the following to AGENTS.md or CLAUDE.md:

> Consult clean-architecture when designing or modifying backend and system architecture; frontend-architecture when designing or modifying UI, routes, client state or data fetching; database-optimization whenever creating or reviewing database-backed code. Apply only relevant instructions and preserve existing behavior, security and performance. Verify changes with evidence and report limitations.

Skills may be installed and used independently. See each skill README for targeted usage, installation and references.

## Design principles

- Portable instructions and focused, progressively loaded references.
- Evidence over speculative optimization; no fabricated benchmarks.
- Safe diagnostics, explicit authorization for production changes.
- Small, independently installable skills; no runtime dependency in your application.

## Repository layout

```text
skills-hub/
  README.md
  skills/
    database-optimization/
      SKILL.md
      README.md
      references/
        indexing/
      scripts/
    clean-architecture/
      SKILL.md
      README.md
      references/
    frontend-architecture/
      SKILL.md
      README.md
      references/
```

## Contributing a skill

Create `skills/<skill-name>/SKILL.md` with name and description frontmatter, a focused workflow, and clear guardrails. Add optional references, scripts and usage documentation. Test instructions against realistic scenarios, document prerequisites, and update the catalog. Never commit credentials or customer data.

## Updating

Pull the latest changes and reinstall the skill folder. Review changes before using scripts against any database. See each skill README for supported engines and limitations.
