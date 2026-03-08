# Knowledge Explorer

A Claude Code companion that serves as a source strategist and research coordinator. The Knowledge Explorer (KE) finds paths to knowledge, identifies authoritative anchor sources, and coordinates the research pipeline across your companion ecosystem.

## Setup

### Prerequisites

- Claude Code installed and configured
- A companion ecosystem with at least one domain companion

### Installation

1. Clone or copy this repository into your companions directory:
   ```
   companions/common/knowledge-explorer/
   ```

2. Configure your knowledge domains (choose one):

   **Option A — Config file (recommended):**
   Create `.knowledge/config.json` at your Project Creator root:
   ```json
   {
     "domains": [
       {
         "path": "/absolute/path/to/domain",
         "name": "domain-name",
         "type": "companion"
       }
     ]
   }
   ```

   **Option B — Auto-discovery:**
   If no config file exists, the KE falls back to scanning `companions/` and `companion-kits/` directories from the Project Creator root.

3. Run `/configure` on first use to designate a write-target domain for research artifacts.

## Usage

The Knowledge Explorer operates in two modes:

### Mode 1 — Knowledge Consultant

Ask the KE directly about any topic. It searches your registered domains, companion ecosystem, and the internet to find authoritative sources.

```
/explore
```

The KE reverse-prompts you to collaboratively evaluate source authoritativeness, then you route findings to the appropriate domain companion for contextualization.

### Mode 2 — Research Planner

Other companions send research questions via `/ask`. The KE returns structured research work plans with anchor sources, adjacent thread suggestions, and decision gates.

### All Skills

| Skill | Purpose |
|-------|---------|
| `/explore` | Main pathfinding interaction — source discovery and gap identification |
| `/configure` | First-run setup — designate write-target domain, verify config |
| `/brief` | Session orientation — load domain config, review prior research state |
| `/checkpoint` | Session capture — persist source maps, gap registers, session state |
| `/ask` | Cross-companion communication — structured handoff documents |
| `/capture-capability` | Capture a reusable pattern as a capability kit |
| `/apply-capability` | Apply capability standards to a target artifact |

## Configuration

### `.knowledge/config.json`

Located at the Project Creator root (gitignored). Defines the domains the KE can search.

```json
{
  "domains": [
    {
      "path": "/absolute/path/to/companion-or-kit",
      "name": "human-readable-name",
      "type": "companion | kit | library"
    }
  ]
}
```

### Designated Domain Directory

The KE writes research artifacts to one user-designated domain directory. This is configured via `/configure` and stored in `tracking/`. The designated domain directory receives:

- `source-maps/` — anchor sources with rationale
- `gap-registers/` — identified knowledge gaps
- `session-state/` — session continuity data

If no write target is designated, the KE operates in read-only mode.

## Knowledge Architecture

Research artifacts follow this structure within the designated domain directory:

```
[designated-domain-directory]/
├── source-maps/
│   └── YYYY-MM-DD-topic-slug.md       # Authoritative anchors with rationale
├── gap-registers/
│   └── YYYY-MM-DD-topic-slug.md       # What's missing, where to look
└── session-state/
    └── last-session.md                 # Session continuity (/checkpoint writes, /brief reads)
```

### Source Maps

Track authoritative anchor sources with rationale for why each is authoritative. Accumulate over time to prevent redundant scouting in future sessions.

### Gap Registers

Track what the ecosystem does not know. Patterns across sessions become maturation signals for the ecosystem.

### Session State

Maintained by `/checkpoint` and read by `/brief` to provide session continuity.

## How It Fits

The Knowledge Explorer is part of a sequential lifecycle:

1. **KE** finds sources and structures searches
2. **Domain companions** contextualize findings using the three-layer filter
3. **Knowledge Architect** encodes contextualized knowledge

The KE is upstream of contextualization. It hands off raw source material — domain companions decide what matters and how to apply it.

## License

Open source. All git-tracked files are generic and work for any user with any domain configuration.
