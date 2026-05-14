# Atomic Design Heuristics

Classification rules used in Phase 3 to assign each React component to an atomic tier.

Reference: Brad Frost's Atomic Design — https://atomicdesign.bradfrost.com

---

## Decision Tree

Apply in order. First matching rule wins.

```
1. Is it animation/motion-only with no visual structure? → SKIP (document only)
2. Is it a SEO/Head component? → SKIP
3. Is it a CMS content passthrough? → SKIP
4. Does it import 0 internal React components AND < 100 lines? → ATOM
5. Does it import 1-3 internal components OR 80-250 lines? → MOLECULE
6. Does it import 3+ internal components OR > 200 lines OR live in /sections/? → ORGANISM
7. Default: MOLECULE
```

---

## Atoms

> Indivisible UI primitives. Cannot be broken down further without losing meaning.

**Characteristics:**
- Zero imports of other internal components
- Under 100 lines (excluding comments/types)
- Self-contained — no layout ownership
- May have animation (GSAP etc.) — represent hover state as static variant in Figma
- Examples: Button, Logo, NavLink, Badge, Icon, Input, Checkbox, Radio, Tooltip, Avatar

**Figma representation:** ComponentSet with all variant × size × state combinations.

**Note on animation-only atoms:** If a component is *purely* an animation wrapper (e.g. only wraps children with motion props), classify as SKIP. If it has its own visual structure AND animation, classify as ATOM and represent the animated state as a static Figma variant.

---

## Molecules

> Small groups of atoms forming a functional UI unit. Do one thing well.

**Characteristics:**
- Imports 1-3 internal components
- 80-250 lines
- Composes atoms into a focused UI pattern
- Examples: SearchBar (Input + Icon), FormField (Label + Input + Error), NavItem (Icon + Text + Badge), NotificationBanner (Text + Button), Card (Image + Heading + Body + Button)

**Figma representation:** ComponentSet. Use `createInstance()` of atom components — never recreate atom structure inside a molecule.

---

## Organisms

> Large, complex UI sections that own a layout zone on the page.

**Characteristics:**
- Imports 3+ internal components
- Over 200 lines
- Contains significant layout logic (sections, columns, grids)
- Lives in `/sections/` subdirectory
- Often has its own page-level padding/margin decisions

**Figma representation:** Regular Figma frames (not ComponentSets) at 1440px (desktop) and 375px (mobile) widths. These can be promoted to components by the design team.

---

## Skip (Document Only)

Components that have no meaningful Figma representation:

| Type | Examples | Reason |
|---|---|---|
| WebGL / Canvas | `WebGLImageHover` | Runtime-only, no static visual |
| Pure motion wrapper | `ParallaxEffects`, `LegalParallaxBackground` | No visual without scroll |
| SEO/Head | `SeoHead` | No visual at all |
| CMS passthrough | `WPPageContent`, `DynamicPageContent` | Content is dynamic, no design tokens |
| Behaviour-only | `ScrollToPlugin` integration | No visual representation |

These are documented in the canvas annotation (Phase 11) with an explanation of what the design team should do instead.

---

## Ambiguous Cases

### Section + Content pairs

Many codebases split sections into a wrapper (`HeroSection.tsx`) and content (`HeroContentSection.tsx`). Treat the pair as a single **Organism** — build the wrapper as the Figma frame and inline the content structure.

### HOC / Provider components

Components that wrap children with context (ThemeProvider, AnimationProvider, etc.) → SKIP. Not visually representable.

### Layout components

Generic layout primitives (`PageLayout`, `Grid`, `Section`) → MOLECULE if they have visual tokens (background, padding, border), SKIP if purely structural.

---

## Figma Naming Convention

| Tier | Figma prefix | Example |
|---|---|---|
| Atom | (none) | `Button`, `Logo`, `NavLink` |
| Molecule | (none) | `NotificationBanner`, `NavPill` |
| Organism | (none) | `Header`, `HeroSection` |
| Section label on canvas | `[Atoms]`, `[Molecules]`, `[Organisms]` | Canvas dividers only |

Do NOT add `Atom/`, `Molecule/` prefixes to Figma component names — the canvas section placement provides that context.
