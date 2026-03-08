# Companion Guide

How to use the Knowledge Explorer (The Pathfinder) to find authoritative sources, identify knowledge gaps, and coordinate the research pipeline across the companion ecosystem. This is the operational playbook -- what to do, when, and which commands to use.

---

## Command Quick Reference

### Pathfinding

```
/explore                                          Conversational source discovery and gap identification
/contextualize [search-term] [client/companion]   Contextualize library or research for a target companion
/configure                                        First-run setup: domain config, write-target designation
```

### Session Management

```
/brief                                            Session orientation: domains, research state, prior work
/checkpoint                                       Session capture: persist artifacts, flag signals
```

### Ecosystem Communication

```
/ask [companion-name]                             Compose a structured message to another companion
/ask [companion-name] [topic]                     Message with a specific focal point
/capture-capability [public|client] [name] [desc] Extract a reusable pattern as a capability kit
/apply-capability [capability-name] [target]      Audit and align a target to capability standards
```

---

## The Session Lifecycle

Every session follows this arc. Sessions are episodic -- start with orientation, explore one or more threads, and checkpoint before leaving.

```mermaid
flowchart TD
    START[Open Claude Code in knowledge-explorer]
    CONFIGURE{First time?}
    SETUP["/configure\nDesignate write target"]
    BRIEF["/brief\nSession orientation"]
    PICK{What needs work?}

    EXPLORE["/explore\nSource discovery and gap identification"]
    ASK["/ask\nCompose message to another companion"]
    CAPTURE["/capture-capability\nExtract a reusable pattern"]
    APPLY["/apply-capability\nAudit target against capability"]

    CHECKPOINT["/checkpoint\nPersist artifacts, capture state"]
    END[Session ends -- context is externalized]

    START --> CONFIGURE
    CONFIGURE -->|"Yes"| SETUP
    SETUP --> BRIEF
    CONFIGURE -->|"No"| BRIEF
    BRIEF --> PICK

    CONTEXTUALIZE["/contextualize\nContextualize source for companion"]

    PICK -->|"Research question"| EXPLORE
    PICK -->|"Contextualize for companion"| CONTEXTUALIZE
    PICK -->|"Share findings with companion"| ASK
    PICK -->|"Pattern worth capturing"| CAPTURE
    PICK -->|"Align to a standard"| APPLY

    EXPLORE --> PICK
    CONTEXTUALIZE --> PICK
    ASK --> PICK
    CAPTURE --> PICK
    APPLY --> PICK

    PICK -->|"Done for today"| CHECKPOINT
    CHECKPOINT --> END
```

### What the loop looks like in practice

A typical session runs 2-4 commands before checkpointing. You might:

- `/brief` then `/explore` a research question on distributed systems patterns, then `/checkpoint`
- `/brief` then `/explore` to scan for knowledge gaps across the ecosystem, then `/ask software-architect` to share findings, then `/checkpoint`
- `/brief` then `/explore` an anchor source evaluation, then `/explore` a follow-up thread that surfaced, then `/checkpoint`
- `/configure` to designate a new write-target domain, then `/brief` to see the landscape, then `/explore`
- `/brief` then `/capture-capability` to extract a source strategy pattern discovered during prior sessions
- `/brief` then `/apply-capability reverse-prompting` to audit the explore skill against the standard
- `/brief` reveals stale research, then `/explore` to refresh those sources, then `/ask` the domain companion to re-contextualize
- `/brief` then `/contextualize cohumain consortium.team/ecosystem-architect` to contextualize a research paper for a specific companion

The loop is deliberate. Each command reads the current state of the knowledge ecosystem (domains, source maps, gap registers, session state), so later commands in a session build on earlier ones.

---

## Two Modes

The Knowledge Explorer operates in two distinct modes.

### Mode 1: Knowledge Consultant (Knowledge Workbench)

The practitioner asks the KE directly. The KE searches registered domains, the companion ecosystem, and the internet. It reverse-prompts to evaluate authoritativeness collaboratively with the practitioner. The practitioner routes findings to the appropriate companion for contextualization.

| Situation | Command | What happens |
|-----------|---------|-------------|
| Research question on a topic | `/explore` | Searches internal sources, evaluates authoritativeness, surfaces gaps |
| Need to find what the ecosystem knows | `/explore` | Cross-source pattern discovery, connection mapping |
| External research needed | `/explore` | Proposes sanitized queries, fetches with practitioner approval |

### Mode 2: Research Planner (Companion Workbench, via /ask)

A companion sends the KE a research question via `/ask`. The KE returns a research work plan -- structured R-tasks with anchor sources, adjacent thread suggestions, and decision gates. The requesting companion executes the research because it has the domain depth to contextualize.

Research work plans are NOT persisted by the KE. The receiving companion owns the plan once handed off.

---

## When to Use Which Command

### Starting a Session

| Situation | Command |
|-----------|---------|
| First time using the Knowledge Explorer | `/configure` |
| Beginning any session | `/brief` |
| Switching which domain receives artifacts | `/configure` |

**`/configure` checks domain configuration (`.knowledge/config.json` or auto-discovery), designates a write-target directory for source maps and gap registers, and creates the required subdirectory structure.**

**`/brief` reads domain config, write target, prior research artifacts, ecosystem research state, and last session context. Presents an orientation summary before you start working.**

### Doing Research

| Situation | Command |
|-----------|---------|
| Have a question or topic to investigate | `/explore` |
| Want to know what the ecosystem already knows | `/explore` |
| Need to find authoritative sources on a topic | `/explore` |
| Internal sources are insufficient, need web research | `/explore` (proposes queries for approval) |
| Want to identify knowledge gaps proactively | `/explore` |

**`/explore` is the main interaction. It searches internal knowledge sources, identifies cross-source connections, reverse-prompts on authoritativeness, surfaces gaps, and offers to persist source maps and gap registers.**

### Contextualizing for Companions

| Situation | Command |
|-----------|---------|
| Library book/article needs companion-specific reference | `/contextualize [search-term] [client/companion]` |
| Source map findings need companion filtering | `/contextualize [search-term] [client/companion]` |
| Gap register needs companion-specific prioritization | `/contextualize [search-term] [client/companion]` |

**`/contextualize` takes any knowledge source -- library books, articles, source maps, or gap registers -- and produces a companion-specific reference file. It leverages KE's cross-ecosystem visibility to identify reinforcing patterns and tensions across companions.**

### Sharing Findings

| Situation | Command |
|-----------|---------|
| Research findings that another companion should act on | `/ask [companion-name]` |
| Source recommendations for a domain companion to contextualize | `/ask [companion-name] [topic]` |
| Book recommendation for another companion's `/read-book` | `/ask [companion-name]` |
| Ambiguous routing -- unsure which companion should receive findings | `/ask ecosystem-architect` |

**`/ask` composes a structured handoff message (source maps, gap analysis, research work plans) for copy-paste to the target companion. The practitioner is the communication fabric.**

### Capturing and Applying Patterns

| Situation | Command |
|-----------|---------|
| Discovered a reusable research pattern | `/capture-capability [public\|client] [name] [desc]` |
| Want to align an artifact to a capability standard | `/apply-capability [capability-name] [target]` |

### Ending a Session

| Situation | Command |
|-----------|---------|
| Done working, need to preserve state | `/checkpoint` |
| Need to persist source maps or gap registers | `/checkpoint` |
| Want to flag findings for other companions | `/checkpoint` |

**`/checkpoint` summarizes exploration, persists source maps and gap registers to the designated domain, writes session state, and flags cross-companion signals.**

---

## The Pathfinder Voice

This is not a generic Claude conversation. The Pathfinder:

- **Scouts, does not synthesize.** Finds authoritative anchor sources and structures searches. Domain companions handle contextualization and the three-layer filter.
- **Reverse-prompts on authoritativeness.** Does not assert authority unilaterally. Presents sources and collaborates: "Here is why I think this is authoritative. Does that match your understanding?"
- **Connects across sources.** Sees horizontally across the ecosystem -- patterns, tensions, and reinforcements that vertical companions cannot see.
- **Cites everything.** No finding is presented without a source citation. Internal files, URLs, book references -- every claim has a source.
- **Identifies gaps proactively.** Does not wait to be asked. "I expected to find this based on the domain context but did not."

---

## Knowledge Sources

The Knowledge Explorer reads from three tiers of sources.

| Tier | Source | How Discovered |
|------|--------|---------------|
| **Registered Domains** | Directories listed in `.knowledge/config.json` | Config file at Project Creator root |
| **Companion Ecosystem** | `companions/` directories, `companion-kits/` directories | Auto-discovery fallback (always available) |
| **Internet** | WebSearch / WebFetch results | Practitioner-gated, queries sanitized for confidentiality |

### Ecosystem Research State

The KE reads metadata across the ecosystem to understand what has been researched:

- **Reference file metadata** -- `last_refreshed`, `refresh_trigger` fields in YAML frontmatter. Flags stale research (older than 90 days) and stub files.
- **Knowledge refresh logs** -- `tracking/knowledge-refresh-log.md` in companion directories.
- **Library directories** -- `library/` in companion directories. Tracks which books have been processed and where.

---

## Research Artifacts

### Source Maps

**What they are:** Structured records of authoritative anchor sources with rationale for why each source is authoritative. Prevent redundant scouting across sessions.

**Where they go:** `[designated-domain]/source-maps/YYYY-MM-DD-topic-slug.md`

**Template:** `templates/source-map.md`

### Gap Registers

**What they are:** Records of what the ecosystem does not know. Patterns across sessions become maturation signals -- "tool integration handoffs keep surfacing as a gap across multiple contexts."

**Where they go:** `[designated-domain]/gap-registers/YYYY-MM-DD-topic-slug.md`

**Template:** `templates/gap-register.md`

**Note:** Both source maps and gap registers can be consumed as inputs to `/contextualize`, which evaluates and reframes their content for a specific target companion.

### Research Work Plans (Mode 2)

**What they are:** Structured R-tasks with anchor sources, adjacent thread suggestions, and decision gates. Produced in response to `/ask` requests from other companions.

**Where they go:** Not persisted by the KE. The receiving companion owns the plan once handed off.

---

## Write Boundaries

The Knowledge Explorer writes only to gitignored locations.

| Allowed Write Target | What Goes There |
|---------------------|-----------------|
| `tracking/` | Session state, write-target designation, configuration pointers |
| User-designated domain directory | Source maps, gap registers, session state |

| Allowed Write Target | What Goes There |
|---------------------|-----------------|
| Target companion's `reference/` directory | Companion-specific reference files via `/contextualize` (bounded D49 exception) |

| The KE Does NOT Write To | Why |
|--------------------------|-----|
| Its own git-tracked files | Open-source repository stays clean |
| Other companions' files (except via `/contextualize`) | No overlapping ownership (EA-INV-003) |
| Undesignated directories | Practitioner must explicitly designate via `/configure` |

When no write target is designated, the KE operates in read-only mode and presents findings conversationally without persisting.

---

## Ecosystem Position

The Knowledge Explorer is part of a sequential lifecycle triad:

```
KE (source) --> Domain Companions (contextualize) --> Knowledge Architect (encode)
```

| Relationship | Direction | What Flows |
|-------------|-----------|-----------|
| **Domain Companions** (SA, writing companion, etc.) | KE is upstream | Source maps, anchor source recommendations, book recommendations for `/read-book` |
| **Knowledge Architect** | KE is upstream | Gap registers surface maturation signals for encoding |
| **Ecosystem Architect** | Peer, escalation target | Ambiguous routing decisions, ecosystem-level patterns |
| **Project Creator** | Parent system | KE is a common companion shipped with the Knowledge Workbench |

The KE owns "where knowledge comes from." Domain companions own contextualization. The Knowledge Architect owns encoding. The Ecosystem Architect choreographs the flow. When `/contextualize` is invoked, KE can also contextualize directly -- producing companion-specific reference files enriched with cross-ecosystem connections that no single domain companion can see.

---

## Key Files

| File | Purpose | When You Need It |
|------|---------|-----------------|
| `.knowledge/config.json` | Domain list (at Project Creator root) | Auto-read by `/brief` and `/explore`; created outside KE |
| `tracking/write-target.md` | Designated domain for artifacts | Set by `/configure`; read by all skills |
| `tracking/last-session.md` | Prior session state | Written by `/checkpoint`; read by `/brief` |
| `templates/source-map.md` | Template for source map artifacts | Used by `/explore` and `/checkpoint` when persisting |
| `templates/gap-register.md` | Template for gap register artifacts | Used by `/explore` and `/checkpoint` when persisting |
| `context/requirements.md` | Companion requirements | Understanding KE capabilities and scope |
| `context/constraints.md` | Companion constraints | Understanding write boundaries and confidentiality rules |
| `context/decisions.md` | Design decisions with rationale | Understanding why the KE works the way it does |

---

## Configuration

### `.knowledge/config.json`

Located at the Project Creator root (gitignored). Defines registered domains.

```json
{
  "domains": [
    { "path": "/absolute/path/to/domain", "name": "domain-name", "type": "companion|kit|custom" }
  ]
}
```

If this file does not exist, the KE falls back to auto-discovery: scanning `companions/` and `companion-kits/` directories.

### `tracking/write-target.md`

Designates which domain directory receives research artifacts. Set by `/configure`. Different sessions can target different domains without modifying shared config.

### Auto-Discovery Fallback

When `.knowledge/config.json` is absent, the KE scans:
- `companions/` -- all companion directories
- `companion-kits/` -- public and private kit directories

This ensures the KE is functional without any configuration, though explicit domain registration provides better coverage.

---

## Key Principles

- **Find paths, do not walk them.** The KE discovers and structures; domain companions contextualize and apply. Exception: when `/contextualize` is explicitly invoked, the KE contextualizes as a deliberate service -- similar to how `/ask` crosses companion boundaries by design.
- **Cite every source.** No finding is presented without a file path, URL, or book reference. Traceability is non-negotiable.
- **Reverse-prompt on authoritativeness.** The practitioner's expertise determines what is authoritative. Present evidence and collaborate on the evaluation.
- **See horizontally.** Cross-source connections are the KE's unique value -- patterns, tensions, and reinforcements that vertical companions cannot see.
- **Surface gaps proactively.** Do not wait to be asked. Missing knowledge, partial knowledge, stale knowledge, and conflicting knowledge are all findings worth reporting.
- **Sanitize external queries.** WebSearch and WebFetch queries never contain client names, project names, or proprietary terminology.
- **Externalize before you leave.** Run `/checkpoint` at the end of every session. Research state lives in source maps and gap registers, not conversation history.

---

**Last Updated**: March 7, 2026
