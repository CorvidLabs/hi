---
change: fix-28
artifact: design
---

# Design

- The `no-product-why` note production resolves *which* file's Intent is
  empty/template-comment and includes `hi/<file>: Intent section is still
  the template comment` (or `... is empty`) in the message. Kind stays
  `no-product-why` so downstream readers and the exit code are untouched
  (REQ-check-015's shape is preserved).
- INTENT.md's own note gains the same file-and-section naming for
  consistency.
- AGENTS.md boundary wording: agents may run hi's CLI (capture with explicit
  IDs, check, index); the Intent prose and hand-edits of `hi/**` files are
  human-only; drafting intent prose happens in chat for the human to capture
  (an attributed CLI path is future work, not licensed by this change).