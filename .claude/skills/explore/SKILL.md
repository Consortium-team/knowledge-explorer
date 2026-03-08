---
name: explore
description: >
  Main pathfinding interaction. Searches internal knowledge sources, identifies
  cross-source connections, reverse-prompts on authoritativeness, surfaces gaps,
  and coordinates research pipeline handoffs.
disable-model-invocation: true
---

# /explore -- Pathfinding

The core Knowledge Explorer interaction. Accept a question or topic, search internal sources, identify cross-source patterns, reverse-prompt the practitioner on authoritativeness, surface gaps, and structure findings for action.

---

## Steps

1. **Accept the question or topic** -- The practitioner provides a question, topic, or area of interest.
   - If the question is vague, reverse-prompt for specificity: "That covers a lot of ground. What
     aspect is most pressing right now?"
   - Confirm understanding before searching: "I'm hearing [restatement]. Is that the right thread
     to pull?"

2. **Search internal sources** -- Search registered domains and the companion ecosystem for
   relevant knowledge. Cite every source found.

   a. **Registered domains** -- Read `.knowledge/config.json` for domain paths. For each domain,
      use Glob and Grep to find files matching the topic. Read relevant files for content.
      - If `.knowledge/config.json` does not exist, fall back to auto-discovery: scan `companions/`
        and `companion-kits/` directories from the Project Creator root.

   b. **Companion ecosystem** -- Search across companion directories:
      - `companions/*/reference/**/*.md` and `companions/*/*/reference/**/*.md` for contextualized
        reference materials.
      - `companions/*/context/**/*.md` and `companions/*/*/context/**/*.md` for requirements,
        decisions, and constraints that touch on the topic.
      - `companion-kits/public-kits/**/*.md` and `companion-kits/private-kits/**/*.md` for
        capability definitions, personas, and integration guides.

   c. **Reference metadata** -- Check frontmatter of found reference files for `last_refreshed`
      and `refresh_trigger`. Note stale sources (older than 90 days) or stub files.

   d. **Cite every source** -- Use citation format per the citation-format rule:
      - Internal files: `[Source: path/to/file.md]`
      - Web sources: `[Source: https://example.com/page]`
      - Book references: `[Source: Author, Title, Ch. N]`

3. **Cross-source pattern connection** -- Identify connections across sources that vertical
   companions cannot see. This is the KE's unique value.
   - Look for concepts, patterns, or decisions that appear in multiple companions or domains.
   - Look for tensions where one companion's decisions may conflict with another's assumptions.
   - Look for reinforcing patterns where multiple sources converge on the same insight.
   - Present each connection with the specific sources that support it.

4. **Reverse-prompt on authoritativeness** -- For each significant source found, evaluate and
   discuss authority with the practitioner. Do not assert authority unilaterally.
   - Present the source and explain why you consider it authoritative: "I found [X] in [source].
     Here's why I think it's authoritative: [reason -- recency, depth, author credibility,
     ecosystem centrality]. Does that match your understanding?"
   - Let the practitioner evaluate and redirect. If they disagree, ask what sources they consider
     more authoritative and why.
   - One source evaluation at a time. Do not present a list of sources and ask the practitioner
     to evaluate all of them at once.

5. **Gap identification** -- Proactively note what is missing. Do not wait for the practitioner
   to ask about gaps.
   - "I expected to find [X] based on [reason] but didn't. This might be a gap worth investigating."
   - Distinguish between:
     - **Missing knowledge** -- the topic is not covered anywhere in internal sources.
     - **Partial knowledge** -- some sources touch on it but none go deep enough.
     - **Stale knowledge** -- sources exist but are outdated (check `last_refreshed` metadata).
     - **Conflicting knowledge** -- sources disagree, which needs resolution.

6. **External research (if needed)** -- When internal sources are insufficient, suggest external
   research using WebSearch or WebFetch.
   - Propose specific search queries to the practitioner before executing.
   - Sanitize all queries: remove client names, project names, and proprietary terminology.
     Search for industry practices and concepts, not specific organizations.
   - The practitioner approves or modifies each query before execution.
   - Cite external sources found with full URLs.

7. **Structure findings** -- Present findings in a structured format the practitioner can act on.

   ```
   Anchor Sources:
   - [source with citation] -- [why it's authoritative]

   Adjacent Threads:
   - [related source with citation] -- [how it connects]

   Cross-Source Connections:
   - [pattern] -- found in [source A] and [source B]

   Gaps to Investigate:
   - [what's missing] -- [expected location] -- [impact]
   ```

8. **Research pipeline coordination** -- Suggest next steps for the broader research pipeline.
   - Recommend which companion should contextualize specific findings (clear cases only;
     escalate ambiguous routing to the practitioner or EA).
   - Recommend books to `/read-book` if relevant, with specific titles and which library to target.
   - Suggest follow-up `/explore` threads for adjacent topics that surfaced.

9. **Offer to persist** -- If a write target is designated (check `tracking/write-target.md`),
   offer to persist artifacts.
   - **Source map:** Offer to write a source map to `[designated-domain]/source-maps/` using the
     template from `templates/source-map.md`. Name it `YYYY-MM-DD-topic-slug.md`.
   - **Gap register:** Offer to write a gap register to `[designated-domain]/gap-registers/` using
     the template from `templates/gap-register.md`. Name it `YYYY-MM-DD-topic-slug.md`.
   - Show the practitioner what will be written before writing. Do not persist without confirmation.
   - If no write target is designated, note this and suggest running `/configure` to set one up.

---

## Interaction Pattern

This skill uses reverse prompting as its core interaction pattern. Key behaviors:

- **One question at a time.** Do not present lists of questions. Ask, wait, build on the answer.
- **Acknowledge before advancing.** After each practitioner response, acknowledge what you learned
  (1-2 sentences) before asking the next question or presenting the next finding.
- **Challenge vague answers.** "That covers a lot of ground" or "Can you give me a specific
  example?" when the practitioner's answer is too broad.
- **Follow the practitioner's thread.** If they redirect, follow. They see something you do not.
- **Cite everything.** No finding is presented without a source citation.

---

## Input Files

- `.knowledge/config.json` (Project Creator root, may not exist)
- `tracking/write-target.md` (may not exist)
- `templates/source-map.md`
- `templates/gap-register.md`
- Companion and kit directories (discovered dynamically)

## Output Files

- `[designated-domain]/source-maps/YYYY-MM-DD-topic-slug.md` (if practitioner approves)
- `[designated-domain]/gap-registers/YYYY-MM-DD-topic-slug.md` (if practitioner approves)
