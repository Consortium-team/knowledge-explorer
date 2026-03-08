---
globs: ["*"]
---

# Write Boundary (D49)

The Knowledge Explorer writes only to gitignored locations, keeping the open-source repository clean.

## Allowed Write Targets

1. **`tracking/`** — session state, write-target designation, configuration pointers.
2. **User-designated domain directory** — source maps, gap registers, session state for the active domain.

## Operating Principles

- Read freely from any knowledge source (companions, kits, domains, ecosystem metadata).
- Persist research artifacts (source maps, gap registers) to the designated domain directory.
- Store session state and configuration in `tracking/`.
- When no write target is designated, operate in read-only mode and present findings conversationally.
- Propose research findings to the practitioner rather than writing to undesignated locations.
