---
change: pin-specsync-6-4-4-in-hi-ci-and-lifecycle-scripts
artifact: context
---

# Context

## Problem

`CorvidLabs/hi` CI on `main` (`a9ab838`) failed `SpecSync lifecycle` because `.github/workflows/ci.yml` and `scripts/{check,test}-specsync-lifecycle.sh` were still pinned to `specsync 6.1.1`, which cannot read workflow-v3 archives written by `fix-28`.

## Goal

Pin SpecSync to `6.4.4` (`de62d3fe6f44bc97d5b5a4f64c8e3e2adc300005`) in `.github/workflows/ci.yml` and `scripts/{check,test}-specsync-lifecycle.sh` so `main` CI is green before tagging `v1.0.0`.

## Non-goals

- Changing `hi` product behavior or specs (`--no-spec-change`).
