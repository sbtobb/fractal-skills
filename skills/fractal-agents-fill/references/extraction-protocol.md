# Module Contract Extraction Protocol

Use this protocol for every Target mode extraction and for each retained Project mode candidate.

## Evidence order

Use evidence in this order. A lower source may clarify a higher source but must not silently override it.

1. Current user-confirmed intent and the existing local `AGENTS.md`
2. Relevant project skills, especially `.agents/skills/decision-*/SKILL.md`
3. Ancestor `AGENTS.md`, module README, design docs, and interface docs
4. Public entry points, exports, build configuration, lint/CI invariant checks, and tests
5. Call relationships, directory structure, and names
6. Git history, only as a staleness or recurring-defect signal

Keep a short evidence ledger while extracting: `claim -> source path -> authority level -> classification`. Drop unsupported or code-restating claims instead of filling sections.

## 3-way claim filter

Before accepting any candidate claim into an L2 manifest, classify it:

1. **Restates code or types** — drop it. Imports, exports, signatures, schemas, and folder structure already prove it.
2. **Mechanically enforceable** — do not write it into `AGENTS.md`. Record it under `Gate candidates` with the exact type, lint rule, invariant script, or contract test that should enforce it in CI.
3. **Irreducible judgment** — candidate for L2 `AGENTS.md`, kept concise and anchored to the code or external dependency it constrains.

## Field extraction

Only extract sections defined by `../fractal-sync/references/protocol/level2.md`. Never emit `## Scope`, `## Members`, or `## Docs`.

### Constraints

Record only irreducible local invariants, non-obvious boundaries, and external library/vendor/runtime quirks that code, types, lints, and tests cannot express. Require evidence from user intent, existing manifest, project decisions, external dependency behavior, or tests/configs demonstrating a non-obvious constraint.

Good candidates:
- External library or vendor quirks (for example, SDK flags, DOM/canvas attributes, or third-party API edge cases that cannot be typed away).
- Concurrency, locking, idempotency, or transactional ordering invariants that span multiple calls and are not enforced by types alone.
- Explicit bounded-context boundary rules that cannot be caught by import lints.

Bad candidates (drop or divert to `Gate candidates`):
- Directory listings, file inventories, or summaries of exported functions/types.
- Import direction, naming, or file-placement rules enforceable by a linter or repo-invariant script.
- Placeholder bullets such as `No module-specific constraints; inherit ancestor constraints`.

When extraction finds zero irreducible constraints (and no confirmed `Exceptions`, `Language`, or `Skills`), do not create an L2 `AGENTS.md`; if one already exists, mark it as a `prune-candidate`.

### Exceptions

Record deliberate, current deviations and their reason. Require explicit authority; unusual code alone is not proof that a deviation is intentional. Remove an exception when explicit evidence shows it ended.

### Language

Record domain terms only when confirmed by the user, an existing manifest, a current decision, or another authoritative project document. Code names may reveal candidates but cannot settle vocabulary alone.

### Skills

Include only project-local skills whose behavior applies specifically to this bounded context. Each entry must name both the skill path and its concrete trigger:

```md
- `.agents/skills/decision-payment-flow/SKILL.md`: Read before changing payment orchestration or provider boundaries.
```

Do not list globally installed skills, every project skill, or a skill without a bounded-context trigger.

## Legacy migration

When refreshing a legacy non-root `AGENTS.md` that contains `## Scope`, `## Members`, or `## Docs`:

- Strip `## Members` and `## Docs` completely.
- Inspect `## Scope`: drop any line that merely summarizes the folder or restates code; move any genuinely irreducible boundary rule into `## Constraints`.
- Strip any `## Constraints` bullets that restate code or are mechanically enforceable (list the latter under `Gate candidates`).
- If zero irreducible sections survive, mark the file as `prune-candidate` (delete on confirmation and remove its root `Local Maps` entry).

## Conflicts

Section Authority in `../fractal-sync/references/protocol/level2.md` decides how each section merges. When evidence conflicts:

- resolve observable facts from the repository
- preserve unresolved intent and mark the bounded context blocked
- emit `decision_drift_signal` when a local constraint conflicts with a decision skill
- never resolve decision authority inside this skill

## Confidence

- **High**: irreducible constraints have at least one authoritative intent or external-quirk source and current structural evidence; no direction-changing conflict remains.
- **Medium**: current structure and an existing manifest agree, but independent intent evidence is incomplete.
- **Low**: constraints are inferred mainly from names or layout, or authoritative sources conflict.

Confidence controls Project mode creation. It does not bypass creation confirmation, sparsity, or the 3-way claim filter.
