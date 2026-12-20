---
change: fix-28
artifact: context
---

# Context

## What led here

AppState autoresearch session, 2026-12-18→19: an agent captured `hi PERF-1`,
left the template comment in the Intent section, read the file-agnostic
`hi check` note as "not blocking", committed and pushed; a human caught the
incomplete doc. The same session surfaced the undocumented agent boundary
around `hi/**`: house rules forbid agent writes, the workflow expects
in-session captures, and neither doc says which is which.

## What a session picking this up mid-flight needs to know

- `hi check` notes are `NoteKind` + message under REQ-check-015; the new
  note reuses kind `no-product-why` with a file-and-section message.
- H2's CLI path (`hi intent --drafted-by`) is deliberately out of scope; the
  boundary documentation in AGENTS.md is the deliverable here.
- chough #540's C5 (criterion-ID discovery) and #537 item 4/5 reference this
  issue; the chough side is separate.
- REQ allocation: check main max was REQ-check-016; this change claims
  REQ-check-017.