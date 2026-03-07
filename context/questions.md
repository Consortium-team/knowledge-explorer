# Questions

Open questions from intake. Resolved questions stay for audit trail.

## Open

| # | Question | Source | Blocks |
|---|----------|--------|--------|
| Q1 | How proactive should gap identification be? Only during active exploration, or opportunistic scanning? | DZR handoff Q4 | Calibrate through usage |
| Q2 | Does the KE need share-mode awareness at ground floor, or defer until KW integration? | PM spec assumption #2 | KW integration |
| Q3 | Does the KE need active document awareness at ground floor, or defer until KW integration? | PM spec assumption #2 | KW integration |
| Q4 | What's the right threshold for "this gap is worth mentioning" vs. noise? | DZR handoff Q4 | Calibrate through usage |

## Resolved

| # | Question | Resolution | Date |
|---|----------|------------|------|
| Q5 | Does the KE apply the three-layer filter? | No — KE is upstream of contextualization. Domain companions apply the filter. | 2026-03-07 |
| Q6 | Does the KE accumulate persistent knowledge? | No in repo; yes in designated domain directory (source maps, gap registers). Stateless code, stateful through domain writes. | 2026-03-07 |
| Q7 | Persona: "The Knowledge Strategist" or something else? | "The Pathfinder" — EA recommendation, founder confirmed | 2026-03-07 |
| Q8 | How does D49 (read-only) work with reverse prompting methodology? | KE writes to gitignored locations only: tracking/ + designated domain. Open-source repo stays clean. | 2026-03-07 |
| Q9 | Does the KE need specialized agents? | Not for ground floor. Generic Agent tool dispatch; extract patterns from usage (D51). | 2026-03-07 |
| Q10 | Does Mode 2 need dedicated handling? | No — incoming /ask handoff documents are ephemeral skills. KE reads and responds naturally. | 2026-03-07 |
