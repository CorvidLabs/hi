---
change: fix-28
artifact: testing
---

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
