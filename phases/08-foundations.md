# Phase 8 — Foundations Page

**Input:** `rawTokens` from Phase 1, variable collections from Phase 2
**Output:** Populated `🎨 Foundations` page in Figma
**MCP Tools:** `mcp_figma_use_figma`, `mcp_figma_get_screenshot`

---

## Page Layout

The Foundations page has one main frame per token category, laid out vertically with 120px gap.

```
🎨 Foundations
  ├── [Section] Colour Palette
  ├── [Section] Semantic Colours
  ├── [Section] Typography Scale
  ├── [Section] Spacing Scale
  ├── [Section] Border Radius
  └── [Section] Gradients
```

---

## Section 8.1 — Colour Palette

Two sub-rows: "Primitive Colours" and "Semantic Colours".

**Primitive swatch grid:**
- One swatch per `Color/Primitive` variable
- Each swatch: 80×80px rectangle, corner radius from `Radius/md` (8px)
- Fill bound to the variable
- Below: token name (caption, `Color/Semantic/text/secondary`)
- Below: hex value (caption, `Color/Semantic/text/secondary`)
- Group by colour group (brand, surface, mono) with a group label above

**Semantic colour table:**
- Two columns: Light Mode | Dark Mode
- Each row: role name, swatch, value reference
- Show how primitives map to semantic roles

---

## Section 8.2 — Typography Scale

For each scale step (`display`, `h1`, `h2`, `h3`, `body-lg`, `body`, `body-sm`, `caption`):

```
Row (horizontal, align baseline):
  Label (scale name) → caption, 120px wide, Color/Semantic/text/secondary
  Specimen text "The quick brown fox" at actual scale size
  Metadata: [size] / [weight] / [line-height]
```

Background: `Color/Semantic/background/page` (dark surface).
Font family: SF Pro Display / Inter Tight (as specified in `Typography/family/sans`).

---

## Section 8.3 — Spacing Scale

A horizontal ruler visualisation:

```
For each spacing value (4, 8, 16, 20, 24, 32, 48, 64, 80, 96, 100, 120):
  Rectangle: height=40px, width=[spacing value]px
  Fill: Color/Primitive/brand/mint at 30% opacity
  Label below: "[N]px / Spacing/[key]"
```

Arranged left-to-right in ascending order.

---

## Section 8.4 — Border Radius

Five pill/rectangle examples showing each radius value:

```
For each radius (none, sm, md, card, button):
  Rectangle: 120×60px
  Fill: Color/Semantic/background/surface
  Stroke: Color/Semantic/border/default
  Corner radius: bound to Radius/[name] variable
  Label below: "[name] — [value]px"
```

---

## Section 8.5 — Gradients

One swatch per gradient:

```
For each gradient:
  Rectangle: 320×120px, corner radius: Radius/card
  Fill: the gradient (applied as gradient fill, not variable — note this in annotation)
  Label below: gradient name + CSS value (caption size)
```

---

## Verify

After building each section: `get_screenshot`, confirm visual correctness, fix before moving to next section.

---

## After Foundations Page

```
Phase 8 complete — Foundations Page

✅ Colour Palette (N primitive swatches, N semantic rows)
✅ Typography Scale (N specimens)
✅ Spacing Scale (N values visualised)
✅ Border Radius (N samples)
✅ Gradients (N swatches)
```
