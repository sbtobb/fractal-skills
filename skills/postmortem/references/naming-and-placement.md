# Naming and Placement

These rules and the frontmatter in `templates/postmortem-template.md` are the standard for
every new postmortem. Apply them even when older postmortems in the repository use another
name pattern or frontmatter, and leave those older files unchanged.

## Default Naming
Use a concise, searchable file name:

`YYYYMMDD-bug-description.md`

`YYYYMMDD` and the frontmatter `date` are both the date the postmortem is written, not the
date of the incident or the fix.

Examples:
- `20260510-login-redirect-loop.md`
- `20260510-empty-cart-price-crash.md`

## Default Placement
Unless a project instruction names another directory, place postmortems under:

`docs/postmortem/`

Do not add per-folder `## Docs` links into nested `AGENTS.md` files; prefer graduating
defect prevention into regression tests, types, or lint/CI gates.
