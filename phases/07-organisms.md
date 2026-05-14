# Phase 7 — Organism Build

**Input:** `componentManifest.organisms`, molecules from Phase 6, atoms from Phase 5
**Output:** Organism frames on `🔒 _DS Components` page
**MCP Tools:** `mcp_figma_use_figma`, `mcp_figma_get_screenshot`

> Organisms are built as regular **Figma frames** (not ComponentSets) because they own full layout zones. They can be promoted to components later by the design team.

---

## The Organism Build Loop

For EACH organism:

```
1. Read source file → understand full layout structure
2. Build a 1440px desktop frame (and 375px mobile if responsive)
3. Instance molecules and atoms from Phases 5-6
4. Add placeholder content for dynamic data (text, images)
5. Bind ALL fills/spacing/radius to Phase 2 variables
6. Screenshot → verify → fix → next organism
```

---

## Priority Order

Build organisms in this order (most foundational first):

1. Header
2. Footer
3. HeroSection
4. SponsorsSection / SponsorSpotlight variants
5. TestimonialsSection
6. WhatToExpectSection
7. SignUpSection
8. Remaining sections (AudienceSection, FaqSection, CalloutSection, etc.)

---

## Organism Build Instructions

### Header

Source: `Header.tsx`. Deps: Logo, NavPill, NotificationBanner molecule, IconButton atom.

Desktop frame (1440×93px):
```
Frame: Header/Desktop
  Fill: transparent (overlaid on hero)
  Children:
    NotificationBanner molecule (full width, top)
    Frame (main row, horizontal, space-between, px=32px, py=20px)
      Frame (left)
        Logo instance (Variant=Default)
        "Presented by" image placeholder (207×45px)
      NavPill molecule instance
```

Mobile frame (375px, hug height):
```
Frame: Header/Mobile
  Frame (main row, horizontal, space-between, px=32px, py=20px)
    Logo instance (Variant=Compact, 56px)
    IconButton instance (Icon=Menu)
```

---

### Footer

Source: `Footer.tsx`, `FooterContent.tsx`. Deps: Logo, SocialLinks.

Desktop frame (1440px):
```
Frame: Footer/Desktop
  Fill: Color/Semantic/background/surface → #211a3b
  Padding: Spacing/30 (120px) horizontal, Spacing/24 (96px) vertical... (read exact from source)
  Children:
    Logo instance (Variant=Default)
    Navigation link columns (text atoms)
    SocialLinks (icon row)
    Legal text → caption, Color/Semantic/text/secondary
    Gradient rule (4px bar at bottom): Gradient/footer-accent
```

---

### HeroSection

Source: `sections/HeroSection.tsx`, `sections/HeroContentSection.tsx`.

Frame (1440×816px):
```
Frame: HeroSection/Desktop
  Fill: Gradient (linear 90deg, Color/Primitive/mono/900 → Color/Primitive/surface/light)
  Children:
    Text (display heading): display size, weight 900, white, max-width ~700px
    Text (sub-heading): h2, Color/Semantic/text/secondary
    Frame (CTA row, gap=Spacing/6)
      Button instance (Primary, lg) → "BOOK TICKETS"
      Button instance (Ghost, lg) → "Learn More"
    Text (event details) → body-sm, Color/Semantic/text/secondary
```

---

### SponsorsSection

Source: `sections/SponsorsSection.tsx` + individual `*SponsorSpotlight.tsx`.

Frame (1440px, hug height):
```
Frame: SponsorsSection/Desktop
  Fill: Color/Semantic/background/page
  Padding: Spacing/24 (96px)
  Children:
    Text (section title) → h2
    Text (section description) → body, Color/Semantic/text/secondary
    Frame (sponsor grid, wrap, gap=Spacing/6)
      SponsorLogoCard instances × N (Tier=Headline)
    Frame (support sponsors, smaller grid)
      SponsorLogoCard instances × N (Tier=Support)
```

---

### Remaining Sections

For each remaining section, follow the same pattern:
1. Create a 1440px frame named `{SectionName}/Desktop`
2. Set fill from `Color/Semantic/background/page` or `background/surface` as appropriate
3. Padding from Spacing variables (match source px values to nearest token)
4. Instance molecules/atoms as children
5. Use text placeholders for dynamic content
6. Screenshot + verify

**Section list:** TestimonialsSection, WhatToExpectSection, AudienceSection, SignUpSection, FaqSection, CalloutSection, SponsorCalloutSection, AboutSection, GalleryGridSection, VideoSection, HowToApplySection, EventOrganiserSpotlight, ImageSection.

---

## Organism Placement

On `🔒 _DS Components`, place in "Organisms" section starting at x=5000.
Stack vertically with 200px gap between each organism frame.

---

## After All Organisms

```
Phase 7 complete — Organisms

✅ Header (desktop + mobile)
✅ Footer (desktop)
✅ HeroSection (desktop)
✅ SponsorsSection (desktop)
✅ [N more sections]

Total: N organism frames built.
Proceeding to Phase 8 — Foundations Page.
```
