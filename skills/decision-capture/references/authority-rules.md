# Decision Admission Signals

Use these signals as helper rules while deciding whether the current task deserves
a decision skill at `.agents/skills/decision-{slug}/SKILL.md` or an executable check via `ENFORCE`.

Decision skills are reserved for **current, irreducible system-level business semantics and design truth** that code, types, lints, and tests cannot express.

## Positive signals

A topic is a good candidate for a decision skill when most of these are true:

- it encodes cross-file business semantics, domain invariants, or eligibility/scoring rules that cannot be linted
- it affects multiple modules, teams, or future workstreams
- it defines a durable tradeoff or domain boundary that code cannot enforce mechanically
- it would cause silent semantic bugs if undocumented
- it is expected to remain true beyond the current task or PR

## Negative signals (reject or graduate via `ENFORCE`)

A topic is not a good candidate for a prose decision skill when any of these dominate:

- it is mechanically checkable (file/folder layout, import boundaries, naming, framework wiring, route/bundle splitting, worker/client isolation) — choose `ENFORCE` and express it as a lint rule, invariant script, type, or contract test instead of prose, because structural prose drifts and actively misleads agents
- it only matters to one module or one feature (belongs in code, tests, or sparse L2 `## Constraints` if non-mechanizable)
- it is mainly a local implementation tradeoff or debugging note
- it is still just exploration input
- it can be fully understood from code, types, or existing tests
- it is likely to expire quickly

## Merge and Separation Criteria

Merge when one change would normally require loading both skills. Keep separate when:
the merged index would exceed roughly 250 lines of decision content; one of them is
reached by a domain the others never touch; or they have no shared invariant.
Merging is not the goal — one authority per co-load unit is.
