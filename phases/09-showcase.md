# Phase 9 — Showcase Page

**Input:** All component sets from Phases 5-7
**Output:** Populated `🧱 Showcase` page
**MCP Tools:** `mcp_figma_use_figma`, `mcp_figma_get_screenshot`

---

## Page Structure

The Showcase page renders every component with all its variants, in context, on the dark background that reflects the actual product.

```
🧱 Showcase
  ├── [Header] Atoms
  ├── Button (all variants × sizes)
  ├── Logo (all variants)
  ├── NavLink (all states)
  ├── Badge (all colours)
  ├── IconButton (all icons)
  ├── [Header] Molecules
  ├── NotificationBanner
  ├── NavPill
  ├── CookieBanner
  ├── SponsorLogoCard (all tiers)
  ├── AgendaCard
  ├── [Header] Organisms
  ├── Header (desktop + mobile)
  └── Footer (desktop)
```

---

## Showcase Frame Setup

Create one master frame: `Showcase / All Components`
- Width: 1440px, height: hug
- Fill: `Color/Semantic/background/page` → `#191824`
- Padding: 96px
- Layout: vertical, gap: 120px

---

## Section Headers

Each section (Atoms, Molecules, Organisms) gets a header row:
```
Frame (horizontal, align centre, gap=16px)
  Rectangle (2px height, fill width, fill=Color/Primitive/brand/pink)
  Text (section name) → h3, uppercase, Color/Semantic/text/secondary
  Rectangle (same)
```

---

## Component Showcase Blocks

For each component:

```
Frame (vertical, gap=32px)
  Text (component name) → h3, Color/Semantic/text/primary
  Text (source file) → caption, Color/Semantic/text/secondary → "JumbleButton.tsx"
  Frame (horizontal, wrap, gap=16px)
    [Instance of each variant combination]
```

### Example — Button block:

```
Text: "Button"
Text: "JumbleButton.tsx"
Frame (variant grid):
  Button instance (Primary, sm)
  Button instance (Primary, md)
  Button instance (Primary, lg)
  Button instance (Ghost, md)
  Button instance (Danger, md)
  Button instance (Primary, md, Hover)
```

---

## Organism Showcase

For organisms, use a full-width 1440px sub-frame to render them at actual scale:

```
Frame: Organism / Header
  Width: 1440px
  Header/Desktop instance
  Header/Mobile instance (375px, shown below)
```

---

## Light + Dark Comparison (if dark mode enabled)

For atoms and molecules, show side-by-side:
```
Frame (horizontal, gap=64px)
  Frame "Dark" (background/page)
    [component instances on dark bg]
  Frame "Light" (background surface — use mono/50 for light)
    [same component instances, Semantic vars auto-switch]
```

---

## Verify

Screenshot after each component block. Confirm instances render correctly and tokens resolve visually.

---

## After Showcase Page

```
Phase 9 complete — Showcase Page

✅ N atoms showcased
✅ N molecules showcased
✅ N organisms showcased
✅ Light + Dark comparison: [yes/no]
```
