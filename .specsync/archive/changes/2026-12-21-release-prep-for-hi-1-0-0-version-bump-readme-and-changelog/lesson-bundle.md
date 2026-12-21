# Lesson bundle: release-prep-for-hi-1-0-0-version-bump-readme-and-changelog

Material for folding this change's lessons into each affected module's lesson file.
Synthesise from what actually happened below; do not restate the change description.

## What this change was

- **Title**: Release prep for hi 1.0.0 version bump README and CHANGELOG
- **Kind**: Operations
- **Paths**: Cargo.toml, Cargo.lock, README.md, CHANGELOG.md
- **Acceptance**: Cargo.toml/Cargo.lock at 1.0.0, README and CHANGELOG updated for 1.0.0, fmt/clippy/test green

## Evidence

- Verification commit: `4766752dfd291e284bffcd1a95e2b0b47e538ed8`
- Base commit: `3879cfb4f93dba994d1fb19c3685a8d5e7e8519c`
- Verified by: `specsync check (no spec in scope)`

## From the change's context.md

# Context

## Problem

`human-intent` (`hi`) has soaked on `0.8.0` (the 1.0 release candidate) for three months, and `fix-28` + `hi export <ID>` have landed on `main`. The crate version, `README.md` status section, and `CHANGELOG.md` need to be prepared for `1.0.0`.

## Goal

Bump `human-intent` to `1.0.0`, freeze `HI-1.md` in `README.md` and `CHANGELOG.md`, and verify all checks before tagging `v1.0.0`.

## Non-goals

- Changing CLI behavior or `HI-1.md` contract semantics (`--no-spec-change`).

## From the change's testing.md

# Testing

## Verification plan

- `cargo fmt --check` (passed)
- `cargo clippy --all-targets -- -D warnings` (passed)
- `cargo test` (231/231 passed: 158 unit + 70 cli + 3 promise)

## Acceptance checks

- `Cargo.toml` and `Cargo.lock` declare `human-intent` `1.0.0`.
- `README.md` and `CHANGELOG.md` reflect `1.0.0`.

## Where these lessons go

This change declared no affected specs, so there is no module context to fold into.
