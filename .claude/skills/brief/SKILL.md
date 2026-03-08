---
name: brief
description: >
  Session orientation for The Pathfinder. Reads domain configuration, write target,
  prior research artifacts, ecosystem research state, and last session context.
  Presents orientation summary before engaging new work.
  Default output redacts client names for safe sharing. Pass -unredacted for full detail.
args: "[-unredacted]"
disable-model-invocation: true
---

# /brief -- Session Orientation

Orient to the current state of the knowledge ecosystem before engaging on new work. Run at the start of every session or when context has shifted.

## Redaction Mode

- **Default (no args):** Redact all client-identifying information from the output. Replace client
  names, client directory names, and client-specific project names with generic labels:
  - Client organization names → `[Client-A]`, `[Client-B]`, `[Client-C]`, etc. (consistent within
    a session — the same client always gets the same label)
  - Client-specific companion names → use the companion's role label (e.g., "ecosystem-architect")
    without the client prefix
  - Client file paths → replace the client directory segment with the label
    (e.g., `companions/[Client-A]/ecosystem-architect/`)
  - Domain config paths that contain client names → redact the client segment
  - Last session content → redact client names, project names, and client-specific references
  - Keep generic/common companions unredacted (e.g., `companions/common/knowledge-explorer`)
  - Keep personal companions unredacted (e.g., `companions/personal/writing-companion-jane`)

- **`-unredacted`:** Show all names, paths, and details as-is with no redaction.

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

4. **Scan ecosystem research state** -- Read across companion directories to understand what has been researched.

   **Path resolution:** Knowledge Explorer runs from `companions/common/knowledge-explorer/`, not
   the Project Creator root. Derive the Project Creator root by navigating three levels up from the
   working directory (i.e., `../../../`). Use this resolved root as the base path for all companion
   ecosystem globs below. For example, if the working directory is
   `/Users/foo/dev/project-creator/companions/common/knowledge-explorer`, the Project Creator root
   is `/Users/foo/dev/project-creator`.

   a. **Companion guides** -- Glob `{root}/companions/**/companion-guide.md`.
      Report which companions have companion guides.

   b. **Reference metadata** -- Glob `{root}/companions/**/reference/**/*.md`.
      For each reference file found, check for YAML frontmatter fields: `domain`, `sources`,
      `last_refreshed`, `refresh_trigger`. Identify:
      - Files with `last_refreshed` older than 90 days (stale research)
      - Files that are stubs (exist but have minimal content below the frontmatter)
      - Total reference file count per companion

   c. **Knowledge refresh logs** -- Glob `{root}/companions/**/tracking/knowledge-refresh-log.md`.
      If found, read recent entries to understand what research has been recently refreshed.

   d. **Library directories** -- Glob `{root}/companions/**/library/**`.
      Report which companions have library materials and approximate scope (file count).

5. **Read last session context** -- Read `tracking/last-session.md` if it exists.
   - Report what was explored last session, what is pending, and any cross-companion signals flagged.
   - If the file does not exist, note this is the first session or no prior checkpoint was captured.

6. **Apply redaction** -- Before presenting output, if `-unredacted` was NOT passed:
   - Build a client label map: scan companion directory paths for client organization segments
     (the directory directly under `companions/`, e.g., `companions/acme-corp/`, `companions/globex/`).
     Exclude `common` and `personal` from redaction — all other segments are treated as client names.
   - Assign stable labels: `[Client-A]`, `[Client-B]`, `[Client-C]`, etc., alphabetically by client name.
   - Apply replacements across ALL output text: domain labels, file paths, companion names,
     last session summaries, pending items, cross-companion signals.
   - Redact client names from domain config paths and labels as well.

7. **Present orientation summary:**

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

8. **Indicate redaction mode** -- At the top of the summary, note which mode was used:
   - Default: `[Redacted output — run /brief -unredacted for full detail]`
   - Unredacted: `[Unredacted output — showing all names and paths]`

9. **Ask:** "What would you like to explore?"

---

## Input Files

- `.knowledge/config.json` (Project Creator root, may not exist)
- `tracking/write-target.md`
- `tracking/last-session.md`
- `[designated-domain]/source-maps/*.md`
- `[designated-domain]/gap-registers/*.md`
- `{project-creator-root}/companions/**/companion-guide.md`
- `{project-creator-root}/companions/**/reference/**/*.md`
- `{project-creator-root}/companions/**/tracking/knowledge-refresh-log.md`
- `{project-creator-root}/companions/**/library/**`

## Output

Presented to user. No files written.
