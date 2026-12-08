# Blocking Interaction Protocol

Use this only when evidence cannot safely settle an irreducible local constraint, external quirk, or domain term.

## Before asking

Check code, tests, lint/CI invariant checks, nearest manifests, relevant project skills, nearby docs, and settled conversation context. Observable facts and mechanically enforceable rules should be resolved without asking.

## Ask one blocking question

Ask one focused question with:

- the conflicting evidence
- the constraint wording (or gate recommendation) each answer would produce
- a recommended answer and reason

Useful forms:

> The existing manifest forbids **X**, but current code breaks **X** and no lint or test enforces it. I recommend keeping **X** as an irreducible constraint (or graduating it to a CI check) rather than silently deleting it. Is **X** still intended truth?

> The existing manifest preserves local constraint **A**, but decision skill `decision-billing` requires **B**. I recommend blocking this manifest and recording a `decision_drift_signal` until authority is resolved. Agreed?

> Code uses **account** for two objects, while the current decision defines this bounded context's term as **customer account**. I recommend recording the precise term in `## Language` and excluding the ambiguous synonym. Is that intended language?

The user may answer `skip` to leave the claim unwritten or `done` to stop questioning and report the bounded context as blocked. Do not continue detail questions after the direction is safe.
