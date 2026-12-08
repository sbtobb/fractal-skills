# Fractal Skills

[English](./README.md) | [简体中文](./README.zh.md)

[![skills.sh](https://skills.sh/b/yaukwan/fractal-skills)](https://skills.sh/yaukwan/fractal-skills)

AI-native documentation and constraint orchestration skills for coding agent projects — a sparse two-layer context protocol (L1 root navigation / L2 bounded-context constraints) paired with business-semantic `decision-*` skills and gate-first drift escalation.

## Quickstart

```bash
npx skills add yaukwan/fractal-skills
```

`npx skills add` makes all Fractal Skills available to your coding agent.

## Why Fractal Skills

### The problem

Coding agents need project context to make sound architectural and domain choices. In practice, mirroring code structure in prose (per-folder member lists, doc indexes, or file headers that repeat imports and exports) burns context tokens, drifts out of sync, and actively misleads agents. At the same time, mechanically checkable rules written only as prose keep failing across sessions.

### The solution

Fractal Skills enforces a **Code-First Gate** across a **sparse two-layer context protocol** and **routable decision skills**:

1. **Restates code or types** → delete the prose (code, types, and directory layout are the truth).
2. **Mechanically enforceable** → graduate into a typed API, lint rule, invariant script, or contract test in CI, then delete the prose.
3. **Irreducible judgment** → keep minimal prose anchored to code, only where it earns its context window.

| Layer | Scope | What lives here |
|-------|-------|-----------------|
| **Level 1** | Project root (`AGENTS.md`) | Short topology, `Local Maps` to existing L2 files, irreducible repo-wide constraints |
| **Level 2** | Sparse bounded-context root (`<context>/AGENTS.md`) | Required `## Constraints` (irreducible local invariants & external vendor quirks); optional `Exceptions`, `Language`, `Skills`. No `Scope`, `Members`, `Docs`, or empty placeholders |
| **Decisions** | Cross-module authority (`.agents/skills/decision-*/`) | Cross-file business semantics and tradeoffs that cannot be linted; mechanically checkable rules graduate via `ENFORCE` instead |

> Level 3 source-file headers (`[INPUT]/[OUTPUT]/[ROLE]`) are retired. In typed codebases they duplicate imports/exports, drift silently, and waste tokens; `fractal-sync` strips legacy L3 headers and legacy L2 sections (`Scope` / `Members` / `Docs`) rather than maintaining them.

Eight source skills cover the build-and-maintain lifecycle:

1. **Bootstrap** the on-demand `docs/` lane structure (`fractal-setup`)
2. **Extract** sparse bounded-context `## Constraints` into local `AGENTS.md` files (`fractal-agents-fill`)
3. **Reconcile & graduate** L2/L1 constraints, escalate recurring drift to CI gates, and prune dead prose or legacy L3 headers (`fractal-sync`)
4. **Capture or enforce** cross-module decisions (`decision-capture`)
5. **Generate** executable task specs from resolved context (`to-task-specs`)
6. **Execute** approved task specs with verified progress and status writeback (`impl-task-spec`)
7. **Record** reusable root-cause postmortems and graduate prevention into tests or CI gates (`postmortem`)
8. **Guide** skill authoring, Code-First Gate, prompt-tax control, ablation pruning, and validation (`skill-design-guidelines`)

No project-local runtime or configuration is installed. Write eligibility comes from the project itself: an existing L2 `AGENTS.md` (`## Constraints`) is reconciled or pruned if empty, a new one is created only on request where irreducible constraints exist, and deleting one stops its maintenance. To exclude a path, add a rule to the project instructions (such as root `AGENTS.md` `Global Constraints`).

### Core advantages

- **Gates over prose.** Recurring drift and mechanically checkable conventions become types, lint rules, invariant scripts, or tests in CI — then the prose is deleted.
- **Zero mirror bloat.** No per-file L3 headers, no `Members` or `Docs` folder inventories, and no placeholder `AGENTS.md` files.
- **Explicit, high-signal decision authority.** `decision-capture` reserves `.agents/skills/decision-*/SKILL.md` for cross-file business semantics that cannot be linted, retiring obsolete skills by deletion plus `docs/archive/decisions/{slug}.md` tombstones.
- **Single responsibility, composable flow.** Each skill does one thing and composes through `FILL → DECIDE → SPEC → BUILD → POSTMORTEM`, with workflow-only skills marked `disable-model-invocation: true` to avoid per-turn prompt tax.

## Composing with execution-skill ecosystems

Fractal Skills is the **knowledge and invariant substrate**: it maintains sparse `AGENTS.md` constraints, current business-semantic decision authority, task specs, and postmortems. It does not try to own implementation, TDD, debugging, or review loops.

Execution-skill ecosystems consume the context Fractal maintains. Use Fractal to keep bounded-context constraints tight, graduate repeatable rules into CI checks, confirm decision truth before specs, and write postmortems after reusable defect fixes; use your execution skills for build, test, diagnosis, and review.

The `BUILD` stage can use `impl-task-spec` as a thin execution protocol: it tracks verified task completion, records evidence, and updates spec status while composing with the project's existing implementation, test, diagnosis, and review practices.

## Source Skills

- **[fractal-setup](./skills/fractal-setup/SKILL.md)** — Bootstrap the on-demand `docs/` layout (empty lanes with `.gitkeep`) and offer the domain-language bridge. Installs no runtime or configuration.
- **[fractal-agents-fill](./skills/fractal-agents-fill/SKILL.md)** — Extract, create, refresh, or migrate sparse bounded-context L2 `## Constraints` manifests. Drops code-restating facts, diverts enforceable rules to `Gate candidates`, strips legacy `Scope`/`Members`/`Docs`, and skips directories with zero irreducible constraints.
- **[fractal-sync](./skills/fractal-sync/SKILL.md)** — Reconcile existing L2/L1 context and repository lifecycle, graduate recurring drift into executable CI gates, strip legacy L3 headers and legacy L2 sections, and prune empty manifests. Its report-only mode runs a 3-way claim-classification and drift-gate audit without writing.
- **[decision-capture](./skills/decision-capture/SKILL.md)** — Full decision lifecycle: `ENFORCE` mechanically checkable rules as CI/lint/test gates, or create, update, supersede, merge, and retire business-semantic `.agents/skills/decision-*/SKILL.md` skills.
- **[to-task-specs](./skills/to-task-specs/SKILL.md)** — Generate executable task specifications from a PRD, resolved context, or conversation context. Groups tasks by functional domain, inherits decision constraints, and produces verifiable acceptance criteria.
- **[impl-task-spec](./skills/impl-task-spec/SKILL.md)** — Implement or resume an approved task spec, verify tasks before checking them off, and write execution evidence and document status back to the spec.
- **[postmortem](./skills/postmortem/SKILL.md)** — Structured root-cause records for reusable or cross-module defects, prioritizing regression tests, types, and lint/CI gates for prevention instead of adding `AGENTS.md` doc links.
- **[skill-design-guidelines](./skills/skill-design-guidelines/SKILL.md)** — Independent Agent Skills authoring and maintenance guidance covering the 3-way Code-First Gate, prompt-tax discipline, blinded ablation pruning, routing, progressive disclosure, and portable structural checks.

## Orchestration Flow

```
FILL → DECIDE → SPEC → BUILD → POSTMORTEM
```

- **SETUP** — `fractal-setup`: bootstrap the on-demand `docs/` layout, outside the main flow.
- **FILL** — `fractal-agents-fill`: extract sparse bounded-context `## Constraints` into local `AGENTS.md` files (and divert enforceable rules to CI gates).
- **DECIDE** — `decision-capture`: enforce mechanically checkable rules as gates and keep cross-module business-semantic decision skills current.
- **SPEC** — `to-task-specs`: turn resolved context into a build-ready task document.
- **BUILD** — `impl-task-spec`: execute the approved spec with your normal implementation, TDD, diagnosis, and review skills, keeping spec progress and status current.
- **POSTMORTEM** — `postmortem`: record reusable or cross-module root causes and graduate prevention into executable checks.
- **AUXILIARY** — `fractal-sync`: reconcile L2/L1 truth, escalate drift into gates, and prune dead prose outside the main delivery stages.
