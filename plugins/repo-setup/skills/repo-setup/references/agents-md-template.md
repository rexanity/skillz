# [Project Name] — Agent Instructions

Shared rules for every coding agent working in this repo (Claude Code, Codex, Cursor, ...).
Tool-specific extras live in that tool's own file (e.g. `CLAUDE.md`).

**Project**: [one-line description]

---

## MANDATORY: TDD + DoD Workflow

**BEFORE coding any task:**

1. **Write tests first** — Red → Green → Refactor. Never skip.
2. **Verify Definition of Done before marking complete:**
   - Tests written AND passing (≥50% coverage)
   - Types/annotations on all public APIs
   - Docstrings on public functions
   - Linting clean (no warnings)
   - No magic numbers (use named constants)
   - No TODOs, no debug print statements
   - No brittle tests: test runtime behavior, contracts and JSON payloads, never code syntax

**Verification commands:**

```bash
# Python/FastAPI
uv run pytest tests/ --cov=app --cov-report=term-missing
uv run ruff check app/ && uv run mypy app/

# TypeScript/Node
bun test --coverage
bun run typecheck && bun run lint

# Rust
cargo test && cargo clippy -- -D warnings
```

*(Customize above for this repo's actual stack)*

---

## Documentation Rules

| What changed? | Where to document |
|---------------|-------------------|
| New feature | `docs/features/{feature-name}/OVERVIEW.md` |
| Architecture decision | `docs/adr/ADR-XXX-{slug}.md` |
| API endpoint changed | Update OpenAPI annotations — no new doc |
| Bug fix | Update troubleshooting guide IF broadly relevant |
| **Feature shipped** | **DELETE implementation docs** — keep only ADR + feature overview |

**Rules:**
1. No implementation docs after feature ships (they become stale)
2. Check existing docs before creating new files
3. Feature docs go in `docs/features/{name}/` — NOT root `docs/`

---

## Database Safety Rules

*(Remove this section if the project has no database)*

**NEVER run without backup:**
- `Base.metadata.create_all()` — can drop/recreate tables (data loss)
- `Base.metadata.drop_all()` — DROPS ALL TABLES

**ALWAYS use migrations** (Alembic, Prisma migrate, etc.) for schema changes.
