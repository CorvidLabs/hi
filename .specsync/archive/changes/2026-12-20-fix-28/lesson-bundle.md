# Lesson bundle: fix-28

Material for folding this change's lessons into each affected module's lesson file.
Synthesise from what actually happened below; do not restate the change description.

## What this change was

- **Title**: Fix 28
- **Kind**: Feature
- **Specs**: check
- **Paths**: .chough/cases/check.fix-28-empty-intent.cases.toml, AGENTS.md, specs/check/requirements.md, src/check.rs, tests/cli.rs
- **Acceptance**: hi check names the exact file and section when an Intent section still holds the template comment (for example hi/perf.md: Intent section is still the template comment), instead of a file-agnostic note; the agent boundary around hi/ is documented in AGENTS.md (what an agent may write via CLI vs what is human-only)

## Evidence

- Verification commit: `a1a2f7e0e4564e48a262fe9a5ddb648a01ff78db`
- Base commit: `2d174b05a10d5e73250815acaa7d2af8340fa0e8`
- Verified by: `specsync check --spec check --spec cli`

## From the change's context.md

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

## From the change's design.md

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

## From the change's testing.md

# Testing

## Evidence per requirement

| Requirement | Evidence (commit / run) | Result |
|---|---|---|
| REQ-check-017 | failing-first test + green run | done — `an_intent_section_still_holding_the_template_comment_is_named_with_its_file_and_section` failed on the file-agnostic `INTENT.md has no product-level why yet` note before the `src/check.rs` change and passes after; `an_empty_intent_is_named_with_the_file_and_section_too` covers the "otherwise empty" half. `cargo test --locked`: 231 passed (158 + 70 + 3), exit 0. `cargo fmt --check` exit 0; `cargo clippy --all-targets -- -D warnings` exit 0. `hi check` on this repository's own `hi/`: exit 0. `chough cases check`: exit 0, case bound to REQ-check-017. `specsync check --strict --require-coverage 100 --force`: 10/10 specs, 100% coverage, exit 0. |

## Verification commands

- `cargo test --locked`
- `specsync check --strict --require-coverage 100 --force`

## Scenarios

1. Family file with template-comment Intent → note names the file and section (AC1).
2. Note kind is `no-product-why`; exit code unchanged (AC2).
3. Empty INTENT.md note also names the file and section.
4. `--json` carries the same message.

## Where these lessons go

- `specs/check/context.md`
