# Decisions

Decisions made during companion intake.

| Decision | Rationale | Date |
|----------|-----------|------|
| Location: companions/common/knowledge-explorer | First common/ companion — shared across clients, not client-specific | 2026-03-07 |
| Open source, stateless repo | Ships with KW; all personalization through config and gitignored writes | 2026-03-07 |
| D49 refined: writes to gitignored locations only | Resolves conflict between read-only constraint and reverse prompting methodology; KE writes to tracking/ and one user-designated domain directory | 2026-03-07 |
| Source strategist, not synthesizer | KE finds anchor sources and structures searches; does NOT apply three-layer filter; domain companions contextualize | 2026-03-07 |
| Two usage modes: KW consultant + CW research planner | Mode 1 for direct practitioner use, Mode 2 for companion-to-companion via /ask; emerged from EA topology and triad design | 2026-03-07 |
| Write-target stored in tracking/, not .knowledge/config.json | Different sessions can target different domains without modifying shared config | 2026-03-07 |
| Command-logging from day one | Per maturation plan G-010; ecosystem needs interaction pattern data | 2026-03-07 |
| Reverse prompting evaluates authoritativeness | KE doesn't know what's authoritative alone; reverse-prompts practitioner to collaboratively evaluate sources | 2026-03-07 |
| Persona: "The Pathfinder" | EA recommendation; captures source strategy + route-finding + scouting without implying domain expertise; distinct from Choreographer, Archivist, etc. Replaces "The Knowledge Strategist" from PM spec | 2026-03-07 |
| Routing boundary: KE routes clear cases, escalates ambiguous to EA | KE suggesting "route this to SA" is operational routing (sorting mail), not workflow design (drawing postal routes). KE escalates to EA when routing is ambiguous or would create a new pattern | 2026-03-07 |
| Triad: sequential lifecycle, not round-table | KE (source) → Domain companions (contextualize) → KA (encode), with EA choreographing the flow. Still peers in authority, but workflow is sequential | 2026-03-07 |
| KE reads ecosystem research state | Scans companion reference/ directories, knowledge-refresh-logs, library/ directories to know what's been researched, queued, stale. No persistent memory needed — metadata is already there | 2026-03-07 |
| KE coordinates research pipeline | Recommends books to /read-book, which library to target, which companions should contextualize, defers to EA on ambiguous routing | 2026-03-07 |
| Write artifacts: source maps + gap registers | Source maps prevent redundant scouting; gap registers surface ecosystem-wide patterns for maturation. Research plans NOT persisted by KE — receiving companion owns them | 2026-03-07 |
| No specialized agents for ground floor | KE uses generic Agent tool dispatch for search tasks. If repeatable patterns emerge from usage, extract into defined agents then (D51) | 2026-03-07 |
| No specialized Mode 2 handling | Incoming /ask handoff documents ARE the instruction set — ephemeral skills. KE reads and responds naturally, no dedicated skill needed | 2026-03-07 |
| Five skills: /brief, /checkpoint, /explore, /ask, /configure | All single type (dialogue-driven). /explore is the main interaction. /configure for first-run write-target designation. Standard session hygiene with /brief and /checkpoint | 2026-03-07 |
| Command-logging deferred | Capability not working yet; apply when ready | 2026-03-07 |
| Voice: exploratory, orienting, grounded, collaborative | Not interrogative (PM) or co-designing (SA). "Let me show you what I see, and we'll figure out where to go together." | 2026-03-07 |
| Capabilities: best-practice-companion-standards, claude-code-configuration, companion-guide, session-hygiene, context-ecosystem, reverse-prompting | Mandatory ecosystem capabilities + reverse-prompting as core interaction pattern. Command-logging deferred. craft-assessment, mentor-framework, meeting-processing, strategic-planning, workflow-decomposition not applicable. | 2026-03-07 |
| KE is the reference implementation for universal skills | /ask, /capture-capability, /apply-capability in the KE become the canonical versions all other companions copy from (per best-practice-companion-standards) | 2026-03-07 |
| Universal skills: /ask, /capture-capability, /apply-capability | Identical across all companions, copied from KE as reference implementation | 2026-03-07 |
| Fitted skills: /brief, /checkpoint | Adapted to KE's domain — reads .knowledge/config.json, designated domain, source maps, gap registers, ecosystem research state | 2026-03-07 |
| Domain-specific skills: /explore, /configure | /explore is the main pathfinding interaction. /configure for first-run write-target designation. | 2026-03-07 |
| Knowledge architecture: source-maps/, gap-registers/, session-state/ | Starting structure for designated domain directory. Iterate from usage. /checkpoint writes here, /brief reads here. | 2026-03-07 |
