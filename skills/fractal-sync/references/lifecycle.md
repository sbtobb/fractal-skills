# Repository Lifecycle Rules

## Document Lanes

- `docs/engineering/`: implementation notes, benchmarks, debt, migrations, and workarounds
- `docs/research/`: explorations, alternatives, and experiments
- `docs/postmortem/`: defect and incident root-cause records
- `docs/specs/`: AI-generated executable task specifications
- `docs/archive/`: retired documents and tombstones

Design decisions live at `.agents/skills/decision-{slug}/` and are managed by `decision-capture`; they are not a repository document lane. Retiring a decision skill removes it from `.agents/skills/` and leaves its body as a tombstone at `docs/archive/decisions/{slug}.md`.

## Naming

- Use lowercase kebab-case unless a lane requires a date prefix.
- Apply these patterns when a document is created; keep the name of an existing document.
- Engineering: `query-perf-benchmark.md`
- Research: `cache-alternatives.md`
- Postmortem: `YYYYMMDD-bug-description.md`
- Specs: `YYYY_MM_dd_task-name.md`
- Archive: preserve the original searchable name when possible.

## Archive Rule

When archiving a document, record:
- death date
- reason
- replacement
- last relevant links

When moving a document into `docs/archive/`, update active indexes and leave a tombstone or replacement pointer where callers would otherwise lose the trail.

## AGENTS.md Rule

- `AGENTS.md` describes current state only.
- Do not append dated history to root or local `AGENTS.md`.
- Do not add `Dependencies` or `Review Triggers` unless the repository has an explicit convention that consumes them.
- Do not keep `Scope`, `Members`, or `Docs` in nested `AGENTS.md` files; delete empty L2 files rather than maintaining boilerplate.
- Update sections in place rather than treating the file as an append-only log.
