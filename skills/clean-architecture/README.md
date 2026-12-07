# Clean Architecture

A portable skill for designing and evolving feature-first applications, Clean Architecture, CCP, modular monoliths and selective microservices without overengineering.

## Use cases
- Scaffold a new application or feature with a suitable folder structure.
- Review module boundaries, business ownership, dependency cycles and coupling.
- Design a modular monolith and decide whether a separate service is justified.
- Incrementally refactor an existing codebase while preserving business behavior.

## Install
From the repository root:

```bash
# Codex
mkdir -p ~/.agents/skills
cp -r skills/clean-architecture ~/.agents/skills/

# Claude Code
mkdir -p ~/.claude/skills
cp -r skills/clean-architecture ~/.claude/skills/
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME/.agents/skills" | Out-Null
Copy-Item -Recurse -Force ./skills/clean-architecture "$HOME/.agents/skills/"
```

For Claude Code substitute "$HOME/.claude/skills". Verify discovery paths for the installed version. Other agents can explicitly read SKILL.md.

## Example prompts
- Use clean-architecture to design this project as a modular monolith. Generate the folder tree, public module APIs, ownership and dependency rules.
- Use clean-architecture to audit this repository for CCP violations and circular dependencies. Report file-level evidence and a migration plan before editing.
- Refactor this module using clean-architecture; preserve API behavior, database transactions and permissions. Use database-optimization for persistence changes.

## References
- [Monoliths and microservices](references/monolith-and-microservices.md)
- [Folder structures and framework examples](references/folder-structures.md)
- [Module boundaries and principles](references/module-boundaries.md)
- [Refactoring and validation](references/refactoring-and-validation.md)

The skill is instruction-only: no runtime dependencies, no automatic deployment, and no production scripts. Architecture decisions should be validated against actual project requirements and tests.
