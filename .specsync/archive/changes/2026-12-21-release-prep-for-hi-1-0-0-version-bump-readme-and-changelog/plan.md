---
change: release-prep-for-hi-1-0-0-version-bump-readme-and-changelog
artifact: plan
---

# Plan

## Approach

1. Bump `Cargo.toml` and `Cargo.lock` from `0.8.0` to `1.0.0`.
2. Update `README.md` `## Status` from `0.8.0` RC to `1.0.0`.
3. Cut `## [1.0.0] 2026-12-21` in `CHANGELOG.md`.

## Out of scope

- Any code or spec changes.

## Steps

1. Update version and docs.
2. Run `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test`.
3. Archive this change and open the `release-prep: hi 1.0.0` PR.

## Risks

- None; release metadata and documentation only.

## Constraints consulted

- `HI-1.md` contract freeze for 1.0.0.
