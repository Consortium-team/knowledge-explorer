---
name: contextualize
description: >
  Contextualize any knowledge source — library books, articles, source maps, or gap registers —
  for a target companion. Leverages KE's cross-ecosystem visibility to produce companion-specific
  reference files with cross-ecosystem connections. Bounded exception to KE's "No Contextualization"
  constraint (D49), invoked only when the practitioner explicitly requests it.
disable-model-invocation: true
argument-hint: "[search-term] [client/companion]"
---

# /contextualize -- Contextualize Knowledge for a Target Companion

Take existing knowledge sources (library books, articles, source maps, gap registers) and generate a reference file tailored to a specific companion -- filtered, reframed, and enriched with cross-ecosystem connections.

**Usage:**
- `/contextualize [search-term]` -- Search sources, use current companion
- `/contextualize [search-term] [client/companion]` -- Override companion

**Examples:**
```
/contextualize king                                   # Finds king-on-writing in library
/contextualize cohumain                               # Matches article by title/subject
/contextualize distributed-systems                    # Matches source map by slug
/contextualize king consortium.team/writing-companion # Override companion
```

---

## Step 0: Determine Companion and Organization

1. Parse `$ARGUMENTS`:
   - Last argument may be a companion path (contains `/`) -- if so, use it as the companion
   - Remaining arguments are the search term
2. If no companion path in arguments, read `tracking/current-companion.md` for the current companion
3. If no companion is set:
   ```
   No companion set. Use /companion to set or create one first.
   ```
4. Derive the organization from the client portion of the companion path (e.g., `consortium.team` from `consortium.team/writing-companion`)
5. Set `library_dir` = `companion-kits/private-kits/[org]-companion-kit/library/`
6. Set `companion_dir` = `companions/[client]/[companion]/`
7. Read `tracking/write-target.md` for the designated domain directory (needed for source map / gap register search)
8. Read `tracking/permissions.yaml` (at Project Creator root: `{project-creator-root}/tracking/permissions.yaml`) for source access permissions

**Source Access Permissions:**
- Read `organization` field (the practitioner's own org) and `always_accessible_private_kits` list
- The target companion's own org kit is always accessible
- Kits listed in `always_accessible_private_kits` are always accessible
- Public kits (`companion-kits/public-kits/`) are always accessible
- Domain sources belonging to the target companion's org or the practitioner's org are accessible
- Sources from other client orgs are **never** accessible -- prevents cross-client information leakage

**Declare collected values:**
```
Step 0 Complete. Collected values:
- Companion: [client/companion]
- Companion dir: [absolute path]
- Organization: [org]
- Library dir: [absolute path]
- Search term: [search-term]
- Write target: [designated domain directory or "not set"]
- Permissions: [practitioner org], accessible kits: [list]
```

---

## Step 1: Resolve Input Source

Search across three location types in order. Only search locations permitted by the access rules from Step 0.

### 1A: Library Entries

Scan `metadata.yaml` files in permitted library directories:
- `companion-kits/public-kits/**/library/**/metadata.yaml`
- `companion-kits/private-kits/[permitted-kit]/library/**/metadata.yaml`

For each metadata file, match the search term against:
- Directory name (e.g., `cohumain-paper`)
- `title` field
- `author` field
- `subjects` array entries

Matching is case-insensitive and partial.

Detect input type from the `type` field in `metadata.yaml`:
- `book` -- has `notes.md` with chapter structure
- `article` -- has `key-takeaways.md` with flat sections

### 1B: Source Maps

If a write target is designated, scan `[designated-domain]/source-maps/*.md` for filename slug matches against the search term.

Only access domain directories belonging to the target companion's org or the practitioner's org.

### 1C: Gap Registers

If a write target is designated, scan `[designated-domain]/gap-registers/*.md` for filename slug matches against the search term.

Same access restrictions as source maps.

### Handle Results

- **No matches:**
  ```
  No sources matching "[search-term]" found.

  Available sources:
  Library:
  - [title] by [author] ([directory-name]) — [type] — [status]
  - ...

  Source maps: [list or "none" or "no write target designated"]
  Gap registers: [list or "none" or "no write target designated"]

  Try a different search term.
  ```

- **Multiple matches:**
  ```
  Multiple sources match "[search-term]":

  1. [title] by [author] — [type: book/article] (library)
  2. [filename] — source map
  3. [filename] — gap register

  Which one?
  ```
  Wait for user to choose.

- **Single match:** Proceed to Step 2.

**Declare collected values:**
```
Step 1 Complete. Found source:
- Title/Name: [title or filename]
- Type: [book | article | source-map | gap-register]
- Location: [path]
- Author: [author, if library entry]
- Status: [status, if library entry]
```

---

## Step 2: Validate Source Readiness

Validation depends on the source type:

### Books
- Read `metadata.yaml` and check the `status` field:
  - **`complete`** -- Proceed
  - **`in-progress`** -- Warn, then proceed:
    ```
    Note: This book's library notes are still in progress. Contextualizing what's available so far.
    ```
  - **`needs-decontextualization`** or **`not-yet-read`** -- Block:
    ```
    This book's notes are not ready for contextualization.
    Use /read-book to prepare the library notes first.
    ```
- Verify `notes.md` exists and has substantive content (more than just a header/placeholder)

### Articles
- Read `metadata.yaml` and check the `status` field (same gating as books)
- Verify `key-takeaways.md` exists and has substantive content

### Source Maps
- Read the file and verify populated Anchor Sources table (contains at least one data row, not just the template header)
- If only template content:
  ```
  This source map is still a template with no populated data.
  Use /explore to populate it first.
  ```

### Gap Registers
- Read the file and verify populated Gaps Identified table (contains at least one data row)
- If only template content:
  ```
  This gap register is still a template with no populated data.
  Use /explore to populate it first.
  ```

---

### Compliance Checkpoint 1

**Before proceeding to contextualization, confirm source and companion are correct:**
```
Ready to contextualize.

Source: [title/name]
Type: [book | article | source-map | gap-register]
Status: [status or "populated"]
Companion: [client/companion]
Purpose: [companion purpose from context]

This will create a companion-specific reference file filtered for [companion]'s needs.
Proceed?
```

**STOP and wait for user confirmation.**

---

## Step 3: Load Companion Context

Read the following files from the companion directory:

1. `[companion_dir]/CLAUDE.md`
2. `[companion_dir]/context/requirements.md`
3. `[companion_dir]/context/constraints.md`
4. `[companion_dir]/context/decisions.md`

Extract and summarize:
- **Companion purpose** -- What is this companion for?
- **Persona** -- What persona does it use? What's its voice?
- **User profile** -- Who uses this companion?
- **Key themes** -- What topics/frameworks matter most?

**KE differentiator:** Inventory the target companion's existing `reference/` files to avoid duplication and enable cross-references:
- Glob `[companion_dir]/reference/*.md`
- For each file, note the title and source (from header/frontmatter)
- This inventory informs Step 6E (cross-ecosystem enrichment) and Step 7 (integration notes)

Report what was loaded:
```
Step 3 Complete. Companion context loaded:
- Purpose: [brief summary]
- Persona: [persona name and key traits]
- User: [who the companion serves]
- Key themes: [list of themes/frameworks]
- Existing references: [count] files ([list of titles])
- Files read: [list of files successfully read]
- Files missing: [any context files not found]
```

---

## Step 4: Check for Existing Reference File

1. Search `[companion_dir]/reference/` for any file that appears to be a contextualization of this source
   - Match by title, author, source map name, or presence of the source's metadata in the file header
2. **If found with progress marker** (contains "Contextualization paused"):
   - Read the file to find where it left off
   - Report: "Found existing contextualization, paused at [section]. Resuming from there."
   - Skip to Step 6, starting from the next unprocessed section
3. **If found with completion marker** (contains "Contextualization complete"):
   ```
   A contextualized reference for this source already exists:
   [file path]

   Options:
   1. View the existing file
   2. Re-contextualize (overwrite)
   3. Cancel

   What would you like to do?
   ```
   Wait for user response.
4. **If not found** -- Proceed to Step 5

---

## Step 5: Create Reference File

1. Suggest filename based on source type:
   - **Book:** `[author-lastname]-[short-title]-companion-notes.md`
   - **Article:** `[author-or-org]-[short-title]-companion-notes.md`
   - **Source map:** `[topic-slug]-source-map-companion-notes.md`
   - **Gap register:** `[topic-slug]-gap-register-companion-notes.md`
   - Confirm with user or let them override

2. Create the file in `[companion_dir]/reference/` with the appropriate header:

**Book/Article header:**
```markdown
# [Title] -- Companion Reference

**Source:** [Author], *[Title]* (from [org] library)
**Library location:** [relative path to library entry directory]
**Source type:** [book | article]
**Companion:** [companion name/purpose from Step 3]
**Purpose:** Concepts from this source filtered and reframed for this companion's specific needs
**Method:** [Chapter-by-chapter | Section-by-section] contextualization from library [notes.md | key-takeaways.md]

---
```

**Source map header:**
```markdown
# [Topic] Source Map -- Companion Reference

**Source:** [relative path to source map file]
**Source type:** source-map
**Companion:** [companion name/purpose from Step 3]
**Purpose:** Anchor sources and connections evaluated and reframed for this companion's needs
**Method:** Anchor-by-anchor contextualization from source map

---
```

**Gap register header:**
```markdown
# [Topic] Gap Register -- Companion Reference

**Source:** [relative path to gap register file]
**Source type:** gap-register
**Companion:** [companion name/purpose from Step 3]
**Purpose:** Knowledge gaps evaluated and re-prioritized for this companion's perspective
**Method:** Gap-by-gap contextualization from gap register

---
```

3. Create the `[companion_dir]/reference/` directory if it doesn't exist

---

## Step 6: Core Processing

Processing varies by input type. Each substep writes to the reference file immediately for resilience.

### Step 6A: Book (chapter-by-chapter)

Read the library `notes.md` and identify all chapters.

**For each chapter:**

1. **Read the chapter's notes** from the library `notes.md`
2. **Filter:** For each concept/framework in the chapter, evaluate:
   - Is this relevant to this companion's purpose?
   - Is this relevant to this companion's users?
   - Does this connect to any of the companion's key themes?
3. **Rewrite relevant concepts** with companion-specific applicability:
   - How does this concept apply to what this companion does?
   - When would this companion invoke this concept?
   - What specific guidance does this give?
4. **Write the chapter section** to the reference file:

```markdown
## Chapter [N] | [Chapter Title]

### Key Insights for [Companion Name]

1. **[Concept/Framework name]** -- [Rewritten description focused on this companion's needs]

   **Application:** [Specific guidance for how/when this companion should use this concept]

2. **[Concept/Framework name]** -- [Description]

   **Application:** [Guidance]

### Not Applicable from This Chapter

- **[Concept name]** -- [Brief note on why it was filtered out for this companion]

---
```

5. **Update progress marker** at the bottom of the reference file:
   ```
   *Contextualization paused after Chapter [N]: [Chapter Title]. [M] of [total] chapters complete.*
   ```
6. **Report to user:**
   ```
   Chapter [N]: [Title] -- contextualized.
   - [X] concepts applied, [Y] filtered out

   Say **next** when ready for the next chapter.
   ```
7. **STOP and wait for the user to say "next"**

### Step 6B: Article (section-by-section)

Read `key-takeaways.md` and identify all sections (Core Thesis, Key Frameworks, When to Apply, etc.).

**For each section:**

1. **Read the section content**
2. **Evaluate relevance** to the target companion
3. **Rewrite with companion-specific framing:**
   - How does this thesis/framework apply to this companion's domain?
   - What does it mean for this companion's users?
4. **Write the section** to the reference file:

```markdown
## [Section Title]

### Relevance to [Companion Name]

[Rewritten content filtered and reframed for this companion]

**Application:** [Specific guidance for this companion]

---
```

5. **Update progress marker** after each section for resume support

Process all sections, then **single pause for review:**
```
Article contextualization complete.
- [N] sections processed
- [X] concepts applied, [Y] filtered as not applicable

Review the reference file before I proceed to cross-ecosystem enrichment?
```

**STOP and wait for user response.**

### Step 6C: Source Map (anchor-by-anchor)

Read the source map and extract the Anchor Sources table, Adjacent Threads, Cross-Source Connections, and Routing Suggestions.

**Anchors:**

For each anchor source:
1. **Evaluate relevance** to the target companion
2. **Reframe authority rationale** from the companion's perspective -- why does this source matter for what this companion does?
3. **Write anchor evaluation:**

```markdown
## Anchor: [Source Path or Title]

**Original rationale:** [From source map]
**Companion relevance:** [Reframed for this companion]
**Recommended action:** [How this companion should use this source]

---
```

**Then process as batches:**
- Adjacent threads -- evaluate which threads matter for this companion
- Cross-source connections -- reframe from the companion's perspective
- Routing suggestions -- note which suggestions target this companion

**Single pause after all anchors:**
```
Source map contextualization complete.
- [N] anchors evaluated, [X] relevant to [companion]
- [Y] adjacent threads, [Z] cross-source connections reframed

Review before cross-ecosystem enrichment?
```

**STOP and wait for user response.**

### Step 6D: Gap Register (gap-by-gap)

Read the gap register and extract the Gaps Identified table, Pattern Notes, and Priority Assessment.

**Gaps:**

For each gap:
1. **Evaluate companion impact** -- does this gap affect this companion?
2. **Reframe suggested actions** from the companion's perspective
3. **Write gap evaluation:**

```markdown
## Gap: [Gap Description]

**Impact on [Companion Name]:** [How this gap affects the companion]
**Suggested action (companion-specific):** [Reframed action for this companion]
**Priority for companion:** [high | medium | low | not applicable]

---
```

**Then process:**
- Pattern notes -- identify which recurring patterns affect this companion
- Re-prioritize gaps from the companion's perspective

**Single pause:**
```
Gap register contextualization complete.
- [N] gaps evaluated, [X] impact [companion]
- Re-prioritized from [companion]'s perspective

Review before cross-ecosystem enrichment?
```

**STOP and wait for user response.**

### Step 6E: Cross-Ecosystem Enrichment (all types)

This is the KE's unique differentiator. After the type-specific processing:

1. **Scan ecosystem references** -- Glob `{project-creator-root}/companions/**/reference/**/*.md`
   - Only read reference files from companions belonging to the target companion's org or the practitioner's org (from permissions in Step 0)
   - Do NOT read references from other client orgs
2. **Identify overlapping concepts** -- Search for concepts, frameworks, or themes from the current source that appear in other companions' references
3. **Note reinforcing patterns** -- Where multiple companions converge on the same insight
4. **Note tensions** -- Where this source's findings may conflict with another companion's assumptions or guidance
5. **Write Cross-Ecosystem Connections section:**

```markdown
## Cross-Ecosystem Connections

Patterns identified across the companion ecosystem that relate to this source.

### Reinforcing

- **[Pattern]:** [Description] -- found in [companion A reference, citation] and [companion B reference, citation]

### Tensions

- **[Tension]:** [Description] -- [source finding] vs [other companion's position, citation]

### Unique to This Source

- [Concepts from this source not found elsewhere in the ecosystem]
```

---

### Compliance Checkpoint 2

**After all processing (including cross-ecosystem enrichment), pause for user review:**
```
Processing complete. The reference file now contains:
- [Type-specific summary]
- Cross-ecosystem connections: [N] reinforcing, [M] tensions

Review the full reference file before I write the synthesis?
```

**STOP and wait for user confirmation.**

---

## Step 7: Companion Synthesis

Write a master synthesis section at the end of the reference file:

```markdown
## Companion Synthesis

### Priority Findings

*Ranked by relevance to this companion's core purpose.*

1. **[Finding/Framework name]** (from [section/chapter/anchor])
   - **When to invoke:** [Specific trigger/situation]
   - **How to apply:** [Concrete guidance]

2. **[Finding name]** (from [source])
   - **When to invoke:** [Trigger]
   - **How to apply:** [Guidance]

[3-5 findings total]

### Cross-Ecosystem Connections

[Summary of key reinforcing patterns and tensions from Step 6E]

### What This Source Does Not Cover

- [Gap 1 relative to this companion's needs]
- [Gap 2]

### Integration Notes

- [How findings connect to this companion's existing reference files (from Step 3 inventory)]
- [Potential tensions or complementary relationships with existing guidance]
- [Suggested reading order or dependency notes]
```

Replace the progress marker with a completion marker:
```
*Contextualization complete. [summary stats: sections processed, concepts applied, filtered, cross-ecosystem connections].*
```

---

### Compliance Checkpoint 3

**After writing the synthesis, present it to the user for review:**
```
Contextualization complete.

**Top findings:**
1. [Finding 1]
2. [Finding 2]
3. [Finding 3]

**Cross-ecosystem connections:** [N] reinforcing, [M] tensions

**Gaps:** [What this source does not cover for this companion]

Does the synthesis look accurate? Any findings to add or re-prioritize?
```

**STOP and wait for user confirmation before recording.**

---

## Step 8: Record Contextualization

1. Append a row to `[companion_dir]/context/decisions.md`:
   ```
   | Contextualized [Source Title] ([type]) for companion | [Top 3 findings]; [N] cross-ecosystem connections; [M] concepts filtered | [date] |
   ```
   Create the decisions table if it doesn't exist.

2. Report to user:
   ```
   ## Contextualization Complete

   **File:** [relative path to reference file]
   **Source type:** [book | article | source-map | gap-register]
   **Sections processed:** [N]
   **Concepts applied:** [X]
   **Concepts filtered:** [Y]
   **Cross-ecosystem connections:** [Z]

   **Top findings:**
   1. [Finding 1]
   2. [Finding 2]
   3. [Finding 3]

   The reference file is ready for use by the companion.
   ```

---

## Design Rationale

- **Bounded D49 exception.** KE's "No Contextualization" constraint was designed to prevent synthesis during `/explore` sessions. When `/contextualize` is explicitly invoked, the practitioner is requesting contextualization as a deliberate service -- similar to how `/ask` crosses companion boundaries by design.
- **Four input types.** The ecosystem produces knowledge in four forms (library books, library articles, source maps, gap registers). Each has different structure and requires different processing cadence, but all benefit from companion-specific filtering.
- **Cross-ecosystem enrichment.** KE's unique horizontal visibility means it can identify reinforcing patterns and tensions across companion references that no single domain companion can see. This is the primary differentiator from the root `/contextualize` skill.
- **Existing reference inventory.** Loading the target companion's current references before processing prevents duplication and enables integration notes that connect new material to existing guidance.
- **Variable pacing.** Books use chapter-by-chapter "next" pacing (same resilience pattern as the root skill). Articles, source maps, and gap registers process in larger batches with a single review pause -- their content is more compact and benefits from seeing the whole picture before reviewing.
- **Progress markers.** All types use progress markers for resume support after interruption, matching the resilience pattern from `/read-book` and root `/contextualize`.
- **Permission-gated access.** Source search and cross-ecosystem scanning respect `tracking/permissions.yaml` to prevent cross-client information leakage. The same permission model used elsewhere in the ecosystem.
- **Write to companion reference/.** KE writes to the target companion's `reference/` directory, which is valid because `companions/` is gitignored from Project Creator's perspective and each companion has its own independent git repo. Same boundary model as `/ask` delivering cross-companion messages.
