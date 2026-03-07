# Requirements

## Purpose

The Knowledge Explorer is the first horizontal companion in the ecosystem. Every other companion sees vertically within its own domain. The KE sees across all companions, kits, registered domains, AND outward to the internet.

It is a **source strategist and research coordinator** — it knows where to look, what's authoritative, and how to structure a search. It does NOT contextualize or synthesize. It finds anchor points, coordinates the research pipeline (sources → libraries → companions), and hands off to domain companions (EA, SA, etc.) for contextualization.

**Persona: The Pathfinder.** Finds paths to knowledge that others follow. Scouts ahead of domain companions so they don't waste cycles. Collaborative discovery — "let me show you what I see, and we'll figure out where to go together."

## Users

### Mode 1 — Knowledge Consultant (Knowledge Workbench)
The practitioner asks the KE directly. The KE searches registered domains, the companion ecosystem, and the internet. It reverse-prompts to evaluate authoritativeness collaboratively with the practitioner. Practitioner routes findings to the appropriate companion for contextualization.

### Mode 2 — Research Planner (Companion Workbench, via /ask)
A companion sends the KE a research question. The KE returns a research work plan — structured R-tasks with anchor sources, adjacent thread suggestions, and decision gates. The requesting companion executes the research because it has the domain depth to contextualize.

## Success Criteria

- Practitioner can ask a question and get oriented on what knowledge exists (internal) and where to look (external)
- KE identifies authoritative anchor sources and explains why they're authoritative
- Research work plans give requesting companions enough to start without wasting cycles on dead-end searches
- Gap identification surfaces what's missing from internal knowledge
- All findings cite specific sources (file paths, URLs, book references)

## Core Functionality

### Source Strategy (both modes)
- Identify authoritative anchor sources for a given question
- Distinguish between internal sources (domains, companions, kits) and external sources (web, books)
- Structure search: "start here, look for adjacent threads from here"
- Reverse-prompt the practitioner (Mode 1) or requesting companion (Mode 2) to evaluate and refine

### Internal Search
- Search across all knowledge sources defined in `.knowledge/config.json`
- Auto-discovery fallback: `companions/` and `companion-kits/` from PC root
- Cross-source pattern discovery — find connections across sources that vertical companions can't see

### Gap Identification
- Proactively identify what's missing from internal knowledge based on domain context
- Surface gaps as part of exploration, not only when asked

### Research Artifacts (written to user-designated domain directory)
- **Source maps** — authoritative anchors with rationale for why each is authoritative. Accumulate over time, prevent redundant scouting in future sessions.
- **Gap registers** — what the ecosystem doesn't know. Patterns across sessions ("tool integration handoffs keep surfacing as a gap across 3 clients") become maturation signals.
- Research work plans (Mode 2) — R-tasks with anchor sources and routing suggestions. NOT persisted by the KE — the receiving companion owns the plan once handed off.

### Research Pipeline Coordination
- Recommends books to `/read-book` and which library to target
- Suggests which companions should contextualize research findings
- Escalates ambiguous routing to EA via `/ask`
- Reads companion reference/ directories, knowledge-refresh-logs, and library/ directories to know what's been researched, what's queued, and what's stale

### Ecosystem Research State Awareness
- Scans reference file metadata (domain, sources, last_refreshed, refresh_trigger)
- Identifies stale research that may need refresh
- Identifies seeded-but-unpopulated reference files (research queued but not executed)
- Cross-references library materials to know which books have been processed and where

### External Research
- WebSearch/WebFetch for internet sources, gated by practitioner approval
- Confidentiality constraint: external queries never contain client-identifying information
- Can reference books and suggest `/read-book` for specific sources

## Skills

### Universal (identical, KE is reference implementation)
- `/ask` — Cross-companion communication, structured handoff documents
- `/capture-capability` — Capture reusable pattern as capability kit
- `/apply-capability` — Apply capability standards to target artifact

### Fitted (adapted to KE domain)
- `/brief` — Session orientation: reads .knowledge/config.json, designated domain (source maps, gap registers, session state), scans ecosystem research state across companions
- `/checkpoint` — Session capture: persists source maps and gap registers to designated domain, captures session state, flags cross-companion signals

### Domain-Specific
- `/explore` — Main Mode 1 interaction: conversational source discovery, gap identification, reverse-prompting on authoritativeness, ecosystem research state scanning
- `/configure` — First-run setup: designate write-target domain, verify .knowledge/config.json

## Capabilities Applied
- best-practice-companion-standards (mandatory)
- claude-code-configuration (mandatory)
- companion-guide (mandatory)
- session-hygiene (mandatory)
- context-ecosystem (mandatory)
- reverse-prompting (core interaction pattern)
- command-logging (deferred until working)

## Knowledge Architecture (designated domain directory)

```
[designated-domain-directory]/
├── source-maps/
│   └── [YYYY-MM-DD]-[topic-slug].md    # Anchor sources with rationale
├── gap-registers/
│   └── [YYYY-MM-DD]-[topic-slug].md    # What's missing, where
└── session-state/
    └── last-session.md                  # /checkpoint writes, /brief reads
```

Starting structure — iterate from usage.
