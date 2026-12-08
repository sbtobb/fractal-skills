# Extraction Result Format

```md
## Extraction Result
- Project root:
- Mode: Target | Project
- Changed / Migrated:
- Unchanged:
- Pruned / Prune candidates:
- Skipped (including skip-no-constraints):
- Blocked:
- Gate candidates (diverted from L2 prose to CI/lint/test):
- Root map updates:
- Decision drift signals:
- Open questions:

### Modules
| Module | Confidence | Basis | Action | Evidence |
|---|---|---|---|---|
| `path` | high | existing | migrated | `source paths` |
```

Target mode contains one module row. Project mode contains one row for every normalized candidate, including `skip-no-constraints`, `prune-candidate`, `declined`, `excluded`, and `blocked` candidates.
