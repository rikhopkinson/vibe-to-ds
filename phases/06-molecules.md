# Phase 6 — Molecule Build

**Input:** `componentManifest.molecules`, atoms from Phase 5, variables from Phase 2
**Output:** One `ComponentSet` per molecule on `🔒 _DS Components` page
**MCP Tools:** `mcp_figma_use_figma`, `mcp_figma_get_screenshot`

---

## The Molecule Build Loop

For EACH molecule in `componentManifest.molecules`:

```
1. Read source file → understand atom deps + layout
2. Identify which Phase 5 atom components to instance
3. Build molecule using figma.createComponent() with instances of atoms
4. Bind any NEW fills/spacing to variables (never add raw values)
5. Screenshot → verify → fix → next molecule
```

> ⚠️ Molecules MUST instance atom components — not recreate them. Use `figma.createInstance()` on the atom component nodes.

---

## Molecule Build Instructions

### NotificationBanner

Source: `NotificationBanner.tsx`

Structure:
```
ComponentSet: NotificationBanner
  Component: State=Default
    Frame, horizontal auto layout, fill width
    Fill: Color/Primitive/brand/purple at 20% opacity
    Padding H: Spacing/6 (24px), Padding V: Spacing/2 (8px)
    Children:
      Text (announcement text) → body-sm, Color/Semantic/text/primary
      Button instance (Variant=Ghost, Size=sm) → "Dismiss"
  Component: State=Dismissed
    Height=0, hidden (opacity=0)
```

---

### NavPill

Derived from the glassmorphic nav container in `Header.tsx`:
```jsx
<div className="...rounded-full border border-white/20 bg-[#1A1528]/40 backdrop-blur-md">
```

Structure:
```
ComponentSet: NavPill
  Component: State=Default
    Frame, horizontal auto layout, rounded-full (Radius/button)
    Fill: #1A1528 at 40% opacity (note: not a named token — flag in annotation)
    Stroke: Color/Semantic/border/default
    Padding L: Spacing/8 (32px), Padding R: Spacing/6 (24px), Padding V: Spacing/1.5 (6px)
    Children:
      NavLink instances × 5 (spaced by Spacing/8 = 32px)
      Button instance (Variant=Primary, Size=md) → "BOOK TICKETS"
```

> Flag `#1A1528` as a hardcoded value gap — recommend adding `surface/nav` to Color/Semantic.

---

### CookieBanner

Source: `CookieBanner.tsx`

Structure:
```
ComponentSet: CookieBanner
  Component: State=Default
    Frame, vertical auto layout
    Fill: Color/Semantic/background/surface
    Stroke: Color/Semantic/border/default
    Corner radius: Radius/card
    Padding: Spacing/6 (24px)
    Children:
      Text "Cookie Policy" → h3, bold, Color/Semantic/text/primary
      Text (description) → body-sm, Color/Semantic/text/secondary
      Frame (button row, horizontal)
        Button instance (Primary, sm) → "Accept"
        Button instance (Ghost, sm) → "Decline"
```

---

### SponsorLogo Card

Derived from usage in `SponsorsSection.tsx` and `*SponsorSpotlight.tsx` files.

Structure:
```
ComponentSet: SponsorLogoCard
  Component: Tier=Headline, State=Default
    Frame, centred
    Fill: Color/Semantic/background/card → rgba(255,255,255,0.02)
    Stroke: Color/Semantic/border/subtle
    Corner radius: Radius/card
    Children:
      Rectangle (image placeholder, 200×80px, fills parent)
      Text (sponsor name) → caption, Color/Semantic/text/secondary
  Component: Tier=Support, State=Default
    Same, smaller (120×48px image placeholder)
```

---

### AgendaCard

Derived from `AgendaGrid.tsx`.

Structure:
```
ComponentSet: AgendaCard
  Component: State=Default
    Frame, vertical auto layout
    Fill: Color/Semantic/background/card
    Stroke: Color/Semantic/border/subtle
    Corner radius: Radius/card
    Padding: Spacing/6 (24px), Gap: Spacing/4 (16px)
    Children:
      Frame (header row)
        Badge instance (Color=Brand)
        Text (time) → caption, Color/Semantic/text/secondary
      Text (session title) → h3, Color/Semantic/text/primary
      Text (speaker) → body-sm, Color/Semantic/text/secondary
```

---

## General Molecule Rules

1. Always use atom instances — never recreate atoms inside a molecule
2. All new fills/spacing/radius reference Phase 2 variables
3. Flag any fills that don't map to a named variable in `_gaps`
4. Place each ComponentSet in the "Molecules" section of `🔒 _DS Components` (x=2000..5000)
5. Screenshot after EVERY molecule

---

## After All Molecules

```
Phase 6 complete — Molecules

✅ NotificationBanner — N variants
✅ NavPill — N variants
✅ CookieBanner — N variants
✅ SponsorLogoCard — N variants
✅ AgendaCard — N variants

Gaps flagged: N hardcoded values (see 📋 Inventory)
Proceeding to Phase 7 — Organisms.
```
