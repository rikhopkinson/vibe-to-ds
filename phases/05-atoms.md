# Phase 5 — Atom Build

**Input:** `componentManifest.atoms`, variable collections from Phase 2
**Output:** One `ComponentSet` per atom on `🔒 _DS Components` page
**MCP Tools:** `mcp_figma_use_figma`, `mcp_figma_get_screenshot`

See [references/plugin-api-patterns.md](../references/plugin-api-patterns.md) for `createComponent`, `createComponentSet`, variable binding.
See [references/rules.md](../references/rules.md) for constraints.

---

## The Atom Build Loop

For EACH atom in `componentManifest.atoms`:

```
1. Read source file → understand props, variants, layout
2. Plan component set matrix (variant × size × state)
3. Build via figma.createComponent() (Plugin API)
4. Bind all fills/strokes/spacing to Phase 2 variables
5. mcp_figma_get_screenshot — verify
6. Fix any issues BEFORE moving to the next atom
```

> ⚠️ ZERO hardcoded hex values in any atom. Every fill, stroke, corner radius, padding must reference a Figma variable.

---

## Atom Build Instructions

### Button (from `JumbleButton.tsx`)

**Variants:** `Variant=Primary, Ghost, Danger`
**Sizes:** `Size=sm, md, lg`
**States:** `State=Default, Hover`

Structure:
```
ComponentSet: Button
  Component: Variant=Primary, Size=md, State=Default
    Frame (auto layout, horizontal, pill shape)
      Text: "Label" → font from Typography/scale/body, color from Color/Semantic/text/inverse
    Fill: Color/Semantic/interactive/primary → brand/mint
    Corner radius: Radius/button → 9999
    Padding H: Spacing/8 → 32px, Padding V: Spacing/3 → 12px
  Component: Variant=Primary, Size=md, State=Hover
    (same, fill slightly lighter — use 80% opacity of primary)
  Component: Variant=Ghost, Size=md, State=Default
    Fill: transparent
    Stroke: Color/Semantic/border/default
    Text: Color/Semantic/text/primary
  Component: Variant=Danger, Size=md, State=Default
    Fill: Color/Semantic/interactive/danger
    Text: white
```

**Note on JumbleButton GSAP glow:** The `Hover` state uses `box-shadow: 0 0 11px 2px rgba(0,244,224,0.22)`. Represent as a mint drop shadow in Figma. Document in annotation as "animation-only in production — Figma shows static representation."

---

### Logo (from `Logo.tsx`)

**Variants:** `Variant=Default, Compact`

Structure:
```
ComponentSet: Logo
  Component: Variant=Default
    SVG frame, width=87px
  Component: Variant=Compact
    SVG frame, width=56px
```

> Read `Logo.tsx` to get the SVG path data. If SVG is too complex, create a placeholder rectangle with the correct dimensions and a note "Import SVG from Logo.tsx manually."

---

### NavLink

Derived from the `<a>` elements inside `Header.tsx` nav mapping.

**Variants:** `State=Default, Active, Hover`

Structure:
```
ComponentSet: NavLink
  Component: State=Default
    Text: "Label" → body font, uppercase, bold, Color/Semantic/text/primary
  Component: State=Active
    Text: Color/Semantic/interactive/primary → brand/mint
  Component: State=Hover
    Text: Color/Semantic/interactive/primary → brand/mint
```

---

### Badge / Tag

Derived from usage in `CommunitySponsorSpotlight.tsx`, `AgendaGrid.tsx`.

**Variants:** `Color=Brand, Mint, Pink, Purple`

Structure:
```
ComponentSet: Badge
  Component: Color=Mint
    Pill frame, Color/Primitive/brand/mint fill at 15% opacity
    Text: Color/Primitive/brand/mint, caption size
    Corner radius: Radius/button
    Padding H: Spacing/4, Padding V: Spacing/1
```

---

### IconButton (Hamburger / Close)

Derived from mobile menu trigger in `Header.tsx`.

**Variants:** `Icon=Menu, Close`

Structure:
```
ComponentSet: IconButton
  Round frame 48×48px
  Fill: rgba(255,255,255,0.05) → Color/Semantic/border/subtle
  Stroke: Color/Semantic/border/default
  SVG icon centred inside (24×24px placeholder)
```

---

## General Atom Rules

1. All atoms use **Auto Layout** — no absolute positioning within the component
2. All colour fills reference `Color/Semantic` variables (not `Color/Primitive` directly)
3. All corner radii reference `Radius/` variables
4. All padding/gap values reference `Spacing/` variables where possible
5. Text styles bind to `Typography/scale/{name}/size` and `Typography/scale/{name}/weight`
6. Place each `ComponentSet` on `🔒 _DS Components` page, in the "Atoms" section (x=0..2000, y=0..∞)
7. Screenshot after EVERY atom before building the next

---

## After All Atoms

```
Phase 5 complete — Atoms

✅ Button — N variants
✅ Logo — N variants
✅ NavLink — N variants
✅ Badge — N variants
✅ IconButton — N variants

All atoms verified by screenshot. Proceeding to Phase 6 — Molecules.
```
