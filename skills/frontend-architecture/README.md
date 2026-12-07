# Frontend Architecture

Portable instructions for building feature-first frontend applications using CCP, Feature-Sliced Design (FSD), explicit module APIs, component composition, state ownership, accessibility and evidence-based performance optimization.

## When to use
- Designing a new frontend or a major feature.
- Reviewing an existing React, Next.js, Vue, Angular or Svelte application.
- Reducing cross-feature coupling, duplicated state, network waterfalls or oversized components.
- Migrating a legacy frontend without changing its existing behavior.

## Install

From the Skills Hub repository root:

```bash
# Codex (user-level)
mkdir -p ~/.agents/skills
cp -r skills/frontend-architecture ~/.agents/skills/

# Claude Code (user-level)
mkdir -p ~/.claude/skills
cp -r skills/frontend-architecture ~/.claude/skills/
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME/.agents/skills" | Out-Null
Copy-Item -Recurse -Force ./skills/frontend-architecture "$HOME/.agents/skills/"
New-Item -ItemType Directory -Force "$HOME/.claude/skills" | Out-Null
Copy-Item -Recurse -Force ./skills/frontend-architecture "$HOME/.claude/skills/"
```

For other coding agents, use the agent's supported skill directory or explicitly reference SKILL.md. Confirm discovery for your installed agent/version. Reload if necessary.

## Usage

### New project

> Use frontend-architecture to design this frontend. Select feature-first or Feature-Sliced Design according to complexity, apply CCP, generate the folder tree and define dependency rules, routing, state ownership, API boundaries and testing strategy before implementation.

### Existing project audit

> Use frontend-architecture to audit this repository. Identify circular dependencies, private imports, misplaced business logic, duplicated state, accessibility problems, request waterfalls and measured performance risks. Report file-level evidence and propose a phased migration. Do not modify production code before presenting the audit.

### Implement a new feature

> Use frontend-architecture to implement this feature. Colocate UI, hooks, validation, API, state and tests; respect module public APIs, existing design system, tenant isolation, loading/error states and accessibility.

### Full-stack project

> Use clean-architecture for domain and backend boundaries, frontend-architecture for the UI, and database-optimization for data access. Preserve all existing business behavior and contracts. Validate the complete user journey.

### Persistent project instruction

Add to AGENTS.md or CLAUDE.md:

> Consult frontend-architecture for frontend implementation and reviews. Prefer feature-first structure, enforce public boundaries, colocate state, preserve accessibility and avoid unnecessary abstractions. Use clean-architecture and database-optimization for relevant full-stack work.

## References
- [Feature-Sliced Design](references/feature-sliced-design.md)
- [Folder structures](references/folder-structures.md)
- [React](references/react.md), [Next.js](references/nextjs.md), [Vue](references/vue.md), [Angular](references/angular.md), [Svelte](references/svelte.md)
- [State management](references/state-management.md)
- [Component design](references/component-design.md)
- [Design system](references/design-system.md)
- [Performance](references/performance.md)
- [Security](references/security.md)
- [Testing and migration](references/testing.md)

Instruction-only, framework-adaptive skill. No runtime dependencies; validate with the actual project and installed framework versions.
