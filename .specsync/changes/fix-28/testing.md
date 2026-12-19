---
change: fix-28
artifact: testing
---

# Testing

## Evidence per requirement

| Requirement | Evidence (commit / run) | Result |
|---|---|---|
| REQ-check-017 | failing-first test + green run | pending |

## Verification commands

- `cargo test --locked`
- `specsync check --strict --require-coverage 100 --force`

## Scenarios

1. Family file with template-comment Intent → note names the file and section (AC1).
2. Note kind is `no-product-why`; exit code unchanged (AC2).
3. Empty INTENT.md note also names the file and section.
4. `--json` carries the same message.