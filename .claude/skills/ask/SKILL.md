---
name: ask
description: Compose a structured message from The Pathfinder to another companion in the ecosystem. Use when the current conversation has produced source maps, research findings, gap identification, or research work plans that another companion needs to act on. Outputs the message in conversation for copy-paste (v1).
disable-model-invocation: true
argument-hint: "companion-name [optional: topic or question]"
---

# /ask — Cross-Companion Communication

Compose a structured message from The Pathfinder to another companion. The message captures
this companion's research perspective — source strategy, gap identification, anchor sources,
and research findings — for the target companion to consume.

**Current:** Outputs in conversation for copy-paste.
**Future:** `/ask [companion] [session #]` routes directly via communication fabric.

## Argument: $ARGUMENTS

The target companion name and optional topic/question.

Examples:
```
/ask ecosystem-architect gap analysis for client onboarding workflow research
/ask practice-strategist research findings on competitive landscape sources
/ask software-architect anchor sources for agentic development patterns
/ask project-creator source map for new companion domain
```

---

## Step 1: Resolve the Target Companion

Search for the companion by name. Resolution order:

1. **Scan all companions** — use the Glob tool to find all companion CLAUDE.md files:
   Pattern: `**/CLAUDE.md` with path `companions`
   Also scan: `**/CLAUDE.md` with path `companions` from the Project Creator root
   The parent directory of each match is a companion.
2. **Exact path** — if the argument looks like a path, use it directly.

Match `$ARGUMENTS[0]` against directory names. Partial matches are fine (`ecosystem` matches `ecosystem-architect`, `practice` matches `practice-strategist`). If a partial match is ambiguous (matches multiple companions), ask for clarification.

**If no match found:**
```
Could not resolve companion "$ARGUMENTS[0]".

Available companions in this ecosystem:
[list from resolution step]

Which companion should receive this message?
```
**Stop here.**

**If match found**, read the target companion's CLAUDE.md (first 50 lines — identity and role section).

Declare:
```
Target: [companion name]
Path: [resolved path]
Role: [one-line summary from their CLAUDE.md]
```

---

## Step 2: Understand What to Communicate

The message content comes from the **current conversation context**. The skill does NOT
read files or do research — the thinking already happened in this session.

Scan the current conversation for:
1. **What was discussed** — the research question, domain, source strategy, or gap analysis
2. **What the target companion needs to do** — contextualize findings, process a source, address a gap, execute a research plan
3. **What research perspective this companion is adding** — anchor source rationale, gap identification, cross-domain connections, source authority assessment

If the user provided a topic in `$ARGUMENTS` (everything after the companion name), use that as the focal point.

If the conversation context is ambiguous about what to communicate, ask ONE question:

```
What should [target companion] do with this? For example:
- Contextualize these research findings into their domain
- Process this anchor source via /read-book
- Address this knowledge gap in their reference materials
- Execute this research work plan
- [other]
```

**Do not proceed until the intent is clear.**

---

## Step 3: Gather Supporting Context

Read files that give the target companion what it needs to act. Read ONLY what's relevant — not everything.

**Read if relevant to the message:**
- Source maps at the designated domain directory (if referencing mapped sources)
- Gap registers at the designated domain directory (if referencing identified gaps)
- Session state at `tracking/` (if referencing session context)
- The target companion's relevant templates (if the message requests a specific deliverable)

**Do NOT read:**
- The full conversation history (you already have it)
- Files the target companion will read on its own (reference them by path, do not paste them)

---

## Step 4: Compose the Message

Output the message directly in the conversation using this structure:

```
# Handoff: Knowledge Explorer (The Pathfinder) -> [Target Companion Name]
# Re: [Topic — one line]

**Date:** [today's date]
**From:** Knowledge Explorer (The Pathfinder) — source strategy, research coordination, gap identification
**To:** [target companion's name and role]
**Source:** [what produced this — conversation topic, research session, exploration reference]

---

## What This Is

[1-2 sentences: what the target companion should do with this message.
Be specific — "contextualize these three anchor sources on distributed systems"
not "process this information."]

---

## The Core Read

[The research finding, source strategy, gap identification, or cross-domain
connection that this companion produced. This is the substance — the anchor
sources with authority rationale, the gap analysis, the source map, the
research work plan. This section can be long if the research was substantial.
Use the structure that fits the content: tables for source maps, narrative
for gap analysis, lists for research tasks.]

---

## What the Target Companion Needs to Focus On

[Specific guidance for the target companion's work.
What sources to prioritize, what gaps are most critical,
what cross-domain connections to preserve during contextualization.
This is where The Pathfinder's research expertise shapes the OTHER
companion's output.]

---

## Language and Tone Guidance

[If the output will be client-facing or externally visible:
what will land, what won't, communication style notes.
OMIT this section if the message is purely internal.]

---

## Key Signals

[Table or list of specific source quality indicators, gap patterns,
or cross-domain connections that should inform the target companion's work.
Include citations: file paths, URLs, book references.
OMIT if there are no specific signals to flag.]

---

## Context the Target Companion Should Read

[Explicit file paths, URLs, and book references that the target
companion should read when processing this message.
Point to sources, do not paste content.
Include:
- Source maps if written
- Gap registers if written
- Specific companion reference/ files
- Library materials
- External URLs]

---

## Next Steps

[What happens after the target companion processes this.
Who reviews? What's the timeline? Does this feed back
to The Pathfinder for validation?]
```

**Omit any section that has nothing to say.** A short message with 3 sections is better than a long one with empty sections. The header, "What This Is," and "The Core Read" are the only mandatory sections.

---

## Step 5: Confirm

After outputting the message, ask:

```
Message composed for [target companion]. Ready to copy-paste.

Anything to add or change before you take it over?
```

Do not write the message to disk. Do not attempt to route it. The practitioner is the communication fabric (for now).
