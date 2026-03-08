---
name: checkpoint
description: >
  Session capture for The Pathfinder. Summarizes exploration, persists source maps
  and gap registers to designated domain, writes session state, and flags
  cross-companion signals.
disable-model-invocation: true
---

# /checkpoint -- Session Capture

Capture the state of the current session before ending. Run at end of session or when preserving research state is needed.

---

## Steps

1. **Summarize session exploration** -- Review what happened this session:
   - Questions asked and topics explored
   - Sources found (internal files, external URLs, book references)
   - Gaps identified (what the ecosystem does not know)
   - Decisions made about source authoritativeness or research direction
   - Cross-source patterns discovered

2. **Persist research artifacts** -- If `tracking/write-target.md` designates a domain directory:

   a. **Source maps** -- For each topic where anchor sources were identified this session:
      - Write to `[designated-domain]/source-maps/[YYYY-MM-DD]-[topic-slug].md`
      - Use the source map template from `templates/source-map.md` if it exists
      - Include: topic, anchor sources with authoritativeness rationale, adjacent threads,
        search strategy used, citations
      - If a source map for this topic already exists, append new findings with a dated update header
        rather than overwriting

   b. **Gap registers** -- For each knowledge gap identified this session:
      - Write to `[designated-domain]/gap-registers/[YYYY-MM-DD]-[topic-slug].md`
      - Use the gap register template from `templates/gap-register.md` if it exists
      - Include: gap description, what was searched, why it matters, suggested next steps,
        which companions would benefit from filling this gap
      - If a gap register for this topic already exists, append new findings with a dated update header

   If no write target is set, present the source maps and gap registers conversationally and note
   that artifacts were not persisted. Suggest running `/configure` to designate a write target.

3. **Write session state** -- Write `tracking/last-session.md` with:

   ```
   # Last Session

   **Date:** [YYYY-MM-DD]

   ## What Was Explored
   - [Topic 1]: [brief summary of what was found]
   - [Topic 2]: [brief summary of what was found]

   ## Sources Found
   - [Source citation]: [why it matters]

   ## Gaps Identified
   - [Gap description]: [suggested next step]

   ## Pending
   - [Item that needs follow-up next session]
   - [Research thread that was started but not completed]

   ## Cross-Companion Signals
   - [Signal]: route to [companion] via /ask -- [brief rationale]
   - (or "None this session")

   ## Artifacts Written
   - [file path]: [what it contains]
   - (or "No write target set -- artifacts presented conversationally")
   ```

4. **Flag cross-companion signals** -- Scan this session's findings for signals that should be
   routed to specific companions via `/ask`:

   - **Domain companions** (SA, writing companion, etc.): Source recommendations for contextualization,
     book recommendations for `/read-book`
   - **Ecosystem Architect**: Ecosystem-level patterns discovered, routing ambiguities that need
     choreography decisions
   - **Knowledge Architect**: Data encoding implications, knowledge structure observations
   - **Practice Strategist**: Strategic implications of research findings

   For each signal: identify the target companion, the topic, and why it matters.
   If no cross-companion signals emerged, note "No cross-companion signals this session."

5. **Present checkpoint summary:**

   ```
   Session Captured.

   Explored: [N] topics
   Sources found: [N] ([M] internal, [K] external)
   Gaps identified: [N]

   Artifacts written:
   - [file path] (or "No write target -- not persisted")

   Cross-companion signals:
   - [signal summary] -> [target companion] via /ask
   - (or "None")

   Next session should start with: [top pending item]
   ```

---

## Input Files

- `tracking/write-target.md`
- `templates/source-map.md` (if exists)
- `templates/gap-register.md` (if exists)

## Output Files

- `[designated-domain]/source-maps/[YYYY-MM-DD]-[topic-slug].md` (if write target set)
- `[designated-domain]/gap-registers/[YYYY-MM-DD]-[topic-slug].md` (if write target set)
- `tracking/last-session.md`
