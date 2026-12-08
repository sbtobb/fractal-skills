# Level 1 Protocol

Level 1 is the root context layer. It orients an agent quickly at repository entry without duplicating code structure.

## Standard Sections

```md
## Project
- Phase:
- Last Reviewed:
- Primary Domains:

## Traversal
1. Start here: pick the owning bounded context from Local Maps.
2. Read that bounded context's AGENTS.md (if present) for irreducible local constraints and external quirks before editing.
3. Load matching .agents/skills/decision-* skills for cross-module business semantics before changing contracts.

## Topology
- `path`: <what lives here>

## Local Maps
- `path/to/AGENTS.md`: <bounded context and irreducible constraint focus>

## Global Constraints
- <irreducible repo-wide rule>
```

## Optional Sections

```md
## Active Context
- `path`: <why it matters now>
```

## Section Authority

- `Project`: mostly intent. Update when project phase or primary domains are deliberately redefined.
- `Traversal`: protocol fact. Keep aligned with this Level 1 protocol.
- `Topology`: fact-derived. Refresh when top-level repo structure or doc lanes change.
- `Local Maps`: fact-derived. Keep entries aligned with existing sparse Level 2 `AGENTS.md` files; remove an entry when its L2 file is deleted or pruned.
- `Global Constraints`: intent. Every rule must pass the Code-First Gate: graduate mechanically checkable repo-wide rules into types, lints, tests, or CI gates and delete the prose; keep only irreducible repo-wide rules.
- `Active Context`: task-local intent. Keep only current high-signal links.

## Hard Rules

- Keep root context short and navigational.
- The root file is project-owned. Synchronize the sections it already has; add a missing section only on request.
- Put global synchronization logic in the `fractal-sync` protocol instead of scattering local trigger sections.
- Do not turn the root file into an implementation dump or per-folder inventory.
- Keep `Local Maps` synchronized opportunistically when creating, refreshing, or pruning a Level 2 manifest; use Report-only Mode to audit drift.
