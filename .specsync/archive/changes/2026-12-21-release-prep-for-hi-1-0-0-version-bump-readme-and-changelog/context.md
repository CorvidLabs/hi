---
change: release-prep-for-hi-1-0-0-version-bump-readme-and-changelog
artifact: context
---

# Context

## Problem

`human-intent` (`hi`) has soaked on `0.8.0` (the 1.0 release candidate) for three months, and `fix-28` + `hi export <ID>` have landed on `main`. The crate version, `README.md` status section, and `CHANGELOG.md` need to be prepared for `1.0.0`.

## Goal

Bump `human-intent` to `1.0.0`, freeze `HI-1.md` in `README.md` and `CHANGELOG.md`, and verify all checks before tagging `v1.0.0`.

## Non-goals

- Changing CLI behavior or `HI-1.md` contract semantics (`--no-spec-change`).
