# vibe-to-ds

> A Figma agent skill that reverse-engineers a React codebase into a fully token-bound atomic design system.

Instead of designing first and coding later, **vibe-to-ds** reads your existing React site, extracts every design decision encoded in it, and builds a complete Figma design system from it — complete with variables, atomic component sets, a foundations page, and a W3C DTCG `tokens.json` exported back to your repo.

Built as a reference implementation against the [Meet Magento UK 2026](https://meetmagentouk.com) website.

---

## What It Does

Given a path to a React + Tailwind project, the skill produces — directly on your Figma canvas:

| Output | Description |
|---|---|
| **Figma Variables** | Colour, typography, spacing, radius — all extracted from `tailwind.config.ts` |
| **Atom ComponentSets** | Button, Logo, NavLink, Badge, Icon — with full variant × state matrices |
| **Molecule ComponentSets** | NotificationBanner, NavPill, Card, etc. — composed from atoms |
| **Organism Frames** | Header, Footer, Hero, all page sections — at 1440px desktop |
| **Foundations Page** | Token visualisation: swatches, type scale, spacing ruler, radius |
| **Showcase Page** | Every component with all variants on the real dark background |
| **`tokens.json`** | W3C DTCG format, written to your repo root, ready for Token Studio |
| **Canvas Annotation** | Extraction report: what was found, inferred, and what gaps exist |

---

## Supported CSS Approaches

| Approach | Status |
|---|---|
| Tailwind CSS | ✅ v1 — primary |
| CSS Custom Properties (`:root {}`) | ✅ v1 |
| CSS Modules | 🔜 v2 |
| Styled Components | 🔜 v2 |
| Vanilla Extract | 🔜 v2 |

---

## Prerequisites

- A React project with Tailwind CSS (or CSS custom properties)
- A Figma account with a personal access token
- An AI agent with MCP support: Claude Code, Claude Desktop, GitHub Copilot, Cursor, Windsurf, etc.
- The [Figma MCP server](https://github.com/figma/mcp-server-guide) connected to your agent

---

## Installation

### Claude Code (terminal)

1. Add the Figma MCP server to `~/.claude.json`:

```json
{
  "mcpServers": {
    "figma": {
      "url": "https://mcp.figma.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_FIGMA_ACCESS_TOKEN"
      }
    }
  }
}
```

2. Clone into your skills directory:

```bash
git clone https://github.com/rikhopkinson/vibe-to-ds.git ~/.claude/skills/vibe-to-ds
```

### Claude Desktop

1. Open config: `~/Library/Application Support/Claude/claude_desktop_config.json`

2. Add the MCP server and clone the repo into your skills path.

### GitHub Copilot (VS Code)

```bash
cd ~/.copilot/skills
git clone https://github.com/rikhopkinson/vibe-to-ds.git
```

---

## How to Trigger

In your AI agent, with your project open:

```
"Extract a design system from /projects/my-app into figma.com/design/abc123"
"Build me a Figma DS from this React codebase"
"vibe-to-ds /projects/my-app"
"Reverse-engineer my React app into Figma"
"Run vibe-to-ds on /Users/me/my-project, create a new Figma file"
```

The skill will ask for any missing information before starting.

---

## Phases

| Phase | What Happens |
|---|---|
| 0. Gather | Collects project path, CSS approach, Figma target |
| 1. Scan | Reads `tailwind.config.ts`, extracts all design tokens |
| 2. Variables | Creates Figma variable collections (color, type, spacing, radius) |
| 3. Inventory | Classifies components as atoms/molecules/organisms, **confirms with you** |
| 4. Bootstrap | Creates DS pages on the target Figma file |
| 5. Atoms | Builds atom ComponentSets with all variants |
| 6. Molecules | Builds molecule ComponentSets using atom instances |
| 7. Organisms | Builds organism frames (sections, header, footer) |
| 8. Foundations | Builds the foundations documentation page |
| 9. Showcase | Renders all components at full scale on a showcase page |
| 10. Export | Writes `tokens.json` (W3C DTCG) to your repo root |
| 11. Annotation | Documents extraction results, gaps, and next steps on canvas |

---

## Repo Structure

```
vibe-to-ds/
├── SKILL.md                         # Agent entry point
├── README.md                        # This file
├── LICENSE                          # MIT
├── phases/
│   ├── 00-gather.md
│   ├── 01-scan.md
│   ├── 02-variables.md
│   ├── 03-inventory.md
│   ├── 04-bootstrap.md
│   ├── 05-atoms.md
│   ├── 06-molecules.md
│   ├── 07-organisms.md
│   ├── 08-foundations.md
│   ├── 09-showcase.md
│   ├── 10-token-export.md
│   └── 11-annotation.md
└── references/
    ├── rules.md                     # Figma Plugin API constraints
    ├── token-schema.md              # W3C DTCG format reference
    ├── atomic-heuristics.md         # Component classification rules
    ├── tailwind-extractor.md        # Tailwind extraction strategy
    └── plugin-api-patterns.md       # Tested Plugin API code snippets
```

---

## MCP Tools Used

- `mcp_figma_use_figma` — All canvas writes
- `mcp_figma_create_new_file` — Create a fresh DS file
- `mcp_figma_get_screenshot` — Visual verification after each step
- `mcp_figma_get_variable_defs` — Idempotency check before writing variables
- `mcp_figma_get_design_context` — Read existing file structure when appending

---

## Contributing

Contributions are welcome! Before opening a PR:

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-improvement`
3. Test your changes end-to-end against a real React project
4. Open a PR with a clear description of what changed and why

**Guidelines:**
- Keep the phase structure intact — each phase is self-contained and verifiable
- Every component built must bind all values to variables (no hardcoded fills)
- New CSS extractor strategies go in `references/` as separate files (e.g. `css-modules-extractor.md`)
- Do not commit personal access tokens, generated `tokens.json`, or local test artifacts

---

## Community Submission

This skill is submitted to the [Figma community resources](https://github.com/figma/community-resources/tree/main/agent_skills) under the **Design Systems** category.

---

## License

[MIT](LICENSE)

---

## Acknowledgements

Built on top of the [Figma MCP Server](https://github.com/figma/mcp-server-guide) by Figma.
Reference implementation developed against the [Meet Magento UK 2026](https://meetmagentouk.com) website.
Inspired by [ds-init-figma](https://github.com/arnaudmorvan/ds-init-figma) and [reconstruct-component-figma](https://github.com/JP4000000/reconstruct-component-figma).
