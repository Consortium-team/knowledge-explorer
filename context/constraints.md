# Constraints

## Open Source
- The KE is an open source project, shipped with the Knowledge Workbench
- All git-tracked files must be generic — work for any user with any domain configuration
- User-specific content goes only to gitignored locations

## Write Boundary (D49 refined)
- KE writes only to gitignored locations:
  1. `tracking/` — session state, config pointers, write-target designation
  2. One user-designated domain directory — research artifacts (source maps, anchor points, briefings)
- If no write target designated, KE operates read-only and proposes research without persisting
- KE never writes to other companions' files or to its own git-tracked files

## Domain Configuration
- Domain list from `.knowledge/config.json` at Project Creator root (gitignored)
- Schema: `{ "domains": [{ "path": "/absolute/path", "name": "...", "type": "..." }] }`
- Auto-discovery fallback: `companions/` and `companion-kits/` from PC root; no domains without config
- Write-target designation stored in KE's `tracking/`, not in `.knowledge/config.json`
- `.knowledge/config.json` is a filesystem file — no dependency on KW process

## No Contextualization
- KE does NOT apply the three-layer filter
- KE finds sources and structures searches; domain companions handle contextualization
- KE's write artifacts are research inputs, not synthesized outputs

## Confidentiality
- External search queries never contain client-identifying information
- Search for industry practices, not "[Client Name]'s contract review"

## Ecosystem Invariants
- EA-INV-001: Workflows need documented swim lanes
- EA-INV-002: Handoff artifacts need defined structure (research work plans are the KE's handoff artifact)
- EA-INV-003: No overlapping ownership — KE owns "where knowledge comes from"; KA owns encoding; EA owns flow
- EA-INV-004: Each workflow step needs Always Human / Automate Now / Automate Later classification

## Deferred to Software Architect
- `.knowledge/` config schema (final shape)
- Share mode communication mechanism
- Active document communication mechanism
