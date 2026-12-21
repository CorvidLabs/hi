---
id: pin-specsync-6-4-4-in-hi-ci-and-lifecycle-scripts
state: verifying
type: operations
base_commit: 00c59cee446b61ae3a96e8cd038a91e28f6214b3
---

# Pin SpecSync 6.4.4 in hi CI and lifecycle scripts

## Intent

Pin SpecSync 6.4.4 in hi CI and lifecycle scripts

## Affected Canonical Specs

- None

## Acceptance Criteria

- test-specsync-lifecycle.sh and check-specsync-lifecycle.sh pass with specsync 6.4.4

## No-spec Rationale

Bump CI and lifecycle scripts from specsync 6.1.1 to 6.4.4 so workflow-v3 archives (fix-28+) pass check-specsync-lifecycle.sh.
