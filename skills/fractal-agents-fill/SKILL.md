---
name: "fractal-agents-fill"
description: "Load when extracting, creating, refreshing, or migrating sparse Level 2 `AGENTS.md` constraint files for a bounded context or project, keeping only irreducible local invariants, external quirks, exceptions, language, or skills that code and automated checks cannot express. Do not load for bootstrap, ordinary code/document synchronization, decision lifecycle, or report-only audits."
license: "Apache-2.0"
disable-model-invocation: true
metadata:
  author: "yaukwan"
  version: "4.0"
  github: "https://github.com/yaukwan/fractal-skills"
---

# Fractal Agents Fill

Extract irreducible local constraints and external quirks from code and project knowledge, then write sparse Level 2 `AGENTS.md` files only at bounded-context roots that genuinely need them.

## Code-First Gate

Apply the 3-way Claim Classification (`skill-design-guidelines`) before writing any L2 entry:

1. **Restates code or types** — drop it; directory layout, imports, exports, and types are the truth.
2. **Mechanically enforceable** — record it under `Gate candidates` for a type, lint rule, invariant script, or contract test in CI; do not write it as L2 prose.
3. **Irreducible judgment** — write concise prose anchored to the code or external dependency it constrains.

If extraction yields zero irreducible non-code constraints (and no confirmed `Exceptions`, `Language`, or `Skills`), do not create an L2 `AGENTS.md`. Never emit placeholder manifests.

## Inputs and mode

Resolve these inputs from the request and current working directory:

- **project root**: the repository root, or the directory the user names as the project
- **target path**: an optional bounded-context directory, file inside it, or existing `AGENTS.md`

Choose exactly one mode:

- **Target mode** when a target path is supplied: extract constraints for one owning bounded context.
- **Project mode** when only a project root is supplied or the user requests a whole-project fill: discover bounded-context roots and existing non-root `AGENTS.md` files, then process each independently.

Do not ask the user to restate a path that can be resolved from the request or working directory.

## Write eligibility

An L2 manifest is a non-root `AGENTS.md` with a `## Constraints` section. A legacy L2 manifest is a non-root `AGENTS.md` containing `## Scope`, `## Members`, or `## Docs`. Resolve file and `AGENTS.md` targets upward to the candidate bounded-context root, then record the first write basis that applies:

| Basis | Applies when | Effect |
| --- | --- | --- |
| `excluded` | A project instruction excludes the path from fractal writes | Do not write; overrides all other rows |
| `requested` | The bounded context owns the target path named in the request | Create, refresh, migrate, or prune its `AGENTS.md` |
| `existing` | The directory already has an L2 or legacy L2 manifest | Refresh or migrate to pure `## Constraints`; mark for deletion if zero irreducible content survives |
| `confirmed` | A discovered bounded context without an L2 manifest was approved in the Project mode creation confirmation | Create its `AGENTS.md` only if irreducible content exists |
| `declined` / `unconfirmed` | The user declined that module, or the confirmation has no answer | Do not write; list an unanswered confirmation under open questions |

Record every write basis in the final report.

## Target mode

1. Resolve the project root and one owning bounded-context directory. Complete when both paths are unambiguous.
2. Check root `AGENTS.md` and other project instructions for a rule excluding the path from fractal writes, then record the write basis. Complete when it is `requested`, or when `excluded` is reported and the run stops.
3. Read root and nearest ancestor `AGENTS.md`, the local manifest if present, relevant code, tests, lint/CI invariant checks, nearby docs, and overlapping project skills. Read `references/extraction-protocol.md` for evidence and 3-way filtering rules. Complete when every candidate claim is anchored and classified.
4. If an irreducible constraint, external quirk, or domain term remains direction-changing and unresolved, read `references/interaction-protocol.md` and ask one blocking question with a recommendation. Complete when writing is safe or the bounded context is marked blocked.
5. Read `../fractal-sync/references/protocol/level2.md` for the Level 2 schema, disallowed sections, and Section Authority. Write `<bounded-context>/AGENTS.md` only if irreducible content exists; strip legacy `Scope`, `Members`, and `Docs` sections when migrating. If an existing manifest has zero irreducible content after stripping, delete it only with explicit confirmation (or report as a prune candidate). Complete when every surviving bullet passes the Code-First Gate.
6. If root `AGENTS.md` exists, add, update, or remove only this manifest's `Local Maps` entry. Complete when unrelated root content is unchanged.

## Project mode

1. Read `references/project-discovery.md` and collect candidate bounded-context roots and existing non-root `AGENTS.md` files. Complete when all supported signals have been considered.
2. Normalize, de-duplicate, and collapse subfolders aggressively. Keep a nested directory only when it owns distinct irreducible constraints or external quirks that its parent does not cover. Complete when no candidate exists merely because it is a directory or package subfolder.
3. Confirm the creation and deletion set. Default to no creation: write a new manifest only when its basis is `requested` or `confirmed` AND irreducible content exists. Refresh or migrate existing manifests without extra confirmation, but ask once before creating new manifests or deleting empty legacy manifests. A request naming those directories is confirmation; a whole-project request is not. Complete when every candidate has a recorded write basis.
4. Process retained candidates independently with Target mode steps 3 and 5:
   - high confidence with irreducible content: refresh, migrate, or create when basis is `confirmed`
   - medium confidence with an existing manifest: refresh or migrate, but do not create a new file
   - zero irreducible content: skip creation (`skip-no-constraints`) or mark an existing manifest for pruning (`prune-candidate`)
   - low confidence or direction-changing conflict: skip and record the blocker
5. Continue after a blocked bounded context when other contexts are independent. Collect questions, gate candidates, and blockers in the final report instead of running a directory-by-directory interview.
6. Update root `Local Maps` only for manifests actually created, refreshed, migrated, or deleted. Do not regenerate the whole map.

## Write rules

- Never emit `## Scope`, `## Members`, `## Docs`, or placeholder constraints.
- Prefer graduating a mechanically checkable rule to a gate candidate over writing it into `AGENTS.md`.
- If `../fractal-sync/references/protocol/level2.md` is missing, `fractal-sync` is not installed: stop and report it instead of writing a manifest from memory.
- When migrating a legacy L2 manifest, strip `Scope`, `Members`, and `Docs` while preserving irreducible constraints, exceptions, language, and skills. When adding `## Constraints` to a non-fractal `AGENTS.md`, keep unrelated custom instructions intact unless they fail the Code-First Gate and the user approves removal.
- A decision conflict is a `decision_drift_signal`, not authority to modify the decision.

## Output contract

Return an `Extraction Result` using `references/output-format.md`. At minimum report:

- project root and mode
- changed, migrated, unchanged, skipped (including `skip-no-constraints`), pruned/prune-candidates, and blocked paths
- write basis for every candidate
- evidence consulted for each changed module
- gate candidates (mechanically enforceable rules diverted from prose to CI/lint/test)
- decision drift signals and root map updates
- unresolved questions

## Completion criteria

- Every created `AGENTS.md` has basis `requested` or `confirmed` and contains genuine irreducible non-code content; no `excluded` path was written.
- Zero manifests contain `## Scope`, `## Members`, `## Docs`, or placeholder constraints.
- Every written bullet passes the Code-First Gate and has evidence at the required authority level.
- Existing manual intent was not silently replaced.
- Project mode discovered sparse bounded-context roots and did not mirror folder depth.
- Root `Local Maps` changed only for manifests written or deleted in this run.
- The final report accounts for every candidate and lists all diverted gate candidates.

## Boundaries

- Bootstrap belongs to `fractal-setup`.
- Reconciling existing docs and graduating drift after code changes belongs to `fractal-sync`.
- Creating, enforcing, or changing cross-module decision authority belongs to `decision-capture`.
- Report-only drift and claim-classification audits belong to `fractal-sync`; this skill extracts, creates, migrates, or prunes L2 manifests.
