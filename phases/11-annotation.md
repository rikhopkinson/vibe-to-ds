# Phase 11 — Canvas Annotation

**Input:** All phase outputs, `rawTokens._gaps`, `componentManifest.skipped`
**Output:** Populated `📋 Inventory` page in Figma
**MCP Tools:** `mcp_figma_use_figma`, `mcp_figma_get_screenshot`

---

## Page Structure

The Inventory page is a living document left on the Figma canvas documenting the extraction process, confidence levels, gaps, and next steps for the design team.

```
📋 Inventory
  ├── [Header] vibe-to-ds — [Project Name]
  ├── [Section] Extraction Summary
  ├── [Section] Component Manifest
  ├── [Section] Gaps & Inferred Values
  └── [Section] Next Steps
```

---

## Header Frame

```
Frame (horizontal, fill width, pill, gradient fill: gradient-pink-purple)
  Text: "vibe-to-ds" → h2, white, bold
  Text: "[DS Name]" → h2, white
  Text: "Generated [date]" → caption, rgba(255,255,255,0.7)
```

---

## Extraction Summary Frame

```
Frame (2-column grid)
  Stat card (fill: surface/light, radius: card):
    Label: "Colour Tokens"
    Number: N
  Stat card:
    Label: "Type Steps"
    Number: N
  Stat card:
    Label: "Spacing Values"
    Number: N
  Stat card:
    Label: "Source"
    Number: "tailwind.config.ts"
```

---

## Component Manifest Frame

Three-column table: `Component | Tier | Variants`

For each built component:
```
Row:
  Checkmark icon (green/mint)
  Component name → body-sm
  Atom / Molecule / Organism → badge
  Variant count → caption
```

For each skipped component:
```
Row:
  Warning icon (amber)
  Component name → body-sm, Color/Semantic/text/secondary
  Reason → caption, italic
```

---

## Gaps & Inferred Values Frame

Sub-section: **Hardcoded Values** (not mapped to a token)
```
For each gap in rawTokens._gaps.hardcoded:
  Row:
    Component name, property name, raw value, recommended token name
```

Sub-section: **Inferred Values** (not in config, derived from usage)
```
"Spacing scale was inferred from Tailwind class frequency — review against design intention"
"Clamp() values resolved to max — mobile sizes not represented in tokens"
```

Sub-section: **Non-Representable Components**
```
For each skipped component:
  Component name: [reason]
  Note: [what the design team should do manually]
```

---

## Next Steps Frame

```
Sticky note (yellow fill):

## Next Steps for the Design Team

1. Review semantic colour bindings — especially border/default opacity values
2. Run ds-compliance-audit skill to verify all component token bindings
3. Add mobile breakpoint variants to organisms (currently desktop-only)
4. Replace image placeholder rectangles with actual asset fills
5. Connect Figma file to Token Studio for bi-directional token sync:
   → tokens.json is at: {config.projectRoot}/tokens.json
6. Review inferred spacing scale vs design intention
7. Consider promoting organism frames to ComponentSets for reuse
```

---

## Verify

```
get_screenshot of the full Inventory page
Confirm: all sections visible, no text clipping, annotation complete
```

---

## Phase 11 Complete

```
Phase 11 complete — Canvas Annotation

✅ Extraction summary documented
✅ Component manifest rendered
✅ N gaps documented
✅ N inferred values flagged
✅ Next steps listed

vibe-to-ds run complete. See SKILL.md for the end-of-run summary template.
```
