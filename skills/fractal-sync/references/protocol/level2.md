# Level 2 Protocol

Level 2 is the sparse bounded-context constraint layer. An L2 manifest exists only at a bounded-context root that carries irreducible local invariants, boundaries, or external quirks that code, types, lints, and tests cannot express.

## Required Sections

```md
## Constraints
- <irreducible local invariant, boundary, or external library/vendor quirk, naming the code anchor it constrains>
```

## Optional Sections

```md
## Exceptions
- <deliberate current deviation and why>

## Language
**Term**: <one or two sentence definition>
_Avoid_: <synonym, ambiguous phrase>

## Skills
- `.agents/skills/decision-example/SKILL.md`: <when work in this bounded context should load it>
```

## Disallowed Sections

Do not include `## Scope`, `## Members`, or `## Docs`:

- Directory layout, imports, exports, and types are the source of truth for module structure and members.
- `docs/` lanes and code anchors replace per-folder `Docs` link lists.
- Never write placeholder constraints (such as `No module-specific constraints; inherit ancestor constraints`). If a directory has no irreducible non-code constraints, do not create an L2 `AGENTS.md` (and delete an existing empty one).

## Section Authority

Every skill that writes an L2 manifest applies this policy.

- `Constraints`: intent and external quirks. Preserve existing irreducible rules; add a rule only when it passes the Code-First Gate (cannot be expressed by code, types, lints, or tests) and has confirmed intent, external vendor/runtime evidence, or current decision authority; remove a rule when a confirmed task outcome ends it or when it is graduated into an executable CI check; report any unconfirmed code/rule contradiction instead of silently deleting the rule.
- `Exceptions`: intent. Add a confirmed deviation; remove one when explicit evidence says it ended.
- `Language`: intent. Add only vocabulary with confirmed intent or the authority of an existing project document.
- `Skills`: fact-derived. Keep only project-local skills relevant to this bounded context with a concrete trigger; remove stale or zero-signal pointers.

Confirmed intent is a user statement, a confirmed task outcome that states the rule or term, or a current decision skill. Implementation details alone are not intent.

A confirmed task outcome contradicts a rule when the outcome itself changes or ends that rule. Code that breaks a rule while the outcome is silent on it does not contradict the rule; report it (and prefer graduating the rule to a machine check).

## Hard Rules

- Create L2 manifests sparsely at bounded-context roots only; never mirror folder depth.
- Every `Constraints` entry must pass the 3-way Claim Classification (`skill-design-guidelines`): delete claims that restate code/types, graduate mechanically checkable rules to lint/type/test/CI gates, and keep only concise irreducible judgment anchored to code.
- Keep this manifest focused on current truth, never history, timestamps, `Dependencies`, or `Review Triggers`.
- `Language` is the fractal-native glossary source; do not create or synchronize `CONTEXT.md` for fractal-managed language.
- When migrating a legacy L2 manifest that contains `## Scope`, `## Members`, or `## Docs`, strip those fact-derived sections and retain only irreducible `Constraints` (and valid optional sections). If nothing irreducible remains, delete the file and remove its root `Local Maps` entry.
