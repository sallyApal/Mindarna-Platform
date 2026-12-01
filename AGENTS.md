# AGENTS.md - Min Darna

## Project
[Two lines: what it is and who it is for.]
Spec: docs/02-spec.md - Domain: docs/03-domain.md - Architecture: docs/04-architecture.md
Decisions: docs/adr/ (read before changing structure)

## Commands
- Install:
- Run:
- Test: (must pass before you finish) 
- Lint:

## Architecture rules
- [From your ADR: modules, boundaries, what may import what]
- Every database schema change = a new migration

## Conventions
- Names follow the glossary in docs/03-domain.md
- One test per acceptance criterion, named after its id (ac_1_2_...)
- User-facing strings live in locale files (ar, en)

## Workflow
- Plan first; wait for approval before writing code
- One story per session; run tests after each step
- Summarise what you did and which criteria pass

## Never
- Never add a dependency without asking
- Never read or write secrets or .env files
- Never edit docs/ or an accepted ADR; propose changes instead