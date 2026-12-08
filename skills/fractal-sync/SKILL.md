---
name: "fractal-sync"
description: "Load after a confirmed code, architecture, or repository-document change to reconcile existing Level 2 constraint manifests, Level 1 navigation, and repository lifecycle, graduate recurring drift into executable gates, and prune dead prose or legacy L3 headers; or when asked for a report-only drift and claim-classification audit. Do not load for bootstrap, bounded-context extraction, or decision lifecycle."
license: "Apache-2.0"
disable-model-invocation: true
metadata:
  author: "yaukwan"
  version: "3.0"
  github: "https://github.com/yaukwan/fractal-skills"
---

# Fractal Sync

Reconcile code and documentation by graduating enforceable rules into executable checks and pruning prose that code already expresses. Keep documentation sparse, current, and limited to irreducible judgment.

## Code-First Gate and Drift Escalation

Apply the 3-way Claim Classification (`skill-design-guidelines`) before writing or keeping any documentation claim:

1. **Restates code or types** — delete the prose; code, types, and directory layout are the truth.
2. **Mechanically enforceable** — graduate the rule into a typed API, compiler check, lint rule, invariant script, or contract test in CI, then delete the prose. Do not rewrite documentation to guard a rule that prose already failed to protect.
3. **Irreducible judgment** — keep minimal prose anchored to the code or external dependency it constrains.

When adding or updating a gate, consolidate into existing lint, test, or CI entry points instead of scattering ad-hoc scripts, and remove obsolete or bypassed checks alongside code changes.

## Write Eligibility

An existing artifact is reconciled or pruned. New manifests are not created here.

| Artifact | Recognized by | Action on sync | Create |
| --- | --- | --- | --- |
| L2 manifest | Non-root `AGENTS.md` with `## Constraints` | Reconcile irreducible rules; graduate enforceable rules to gates; delete file (and its `Local Maps` entry) if no irreducible content remains | Never here; creation belongs to `fractal-agents-fill` |
| Legacy L2 / L3 prose | Non-root `AGENTS.md` with `## Scope`, `## Members`, or `## Docs`; or source-file L3 headers (`INPUT` / `OUTPUT` / `ROLE` / `POS` / `PROTOCOL`) | Never maintain as mirror prose; strip fact-derived sections and legacy L3 headers on affected paths, graduating any real invariant to a gate or L2 `Constraints` | Never |
| Root `AGENTS.md` | The repository-root file | Reconcile existing Level 1 sections | A missing Level 1 section, or the file itself, only on request |

- Leave a nested `AGENTS.md` that has neither `## Constraints` nor legacy L2 sections (`## Scope`/`## Members`/`## Docs`) unchanged.
- A project instruction that excludes a path from fractal writes, such as a root `Global Constraints` rule, overrides this table.

## Workflow

1. **Confirm the outcome.** Establish the confirmed task outcome and affected paths. Complete when the intended contract can be stated without guessing.
2. **Read current truth.** Read root `AGENTS.md`, relevant existing local `AGENTS.md`, affected code, tests, lint/CI invariant checks, current decisions, and repository docs.
3. **Classify and select the write set.** Apply Write Eligibility to every affected path and classify every affected prose claim under the 3-way Claim Classification. Complete when each artifact is classified as reconcile, graduate-to-gate, prune-legacy, excluded, or absent.
4. **Escalate and reconcile outward.** Process affected layers in order:
   - **Graduate enforceable drift**: convert mechanically checkable or recurring rules into types, lint rules, invariant scripts, or contract tests in existing CI entry points, verify the check fails on violation, and delete the corresponding prose.
   - **Strip legacy L3 headers**: remove obsolete `[INPUT]/[OUTPUT]/[ROLE]/[POS]` headers on affected files; graduate real invariants to code/gates or promote non-mechanizable module-wide invariants to L2 `Constraints`.
   - **Reconcile L2 manifests**: update `## Constraints` (and optional `Exceptions`, `Language`, `Skills`) for confirmed non-code changes; strip legacy `Scope`, `Members`, and `Docs` sections; delete an L2 file if pruning leaves no irreducible content.
   - **Reconcile root `AGENTS.md`**: update existing Level 1 sections when top-level topology, `Local Maps` (including deleted L2 files), or irreducible `Global Constraints` changed.
   - **Reconcile repository docs and decision references**: update `docs/` lane placement, indexes, and lifecycle; when a `decision-*` skill was renamed, merged, or removed, rewrite every reference to the old slug in the same operation (see `../decision-capture/references/retirement-and-references.md`, Reference Rewrite).
5. **Prove both directions.** Verify every graduated rule has a passing fail-closed check, every surviving documentation claim resolves against code and passes the Code-First Gate, and no dangling paths or `decision-*` slugs remain.
6. **Report the sync.** List `graduated-to-gate`, `changed`, `pruned`, `checked-no-change`, `blocked`, and `not-maintained` items across code, gates, and documentation.

## Direction Rules

### Code to documentation

Treat implementation changes as evidence, not automatic design authority. If code, types, or tests already express the change, add no prose and delete any prose now made redundant. Update L2 `Constraints` or root navigation only when an irreducible contract changed.

### Documentation to code

Resolve documented paths, modules, and constraints against the repository. If the document records confirmed intended design, align code to it and graduate the check if mechanically enforceable. If the document is stale, delete or correct it. If authority is ambiguous, report one blocker rather than choosing silently.

### Mixed changes

Use the confirmed task outcome as authority and reconcile both diffs against it. Neither side wins merely because it changed most recently.

## Report-only Mode

When the user asks for a drift report, inventory, audit, or health check instead of a sync, write nothing.

1. Set the scope to the paths the user names. When none are named, inspect root `AGENTS.md`, every non-root `AGENTS.md`, legacy L3 headers, active `.agents/skills/decision-*` skills (audit only), and `docs/` lane documents.
2. Read the Canonical References for each layer in scope, then read current truth as in Workflow step 2. No task outcome applies.
3. Classify every documentation claim into `restates-code` (delete), `mechanically-enforceable` (graduate to CI gate and delete), or `irreducible-judgment` (candidate to keep if concise). Flag legacy L2 sections (`## Scope`, `## Members`, `## Docs`), placeholder/empty L2 files, legacy L3 headers, and stale or bypassed invariant checks. For `docs/` documents, check lane placement only; do not rewrite names or frontmatter.
4. Report each finding as `drift` or `prune-candidate`: its path, byte size or layer, the documented claim, classification, conflicting or redundant fact, and the exact gate or deletion a sync would perform. Report checked-clean counts per layer.
5. For every `mechanically-enforceable` claim or recurring drift class, name the exact executable check (type, lint rule, invariant script, or contract test) and target CI entry point that replaces the prose.

Complete when every artifact in scope was audited and no file changed.

## Canonical References

- Read `references/protocol/level2.md` before writing, migrating, pruning, or checking an L2 manifest; it holds the schema and Section Authority.
- Read `references/protocol/level1.md` before changing or checking root navigation or global constraints.
- Read `references/lifecycle.md` when placing, naming, or checking a repository document, or moving it between `engineering / research / postmortem / specs / archive`.
- Read `references/frontmatter.md` when creating repository-document metadata.

The protocol references are the single source of truth for schema meaning.

## Completion Criteria

- Every affected path is classified under Write Eligibility; no new L2 manifest or L3 header was created.
- Every mechanically enforceable drift item was graduated to an executable check (or reported as blocked) and its redundant prose removed.
- Every surviving documentation claim passes the Code-First Gate and resolves against current code.
- Deleted, moved, or pruned entities leave no stale `Local Maps`, indexes, or `decision-*` slug references.
- The final report accounts for gates added/pruned, docs changed/pruned, and any blockers.

## Boundaries

- Bootstrap belongs to `fractal-setup`.
- Bounded-context extraction, creation, or migration of Level 2 `AGENTS.md` files belongs to `fractal-agents-fill`.
- Decision freshness checks, enforcement, creation, update, supersession, merge, and retirement belong to `decision-capture`, as does the reference rewrite that follows a decision-skill rename or removal.
- Postmortem content quality, naming, frontmatter, and prevention graduation belong to `postmortem`; this skill owns later repository lifecycle transitions.
