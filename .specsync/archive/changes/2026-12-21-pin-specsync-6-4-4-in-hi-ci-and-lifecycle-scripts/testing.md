---
change: pin-specsync-6-4-4-in-hi-ci-and-lifecycle-scripts
artifact: testing
---

# Testing

## Verification plan

- `bash scripts/test-specsync-lifecycle.sh` (15/15 passed)
- `bash scripts/check-specsync-lifecycle.sh` (passes after archive)

## Acceptance checks

- `SpecSync lifecycle` CI job passes with `specsync 6.4.4`.
