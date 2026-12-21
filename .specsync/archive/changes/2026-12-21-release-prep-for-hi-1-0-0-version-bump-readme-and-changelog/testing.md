---
change: release-prep-for-hi-1-0-0-version-bump-readme-and-changelog
artifact: testing
---

# Testing

## Verification plan

- `cargo fmt --check` (passed)
- `cargo clippy --all-targets -- -D warnings` (passed)
- `cargo test` (231/231 passed: 158 unit + 70 cli + 3 promise)

## Acceptance checks

- `Cargo.toml` and `Cargo.lock` declare `human-intent` `1.0.0`.
- `README.md` and `CHANGELOG.md` reflect `1.0.0`.
