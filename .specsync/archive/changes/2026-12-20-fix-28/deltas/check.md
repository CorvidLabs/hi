---
spec: check
---

# Delta: check

## Added

### REQUIREMENT REQ-check-017

Named empty-Intent note. When a family file's Intent section still holds the
template comment (or is otherwise empty), `hi check` SHALL name the exact
file and the section in the note — for example `hi/perf.md: Intent section
is still the template comment` — instead of a file-agnostic note about
INTENT.md. The note stays a `no-product-why` note with no effect on the exit
code, per REQ-check-015's shape.

#### Acceptance Criteria

- A family file whose Intent section holds only the template comment produces a note naming that file and the Intent section.
- The note's kind remains `no-product-why`; exit code unchanged.
- A genuinely empty INTENT.md keeps its note, now also naming the file and section.
- `--json` carries the same file-and-section message.