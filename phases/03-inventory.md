# Phase 3 — Atomic Inventory

**Input:** `config.projectRoot`, `config.componentScope`
**Output:** `componentManifest` — user-confirmed list of atoms/molecules/organisms to build

See [references/atomic-heuristics.md](../references/atomic-heuristics.md) for classification rules.

---

## Step 3.1 — Walk Component Files

Scan all files in `{projectRoot}/src/components/**/*.{tsx,jsx}`.

For each file, collect:
- File path
- Line count
- List of React component imports (`import { X } from '@/components/...'`)
- Prop interface (if TypeScript: extract from `interface Props` or `type Props`)
- Whether it contains: fetch calls, state, layout ownership, animation-only logic

---

## Step 3.2 — Classify Each Component

Apply heuristics in order:

**Atom** — ALL of the following are true:
- Imports 0 internal React components
- Under 100 lines
- No layout frame ownership (not a section/page container)
- Not animation-only (if animation-only → mark as `skip-figma`)

**Molecule** — ANY of the following:
- Imports 1-2 internal components
- 80-250 lines
- Composes atoms into a small, self-contained UI unit

**Organism** — ANY of the following:
- Imports 3+ internal components
- Over 200 lines
- Owns a full page layout zone (section-level)
- Lives in `/sections/` subdirectory

**Skip (document only)** — component falls into one of these categories:
- WebGL / Canvas animation (`WebGLImageHover`, `ParallaxEffects`)
- Pure motion wrapper with no visual structure
- SEO/Head metadata component (`SeoHead`)
- CMS content wrapper with no design tokens (`WPPageContent`, `DynamicPageContent`)

---

## Step 3.3 — Extract Variant Signals

For each atom and molecule, extract variant information:

1. **From prop interface:**
   - `variant?: 'primary' | 'secondary' | 'ghost'` → creates variant property
   - `size?: 'sm' | 'md' | 'lg'` → creates size property
   - `disabled?: boolean` → creates state

2. **From className patterns:**
   - Conditional class application → implies variants
   - `isActive` boolean → implies active state

3. **From Tailwind arbitrary values:**
   - Unique colours used per-component not in tokens → flag as gap

---

## Step 3.4 — Present Component Manifest

Present to user **before any Figma writes**:

```
## Component Manifest — Confirmation Required

### Atoms (will build as Figma component sets)
- Logo [variants: Default, Compact]
- Button/JumbleButton [variants: Primary(mint), Ghost, Danger; sizes: sm, md, lg; states: Default, Hover]
- NavLink [variants: Default, Active]
- ...

### Molecules (will build as Figma component sets)
- NotificationBanner [states: Default, Dismissed]
- CookieBanner [states: Default]
- NavPill (Header nav pill) [state: Default]
- ...

### Organisms (will build as Figma frames — not component sets)
- Header [responsive: desktop, mobile]
- Footer [responsive: desktop, mobile]
- HeroSection
- ...

### Skipped (documented in canvas annotation)
- WebGLImageHover — canvas animation, no Figma representation
- ParallaxEffects — motion wrapper only
- SeoHead — head metadata, no visual
- WPPageContent — CMS content wrapper

Proceed? [Yes / Adjust list]
```

> ⛔ Do NOT proceed to Phase 4 until user confirms the manifest.

---

## Step 3.5 — Build Final Manifest Object

```json
{
  "atoms": [
    { "name": "Button", "sourceFile": "JumbleButton.tsx", "variants": ["Primary", "Ghost", "Danger"], "sizes": ["sm", "md", "lg"], "states": ["Default", "Hover", "Disabled"] },
    { "name": "Logo", "sourceFile": "Logo.tsx", "variants": ["Default", "Compact"] }
  ],
  "molecules": [
    { "name": "NotificationBanner", "sourceFile": "NotificationBanner.tsx", "states": ["Default"] }
  ],
  "organisms": [
    { "name": "Header", "sourceFile": "Header.tsx", "responsive": ["desktop", "mobile"] },
    { "name": "HeroSection", "sourceFile": "sections/HeroSection.tsx", "responsive": ["desktop"] }
  ],
  "skipped": [
    { "name": "WebGLImageHover", "reason": "canvas animation", "note": "No static Figma representation possible" }
  ]
}
```
