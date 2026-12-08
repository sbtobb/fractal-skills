# Repository Frontmatter Convention

Recommended for new repository documents under `docs/`:

```yaml
---
type: engineering | research | postmortem | specs | archive
status: <defined by the producing skill>
updated: YYYY-MM-DD
related:
  - ./relative/path.md
---
```

Optional extension fields:

```yaml
owners: [@owner]
domain: <domain-name>
reviewed: YYYY-MM-DD
tags: [keyword]
changelog:
  - date: YYYY-MM-DD
    type: create | amend | deprecate | review
    description: <what changed>
    trigger: <why>
```

## Rules

- Treat only the minimal required fields as protocol core.
- Apply this convention when creating new documents; do not rewrite existing documents' frontmatter merely to normalize them.
- Postmortem frontmatter follows the `postmortem` skill template instead of the fields above.
- `status` values are defined by the producing skill; the shared protocol defines only field shape.
- Add extension fields only when needed; do not require them repository-wide.
- Keep change history in `changelog` or git history, never inside `AGENTS.md`.
- Use relative paths.
- When a target system accepts only a minimal frontmatter subset, shrink to that subset.
