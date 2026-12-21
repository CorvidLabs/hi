# Lesson bundle: pin-specsync-6-4-4-in-hi-ci-and-lifecycle-scripts

Material for folding this change's lessons into each affected module's lesson file.
Synthesise from what actually happened below; do not restate the change description.

## What this change was

- **Title**: Pin SpecSync 6.4.4 in hi CI and lifecycle scripts
- **Kind**: Operations
- **Paths**: .github/workflows/ci.yml, scripts/check-specsync-lifecycle.sh, scripts/test-specsync-lifecycle.sh
- **Acceptance**: test-specsync-lifecycle.sh and check-specsync-lifecycle.sh pass with specsync 6.4.4

## Evidence

- Verification commit: `bcda23e5981dc45ca57048d1b7c00ad0c5ed3559`
- Base commit: `00c59cee446b61ae3a96e8cd038a91e28f6214b3`
- Verified by: `specsync check (no spec in scope)`

## From the change's context.md

# Context

## Problem

`CorvidLabs/hi` CI on `main` (`a9ab838`) failed `SpecSync lifecycle` because `.github/workflows/ci.yml` and `scripts/{check,test}-specsync-lifecycle.sh` were still pinned to `specsync 6.1.1`, which cannot read workflow-v3 archives written by `fix-28`.

## Goal

Pin SpecSync to `6.4.4` (`de62d3fe6f44bc97d5b5a4f64c8e3e2adc300005`) in `.github/workflows/ci.yml` and `scripts/{check,test}-specsync-lifecycle.sh` so `main` CI is green before tagging `v1.0.0`.

## Non-goals

- Changing `hi` product behavior or specs (`--no-spec-change`).

## From the change's testing.md

# Testing

## Verification plan

- `bash scripts/test-specsync-lifecycle.sh` (15/15 passed)
- `bash scripts/check-specsync-lifecycle.sh` (passes after archive)

## Acceptance checks

- `SpecSync lifecycle` CI job passes with `specsync 6.4.4`.

## Where these lessons go

This change declared no affected specs, so there is no module context to fold into.
