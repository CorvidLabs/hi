---
change: fix-28
artifact: plan
---

# Plan

## Approach

1. In the check pass that produces the `no-product-why` note, when the cause
   is a family file's Intent section still holding the template comment (or
   being empty), name the file and the section in the message.
2. Document the agent boundary in AGENTS.md: agents may capture criteria and
   run `hi check`/`hi index` via the CLI; the Intent prose and any
   hand-editing of `hi/**` files are human-only; an agent asked to draft
   intent prose proposes it in chat for the human to capture.

## Steps

1. Locate the `no-product-why` note production; add file+section resolution.
2. Update tests (note message asserts file and section; kind and exit unchanged).
3. Write the AGENTS.md boundary section.

## Out of scope

- `hi intent --drafted-by` CLI; capture behavior; retirement behavior.

## Risks

- Low: message wording only; the note kind and exit code stay fixed by
  REQ-check-015.

## Constraints consulted

- REQ-check-015 (Note shape, stable kinds); CHECK-3 (every problem names the
  file and the line).