# Project Module Discovery

Use this only in Project mode. Discovery proposes sparse bounded-context candidates; Write eligibility in `SKILL.md` and the 3-way claim filter in `references/extraction-protocol.md` separately decide whether each candidate is written, migrated, skipped, or pruned.

## Candidate signals

Collect candidates from all available signals:

1. Existing non-root `AGENTS.md` files (including legacy manifests to migrate or prune)
2. Root `AGENTS.md` `Topology` and `Local Maps` paths
3. Top-level bounded-context roots and workspace package roots
4. Subtrees that own a distinct external integration, state machine, persistence/ledger boundary, or vendor quirk

Ignore generated output, dependencies, caches, vendored trees, and VCS metadata, unless a project instruction excludes the path from fractal writes: report that path once as an `excluded` candidate.

## Boundary normalization (Sparsity-first)

- Normalize every candidate to a project-relative directory.
- Never mirror folder depth or turn every subdirectory into a manifest.
- Collapse leaf folders, UI subcomponents, utilities, and thin wrappers into their owning bounded-context root.
- Keep a nested child only when it owns distinct irreducible constraints or external vendor quirks that its parent does not cover.
- Treat an existing legacy `AGENTS.md` as an audit target, not automatic proof that the directory deserves to keep a manifest.

## Candidate decision

For each candidate, record:

```text
path | signals | confidence | write basis | action
```

Actions:

- `create`: high confidence, genuine irreducible content exists, no L2 manifest exists, write basis `confirmed`
- `refresh`: high or medium confidence with an existing pure-Constraints L2 manifest that retains irreducible content
- `migrate`: existing legacy L2 manifest (`Scope`/`Members`/`Docs`) stripped down to pure `## Constraints`
- `prune`: existing manifest has zero irreducible content after filtering and deletion is confirmed (otherwise `prune-candidate`)
- `unchanged`: existing L2 manifest already passes the Code-First Gate and reflects current truth
- `skip-no-constraints`: no irreducible non-code constraints found; do not create a manifest
- `skip`: write basis `declined`, `unconfirmed`, or `excluded`, or evidence is too weak to create
- `blocked`: authoritative evidence conflicts or an irreducible constraint remains direction-changing

Project mode must account for every normalized candidate with exactly one action.

## Interaction rule

Do not interview the user once per candidate. Ask the single confirmation from `SKILL.md` covering proposed creations and empty-manifest deletions, continue independent work, then report blocked candidates and diverted gate candidates in the final report. Ask another immediate question only when one ambiguity changes the project-wide boundary model and would invalidate the remaining discovery.
