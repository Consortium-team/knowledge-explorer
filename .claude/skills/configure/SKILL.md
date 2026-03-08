---
name: configure
description: >
  First-run setup for the Knowledge Explorer. Checks domain configuration,
  designates a write-target directory for research artifacts, and creates
  required subdirectories.
disable-model-invocation: true
---

# /configure -- First-Run Setup

Set up the Knowledge Explorer for first use. Check domain configuration, designate a write target for research artifacts, and create the required directory structure.

---

## Steps

1. **Check domain configuration** -- Read `.knowledge/config.json` at the Project Creator root.

   - **If found:** Report the registered domains.
     ```
     Domain configuration found. Registered domains:
     - [domain name]: [path] ([type])
     ```

   - **If not found:** Note this and explain the options.
     ```
     No .knowledge/config.json found. The Knowledge Explorer will use auto-discovery
     to find knowledge sources by scanning companions/ and companion-kits/ directories.

     You can create .knowledge/config.json later for explicit domain registration:
     {
       "domains": [
         { "path": "/absolute/path/to/domain", "name": "domain-name", "type": "companion|kit|custom" }
       ]
     }
     ```

   - Whether config exists or not, verify auto-discovery works: scan `companions/` and
     `companion-kits/` from the Project Creator root and report what is found.

2. **Designate write target** -- Ask the practitioner which domain directory should receive
   source maps and gap registers.

   - Present the available options based on what was discovered in step 1.
   - Explain what gets written there: "Source maps (anchor sources with rationale), gap registers
     (what the ecosystem doesn't know), and session state (checkpoint data)."
   - The practitioner chooses a directory or declines (read-only mode).
   - If the practitioner declines, note that the KE will operate in read-only mode and
     present findings conversationally without persisting.

3. **Verify write target** -- If the practitioner designated a write target:

   - Confirm the directory exists and is accessible.
   - Confirm the directory is gitignored (check relevant `.gitignore` files). If not gitignored,
     warn the practitioner: "This directory is not gitignored. The Knowledge Explorer writes only
     to gitignored locations to keep the repository clean. Add it to .gitignore or choose a
     different directory."
   - If the directory does not exist, ask whether to create it.

4. **Create subdirectories** -- Within the designated write-target directory, create the
   required subdirectories if they do not already exist:

   - `source-maps/` -- for anchor source artifacts
   - `gap-registers/` -- for knowledge gap artifacts
   - `session-state/` -- for checkpoint and session data

   Report what was created:
   ```
   Created directory structure in [write-target]:
   - source-maps/    (anchor sources with rationale)
   - gap-registers/  (knowledge gap tracking)
   - session-state/  (session checkpoint data)
   ```

5. **Write configuration** -- Persist the write-target designation to `tracking/write-target.md`.

   ```markdown
   # Write Target

   **Designated domain:** [directory path]
   **Configured:** YYYY-MM-DD

   ## Subdirectories

   - source-maps/ -- anchor source artifacts
   - gap-registers/ -- knowledge gap artifacts
   - session-state/ -- session checkpoint data
   ```

   If the practitioner chose read-only mode, write:

   ```markdown
   # Write Target

   **Mode:** read-only
   **Configured:** YYYY-MM-DD

   No write target designated. The Knowledge Explorer operates in read-only mode,
   presenting findings conversationally without persisting artifacts.
   ```

6. **Confirm and orient** -- Summarize the configuration:

   ```
   Configuration complete.

   Domains: [N registered | auto-discovery only]
   Write target: [path | read-only mode]
   Subdirectories: [created | already existed | N/A]

   Run /brief to see the full knowledge landscape, or /explore to start pathfinding.
   ```

---

## Input Files

- `.knowledge/config.json` (Project Creator root, may not exist)
- `tracking/write-target.md` (may not exist yet)

## Output Files

- `tracking/write-target.md` (created or updated)
- `[designated-domain]/source-maps/` (created if needed)
- `[designated-domain]/gap-registers/` (created if needed)
- `[designated-domain]/session-state/` (created if needed)
