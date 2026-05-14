---
name: vibe-to-ds
description: "Reverse-engineers a React codebase into an atomic design system in Figma. USE WHEN: you have a vibe-coded or hand-built React site and want to extract its design tokens and component structure into a Figma design system — complete with variables, atomic component sets, foundations page, showcase, and a W3C DTCG tokens.json export back to the repo. Supports Tailwind CSS (v1), CSS custom properties, and CSS Modules. Does NOT require an existing Figma DS or tokens file."
argument-hint: "Path to React project root + Figma file link (e.g. '/projects/my-app figma.com/design/abc123/...'). Omit Figma link to create a new file."
---

## Goal

Read a React codebase, extract every design decision encoded in it (tokens, component variants, layout patterns), and materialise a fully token-bound atomic design system directly onto the Figma canvas.

**This skill produces:**
1. Figma variable collections bound to extracted tokens
2. Atom / Molecule / Organism component sets
3. Foundations documentation page
4. Showcase page (all variants, light + dark)
5. `tokens.json` (W3C DTCG format) written back to the repo
6. Canvas annotation summarising extraction, confidence, and gaps

**This skill does NOT:**
- Build full page layouts or mockups
- Implement Code Connect
- Overwrite existing Figma variables (it checks first)
- Support Vue, Svelte, or non-React codebases (v1)

---

## MCP Tools

- `mcp_figma_use_figma` — All canvas writes (variables, components, pages)
- `mcp_figma_create_new_file` — Bootstrap a fresh Figma file (if requested)
- `mcp_figma_get_screenshot` — Visual verification after every build step
- `mcp_figma_get_variable_defs` — Read existing variables before writing (idempotency)
- `mcp_figma_get_design_context` — Read existing pages before appending

> ⚠️ `mcp_figma_use_figma` runs Figma Plugin API code. Read [references/rules.md](./references/rules.md) **before the first MCP call**.
> ⚠️ NEVER chain 3+ `use_figma` calls without an intermediate `get_screenshot`.
> ⚠️ NEVER hardcode hex values in component fills/strokes. Bind to variables from Phase 2.

---

## Execution Modes

Detect user intent and select the appropriate mode:

### Mode 1: `full` — Full extraction from scratch
**Trigger:** Path to project + Figma link (or "create new")
**Flow:** Phase 0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11

### Mode 2: `tokens-only` — Extract tokens and create Figma variables only
**Trigger:** "Just extract tokens", "update my variables", "sync tokens"
**Flow:** Phase 0 → 1 → 2 → 10 (skip component build)

### Mode 3: `components-only` — Build components on an existing token base
**Trigger:** "Build components", Figma link to a file that already has variables
**Flow:** Phase 0 → 3 (inventory) → 5 → 6 → 7 → 9

### Mode 4: `update` — Re-run on changed codebase
**Trigger:** "Update the DS", "re-sync"
**Flow:** Discovery step → run only phases where changes detected

**Discovery step (Modes 3, 4):**
```
1. get_variable_defs to list existing collections
2. get_screenshot of all DS pages
3. Identify what already exists vs what needs building/updating
4. NEVER recreate variables or components that already exist
```

---

## Golden Rule: Verify After Every Call

```
AFTER every mcp_figma_use_figma call:
  1. get_screenshot of the modified page
  2. Check: elements visible? overlaps? collapsed heights? correct colours?
  3. If problem → fix BEFORE moving to the next step
```

Read [references/rules.md](./references/rules.md) before the first MCP call.
Use patterns from [references/plugin-api-patterns.md](./references/plugin-api-patterns.md).
Use atomic classification from [references/atomic-heuristics.md](./references/atomic-heuristics.md).
Use token extraction from [references/tailwind-extractor.md](./references/tailwind-extractor.md).

---

## Phase Overview

| Phase | File | Output |
|---|---|---|
| 0. Gather | [phases/00-gather.md](./phases/00-gather.md) | Confirmed config object |
| 1. Scan | [phases/01-scan.md](./phases/01-scan.md) | Raw token manifest |
| 2. Variables | [phases/02-variables.md](./phases/02-variables.md) | Figma variable collections |
| 3. Inventory | [phases/03-inventory.md](./phases/03-inventory.md) | Component manifest (user-confirmed) |
| 4. Bootstrap | [phases/04-bootstrap.md](./phases/04-bootstrap.md) | Figma pages created |
| 5. Atoms | [phases/05-atoms.md](./phases/05-atoms.md) | Atom component sets |
| 6. Molecules | [phases/06-molecules.md](./phases/06-molecules.md) | Molecule component sets |
| 7. Organisms | [phases/07-organisms.md](./phases/07-organisms.md) | Organism component sets |
| 8. Foundations | [phases/08-foundations.md](./phases/08-foundations.md) | Foundations page |
| 9. Showcase | [phases/09-showcase.md](./phases/09-showcase.md) | Showcase page |
| 10. Export | [phases/10-token-export.md](./phases/10-token-export.md) | tokens.json in repo root |
| 11. Annotation | [phases/11-annotation.md](./phases/11-annotation.md) | Canvas gap report |

### Dependency Order

```
Phase 0 (Gather)
  └─→ Phase 1 (Scan)
        └─→ Phase 2 (Variables) ─────────────────────────────┐
              └─→ Phase 3 (Inventory)                          │
                    └─→ Phase 4 (Bootstrap)                    │
                          ├─→ Phase 5 (Atoms) ←────────────── ┤
                          │     └─→ Phase 6 (Molecules) ←──── ┤
                          │           └─→ Phase 7 (Organisms)← ┤
                          ├─→ Phase 8 (Foundations) ←──────── ┘
                          └─→ Phase 9 (Showcase) ←── Phase 5+6+7
                    └─→ Phase 10 (Token Export) ← Phase 1
              └─→ Phase 11 (Annotation) ← all phases
```

**Parallelisable after Phase 2:** Phases 8 and 10 can run independently of 5-7.

---

## Execution Workflow

```
For each phase:
  1. Read the phase file
  2. Execute described steps
  3. Screenshot + visual verification
  4. If OK → next phase
  5. If problem → fix within this phase BEFORE continuing
```

One MCP call = one verifiable unit of work.

---

## Page Architecture

| Figma Page | Content |
|---|---|
| `🔒 _DS Components` | ALL component sets live here. Never present in showcase — instances only |
| `🎨 Foundations` | Token visualisation: swatches, type scale, spacing ruler, radius, gradients |
| `🧱 Showcase` | Every component rendered with all variants in light + dark |
| `📋 Inventory` | Canvas annotation: extraction report, gaps, inferred values, next steps |

---

## End-of-Run Summary

Produce this summary when all phases complete:

```markdown
## vibe-to-ds complete: [Project Name]

### Extraction
- Tokens: [N] colours · [N] type steps · [N] spacing values · [N] radii
- Source: [tailwind.config.ts / CSS vars / etc.]

### Components Built
- Atoms: [N] · Molecules: [N] · Organisms: [N]

### Token Export
- tokens.json written to [path]

### Gaps (see 📋 Inventory page)
- [N] components not representable in Figma (motion/canvas/WebGL)
- [N] inferred values (not in config)

### Next Steps
1. Review token bindings (run ds-compliance-audit skill)
2. Add mobile breakpoint variants to organisms
3. Sync tokens.json → code via Token Studio
4. Submit design system to design team for review
```
