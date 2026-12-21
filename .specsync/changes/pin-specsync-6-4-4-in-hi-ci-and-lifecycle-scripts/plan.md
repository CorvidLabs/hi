---
change: pin-specsync-6-4-4-in-hi-ci-and-lifecycle-scripts
artifact: plan
---

# Plan

## Approach

Update `.github/workflows/ci.yml`, `scripts/check-specsync-lifecycle.sh`, and `scripts/test-specsync-lifecycle.sh` from `specsync 6.1.1` to `specsync 6.4.4`.

## Out of scope

- Product code or specification changes.

## Steps

1. Update SpecSync pin to `6.4.4` (`de62d3fe6f44bc97d5b5a4f64c8e3e2adc300005`).
2. Run `bash scripts/test-specsync-lifecycle.sh` and `bash scripts/check-specsync-lifecycle.sh`.

## Risks

- None; CI pin upgrade only.

## Constraints consulted

- `scripts/check-specsync-lifecycle.sh` exact version guard.
