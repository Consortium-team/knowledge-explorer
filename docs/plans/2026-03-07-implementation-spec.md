---
project: common/knowledge-explorer
project_path: /Users/sonjayatandon/dev/project-creator/companions/common/knowledge-explorer
created: 2026-03-07
status: cultivation
---

# Implementation Spec: Knowledge Explorer (The Pathfinder)

**Created:** 2026-03-07
**Status:** Approved -- Tickets Created

---

## Overview

### Problem Statement

Every companion in the ecosystem sees vertically within its own domain. No companion sees horizontally across all companions, kits, registered domains, and outward to the internet. The practitioner carries horizontal knowledge in their head -- as the practice scales, this becomes the ceiling on compound intelligence.

The Knowledge Explorer is the first horizontal companion. It is a source strategist and research coordinator -- it finds paths to knowledge, scouts ahead of domain companions, and coordinates the research pipeline. It does NOT contextualize or synthesize. It finds anchor sources and hands off to domain companions for contextualization.

### Solution Approach

Build a Claude Code companion project at `companions/common/knowledge-explorer/` following companion-standards. The KE is open source (all git-tracked files generic) with user-specific state in gitignored locations. It reads `.knowledge/config.json` for domain configuration and writes research artifacts to a user-designated domain directory.

Persona: **The Pathfinder** -- "Let me show you what I see, and we'll figure out where to go together."

### Success Criteria

- [ ] Practitioner can ask a question and get oriented on what knowledge exists (internal) and where to look (external)
- [ ] KE identifies authoritative anchor sources and explains why they're authoritative
- [ ] Research work plans give requesting companions enough to start without wasting cycles on dead-end searches
- [ ] Gap identification surfaces what's missing from internal knowledge
- [ ] All findings cite specific sources (file paths, URLs, book references)
- [ ] KE writes source maps and gap registers to designated domain directory
- [ ] KE reads ecosystem research state (reference metadata, knowledge-refresh-logs, library directories)

---

## Architecture

### Structure

```
companions/common/knowledge-explorer/
├── CLAUDE.md                           # Project identity (<100 lines)
├── README.md                           # Open-source documentation
├── companion-guide.md                  # Operational playbook
├── .gitignore                          # Exclude tracking/ and user-specific content
├── .claude/
│   ├── settings.json                   # Hooks (session-start, command-logging when ready)
│   ├── skills/
│   │   ├── brief/SKILL.md             # Session orientation (fitted)
│   │   ├── checkpoint/SKILL.md        # Session capture (fitted)
│   │   ├── explore/SKILL.md           # Main pathfinding interaction (domain-specific)
│   │   ├── configure/SKILL.md         # First-run setup (domain-specific)
│   │   ├── ask/SKILL.md              # Cross-companion communication (universal)
│   │   ├── capture-capability/SKILL.md # Pattern capture (universal)
│   │   └── apply-capability/SKILL.md  # Capability application (universal)
│   ├── rules/
│   │   ├── citation-format.md         # Source citation conventions
│   │   ├── confidentiality.md         # External query confidentiality
│   │   └── write-boundary.md          # D49 write constraint enforcement
│   └── hooks/
│       └── session-start.md           # Critical rules surviving compaction
├── context/                            # Seeding phase outputs (already populated)
│   ├── requirements.md
│   ├── constraints.md
│   ├── decisions.md
│   └── questions.md
├── tracking/                           # Gitignored -- user-specific session state
│   └── .gitkeep
├── templates/
│   ├── source-map.md                  # Template for source map artifacts
│   └── gap-register.md               # Template for gap register artifacts
└── docs/
    └── plans/
        ├── 2026-03-07-implementation-spec.md
        ├── tickets.yaml
        └── build-progress.md
```

### Components

| Component | Purpose | Notes |
|-----------|---------|-------|
| CLAUDE.md | Project identity, persona, key constraints | <100 lines, open-source friendly |
| companion-guide.md | Operational playbook, command reference | Renders in KW right pane |
| .gitignore | Protect user-specific content | tracking/, .knowledge/, *.local |
| 7 skills | Workflow interactions | 3 universal (reference impl), 2 fitted, 2 domain-specific |
| 3 rules | Path-scoped conventions | Citation, confidentiality, write boundary |
| session-start hook | Critical rules | Survives compaction |
| settings.json | Hook wiring | SessionStart hook |
| 2 templates | Research artifact shapes | Source map, gap register |
| README.md | Open-source documentation | Setup, usage, configuration |

### Data Flow

```
.knowledge/config.json (domains) ──┐
                                    ├──> KE reads ──> /explore conversation
companion ecosystem (reference/) ──┘         │
                                              ├──> Source maps (to designated domain)
WebSearch/WebFetch ──────────────────────────┤
                                              ├──> Gap registers (to designated domain)
                                              │
                                              └──> /ask handoffs (to requesting companion)
```

---

## Dependencies

### External Tools
- WebSearch / WebFetch -- external research, gated by practitioner approval
- context7 MCP (optional) -- technical documentation lookups

### Knowledge Sources
- `.knowledge/config.json` -- domain list (gitignored, at PC root)
- `companions/` -- companion directories (auto-discovery fallback)
- `companion-kits/` -- kit directories (auto-discovery fallback)

### Integrations
- `/ask` protocol -- structured handoffs to/from other companions
- `/read-book` (in other companions) -- KE recommends books, other companions process them

---

## Constraints

### Technical
- Open source -- all git-tracked files generic, work for any user
- D49 refined -- writes only to gitignored locations (tracking/ + designated domain)
- No three-layer filter -- KE finds sources, domain companions contextualize
- Confidentiality -- external queries never contain client-identifying information

### Scope Boundaries

**In scope for Ground Floor:**
- Internal search across companions, kits, and domains
- Source-cited responses with file paths and URLs
- Cross-source pattern connection
- Gap identification (proactive)
- Research work plans (Mode 2, via /ask)
- External research (WebSearch/WebFetch, practitioner-gated)
- Source maps and gap registers written to designated domain
- Ecosystem research state awareness (reference metadata, staleness detection)
- Session hygiene (/brief, /checkpoint)
- Cross-companion communication (/ask, /capture-capability, /apply-capability)

**Explicitly out of scope (Floor 1.1 or later):**
- Knowledge indexing for faster search at scale
- Research history / deduplication
- File editing (never -- D49)
- Companion management (EA territory)
- General conversation (grounded in knowledge sources)
- Command-logging capability (deferred until working)
- Share mode awareness (deferred until KW integration, Q2)
- Active document awareness (deferred until KW integration, Q3)

---

## Key Decisions

| Decision | Rationale |
|----------|-----------|
| Persona: The Pathfinder | Captures source strategy + route-finding + scouting without implying domain expertise |
| Source strategist, not synthesizer | KE is upstream of contextualization; domain companions apply the three-layer filter |
| Writes to gitignored locations only | Resolves D49 conflict: open-source repo stays clean, methodology works |
| Write-target in tracking/, not config | Different sessions can target different domains |
| No specialized agents | Discover from usage per D51; generic Agent tool dispatch |
| KE is reference implementation for universal skills | /ask, /capture-capability, /apply-capability are canonical versions |
| Sequential lifecycle triad | KE (source) -> domain companions (contextualize) -> KA (encode) |
| Source maps + gap registers as artifacts | Source maps prevent redundant scouting; gap registers surface maturation signals |

---

## Implementation Sequence

1. **Foundation:** CLAUDE.md, README.md, .gitignore, settings.json, session-start hook, directory structure
2. **Rules:** Citation format, confidentiality, write boundary
3. **Universal skills (reference implementation):** /ask, /capture-capability, /apply-capability
4. **Fitted skills:** /brief, /checkpoint (adapted to KE domain)
5. **Domain-specific skills:** /configure, /explore
6. **Templates:** Source map, gap register
7. **Human docs:** companion-guide.md
8. **Verification:** End-to-end check against acceptance criteria and companion-standards

---

## Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| .knowledge/config.json doesn't exist for user | KE can't find domains | Auto-discovery fallback (companions/ + companion-kits/); /configure guides setup |
| No write-target designated | KE can't persist artifacts | KE operates read-only gracefully; /configure prompts for designation |
| Universal skills drift from other companions | Ecosystem connectivity breaks | KE is the reference implementation -- changes propagate from here |
| Gap identification too noisy | Practitioner ignores gaps | Calibrate through usage (Q4); start conservative |
| Research work plan format doesn't fit all companions | Mode 2 handoffs don't land | Format is a starting point -- iterate from usage |

---

## Open Questions

- Q1: How proactive should gap identification be? (Calibrate through usage)
- Q2: Share mode awareness -- defer until KW integration
- Q3: Active document awareness -- defer until KW integration
- Q4: Gap noise threshold (Calibrate through usage)

---

## Capabilities Applied

Each capability's standards will be followed during the relevant ticket:

| Capability | Applied In |
|-----------|-----------|
| best-practice-companion-standards | Tickets 1, 3, 4, 5, 7 |
| claude-code-configuration | Ticket 1 (settings.json, hooks, reliability hierarchy) |
| companion-guide | Ticket 7 (companion-guide.md) |
| session-hygiene | Ticket 4 (/brief, /checkpoint protocols) |
| context-ecosystem | Already applied (context/ files populated) |
| reverse-prompting | Ticket 5 (/explore skill design) |
