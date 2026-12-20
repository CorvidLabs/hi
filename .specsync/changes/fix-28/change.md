---
id: fix-28
state: verifying
type: feature
base_commit: 2d174b05a10d5e73250815acaa7d2af8340fa0e8
---

# Fix 28

## Intent

fix 28

## Affected Canonical Specs

- `check`

## Acceptance Criteria

- hi check names the exact file and section when an Intent section still holds the template comment (for example hi/perf.md: Intent section is still the template comment), instead of a file-agnostic note; the agent boundary around hi/ is documented in AGENTS.md (what an agent may write via CLI vs what is human-only)

## No-spec Rationale

Not applicable
