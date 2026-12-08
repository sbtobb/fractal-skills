---
name: "postmortem"
description: "Load when bugfix, regression, incident, or reliability work should leave behind a reusable root-cause record, especially after expected behavior has been restored. Do not load for pure feature work, cosmetic polish, formatting, or behavior-preserving refactors"
license: "Apache-2.0"
metadata:
  author: "yaukwan"
  version: "2.0"
  github: "https://github.com/yaukwan/fractal-skills"
---

# Postmortem

## Core Rule

Produce a postmortem when the primary nature of the task is **defect correction** and the root cause is reusable or crosses module boundaries. When the fix is local and the root cause is not reusable, record the change in the changelog instead of a postmortem.

## Workflow

1. Determine whether the task is primarily defect correction; read `references/decision-rules.md` for mixed or unclear cases
2. Read `templates/postmortem-template.md` for required evidence, output structure, and quality checks; collect implementation evidence and draft the postmortem
   - Write the body text in the language that project or user instructions set for documents; when none sets one, use the language of the user's request
   - Keep the template's frontmatter keys and section headings unchanged
3. Read `references/naming-and-placement.md` and save the document under its naming and placement rules
4. Graduate prevention using the Code-First Gate (`skill-design-guidelines`):
   - Prefer converting each prevention item into a regression test, type constraint, or lint/CI gate (add it in the same change when in scope, or record the concrete gate target as a follow-up)
   - Do not add `## Docs` retrieval links to nested `AGENTS.md` files
   - Only when a prevention rule is irreducible and cannot be enforced mechanically (such as an external vendor quirk), flag it as an L2 `## Constraints` candidate for `fractal-sync`
5. Reread the saved postmortem and verify any added test or gate; return the document path and prevention outcomes in the final delivery

## Boundaries

- This skill owns whether defect work deserves a postmortem, its quality bar, its naming, placement, and frontmatter, and classifying its prevention into gates vs irreducible constraint candidates.
- Lifecycle transitions and `AGENTS.md` synchronization belong to `fractal-sync`.

## Final Handoff Requirement

When you complete a bugfix, the final delivery must include:

- fix summary
- verification method
- postmortem document path
- brief root cause and prevention summary
- prevention outcomes: gate added, gate proposed, L2 constraint candidate, or none (with reason)
