---
change: fix-28
artifact: requirements
---

# Requirements

## Why

`hi PERF-1 "…"` created `hi/perf.md` with the template comment still in the
Intent section. `hi check` reported a file-agnostic note ("INTENT.md has no
product-level why yet"), so the agent committed and pushed the incomplete
doc; a human caught it afterwards. Also from the same session: house rules
say `hi/**` is off-limits to agents, yet the Chough workflow expects agents
to capture intent in-session — what an agent MAY write is undocumented.
(Issue #28, H1 + H2.)

## Acceptance criteria (observable outcomes)

- AC1: An Intent section still holding the template comment yields a
  `hi check` note naming the exact file and the Intent section.
- AC2: The note kind stays `no-product-why`; the exit code is unchanged.
- AC3: The agent boundary (what an agent may write via CLI vs what is
  human-only prose) is documented in AGENTS.md.

## Out of scope

- An attributed `hi intent <id> "<text>" --drafted-by <agent>` CLI path
  (H2's second suggestion) — filed for a later change once the boundary
  wording is agreed.
- Any change to capture or retirement behavior.