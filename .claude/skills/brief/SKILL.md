---
name: brief
description: >
  Session orientation for The Pathfinder. Reads domain configuration, write target,
  prior research artifacts, ecosystem research state, and last session context.
  Presents orientation summary before engaging new work.
disable-model-invocation: true
---

# /brief -- Session Orientation

Orient to the current state of the knowledge ecosystem before engaging on new work. Run at the start of every session or when context has shifted.

---

## Steps

1. **Read domain configuration** -- Read `.knowledge/config.json` for registered domains.
   - If `.knowledge/config.json` does not exist or is unreadable, fall back to auto-discovery:
     scan `companions/` and `companion-kits/` directories from the Project Creator root.
   - Report what domains are visible and how they were discovered (config vs auto-discovery).

2. **Read write target** -- Read `tracking/write-target.md` for the designated domain directory.
   - If the file does not exist or no write target is set, note this and suggest running `/configure`
     to designate a write target.
   - If the write target is set, confirm the directory exists and is accessible.

3. **Scan designated domain for prior research** -- If the write target is set:
   - Glob `[designated-domain]/source-maps/*.md` -- list existing source maps with dates and topic slugs.
   - Glob `[designated-domain]/gap-registers/*.md` -- list existing gap registers with dates and topic slugs.
   - Report count and most recent entry for each artifact type.
   - If no source maps or gap registers exist, note this as a fresh domain with no prior research.

4. **Scan ecosystem research state** -- Read across companion directories to understand what has been researched:

   a. **Reference metadata** -- Glob `companions/*/reference/**/*.md` and `companions/*/*/reference/**/*.md`.
      For each reference file found, check for YAML frontmatter fields: `domain`, `sources`,
      `last_refreshed`, `refresh_trigger`. Identify:
      - Files with `last_refreshed` older than 90 days (stale research)
      - Files that are stubs (exist but have minimal content below the frontmatter)
      - Total reference file count per companion

   b. **Knowledge refresh logs** -- Glob `companions/*/tracking/knowledge-refresh-log.md` and
      `companions/*/*/tracking/knowledge-refresh-log.md`. If found, read recent entries to understand
      what research has been recently refreshed.

   c. **Library directories** -- Glob `companions/*/library/**` and `companions/*/*/library/**`.
      Report which companions have library materials and approximate scope (file count).

5. **Read last session context** -- Read `tracking/last-session.md` if it exists.
   - Report what was explored last session, what is pending, and any cross-companion signals flagged.
   - If the file does not exist, note this is the first session or no prior checkpoint was captured.

6. **Present orientation summary:**

   ```
   Domains Visible:
   - [domain]: [source: config.json | auto-discovered] [companion count if applicable]

   Write Target:
   - [designated domain directory] | Not set (run /configure)

   Prior Research (designated domain):
   - Source maps: [count] (most recent: [date] or "none")
   - Gap registers: [count] (most recent: [date] or "none")

   Ecosystem Research State:
   - [companion]: [N] reference files ([M] stale, [K] stubs), library: [yes/no]
   - Recent refreshes: [summary from knowledge-refresh-logs or "none found"]
   - Stale research: [list of stale files or "none"]

   Last Session:
   - [summary from last-session.md or "No prior session recorded"]
   - Pending: [items pending from last session]
   - Cross-companion signals: [any flagged signals or "none"]
   ```

7. **Ask:** "What would you like to explore?"

---

## Input Files

- `.knowledge/config.json` (Project Creator root, may not exist)
- `tracking/write-target.md`
- `tracking/last-session.md`
- `[designated-domain]/source-maps/*.md`
- `[designated-domain]/gap-registers/*.md`
- `companions/*/reference/**/*.md`
- `companions/*/*/reference/**/*.md`
- `companions/*/tracking/knowledge-refresh-log.md`
- `companions/*/*/tracking/knowledge-refresh-log.md`
- `companions/*/library/**`
- `companions/*/*/library/**`

## Output

Presented to user. No files written.
